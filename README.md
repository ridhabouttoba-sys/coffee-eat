# COFFEE EAT — Digital Menu (FR / عربي · Light & Dark)

Single-file luxury digital menu (`index.html`) for **COFFEE EAT**, Sorecal - Bab Ezzouar.

## Manage the menu from Google Sheets
1. Import `coffee-eat-menu.csv` into a Google Sheet (File → Import → Upload).
2. File → Share → Publish to web → select the sheet → **CSV** → Publish.
3. Paste the URL into `CONFIG.googleSheetCsvUrl` at the top of `<script>` in `index.html`, then redeploy.

Columns: `category,category_ar,name,name_ar,description,description_ar,price,image_url,available`
- `category` / `category_ar`: `Group / Section` (e.g. `Pizzas / Signature` and `البيتزا / بيتزا الشيف الخاصة`) — the group becomes a category pill, the section a sub-heading.
- `price`: number in DA (e.g. `1500`).
- `available`: `oui` to show, `non` (or `no` / `false` / `0`) to hide instantly.

## Deploy
```bash
npx wrangler pages deploy . --project-name=coffee-eat
```
