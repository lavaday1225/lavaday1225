# 讓雲端 AI Agent 操作自己電腦上的 Coding Agent

![Muse 雲端 agent 操控本機 coding agent 架構](/images/muse-agent-architecture.svg)

## 問題

Muse（Windows App）的 computer use 功能會封鎖終端機類應用程式，無法直接操作 terminal，因此雲端 agent 不能直接在本機啟動或控制 CLI 型 coding agent。

## 解法架構

```text
Muse（雲端 VM）
  → Tailscale tailnet（WireGuard 私人加密網路，不開公開 port）
  → Windows portproxy
  → WSL2 Ubuntu SSH（專用帳號、無 sudo、金鑰登入、僅可寫入 projects 目錄）
  → herdr（管理 pane）
  → agy / opencode / Codex
```

- **Muse（雲端 VM）**：負責高層指令與操作編排。
- **Tailscale tailnet**：提供雲端 VM 與本機之間的私網通道，不暴露公開連接埠。
- **Windows portproxy**：將外部進入的連線轉送到 WSL2。
- **WSL2 Ubuntu SSH**：實際執行環境；以專用帳號登入，停用密碼與 sudo，限制寫入範圍。
- **herdr**：管理終端 pane，讓 agent 可切換與監看不同工作視窗。
- **agy / opencode / Codex**：實際執行程式修改與開發任務的 coding agent。

## 設定步驟

### 1. 安裝 opencode / agy / herdr

在 WSL2 安裝後續要由 agent 使用的 CLI 工具。

```bash
# 安裝 opencode（依官方安裝方式）
curl -fsSL https://opencode.ai/install | bash

# 安裝 agy / herdr（依實際套件來源替換）
# 例：npm/pip/binary release，以下為佔位示意
npm install -g <AGY_PACKAGE>
npm install -g <HERDR_PACKAGE>
```

### 2. 建立專用帳號與 projects 目錄權限

建立低權限專用帳號，並讓該帳號只能在共用 projects 目錄內協作寫入。

```bash
sudo apt update
sudo apt install -y openssh-server

sudo adduser <AGENT_USER>                  # 建立專用帳號（不給 sudo）
sudo groupadd projects                       # 建立共用群組
sudo usermod -aG projects <AGENT_USER>       # 將專用帳號加入群組

sudo mkdir -p /home/<AGENT_USER>/projects
sudo chown -R <AGENT_USER>:projects /home/<AGENT_USER>/projects
sudo chmod -R g+rwX /home/<AGENT_USER>/projects  # 群組可讀寫，目錄可進入
sudo chmod g+s /home/<AGENT_USER>/projects        # 新檔案繼承 projects 群組
```

### 3. 限制 SSH 僅允許金鑰登入

用獨立設定檔收斂 SSH 規則，只開放指定帳號金鑰登入。

```bash
sudo tee /etc/ssh/sshd_config.d/muse.conf >/dev/null <<'EOF'
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers <AGENT_USER>
EOF

sudo systemctl restart ssh
```

### 4. 產生 SSH 金鑰並安裝公鑰

在雲端 VM 產生專用金鑰，將公鑰寫入目標帳號的 `authorized_keys`。

```bash
# 在雲端 VM 執行：產生專用金鑰
ssh-keygen -t ed25519 -f ~/.ssh/<KEY_NAME> -C "<KEY_COMMENT>"

# 將公鑰安裝到 WSL2 目標帳號（在可連線時執行）
ssh-copy-id -i ~/.ssh/<KEY_NAME>.pub <AGENT_USER>@<WINDOWS_TAILSCALE_IP>

# 在 WSL2 目標帳號確認權限（必要時修正）
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### 5. 建立 Tailscale 連線

兩端都加入同一個 tailnet，並在管理介面核准節點。

```bash
# 兩端（雲端 VM / Windows 主機）各自執行
tailscale up

# 確認對端節點已出現且可達
tailscale status
```

### 6. 設定 Windows portproxy 與防火牆

把 Windows 的 tailnet 入口轉送到 WSL2，並只允許雲端 VM 的 tailnet IP 連入。

```powershell
# Windows PowerShell（系統管理員）：轉送 SSH 到 WSL2
netsh interface portproxy add v4tov4 `
  listenaddress=<WINDOWS_TAILSCALE_IP> listenport=22 `
  connectaddress=<WSL2_IP> connectport=22

netsh interface portproxy show v4tov4

# 防火牆只放行來自雲端 VM 的連線
New-NetFirewallRule -DisplayName "SSH from Muse VM" `
  -Direction Inbound -Action Allow -Protocol TCP `
  -LocalPort 22 -RemoteAddress <CLOUD_VM_TAILSCALE_IP>
```

### 7. 驗證 SSH 登入

從雲端 VM 實際登入，確認身分與權限符合預期。

```bash
ssh -i ~/.ssh/<KEY_NAME> <AGENT_USER>@<WINDOWS_TAILSCALE_IP> "whoami"
# 預期輸出：<AGENT_USER>
```

### 8. 用 herdr 啟動與派工

啟動 herdr 服務後建立 workspace/agent，再送出任務並讀取輸出。

```bash
# 啟動 herdr server
herdr server start

# 建立 workspace 並啟動 agent
herdr workspace create <WORKSPACE_NAME> --cwd /home/<AGENT_USER>/projects/<REPO_NAME>
herdr agent start --workspace <WORKSPACE_NAME> --name <AGENT_NAME> --cmd "opencode"

# 派工、讀取輸出、查看狀態
herdr prompt --workspace <WORKSPACE_NAME> --agent <AGENT_NAME> "<TASK_PROMPT>"
herdr read --workspace <WORKSPACE_NAME> --agent <AGENT_NAME>
herdr list
```

### 9. 本機旁觀 agent 執行

需要人工觀察時，以同一個專用帳號 attach 到 herdr session，結束旁觀用 `Ctrl+B d`。

```bash
# 在 WSL2 本機以專用帳號進入 herdr 畫面旁觀
sudo -u <AGENT_USER> herdr attach --workspace <WORKSPACE_NAME>

# 離開旁觀（不關閉 session）：Ctrl+B d
```

### 10. 設定 deploy key（只給需要推送的 repo）

為單一 repo 產生 deploy key 並授權寫入，避免把個人帳號憑證交給 agent。

```bash
# 產生 repo 專用 deploy key
ssh-keygen -t ed25519 -f ~/.ssh/<DEPLOY_KEY_NAME> -C "deploy-key:<REPO_NAME>"

# 將公鑰加到 GitHub repo（允許寫入）
gh repo deploy-key add ~/.ssh/<DEPLOY_KEY_NAME>.pub \
  --repo <OWNER>/<REPO_NAME> --title "<DEPLOY_KEY_TITLE>" --allow-write
```

## 使用風險

- **模型資料使用**：免費模型的 prompt 內容可能被用於改進模型；公司程式碼與敏感資訊不應餵入。
- **權限邊界**：agent 權限非沙盒隔離，需靠專用帳號、無 sudo、目錄限制來框住可操作範圍。
- **輸出品質**：免費模型約每 3 個任務可能出錯 1 次，產出需獨立驗證，不可直接信任。
- **憑證管理**：push 憑證不提供給 agent，避免自動化流程誤推送或外洩權限。

## 日常流程

Muse 收到指令後，經 tailnet SSH 進入 WSL2，由 herdr 切到指定 pane 驅動 coding agent 執行任務，人再檢查結果與決定是否提交推送。
