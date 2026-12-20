# 讓雲端 AI Agent 操作自己電腦上的 Coding Agent

![Muse 透過 Tailscale SSH 控制本機 coding agent 的架構圖](/images/muse-agent-architecture.svg)

## 問題

Muse（Windows App）的 computer use 功能會封鎖終端機類應用程式，無法直接操作 terminal，因此雲端 agent 不能直接在本機啟動或控制 CLI 型 coding agent。

## 解法

用 Tailscale 把雲端 VM 與本機 WSL2 接到同一個 tailnet，再讓雲端 agent 透過 SSH 登入 WSL2 的專用低權限帳號，由 `herdr` 管理終端 pane，驅動本機的 `agy` / `opencode` / Codex 等 coding agent。SSH 只走 tailnet 私網，不對外開公開 port。

## 設定步驟

### 1. 安裝 coding agent 與 herdr

```bash
# 安裝 opencode（依官方安裝方式）
curl -fsSL https://opencode.ai/install | bash

# 安裝 agy / herdr（依實際套件來源替換為對應指令）
# npm install -g <AGY_PACKAGE>
# npm install -g <HERDR_PACKAGE>
```

在 WSL2 安裝要被遠端驅動的 coding agent 與 `herdr`，後續由 `herdr` 負責送指令與切換 pane。

### 2. 安裝 OpenSSH 並建立專用帳號

```bash
sudo apt update
sudo apt install -y openssh-server

sudo adduser <AGENT_USER>                  # 建立專用帳號（不給 sudo）
sudo groupadd projects
sudo usermod -aG projects <AGENT_USER>
sudo mkdir -p /home/<AGENT_USER>/projects
sudo chown -R <OWNER_USER>:projects /home/<AGENT_USER>/projects
sudo chmod -R g+rwX /home/<AGENT_USER>/projects
sudo chmod g+s /home/<AGENT_USER>/projects
```

安裝 SSH server 並建立不具 sudo 的專用帳號，把可寫範圍限制在 `projects` 目錄。

### 3. 限制 sshd（停用密碼 / root，限定使用者）

```bash
sudo tee /etc/ssh/sshd_config.d/agent.conf >/dev/null <<'EOF'
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
AllowUsers <AGENT_USER>
EOF

sudo sshd -t
sudo systemctl restart ssh
```

只允許金鑰登入、禁止 root、限制可登入帳號，縮小 SSH 暴露面。

### 4. 設定 SSH 金鑰

```bash
# 在雲端 VM / 控制端產生專用金鑰
ssh-keygen -t ed25519 -f ~/.ssh/<KEY_NAME> -C "<KEY_COMMENT>"

# 將公鑰安裝到 WSL2 專用帳號
ssh-copy-id -i ~/.ssh/<KEY_NAME>.pub <AGENT_USER>@<WSL_TAILSCALE_IP>
```

用專用金鑰做驗證，不使用密碼；私鑰只留在控制端。

### 5. 兩端加入 Tailscale tailnet

```bash
# 雲端 VM 與本機 WSL2 各自執行
tailscale up
tailscale status
tailscale ip -4
```

讓兩端加入同一個 tailnet，取得私網位址（通常為 `100.x.y.z`），不需開公開 port。

### 6. WSL2 內直接安裝 Tailscale 直連（取代 portproxy）

```bash
# 在 WSL2 內安裝並啟動 Tailscale，讓 WSL2 直接成為 tailnet 節點
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
sudo systemctl enable --now ssh
```

建議讓 WSL2 自己加入 tailnet 直接接受 SSH，避免 Windows `portproxy` 轉送。`portproxy` 在重開機或 WSL2 IP 變動後容易失效，需要手動重設，不適合作為穩定入口。

### 7. 從控制端驗證 SSH 連線

```bash
ssh -i ~/.ssh/<KEY_NAME> <AGENT_USER>@<WSL_TAILSCALE_IP> "whoami && hostname"
```

先用最小指令確認 tailnet 與 SSH 金鑰鏈路正常，再交給 agent 使用。

### 8. 用 herdr 派工給 coding agent

```bash
herdr list
herdr send --pane <PANE_NAME> -- "opencode run '<TASK_PROMPT>'"
```

透過 `herdr` 指定目標 pane，把任務文字送進已在該 pane 執行的 coding agent。

### 9. 旁觀執行狀態

```bash
herdr capture --pane <PANE_NAME>
# 或直接 attach 到對應終端觀察
```

人類可隨時查看 pane 輸出，確認 agent 正在做什麼、是否卡住或偏離任務。

### 10. 設定 deploy key（只給指定 repo）

```bash
# 在本機產生僅供該 repo 使用的 deploy key
ssh-keygen -t ed25519 -f ~/.ssh/<REPO>_deploy_key -C "deploy-key"

# 將 .pub 內容加到 GitHub repo 的 Deploy keys（不需推送就不要勾選寫入權限）
cat ~/.ssh/<REPO>_deploy_key.pub
```

push 憑證與 agent 執行權限分離；若不需要 agent 推送，就不要給寫入權限或不要提供憑證。

## 使用風險

- **模型資料使用**：免費模型的 prompt 內容可能被用於改進模型；公司程式碼與敏感資訊不應餵入。
- **權限邊界**：agent 權限非沙盒隔離，需靠專用帳號、無 sudo、目錄限制來框住可操作範圍。
- **輸出品質**：免費模型約每 3 個任務可能出錯 1 次，產出需獨立驗證，不可直接信任。
- **憑證管理**：push 憑證不提供給 agent，避免自動化流程誤推送或外洩權限。

## 不自動睡眠（Windows）

```powershell
powercfg /setacvalueindex scheme_current sub_sleep standby-timeout-ac 0
powercfg /setdcvalueindex scheme_current sub_sleep standby-timeout-dc 0
powercfg /setacvalueindex scheme_current sub_sleep hibernate-timeout-ac 0
powercfg /setactive scheme_current
```

睡眠會凍結整台機器，SSH/tailnet/agent 連線會全部中斷；插電時設為不睡眠，把本機當小伺服器用。

## 踩坑紀錄

- **WSL 卡死**：先重啟 `LxssManager`（`Restart-Service LxssManager`），仍異常就重開機。
- **portproxy 重開後失效**：Windows `portproxy` 在重開機或 WSL2 IP 變動後容易壞，改為 WSL2 內直接安裝 Tailscale 直連。
- **sshd 沒自動起來**：需執行 `sudo systemctl enable --now ssh`，確保開機後 SSH 可用。
- **agent pane 找不到工具**：pane 的 PATH 可能沒載入 mise，先 `export PATH="$HOME/.local/share/mise/shims:$PATH"`（或初始化 mise）再執行 agent。

## 日常流程

Muse 收到指令後，經 tailnet SSH 進入 WSL2，由 `herdr` 切到指定 pane 驅動 coding agent 執行任務；人再檢查結果與決定是否提交推送。
