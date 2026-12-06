## Active Tasks

**Last Updated:** 2026-08-15

- [x] 2026-08-15: 4 AM cron crashed — template required `readings.firstReading`; Assumption API JSON omitted it. Guarded firstReading like psalm/secondReading. Manual resend delivered.
- [x] catholic-readings-api `readings/2026/08-15.json` firstReading restored (Revelation 11:19A; 12:1-6A, 10AB). Pushed `900503b`.
- [/] Monitor cron execution and log reliability on production server.
  - Deployment now automated via GitHub Actions (push to main → git pull on the server)
  - Check cron.log periodically: `ssh <DEPLOY_USER>@<SERVER> "tail -50 <APP_DIR>/cron.log"`
  - **2026-06-29:** Cron missed today — `run.sh` had the wrong `cd` path. Fixed and deployed. PR #2 merged. Email fired manually.
- [ ] Add support for attachments or liturgical images (optional).

---

> [!TIP]
> Completed tasks have been moved to `.agent/Tasks/completed/2026-01/` for historical record.
