# Smart Fraud Radar

نسخة ويب من لوحة محاكاة كشف الاحتيال، باللغتين العربية والإنجليزية. البيانات اصطناعية ولا يوجد اتصال فعلي بالبنوك أو كليك.

## User requirements

- طلبت المستخدمة الحفاظ على HTML وCSS وJavaScript المرفق كما هو دون تعديل أو إعادة تصميم.
- لا تضف وظائف مصرفية حقيقية أو تنشر الموقع دون موافقتها.

## Run & operate

- Start the managed workflow `artifacts/smart-fraud-radar: web`.
- Main preview: `/`. Exact latest uploaded document: `/dashboard.html`.
- Previous website, preserved without modification: `/previous.html`.
- `pnpm run typecheck` checks the workspace.
- `node scripts/verify-fraud-source.mjs` verifies byte-for-byte preservation.
- With the web workflow running: `node scripts/smoke-fraud-radar.mjs`.
- Browser tests use the system Chromium package configured in `.replit`.

## Structure

- `artifacts/smart-fraud-radar/`: standalone React-Vite frontend.
- `public/dashboard.html`: unchanged latest uploaded document.
- React only hosts that document in a full-viewport iframe, keeping its styles, scripts, and interactions isolated from the scaffold.
- `.migration-backup/attached_assets/`: tracked original uploads; `.migration-backup/index.html`: previous website.
- The API and canvas packages are pre-existing workspace scaffolding, not requirements of this client-only site.

## Publishing

The web artifact is configured with `serve = "static"`, its Vite build command and `dist/public` output directory. Publishing is not performed by this task; the user must approve final publishing in the Publishing interface after merging.

No database setup, schema changes, or runtime server are needed by this website. The post-merge script installs dependencies only.
