# RA Sales Board

Lead tracking and performance dashboard for a stock market research analyst (RA) business.

## Deploy on Vercel
1. Create a new GitHub repository and upload these files to its ROOT (`index.html` must be at the top level).
2. In Vercel: Add New -> Project -> import the repository.
3. Framework Preset: Other. Leave Build Command and Output Directory empty. Deploy.

## Notes
- This is a static site (one `index.html`). Data is saved in the visitor's own browser (demo mode), so it is not shared between employees.
- Sample data loads on first open. Use browser site-data clearing to reset it.
- For shared data and per-employee privacy, a backend such as Firebase or Supabase is needed.
