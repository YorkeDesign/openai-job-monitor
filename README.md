# openai-job-monitor
Daily OpenAI job monitoring for San Francisco roles

A GitHub Actions job pulls OpenAI's open roles from the Ashby public job-board API once a day, keeps the ones in San Francisco or the Bay Area, tracks each role's first-seen, last-seen and closed dates in a JSON database committed back to this repo, and emails a digest of new roles. A static dashboard (`Index.html`, served by GitHub Pages on the domain in `CNAME`) reads `job_data/dashboard_data.json`.

## Status (checked 2026-11-29)

- **The daily run is broken.** Every scheduled run since 2026-11-06 has failed at `actions/setup-python`: `ubuntu-latest` is now Ubuntu 26.04, which has no Python 3.9 build. The last good data is from 2026-11-05 (569 active SF roles, 32 closed). Fixing it means pinning a supported Python (or the runner) in `.github/workflows/main.yml`.
- **CV matching is not wired in.** `job_matcher.py` holds a keyword scorer and an optional Claude API scorer, but `openai_job_monitor.py` never imports it, so no role in `job_data/` carries a `match_analysis` and the dashboard's match-score sort has nothing to sort on. The workflow's `enable_cv_matching` and `profile_path` config keys are read by nothing.

## Tech Stack

- **Language / runtime:** Python 3.9 in CI (stdlib + `requests`, `schedule`).
- **Data source:** OpenAI careers via the Ashby public job-board API (no key required), filtered on location text containing "san francisco", "sf" or "bay area" (primary or secondary location).
- **Notifications:** Gmail SMTP for the digest email, with an optional CSV attachment; departments listed in `excluded_departments` are left out of the email.
- **Frontend:** static `Index.html` dashboard served via GitHub Pages (custom domain via `CNAME`).
- **Hosting / scheduling:** GitHub Actions cron at 20:00 UTC (9 AM NZDT), plus manual `workflow_dispatch`; no server.
- **Storage:** flat JSON files under `job_data/` (`openai_jobs_database.json`, `current_openai_jobs.json`, `dashboard_data.json`) committed back to the repo by the Action.

### Paid services

None in operation. `job_matcher.py` would call the Anthropic API (`claude-3-5-sonnet-20241022`, metered per token) if it were wired in and given `ANTHROPIC_API_KEY`; today it is not, and the workflow passes no such key. Ashby, Gmail SMTP and GitHub Actions/Pages are free.

## Running locally

```bash
cp config.example.json config.json   # fill in the Gmail sender, recipient and app password
pip install requests schedule
python openai_job_monitor.py --run-once
```

Without `--run-once` it stays running and checks daily at `check_time`. Never commit `config.json`: it holds the Gmail app password, and CI writes its own from Actions secrets.
