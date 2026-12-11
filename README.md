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
