# Monitoring Stack (Prometheus + Grafana)

Стек мониторинга хоста и Docker-контейнеров на базе Docker Compose:
* **Prometheus** (`:9090`) — сбор и хранение метрик
* **Grafana** (`:3000`) — визуализация дашбордов и алертинг в Telegram
* **Node Exporter** (`:9100`) — метрики ОС и железа
* **cAdvisor** (`:8080`) — метрики Docker-контейнеров

## Запуск
* Запуск стека: `docker compose up -d`
* Остановка стека: `docker compose down`
