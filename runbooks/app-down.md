# Runbook: AppDown (severity: page)

**Meaning.** For 30 seconds Prometheus could not scrape `lab14-app`, or the target does not exist at all.

**Impact.** The service is probably unavailable to every user. While AppDown fires, Alertmanager inhibits
HighErrorRate and HighLatencyP95.

## Check, in this order
1. Is the container running? `docker compose ps -a lab14-app`
2. Does it answer? `curl -si http://localhost:8000/healthz`
3. Why did it stop? `docker compose logs --tail 50 lab14-app`
4. Prometheus → Status → Target health, and the query `up{job="lab14-app"}`.
5. Last lines before the outage, in Loki: `{service="lab14-app"}`
6. App answers but the target is DOWN: check `monitoring/prometheus.yml` and the compose network.

## Fix
- Stopped: `docker compose start lab14-app`
- Crashing: revert the last change, then `docker compose up -d --build lab14-app`
- Planned maintenance: create a silence first
  `docker compose exec alertmanager amtool --alertmanager.url=http://localhost:9093 silence add alertname=AppDown --duration=15m --comment="planned restart" --author=<you>`

Resolved when the target is UP and the webhook prints `[RESOLVED] AppDown`.

## Escalate
Not back within 10 minutes: the app owner, then whoever runs the Docker host.
