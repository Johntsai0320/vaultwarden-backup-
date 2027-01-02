# NAS 維運 Feature Map — Vaultwarden + Vaultwarden-Backup

本文件以維運者視角定義本堆疊之關鍵服務行為、設定不變量與驗收判準，所有變更須維持對應檢查綠燈。

## 1. 核心服務與設定對照

| 服務 / 模組 | 檔案 / 欄位（SSOT） | 預期行為與安全不變量 | 對應驗證方式 |
| --- | --- | --- | --- |
| Vaultwarden 主服務 | `docker-compose.yml` → `services.vaultwarden` | 映像 `ghcr.io/dani-garcia/vaultwarden:latest`、預設 `127.0.0.1:8200:80`、`mem_limit: 256m`、`memswap_limit: 384m`、`no-new-privileges:true`、`/healthcheck.sh` 探針、`ENABLE_WEBSOCKET=true` | CI `verify` YAML 結構檢查 + NAS `healthy` 狀態 |
| 帳號與後台預設防護 | `docker-compose.yml` + `.env.example` | `SIGNUPS_ALLOWED=false`、`INVITATIONS_ALLOWED=false`、`SHOW_PASSWORD_HINT=false`、`ADMIN_TOKEN` 預設留空停用 `/admin` | `.env.example` 與 Compose 檢核 |
| DS718+ HDD/RAM 調校 | `docker-compose.yml` + `.env.example` | `LOG_LEVEL=warn`、`DATABASE_MAX_CONNS=4`、`DATABASE_TIMEOUT=30`、`ROCKET_WORKERS=2`、`json-file` log 限 `5m x 2` | Compose 欄位檢核 + `.env.example` 對齊 |
| 加密熱備份 Sidecar | `docker-compose.yml` → `services.backup` | `mem_limit: 384m`、`memswap_limit: 512m`、依賴 `vaultwarden` `service_healthy`、`ZIP_PASSWORD` 採 `${ZIP_PASSWORD:?...}` fail-closed、`7z` 加密熱備份 | CI `verify` YAML 結構檢查 + `docker compose config --quiet` |
| 3-2-1 備份與憑證隔離 | `rclone/rclone.conf.example` + `.gitignore` | `[BitwardenBackup]` 本機 `./backups` 與 `[GoogleDrive]` 異地同步；`.env`、`rclone/rclone.conf`、`data/*`、`backups/*` 絕不入庫 | CI `Check for sensitive files`（`git ls-files -z`） |
| 變數文件一致性 | `docker-compose.yml` ↔ `.env.example` | `docker-compose.yml` 內所有 `${VAR:-...}` / `${VAR:?...}` 均須於 `.env.example` 有說明條目 | CI `Validate YAML files and env documentation` |

## 2. 端口規劃（Synology DS718+ 避衝突）

- `8200`（預設 `127.0.0.1`）：`vaultwarden`（避開 `novel:3000`、`uptime-kuma:3001`、`homepage:3010`、`LibreTV:8080`、`nginx:8088/8443`）

## 3. 完成判準（Definition of Done）

- `Check for sensitive files` 通過（0 個敏感檔被 Git 追蹤）。
- `Validate YAML files and env documentation` 通過（YAML 可解析、必要服務存在、無遺漏變數）。
- 若實機異動 `docker-compose.yml`，以 `ZIP_PASSWORD=dummy docker compose config --quiet` 驗證展開無誤。
- 所有 GitHub Actions CheckRun 綠燈，且 `.github/workflows/*.yml` 內 Action 皆鎖定 40-char SHA。
