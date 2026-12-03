# lab14-observability

Practice 14 (Track B, Docker Compose): a Flask app with RED metrics and JSON logs, Prometheus with
recording and alert rules, Alertmanager with a webhook, Grafana with a provisioned dashboard, Loki and
Grafana Alloy.

## Run

```bash
echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env
docker compose up -d --build
```

| What | Where |
|---|---|
| App | http://localhost:8000 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Grafana (user `admin`, password in `.env`) | http://localhost:3000 |
| Notifications | `docker compose logs -f webhook` |

Dashboard: [dashboards/lab14.json](dashboards/lab14.json). Rules: [monitoring/rules.yml](monitoring/rules.yml).
Runbooks: [runbooks/](runbooks/). Stop with `docker compose down -v`.
