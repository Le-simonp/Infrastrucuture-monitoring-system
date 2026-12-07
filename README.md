# Infrastructure Monitoring System

Stack: **Prometheus** + **Node Exporter** + **cAdvisor** + **Alertmanager** + **Grafana**, semuanya jalan via Docker Compose.

```
Node Exporter (metrik host) ─┐
cAdvisor (metrik container) ─┼─> Prometheus ─> Grafana (dashboard)
Prometheus itself ───────────┘        └─> Alertmanager (notifikasi)
```

## Cara pakai

```bash
docker compose up -d
docker compose ps
```

| Service       | URL                    |
|---------------|------------------------|
| Grafana       | http://localhost:3000  |
| Prometheus    | http://localhost:9090  |
| Alertmanager  | http://localhost:9093  |

Login Grafana: lihat `.env` (ganti password sebelum dipakai serius).
Dashboard **Infrastructure Overview** otomatis muncul di folder *Infrastructure*.
Untuk dashboard lebih lengkap: Grafana > Dashboards > Import > ID **1860** (Node Exporter Full).

## Cek target

Buka http://localhost:9090/targets, semua harus berstatus **UP**.

## Monitor server lain

1. Install/jalankan node_exporter di server tujuan (port 9100).
2. Tambahkan target di `prometheus/prometheus.yml` (lihat contoh `node-remote`).
3. Reload tanpa restart: `curl -X POST http://localhost:9090/-/reload`

## Alert

Aturan ada di `prometheus/alert.rules.yml` (InstanceDown, HighCPU, HighMemory, DiskAlmostFull).
Atur tujuan notifikasi (webhook/Telegram/email) di `alertmanager/alertmanager.yml`.

## Catatan platform

- **Linux**: jalan langsung.
- **Windows/macOS (Docker Desktop)**: Node Exporter dan cAdvisor membaca VM Docker, bukan host Windows aslinya. Untuk host Windows pakai `windows_exporter`, lalu tambahkan sebagai target di Prometheus.

## Struktur

```
.
├── docker-compose.yml
├── .env
├── prometheus/        prometheus.yml, alert.rules.yml
├── alertmanager/      alertmanager.yml
└── grafana/
    ├── provisioning/  datasource + dashboard provider
    └── dashboards/    infra-overview.json
```
