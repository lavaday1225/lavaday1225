# 讓雲端 AI Agent 操作自己電腦上的 Coding Agent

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

```powershell
# Windows portproxy：把 tailnet IP 的 SSH 入口轉送到 WSL2
netsh interface portproxy add v4tov4 `
  listenaddress=<WINDOWS_TAILSCALE_IP> listenport=22 `
  connectaddress=<WSL2_IP> connectport=22

netsh interface portproxy show v4tov4
```

## Tailnet 是什麼

Tailnet 是 Tailscale 建立的私人網路，底層使用 WireGuard 加密。裝置加入同一個 tailnet 後，可用私有身分互連，不需要在路由器或防火牆上開放公開 port，降低暴露面。

```bash
# Tailscale：加入 tailnet 並確認節點可見
tailscale up
tailscale status
```

## SSH 是什麼

SSH（Secure Shell）是透過加密通道遠端登入與執行指令的協定。此架構使用金鑰驗證取代密碼，並搭配專用低權限帳號，讓雲端 agent 只能在限定範圍內操作本機開發環境。

```ini
# /etc/ssh/sshd_config（WSL2）
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
AllowUsers <AGENT_USER>
```

```bash
# 從雲端 VM 經 tailnet 以金鑰登入專用帳號
ssh -i ~/.ssh/<KEY_NAME> <AGENT_USER>@<WINDOWS_TAILSCALE_IP>
```

## 使用風險

- **模型資料使用**：免費模型的 prompt 內容可能被用於改進模型；公司程式碼與敏感資訊不應餵入。
- **權限邊界**：agent 權限非沙盒隔離，需靠專用帳號、無 sudo、目錄限制來框住可操作範圍。
- **輸出品質**：免費模型約每 3 個任務可能出錯 1 次，產出需獨立驗證，不可直接信任。
- **憑證管理**：push 憑證不提供給 agent，避免自動化流程誤推送或外洩權限。

## 日常流程

Muse 收到指令後，經 tailnet SSH 進入 WSL2，由 herdr 切到指定 pane 驅動 coding agent 執行任務，人再檢查結果與決定是否提交推送。

```bash
# herdr：列出 pane 並把任務送給指定 coding agent
herdr list
herdr send --pane <PANE_NAME> -- "opencode run '<TASK_PROMPT>'"
```
