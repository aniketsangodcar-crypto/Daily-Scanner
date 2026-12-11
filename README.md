# Daily Scanner

Automated India Institutional Equity Screener (v8.2).

## Live dashboard
https://aniketsangodcar-crypto.github.io/Daily-Scanner/

## Automation
GitHub Actions runs the screener every day at **9:45 AM India Standard Time** (04:15 UTC). It also runs on pushes to `main` and can be started manually from the Actions tab. Scheduled starts can be delayed slightly by GitHub during periods of high load.

The workflow:
1. Installs the Python dependencies.
2. Restores the screener's local data cache.
3. Runs `institutional_screener.py`.
4. Publishes the latest interactive dashboard, dual-approval view, and available CSV/PDF exports to GitHub Pages.

## Files
- `institutional_screener.py` — screener engine.
- `screener_config.json` — cloud-friendly settings.
- `.github/workflows/daily-screener.yml` — daily automation and deployment.
- `requirements.txt` — Python dependencies.

## Enable Pages
If this repository has not had Pages enabled before, open **Settings → Pages** and select **GitHub Actions** as the build/deployment source.

## Privacy
This is a public repository and its Pages site is public. Do not commit API keys, tokens, private holdings, or `investment/Portfolio_Tracker.xlsx`. Personal portfolio files are excluded by `.gitignore`.

## Data caveat
The screener's own notes identify some fields (such as promoter pledge, auditor changes, related-party details, and FII/DII breakdown) as unavailable from its current data sources. Treat the output as research support, not investment advice.
