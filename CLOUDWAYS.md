# next-npm-csr · Cloudways deploy

| Field | Value |
|-------|-------|
| Framework Preset | Next.js |
| Package Manager | npm |
| Build Command | `npm install && npm run build` |
| Output Directory | `.` *(project root — not `out` alone)* |
| Entry File | `server.js` |
| Start Command | `npm start` |
| Node | >=18.18.0 |

## How it works

1. `npm run build` runs `next build` with `output: 'export'`, creating the static CSR bundle in `out/`.
2. `npm start` runs `server.js` in production mode, which serves files from `out/` with SPA fallback.
3. `GET /healthz` is handled directly by `server.js` for platform health checks.

## Notes

- **Do not** set Output Directory to `out` only — `server.js` lives at the project root and must be included in the deploy.
- The app listens on `process.env.PORT` (Cloudways sets this automatically).
- Regenerate `package-lock.json` with `./generate-lockfile.sh` before pushing if you change dependencies.

## Verify after deploy

```bash
curl https://your-app-url/healthz
# → {"ok":true,"mode":"next-custom-csr","runtime":"node v..."}
```
