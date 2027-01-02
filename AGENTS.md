# AGENTS.md — Vaultwarden + Vaultwarden-Backup（Synology DS718+）

## 1. 專案範圍與目錄邊界
- **專案類型**：Synology DS718+（2GB RAM、純 HDD）Docker Compose 私人密碼庫與加密熱備份堆疊（無應用程式原始碼，預設監聽 `127.0.0.1:8200`）
- **核心檔案與單一真相來源（SSOT）**：
  - `docker-compose.yml`：`vaultwarden` 與 `backup` 雙容器定義、記憶體上限、健康檢查與掛載點
  - `.env.example`：所有環境變數範本與預設值說明（與 `docker-compose.yml` 的 `${VAR:-...}` / `${VAR:?...}` 必須保持對齊）
  - `rclone/rclone.conf.example`：Rclone 本機與 Google Drive 遠端設定範本
  - `README.md`：NAS 部署、無頭 rclone 授權、HTTPS 反向代理與災難還原手順
- **嚴禁提交檔案**：`.env`（排除 `.env.example` / `.env.sample` / `.env.template`）、`rclone/rclone.conf`、`data/*`（僅保留 `data/.gitkeep`）、`backups/*`（僅保留 `backups/.gitkeep`）、`*.pem`、`*.key`、`*.db`、`*.db-shm`、`*.db-wal`、`*.sqlite*`、`cookies.txt`、`allcookie.txt`

## 2. 架構與安全不變量
- `vaultwarden` 預設綁定 `127.0.0.1:8200`，並預設 `SIGNUPS_ALLOWED=false`、`INVITATIONS_ALLOWED=false`、`SHOW_PASSWORD_HINT=false`、`ENABLE_WEBSOCKET=true`。
- `backup` 透過 `ZIP_PASSWORD=${ZIP_PASSWORD:?...}` 強制 fail-closed；缺少密碼時不得靜默啟動。
- 記憶體限制須維持 DS718+ 2GB RAM 安全邊界（`vaultwarden`: `mem_limit: 256m`、`backup`: `mem_limit: 384m`）。
- 任何服務結構、環境變數或備份策略異動，須同步更新 [docs/feature-map/nas-ops.md](docs/feature-map/nas-ops.md)。

## 3. 跨平台一鍵驗收指令
- **敏感檔檢查（零憑證入庫）**：
  ```bash
  python3 - <<'PY'
  import os, re, subprocess, sys
  raw = subprocess.check_output(["git", "ls-files", "-z"]).decode("utf-8", errors="surrogateescape")
  files = [f for f in raw.split("\0") if f]
  allow_env_re = re.compile(r"(^|/)\.env\.(example|sample|template)$")
  deny_env_re = re.compile(r"(^|/)\.env(\.|$)")
  deny_ext_re = re.compile(r"\.(pem|key|db|sqlite\d*)(-(shm|wal|journal))?$")
  allowed_runtime = {"data/.gitkeep", "backups/.gitkeep", "rclone/.gitkeep", "rclone/rclone.conf.example"}
  bad = [f for f in files if (fn := f.replace("\\", "/").lower()) and ((deny_env_re.search(fn) and not allow_env_re.search(fn)) or os.path.basename(fn) in {"cookies.txt", "allcookie.txt", "rclone.conf"} or deny_ext_re.search(fn) or (fn.startswith(("data/", "backups/", "rclone/")) and fn not in allowed_runtime))]
  sys.exit(f"Sensitive files: {sorted(bad)}") if bad else print("OK: 0 sensitive files")
  PY
  ```
- **YAML 結構與 `.env.example` 變數對齊檢查**（與 `.github/workflows/ci.yml` 相同）：
  ```bash
  python3 - <<'PY'
  import re, sys, yaml
  t = open("docker-compose.yml", encoding="utf-8").read()
  c = yaml.safe_load(t)
  assert {"vaultwarden", "backup"} <= set(c["services"])
  e = open(".env.example", encoding="utf-8").read()
  m = set(re.findall(r"\$\{([A-Z0-9_]+):[-?]", t)) - set(re.findall(r"^#?\s*([A-Z0-9_]+)=", e, re.M))
  sys.exit(f"Missing in .env.example: {sorted(m)}") if m else print("OK")
  PY
  ```
- **Docker Compose 語法驗證**（若本機已安裝 Docker Compose）：
  `ZIP_PASSWORD=dummy docker compose config --quiet`

## 4. 已知踩坑與回歸清單
- `ADMIN_TOKEN` 與 `ZIP_PASSWORD` 若含 `$`（例如 Argon2id 雜湊 `$argon2id$...`），`.env` 內必須以單引號包覆，避免 Compose 誤作變數展開。
- Google Drive `rclone` 若選擇 `drive.file` scope，勿預先於網頁手動建立 `VaultwardenBackup` 資料夾。
- 寫入 GitHub Actions Workflow 時，所有 `uses:` Action 必須鎖定完整 40-char 小寫 SHA。

## 5. 人機權責邊界
- **Agent 可自主執行**：維護 `docker-compose.yml`、`.env.example`、`rclone/rclone.conf.example`、CI 檢查與文件；執行敏感檔檢查與 YAML 驗證；於 feature 分支 commit 並追綠 CI、產出 30 秒證據卡。
- **必須由老闆決策**：合併 PR 至 `main`、維護 NAS 實機 `.env` 與 `rclone/rclone.conf`、完成 Google Drive OAuth 授權、執行生產環境部署或災難還原。
