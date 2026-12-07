# UTH Coffee Backup Information

Recorded: **2026-12-07 13:54 ICT (UTC+7)**. Source information was queried directly. Odoo/PostgreSQL were not stopped and no write was made to either source database.

## MAIN

| Property | Value |
| --- | --- |
| Database | `uth_coffee_test` |
| Source database size | 87,391,255 bytes (`pg_database_size`) |
| Backup file | `UTH_Coffee_MAIN_uth_coffee_test_20261207.zip` |
| Path | `07_Database_Backup/UTH_Coffee_MAIN_uth_coffee_test_20261207.zip` |
| ZIP size | 24,698,059 bytes (about 23.55 MiB) |
| Odoo | `19.0-20261114` (ZIP manifest) |
| PostgreSQL | Server/tool `16.14`; ZIP manifest records major version `16.0` |
| SHA-256 | `B1131312688CB13D4F63D182FC55A1897FE0028DA4A6C18397D522DF9C8BA7A6` |
| ZIP contents | `dump.sql`, `manifest.json`, 661 filestore entries |
| Checks | PASS: manifest parsed; database/version match; every ZIP member read to end with no CRC/decompression error |
| Restore trial | Not performed. Requires a new isolated database/host and separate confirmation |

MAIN filestore source: `C:\Users\LENOVO\AppData\Local\OpenERP S.A\Odoo\filestore\uth_coffee_test` (661 files, 41,309,487 bytes before packaging).

## QA

| Property | Value |
| --- | --- |
| Database | `uth_coffee_qa` (confirmed in the running PostgreSQL catalog) |
| Source database size | 75,799,575 bytes |
| Backup ZIP | Not created |
| Filestore | Path not confirmed: QA service configuration was denied read access; no QA folder exists under MAIN `data_dir` |
| Checks/restore | Not performed; no QA ZIP is available to check |

Do not treat the MAIN archive as a QA archive. Completing QA requires read access to the QA service configuration/directory, or an administrator to provide the exact QA `data_dir` and grant filestore read access. Then create an Odoo-native QA ZIP and record/check its checksum in the same way.

## Validation limits

ZIP checks confirm Odoo archive structure, manifest, presence of the SQL dump, and CRC integrity for every compressed member. No actual restore was run because that would create a new database and requires separate confirmation under the handover requirements. Odoo UI restoration has therefore not yet been demonstrated.