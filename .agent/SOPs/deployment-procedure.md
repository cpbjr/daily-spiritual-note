# Deployment Procedure: Daily Spiritual Note

**Last Updated:** 2026-12-06
**Purpose:** How changes get from development to production

---

## Overview

This is a Python job scheduled by **Hermes cron** on a private VPS. Deployment is automated via GitHub Actions: pushing to `main` triggers an SSH-based `git pull` on the server within ~30 seconds.

| Item | Value |
|------|--------|
| **App directory** | `<APP_DIR>` (recorded in the private ops note, not in this repo) |
| **Server** | a private VPS, reachable only by the deploy user |
| **GitHub repo** | `https://github.com/cpbjr/daily-spiritual-note` |
| **Schedule** | Hermes cron `daily-spiritual-note` — `0 4 * * *` America/Denver (4:00 AM MT) |
| **Wrapper** | `~/.hermes/scripts/daily-spiritual-note.sh` → `main.py` |

**AI path (production defaults):** primary `xai-oauth` / `grok-4.3` (Hermes SuperGrok OAuth on the server), fallback `nous` / `Hermes-4-405B`.

---

## Normal Deployment Flow

```
Edit → commit → git push origin main → GitHub Action deploys → server updated
```

1. Make changes and push to `main` (or merge a PR).
2. GitHub Action (`.github/workflows/deploy.yml`) SSHes into the server as the deploy user and runs `git pull origin main`.
3. Changes are live within ~30 seconds.
4. The next Hermes cron run picks up the new code (or re-run the job to verify).

**The `.env` file on the server is NOT in git** — it stays untouched by deployments.
`venv/`, `logs/`, and local secrets are ignored by git.

---

## GitHub Actions Setup

Workflow: `.github/workflows/deploy.yml`.

### Secrets (repo Settings → Secrets and variables → Actions)

| Secret | Purpose |
|--------|---------|
| `DEPLOY_SSH_KEY` | Private key authorized for the deploy user on the server |

The private key is never committed. Its matching public key belongs in the deploy user's `authorized_keys`.

### If the Action fails

1. Check the Actions tab on GitHub for error output.
2. Common causes: SSH key rotated or removed, server unreachable, git conflict on the server.
3. Manual fallback:

```bash
ssh <DEPLOY_USER>@<SERVER> 'cd <APP_DIR> && git pull origin main'
```

---

## Server Git Setup

```bash
cd <APP_DIR>
git remote -v
git log --oneline -3
git status
```

Keep the working tree clean of uncommitted production-only edits (or commit them).
`.env` is safe because it is gitignored.

---

## Cron Configuration

**Scheduler:** Hermes (`daily-spiritual-note`, job id may vary).
**Not** a system crontab on the server.

```bash
# Cron wrapper
~/.hermes/scripts/daily-spiritual-note.sh

# App logs
<APP_DIR>/logs/cron-YYYYMMDD.log
```

To check recent execution:

```bash
tail -50 <APP_DIR>/logs/cron-$(date +%Y%m%d).log
```

---

## Legacy host

Earlier production ran on a different host. Its crontab for this app stays **disabled** to avoid duplicate emails, and the deploy workflow no longer targets it.
