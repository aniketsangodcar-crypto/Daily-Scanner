# Daily Scanner

Automated India Institutional Equity Screener.

## Schedule
GitHub Actions is configured for 9:45 AM India Standard Time (04:15 UTC), daily. GitHub may start scheduled jobs a little later during periods of load.

## Setup
1. Add the screener engine as `institutional_screener.py` in the repository root.
2. Keep optional companion modules (for example `ft_dashboard.py` and `ft_kronos.py`) alongside it if you use them. The engine has a legacy-dashboard fallback if `ft_dashboard.py` is absent.
3. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
4. Run the **Daily Institutional Screener** workflow once manually from the Actions tab to verify the first build.

The workflow stores the screener cache between runs and publishes the latest dashboard to GitHub Pages.

## Data and privacy
Do not commit personal portfolio workbooks, API keys, tokens, or private holdings to this public repository. The published dashboard and any CSV/PDF files in the Pages artifact are publicly accessible.
