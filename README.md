# Appnary schedules

Two timed calls to the Appnary apps. This repository is public only because scheduled GitHub
Actions workflows in it then run on the free public minutes; it holds no code and no secrets,
and both endpoints are unauthenticated by design (they only start work the app already does on
its own timer, and each store is handled at most once a day).

| Workflow | Call |
|---|---|
| `vigil-auto-scan.yml` | `POST https://cp.appnary.com/api/vigil/auto-scan` every 30 minutes |
| `vigil-weekly-report.yml` | `POST https://cp.appnary.com/api/vigil/weekly-report` Mondays 07:00 UTC |

Why not from the app repo (`Appnary/cp.appnary.com`)? Its workflows were registered and active but
no `schedule`-triggered run has ever happened there, including the weekly report's Monday cron. The
same workflows live here so the timer does not depend on the private repo's Actions allowance.

## Status: dormant

Scheduled workflows do not fire for this account at all: a fresh public repo with a
`*/5 * * * *` cron produced no runs, and both org repos have zero `schedule` runs in their
history. Manual (`workflow_dispatch`) runs work, so this is scheduling, not Actions.

The app no longer depends on this: the background scan rides on ordinary traffic
(`OpportunisticScan` in cp.appnary.com), so a health check, a merchant visit or a Shopify
webhook starts a batch at most every 30 minutes. These workflows are kept for whichever
scheduler does work again.
