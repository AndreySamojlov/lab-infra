# START / STOP
```bash
docker compose up -d
docker compose down
docker compose restart

# optional local-only service overlay; empty in the canonical platform repo
docker compose -f services/docker-compose.yml --env-file services/.env up -d --build
docker compose -f services/docker-compose.yml --env-file services/.env ps
docker compose -f services/docker-compose.yml --env-file services/.env logs --tail 50
```
# HEALTH-CHECK

|                             | cmd                                                                                                                                                                                                                                                                                                                                   | check                                                                                                                                                 | result                |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| **Доступ к серверу**        | ssh root@104.248.41.116<br>ssh root@lab-do                                                                                                                                                                                                                                                                                            | root@lab-01:~#                                                                                                                                        | → доступ есть         |
| **Контейнеры**              | docker ps                                                                                                                                                                                                                                                                                                                             | lab-n8n Up  <br>lab-postgres Up  <br>lab-grafana Up<br>lab-prometheus Up<br>lab-node-exporter Up<br>lab-cadvisor Up<br>lab-loki Up<br>lab-promtail Up | → все запущены        |
| **Ресурсы**                 | docker stats                                                                                                                                                                                                                                                                                                                          | CPU < 10%  <br>MEM < 50%  <br>нет аномалий                                                                                                            | → нагрузка норм       |
| **Локальная сеть (docker)** | docker exec lab-caddy wget -qO- http://n8n:5678  <br>docker exec lab-caddy wget -qO- http://grafana:3000                                                                                                                                                                                                                              | HTTP response получен                                                                                                                                 | → сервисы отвечают    |
| **Локальная сеть (caddy)**  | curl -vk --resolve n8n.samandrey.work:443:127.0.0.1 https://n8n.samandrey.work  <br>curl -vk --resolve grafana.samandrey.work:443:127.0.0.1 https://grafana.samandrey.work                                                                                                                                                            | Открыт UI                                                                                                                                             | → html получен        |
| **DNS**                     | nslookup n8n.samandrey.work                                                                                                                                                                                                                                                                                                           | Получен IP                                                                                                                                            | → IP = 104.248.41.116 |
| **Внешний доступ**          | https://n8n.samandrey.work/<br>https://grafana.samandrey.work/                                                                                                                                                                                                                                                                        | UI открывается                                                                                                                                        | → доступ извне есть   |
| **База данных**             | docker exec -it lab-postgres psql -U admin -d n8n                                                                                                                                                                                                                                                                                     | SELECT 1;                                                                                                                                             | → БД работает         |
| **Логи**                    | docker logs -t --tail 10 lab-n8n  <br>docker logs -t --tail 10 lab-postgres  <br>docker logs -t --tail 10 lab-grafana<br>docker logs -t --tail 10 lab-loki<br>docker logs -t --tail 10 lab-promtail<br>docker logs -t --tail 10 lab-prometheus<br>docker logs -t --tail 10 lab-node-exporter    docker logs -t --tail 10 lab-cadvisor | нет FATAL <br>/ crash<br>/ restart loop                                                                                                               | → сервисы стабильны   |
| **Локальный overlay services** | docker compose -f services/docker-compose.yml --env-file services/.env ps                                                                                                                                                                                                                                                             | overlay используется только если вы временно подняли свои приватные сервисы                                                                          | → overlay под контролем |



# COMMANDS

## Docker
docker compose up -d              # запуск всех сервисов  
docker compose down              # остановка  
docker compose restart           # перезапуск  
docker compose ps                # статус сервисов  
docker compose logs              # все логи (агрегировано)

docker compose up -d --force-recreate grafana   # пересоздать контейнер  
docker compose up -d --build                    # пересобрать (если есть build)

docker ps                      # список контейнеров  
docker stats                   # нагрузка (CPU / RAM)  
docker inspect lab-n8n         # подробности контейнера
## Optional services overlay
docker compose -f services/docker-compose.yml --env-file services/.env up -d --build
docker compose -f services/docker-compose.yml --env-file services/.env ps
docker compose -f services/docker-compose.yml --env-file services/.env logs --tail 50

Канонический platform repo держит `services/docker-compose.yml` пустым.
Если для эксперимента нужен внутренний сервис, держите его локально или в
отдельном project repo, а не коммитьте сюда бизнес-логику.
## Logs
docker logs --tail 50 lab-n8n  
docker logs --tail 50 lab-n8n-mcp  
docker logs --tail 50 lab-postgres  
docker logs --tail 50 lab-grafana  
docker logs -f lab-n8n         # realtime
docker logs -f lab-n8n-mcp
## PostgreSQL
docker exec -it lab-postgres psql -U admin -d n8n
Внутри:
SELECT 1;        -- проверка  
\dt              -- список таблиц  
\q               -- выход

