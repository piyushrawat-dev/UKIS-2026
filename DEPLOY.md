# Deploying e-Prastav on AWS Amplify (Gen 3)
The repo currently holds only docs and specs (no `package.json`, no source). `amplify.jsonc` publishes `public/` (a placeholder page) so a deploy succeeds. Replace it when the app exists.
## Current setup
- Amplify Gen 3 app `e-prastav`, region `ap-south-1`, connected to `github.com/piyushrawat-dev/UKIS-2026`.
- Every push to `main` deploys to production: https://e-prastav.amplify.app
- `amplify.jsonc` overrides the build settings stored on the app (`npm install` / `npm run build` / `dist`).
## Useful commands
- Check credentials: `aws amplifygen3 app list --region ap-south-1`
- App overview: `aws amplifygen3 app get --app e-prastav --region ap-south-1`
- Deployments: `aws amplifygen3 deployment list --app e-prastav --env production --region ap-south-1`
- Build log of a deployment: `aws amplifygen3 logs get --log-type build -d <id> --app e-prastav --env production --region ap-south-1`
- Deploy local files to preview without pushing: `aws amplifygen3 deploy --region ap-south-1`
## When the real app is added
- Vite/React SPA: set `deploy.install` to `npm ci`, `deploy.build` to `npm run build`, `output_directory` to `dist`, and add `"spa_fallback"` (see the skill's `core-routes.md`).
- Next.js: run `aws amplifygen3 create` and keep the generated `deploy` block. Needs `next` 15.5.15+ or 16+.
- Node.js API (the design calls for a Node API plus PostgreSQL): use `@aws-amplifygen3/adapter-nodejs` as `deploy.build`, and the Gen 3 managed Postgres backend (`aws amplifygen3 app edit --backend add`). Background-job workers, OCR, malware scanning and object storage are not served by Amplify Hosting and need separate AWS services. The design also requires data-sovereignty approval before choosing a provider.
## Environment variables and secrets
None required today. Names will be added here as the app defines them. Set with `aws amplifygen3 var set <NAME>` and `--secret` for secrets. Never put secrets in `VITE_*`/`NEXT_PUBLIC_*` or commit `.env*`.
