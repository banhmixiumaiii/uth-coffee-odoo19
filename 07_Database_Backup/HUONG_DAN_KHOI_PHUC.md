# UTH Coffee Restore Guide

## 1. Scope and available files

The native Odoo ZIP for MAIN is `07_Database_Backup/UTH_Coffee_MAIN_uth_coffee_test_20261207.zip`. It contains `dump.sql`, `manifest.json`, and the filestore. Restore it with Odoo Database Manager. Do not use `pg_restore` for this ZIP.

The QA ZIP is not available yet. Do not treat the MAIN archive as a QA backup. Complete the QA archive and checksum in `BACKUP_INFO.md` before restoring QA.

## 2. Prepare an isolated restore host

1. Install a compatible Odoo Community 19 build (the archive manifest reports `19.0-20261114`) and PostgreSQL (the source server runs `16.14`). Install a compatible wkhtmltopdf if PDF output is required.
2. Copy `02_Ma_nguon/uth_coffee_management` into a custom addons folder. Add its parent folder and the standard Odoo addons folder to `addons_path`.
3. Use an isolated Odoo/PostgreSQL environment for a restore trial: separate ports, a separate `data_dir`, restricted access, and no connection to the live MAIN/QA service. Never overwrite an active database.
4. Give the Odoo service account read access to source code, write access to its `data_dir`, and database access. Configure the database manager master password locally. Do not put passwords or tokens in Git or handover documents.

## 3. Restore database and filestore

1. Start Odoo and PostgreSQL in the isolated environment using the destination host's approved procedure. Open `http://127.0.0.1:<isolated-port>/web/database/manager`.
2. Choose **Restore Database**, enter the destination Odoo master password, select the ZIP, and use a new database name such as `uth_coffee_test_restore_20261207`. Never reuse a live database name.
3. Odoo imports `dump.sql` and places the filestore under `data_dir/filestore/<destination-database-name>`. Wait for the success response; do not interrupt the operation.
4. Sign in to the new database and confirm the Apps screen opens without missing-module errors.
5. If Database Manager is disabled, restore on a separate isolated host using the DBA process for that host. Do not enable database management or change the live service configuration just to restore a backup.

## 4. Module and configuration after restore

- The ZIP records which modules were installed when it was made. The handover source folder supplies `uth_coffee_management`. Put the source in `addons_path` before opening the restored database. If module source and database versions do not match, stop and reconcile the handover version; do not upgrade MAIN/QA directly.
- Confirm `uth_coffee_management` and its POS, Restaurant, Self Order, Inventory, Purchase, MRP, Accounting, and Contacts dependencies are installed.
- Set PostgreSQL host/port, `data_dir`, `addons_path`, `dbfilter`, proxy mode, base URL (`web.base.url`), and certificates for the destination host. Re-enter passwords and tokens from an approved secret store; do not copy live secrets into this package.
- Review email/SMTP, scheduled jobs, payment providers, webhooks, external integrations, tunnels, and user access. On a test clone, disable external email/payment and side-effecting jobs until explicitly approved.
- If the hostname or database name changes, review Self Order links, QR/link tracker records, table names, POS configuration, and attachments. Reprint QR codes if their URLs no longer work.
- Install a compatible wkhtmltopdf and check PATH/bin_path when invoice or report PDF output is needed.

## 5. Post-restore business checks

Run sample transactions only in the isolated database. Do not interact with a live POS session.

- **POS:** sign in as an employee; check POS settings, products, prices, tables, and payment methods. In the clone, open a trial session, place a sample order, use a test payment method, check the receipt, and close the trial session.
- **Self Order and QR:** open the ordering page and verify shop/table/menu/images/prices. Scan at least one indoor and one outdoor QR. Add an item and submit the sample order; confirm it reaches POS. Do not use real payments or webhooks.
- **Inventory and recipes:** check bills of materials, stock, and ingredient moves after the sample order; check a refund on the clone and reconcile quantities.
- **Purchase/accounting:** check vendors, purchase orders, receipts, vendor/customer invoices, and posting state using test records.
- **Reports:** open session sales and inventory reports and export a PDF. Review Odoo/PostgreSQL logs and browser errors.
- Compare attachment counts and open sample images/banners/documents to detect missing filestore data. Record the result, time, clone database name, and ZIP checksum.

## 6. Backup handling

Keep the ZIP and `BACKUP_INFO.md` in access-controlled handover storage. Encrypt storage when copying or archiving it. Recompute SHA-256 after each transfer. Do not commit or push ZIPs, database dumps, filestore, passwords, or tokens to GitHub.