1. SSH-туннель поддерживается автоматически: Windows Scheduled Task `lab-do-db-tunnel`
   (триггер «при входе в систему») держит `scripts\db-tunnel.ps1` живым — keepalive +
   авто-реконнект внутри скрипта, и перезапуск самой задачи, если процесс всё же
   упадёт целиком. Лог: `%USERPROFILE%\.lab-infra\db-tunnel.log`.
	- проверить статус: `Get-ScheduledTask -TaskName lab-do-db-tunnel`
	- **перед любым ручным запуском проверьте, не занят ли уже порт**:
	  `Get-NetTCPConnection -LocalPort 15432 -State Listen` — если что-то уже слушает,
	  не поднимайте второй туннель поверх. Разные несогласованные ad-hoc туннели на
	  один и тот же порт (без цикла реконнекта, без надзора) — сами по себе источник
	  нестабильности: конкурируют за порт и осиротевают без восстановления, когда
	  падают. Используйте общий supervised-туннель выше, а не отдельный `ssh -L 15432:...`.
	- разовый ручной запуск (только если задача не заведена на этой машине):
	  `powershell -File scripts\db-tunnel.ps1` (Ctrl+C — стоп)
	- сервер дополнительно настроен на `ClientAliveInterval 30` / `ClientAliveCountMax 3`
	  (`/etc/ssh/sshd_config` на VM) — без этого NAT/простой рвёт туннель без
	  быстрого обнаружения ни одной стороной
2. Connect from DBeaver:  
	- Host: localhost  
	- Port: 15432  
	- User: admin  
3. List databases: docker exec -it lab-postgres psql -U admin -l  
4. Backup database  
	- mkdir -p /opt/backups/postgres  
	- docker exec lab-postgres pg_dump -U admin -d <analytics_db> > /opt/backups/postgres/<analytics_db>.sql  
5. Restore database  
	- docker exec -i lab-postgres psql -U admin -d <analytics_db> < /opt/backups/postgres/<analytics_db>.sql  
6. Test restore: 
	- CREATE DATABASE <analytics_db>_test;  
	- docker exec -i lab-postgres psql -U admin -d <analytics_db>_test < backup.sql  
