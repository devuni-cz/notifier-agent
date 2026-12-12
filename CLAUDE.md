# notifier-agent

Composer balíček `devuni/notifier-agent` (namespace `Devuni\Notifier\`) — Laravel klient pro control plane [notifier.devuni.cz](https://notifier.devuni.cz) (repo `notifier-devuni-cz`). Instaluje se do klientských i interních Laravel aplikací a dělá: šifrované (AES-256 ZIP) zálohy DB a `storage/app/public` nahrávané po chuncích do control plane, restore vlastních záloh, hourly heartbeat a zobrazování oznámení (Filament banner / Blade komponenta / data pro Inertia). Nahrazuje starý `devuni/notifier-package` (`conflict` v `composer.json`). Veřejný balíček na Packagistu, licence MIT.

- Repo je na **GitHubu** (`github.com/devuni-cz/notifier-agent`), ne na GitLabu: pull requesty, CI = GitHub Actions. Kód, komentáře, README, CHANGELOG anglicky; `TODO.md` a plány v `docs/` česky.
- PHP `^8.4`, Laravel `^12.55 || ^13.14`, testy Pest 4/5 + Orchestra Testbench. `composer.lock` je v `.gitignore` (knihovna).

## Struktura

- `src/NotifierServiceProvider.php` — registrace configu, commandů, route, views, Blade komponenty a Filament render hooků (jen když existuje `filament/support`).
- `src/Commands/` — `notifier:install` (wizard, zapisuje `NOTIFIER_*` do `.env`), `notifier:check`, `notifier:database-backup`, `notifier:storage-backup`, `notifier:heartbeat`, `notifier:database-restore`, `notifier:storage-restore`.
- `src/Controllers/NotifierSendBackupController.php` + `src/Middleware/VerifyNotifierTokenMiddleware.php` + `routes/web.php` — trigger endpoint `POST {prefix}/backup` (control plane jím spouští zálohy). `src/Jobs/ProcessBackupJob.php` = queue varianta.
- `src/Services/` — `NotifierApiClient`, `ChunkedUploadService`, `NotifierDatabaseService`/`NotifierStorageService` (backup), `NotifierRestoreService`, `VerifiedArchive`, `HeartbeatService`, `AnnouncementsService`.
  - `Services/Database/` — dumpery/importéry MySQL a PostgreSQL (vč. YugabyteDB `ysql_dump`/`ysqlsh`), `SqlDirectiveGuard` a `PsqlScriptScanner` (kontrola SQL dumpu před importem).
  - `Services/Zip/` — `CliZip*` (7z) a `PhpZip*` (ext-zip), `BackupSeal` (pečeť v ZIP komentáři, od 1.9.0), ochrana proti velikosti po rozbalení.
- `src/Interfaces/` — kontrakty dumperů/importérů/ZIP; změna signatury je breaking pro vlastní implementace v aplikacích (viz CHANGELOG 1.9.0 „Upgrading").
- `config/notifier.php` — všechny `NOTIFIER_*` klíče, `excluded_tables`, `excluded_files`. Nový klíč = i řádek v README tabulce Configuration.
- `resources/views/` — announcements banner (Blade + Filament). `resources/boost/` — Laravel Boost guideline (`guidelines/core.md`) a skill `notifier-restore`; `tests/Unit/BoostResourcesTest.php` hlídá, že zmíněné commandy/volby/klíče existují — při přejmenování commandu nebo klíče uprav i tyto soubory.
- `tests/Unit/`, `tests/Feature/`, `tests/Filament/` (vlastní TestCase třídy pro varianty Filament hooků), `tests/Fixtures/seal/`.
- `docs/` — `RELEASE_GUIDE.md`, plány (`consumer-migration-plan.md` = migrace klientů z notifier-package, `multi-site-failover-plan.md`, `remediation-plan-2026-06-30.md`). `TODO.md` = backlog z auditu (reference `soubor:řádek` mohou být zastaralé).

## Příkazy

PHP nástroje pouští globální Herd PHP 8.5 (vyhovuje `^8.4`). `composer.lock` v repu není, `composer install` tedy řeší závislosti nanovo.

```powershell
composer test              # vendor/bin/pest --order-by random
composer analyse           # PHPStan (Larastan) level 5 nad src/
composer format            # Pint (vlastní pravidla v pint.json: final_class, strict_types, strict_comparison, ordered_class_elements…)
composer lint:check        # pint --test + phpstan + rector --dry-run (bez zápisu)
composer check             # lint (PÍŠE změny: pint + rector) + test
vendor/bin/pest tests/Unit/Services/Zip/PhpZipCreatorTest.php   # jeden soubor
```

- Testy běží na SQLite `:memory:` (Testbench) a `Http::preventStrayRequests()` je globálně v `tests/TestCase.php` — každý HTTP volající test musí `Http::fake()`.
- Některé testy se samy skipnou bez nástrojů: 7z (CI ho instaluje a hlídá), `mysqldump`, pg klienti. Několik testů je `skipOnWindows()`/`onlyOnWindows()` (psql přes stdin vs. pracovní kopie na Windows) — zelený běh na Windows tedy nepokrývá vše, co běží v CI na Ubuntu.
- `tests/Feature/PostgresFailedRestoreTest.php` běží jen s `NOTIFIER_TEST_PGSQL_PORT` a **zakládá/maže databáze na zadaném clusteru** — jen jednorázový PostgreSQL cluster, nikdy lokální Postgres s projektovými DB (5432). Na Windows nastav i `NOTIFIER_TEST_PGSQL_BIN`.
- Rector se v CI nespouští (jen lokálně). CI (`.github/workflows/ci.yml`) = matrix PHP 8.4/8.5(/8.6 experimental) × Laravel 12/13/latest + PHPStan + `pint --test`; běží na push/PR do `main`/`develop` a týdně.
- `composer release` volá `scripts/release.sh` (bash, interaktivní, vytváří a pushuje tag) — nespouštět.

## Release

- SemVer, tag `vX.Y.Z` na `main`. **Push tagu = okamžitá publikace na Packagistu** všem konzumentům (Packagist nečeká na schválení). Renovate (`renovate-bot`) má pro `devuni/*` zapnutý automerge, takže nová verze se do sledovaných klientských repozitářů dostane bez review.
- Postup: změny do `CHANGELOG.md` pod `## [Unreleased]` (Keep a Changelog, sekce Added/Changed/Fixed/Removed, u breaking změn `### Upgrading`). Release dělá člověk přes GitHub Actions „Version Bump" (workflow_dispatch: přesune Unreleased do nové verze, commit + tag na `main`), workflow „Release" pak vytvoří GitHub Release z odpovídající sekce CHANGELOGu — bez sekce release selže.
- Tag ani release Claude nevytváří.

## Pasti a pravidla

- Balíček běží v produkci na desítkách webů: změna chování restore/backupu, výchozích hodnot configu nebo formátu archivu je kritická. Zpětnou kompatibilitu se staršími zálohami (nepečetěné před 1.9.0) a s oběma Laravel majory drž, dokud ji `composer.json` deklaruje.
- Restore přepisuje živá data: zachovej pořadí ověření pečeti před rozbalením, safety dump před importem, odmítání spustitelných souborů ve storage záloze a limity stahování/rozbalení. `--force` nesmí nahradit `--accept-unverified`.
- Tajemství (`NOTIFIER_BACKUP_CODE`, `NOTIFIER_BACKUP_PASSWORD`, `NOTIFIER_RESTORE_TOKEN`, `NOTIFIER_TRIGGER_SECRET`) se nesmí logovat ani objevit v argv procesu — ZIP heslo jde přes stdin, tokeny se porovnávají `hash_equals`, requesty s tokenem nesledují redirecty. Drž to i v nových cestách.
- Trigger route: `throttle` musí zůstat **před** ověřením tokenu (jinak brute-force tokenu).
- Filament je jen `require-dev`/`suggest`: v `src/` ho nikdy nepoužívej bez `class_exists` guardu.
- `nesbot/carbon` `3.12.0` je v `conflict` záměrně (rozbitý s Laravel 12.62+).
- `.env*` soubory jsou v `.gitignore`; tajemství nepatří ani do testů/fixtures (používej vymyšlené hodnoty).
