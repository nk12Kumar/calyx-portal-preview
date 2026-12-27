# Calyx — preview

A public preview of **Calyx**, a white-label employee and operations portal: identities, ID and
visiting cards, revocable QR badges, transfers, roles and audit — plus sales, production, inventory,
quality, service and traceability in the same sign-in.

**Live page:** https://nk12kumar.github.io/calyx-portal-preview/

## What this repository is

A showcase, not the source. It holds the landing page, two screenshots of the running application
and a download of the placeholder brand kit. The working source is private, and this repository is
never a dependency of it.

## What Calyx is

A staff portal you can rename and hand to any company. Every company name, legal name, mail domain,
logo, postal address and employee-number prefix is a placeholder driven from one file, so branding
another company is two commands instead of a week of search-and-replace:

```bash
python scripts/rebrand.py --brand brands/newco.json
python scripts/make_brand_assets.py
```

Stack: FastAPI · SQLAlchemy 2 · React 19 · TypeScript · Vite · SQLite or PostgreSQL.
Runs from a double-click on Windows, Docker Compose, or a portable folder that phones on the same
Wi-Fi can reach.

## Contents

| Path | What it is |
| --- | --- |
| `index.html` | The preview page (GitHub Pages, no build step) |
| `assets/sign-in.png`, `assets/directory.png` | Screenshots of the running portal |
| `assets/calyx-logo.svg`, `assets/calyx-cover.png` | Placeholder wordmark and 4K sign-in artwork |
| `assets/icon-*.png`, `assets/favicon.svg` | App icons generated from the same brand file |
| `assets/brand.json` | The identity file the artwork was drawn from |
| `download/calyx-brand-kit.zip` | The same assets, zipped for download |

## Notes

- The branding is intentionally fictional. `calyx.example` is a reserved domain that cannot resolve
  to anybody's real website.
- No customer data, employee records or credentials appear in this repository.
- Screenshots come from a local first-run instance with six fictional employees.
