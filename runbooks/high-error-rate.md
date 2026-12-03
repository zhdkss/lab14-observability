# Runbook: HighErrorRate (severity: page) and HighLatencyP95 (severity: ticket)

**Meaning.** HighErrorRate: more than 2 % of requests returned 5xx for 1 minute (with more than 0.5 req/s).
HighLatencyP95: p95 latency has been above 0.5 s for 1 minute.

**Impact.** Users see failed or slow requests, mostly on `/api/orders`.

## Check, in this order
1. Grafana → "lab14 — RED": when did it start, which route (panel "p95 by route")?
2. Prometheus (http://localhost:9090):
   - `job:http_errors:ratio_rate1m{job="lab14-app"}`
   - `sum by (route, status) (rate(http_requests_total{job="lab14-app"}[1m]))`
   - `histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))`
3. Grafana → Explore → Loki:
   - `{service="lab14-app"} | json | status >= 500`
   - `{service="lab14-app"} | json | duration_ms > 500`
   - take a `request_id` and read its whole story: `{service="lab14-app"} |= "<request_id>"`
4. Was something changed? `docker compose logs lab14-app | grep "chaos changed"`, `git log --oneline -5`.

## Fix
- Fault switch left on: `curl -X POST "http://localhost:8000/chaos?error_rate=0&slow_ms=0"`.
- Bad release or config: revert the commit, then `docker compose up -d --build lab14-app`.
- Hung process: `docker compose restart lab14-app`.

Resolved when the webhook prints `[RESOLVED]`.

## Escalate
Not improving after 15 minutes: the app owner; for `database timeout` errors, also the database owner.
