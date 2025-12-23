# Deploy (Cloudflare Pages)

## Struktur
- `index.html` (aplikasi)
- `functions/` (Cloudflare Pages Functions proxy JSONBin)
- `package.json` (opsional, hanya untuk build step menghasilkan `dist/index.html`)

## Cloudflare Pages Settings
- Framework preset: None
- Build command: `npm run build`
- Build output directory: `dist`

## Environment Variables (Cloudflare Pages)
- `JSONBIN_MASTER_KEY` = API key JSONBin (server-side)

## Notes
- Endpoint proxy tersedia di:
  - `/api/jsonbin/b`
  - `/api/jsonbin/b/:id`
  - `/api/jsonbin/b/:id/latest`