7. Basic checks:   
	- SELECT current_database();  
	- SELECT count(') FROM information_schema.tables;
8. Backup (manual)  
	  - cd /opt/lab-infra
	  - ./scripts/backup-postgres.sh  
	  - ls /opt/backups/postgres  
9. Restore (test)  
	  - CREATE DATABASE restore_test;  
	  - docker exec -i lab-postgres psql -U admin -d restore_test < /opt/backups/postgres/<...>.sql  
- Check:  
	- SELECT count(*) FROM information_schema.tables;

## Git
git init  
git status                     # текущее состояние  
git add .                      # добавить изменения  
git commit -m "message"       # зафиксировать  
git log --oneline             # история

## Monitoring  
**Prometheus**  
- UI: http://localhost:9090  
- health: curl http://localhost:9090/-/healthy  
**Node Exporter**  
- metrics endpoint:  http://localhost:9100/metrics  
**Grafana datasource**
- Prometheus URL inside docker network:  http://prometheus:9090
**Loki**
- health: curl http://localhost:3100/ready
- API labels: curl -G -s "http://localhost:3100/loki/api/v1/labels"
**Promtail**
- check logs: docker logs --tail 50 lab-promtail
**Grafana datasource**
- Loki URL inside docker network: http://loki:3100
**cAdvisor**
- UI / endpoint: http://localhost:8080
- container metrics source for Prometheus

## n8n-mcp

Dedicated MCP server for AI-assisted n8n workflow building. Hosted on the same VM and Docker network as `n8n`, reaches it over the internal Docker hostname `http://n8n:5678`.

**Endpoints**
- Base: `https://n8n-mcp.samandrey.work`
- MCP for clients: `https://n8n-mcp.samandrey.work/mcp` (clients must use the `/mcp` path, not the root)
- Health: `https://n8n-mcp.samandrey.work/health`

**Required `.env` variables**
```env
N8N_MCP_API_KEY=<n8n-api-key-from-Settings-API>
N8N_MCP_AUTH_TOKEN=<32+ char random; bearer for MCP clients>
N8N_MCP_LOG_LEVEL=info
N8N_MCP_AUTH_RATE_LIMIT_WINDOW=900000
N8N_MCP_AUTH_RATE_LIMIT_MAX=300
```
Compose maps `N8N_MCP_AUTH_TOKEN` to both `MCP_AUTH_TOKEN` and `AUTH_TOKEN`.

**Deploy**
```bash
docker compose pull n8n-mcp
docker compose up -d n8n-mcp caddy
```
On first introduction also confirm DNS for `n8n-mcp.samandrey.work` points to the VM.

**Verify** (three levels)
```bash
# 1) Docker network
docker exec lab-caddy wget -qO- http://n8n-mcp:3000/health

# 2) Through Caddy on the server
curl -vk --resolve n8n-mcp.samandrey.work:443:127.0.0.1 https://n8n-mcp.samandrey.work/health

# 3) MCP endpoint (initialize handshake)
TOKEN=$(grep '^N8N_MCP_AUTH_TOKEN=' .env | cut -d= -f2-) && curl -i -X POST https://n8n-mcp.samandrey.work/mcp -H "Authorization: Bearer $TOKEN" -H "Accept: application/json, text/event-stream" -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl-smoke-test","version":"1.0.0"}}}'
```

**Logs**
```bash
docker logs --tail 50 lab-n8n-mcp
docker logs -f lab-n8n-mcp
```

**Image pin** (overrides README §9 floating tag for n8n-mcp)
- Pinned digest: `ghcr.io/czlonkowski/n8n-mcp/n8n-mcp@sha256:564cb0b1e9b967dbd1219edbcf4d2b32a788de954478fc81d638c6c3a05a7db2`
- To bump:
  ```bash
  docker pull ghcr.io/czlonkowski/n8n-mcp/n8n-mcp:latest
  docker image inspect --format '{{index .RepoDigests 0}}' ghcr.io/czlonkowski/n8n-mcp/n8n-mcp:latest
  ```
  Paste the returned `...@sha256:...` into `docker-compose.yml` for the `n8n-mcp` service, then `docker compose up -d n8n-mcp`. Do not move back to a floating `:latest` tag.

**Client setup**: see `mcp/rendered/claude-cowork.md` (Cowork) and `mcp/rendered/codex.toml` (Codex CLI), generated from `mcp/servers.json`. See `mcp/README.md` for the management-layer rationale.

**Codex troubleshooting**
- Codex uses direct remote HTTP MCP config (`url` plus `bearer_token_env_var`) for this endpoint.
- Avoid `mcp-remote` for Codex here: observed desktop sessions can receive a server-side protocol `400` through the stdio bridge and surface it as a 120s timeout.
- If an existing Codex dialog starts timing out MCP calls while `/health` and direct `/mcp` tools-call smoke tests pass, fully restart Codex or open a fresh dialog. Config changes are read on startup.

## SSH-показатели tunnel-daemon

Экспортёр на `lab-do` работает как `tunnel-ssh-exporter.service`. Он слушает `172.17.0.1:9817`, а Prometheus опрашивает задание `tunnel-ssh` раз в 60 секунд. UFW пропускает TCP 9817 только с `172.18.0.0/16` через `br-a10623c2d3db` к `172.17.0.1`. Перед переустановкой проверьте адреса Docker-мостов: имена интерфейсов и подсети могут измениться.

Исходники и unit находятся в репозитории `tunnel-daemon` (`server/` и `deploy/tunnel-ssh-exporter.service`). Для обновления перенесите только эти файлы в `/opt/tunnel-daemon/server/` и `/etc/systemd/system/tunnel-ssh-exporter.service`, затем выполните `systemctl daemon-reload` и `systemctl restart tunnel-ssh-exporter.service`. Не переносите `registry.toml` и ключи.

Проверка:

```sh
systemctl is-enabled tunnel-ssh-exporter.service
systemctl is-active tunnel-ssh-exporter.service
curl -fsS http://172.17.0.1:9817/metrics | grep tunnel_ssh_collector_success
ufw status numbered | grep 9817
```

Проверяйте задание `tunnel-ssh` в Prometheus Targets: `up=1`; старые задания должны оставаться `up`. При `tunnel_ssh_collector_success{source="<источник>"}=0` проверьте `journalctl -u tunnel-ssh-exporter.service -n 50 --no-pager`. Данные журнала считаются с первого запуска; файл курсора и счётчиков находится в `/var/lib/tunnel-ssh-exporter/journal-state.json`.

Для отката удалите только задание `tunnel-ssh` из активного `/opt/lab-infra/monitoring/prometheus/prometheus.yml`, предварительно сохранив копию файла и проверив новый конфиг через `promtool check config`. Отправьте SIGHUP только контейнеру `lab-prometheus`. Затем выполните `systemctl disable --now tunnel-ssh-exporter.service` и удалите правило UFW с комментарием `tunnel-ssh-metrics` по его номеру из `ufw status numbered`. Не трогайте остальные правила и задания. Точка восстановления первого развёртывания лежит в `/root/tunnel-ssh-exporter-backup-20261019T121045Z`.


## Ticket: резервирование и проверка восстановления

Сверка Git/runtime от 14 декабря 2026 года: проверенный рабочий backup script имеет SHA-256 `20aca875b31c9c61a002fa29e67e1ce1d7b56669b5cf08517715a419adf0d346`. Этот коммит добавляет только `ticket` к каноническому списку баз; предшествовавшие рабочие изменения резервирования (hardening и `job_machine`) принадлежат другим работам и остаются вне этого коммита. Полный Git-файл скрипта не совпадает с рабочим файлом: перед применением на сервере требуется сверка, заменять runtime полным Git-файлом нельзя.

`ticket` включён в `scripts/backup-postgres.sh` вместе с прежними базами. Root cron запускает скрипт ежедневно в 03:00 UTC; umask 077, общий lock, резерв 4 GiB и атомарная публикация gzip сохранены. Проверка 14 декабря 2026 года включала ручной dump только `ticket`; будущий запуск cron для этой базы тогда ещё не наблюдался.

Приложение принадлежит отдельному [репозиторию Ticket](https://github.com/AndreySamojlov/ticket), Compose расположен в `/opt/ticket`; общий стек lab-infra для его запуска не пересоздаётся. Процедура и границы проверки принадлежат [эксплуатации Ticket](https://github.com/AndreySamojlov/ticket/blob/main/deploy/README.md), точные hashes и контрольные значения — Task Result Backup and Recovery того репозитория.

Восстановление разрешается отдельно и выполняется в новом временном PostgreSQL точного digest, с `--network none`, без host ports/рабочих томов и с собственным tmpfs. Сравниваются схема, владельцы и полная история миграций; CLI точного образа подключается только к namespace временного кластера. Проверка Foundation 14 декабря 2026 года прошла, собственный restore-контейнер удалён, список Docker volumes не изменился. Она подтверждает восстановление инфраструктурной схемы; предметных данных в этой поставке нет.

Откат backup возвращает только строку массива баз из приватной recovery copy после проверки hash, затем `bash -n` и сравнения cron. Рабочие БД, роли и существующие dumps сохраняются; restore поверх рабочей БД не входит в эту процедуру. Recovery point этой поставки: `/root/ticket-foundation-recovery-20261214T1400Z`, root-only.

Уточнение 14 декабря 2026 года, 14:17 UTC: Ticket обновлён отдельным разрешённым исправлением до image `sha256:6c51c256d0ad6aaddcc267060bef380902c03bc5f07553a0f7fe318e6053ea06`. Технический `GET /health` возвращает JSON `{"status":"ok"}` после startup schema check и используется для liveness Docker/туннеля; постоянную доступность БД он не проверяет. SQL не менялся, повторная миграция не выполнялась; backup script, cron и существующий dump сохранены.


## Job Platform isolated runtime

JP is deployed independently under `/opt/job-platform`, Compose project `job-platform`. Operational commands and reviewed installer: `AndreySamojlov/job-platform`, `deploy/README.md`. The first reviewed release is `7fb99dad4d7cc22529911873c8fc5404197fdc2d`.

PostgreSQL: own database `jp`, NOLOGIN owner `jp_owner`, restricted login `jp_app`. HBA prefix: `local jp jp_app scram-sha-256`; `local all jp_app reject`; `host jp jp_app all scram-sha-256`; `host all jp_app all reject`. No other role or database ACL is changed. HBA is reloaded without a PostgreSQL restart.

The existing daily PostgreSQL backup includes `jp`; its lock, reserve and schedule remain. JP health/readiness: `http://127.0.0.1:18187/health` and `/ready`. Secrets and recovery points are root-only under `/opt/job-platform/private/`. Rollback stops only the JP service and preserves DB, isolation and backups. Restore verification must use an isolated network-none PostgreSQL, never a working database.

The shared repository already had uncommitted deployment drift before JP. This commit records only JP registration and this section; those earlier edits are retained.
