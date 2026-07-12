# Separate dashboard applications

Each application has its own Vite entry point, package scripts, fixed data source, login gate, theme, and `dist` output.

## Resort Dashboard

```powershell
cd resort-dashboard
npm run dev
```

Reads date-based reports from `reports_resort` and renders them with `Competitor_Report_redesigned_profiles.html`.

## Gold Compi Dashboard

```powershell
cd gold-compi-dashboard
npm run dev
```

Reads reports from `GOLD_reports` and renders the selected report with the competitor profile template.

## Gold Sentiment Dashboard

```powershell
cd gold-sentiment-dashboard
npm run dev
```

Reads `fb_group_sentiment_reports` from the separate Gold Sentiment Supabase project. It creates one report card per date and injects every group for that date into `gold-dashboard-v11.html`.

## Production builds

Run `npm run build` inside each application. Each deployable build is written to that application's own `dist` directory.

The applications reuse the installed packages and shared report-rendering components from `report-dashboard`; they do not modify either Supabase database.
