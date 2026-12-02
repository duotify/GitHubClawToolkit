# Antigravity Personal 範本

在 GitHub Actions 以 Headless Mode（`agy -p`）執行 Antigravity CLI（`agy`），透過**個人 Google 帳號訂閱額度**（Free、Google AI Plus、Google AI Pro 或 Google AI Ultra）執行任務，不需要建立或綁定 GCP 專案。

## 前置條件

- 個人 Google 帳號（如 `@gmail.com`，含 Free、Google AI Plus、Google AI Pro 或 Google AI Ultra 方案）
  > ℹ️ 企業／學校 Google Workspace 帳號預設不包含 Antigravity 個人訂閱方案額度。
- 本機已安裝 Antigravity CLI（`agy`）
- GitHub 專案已由龍蝦堡建立

> ⚠️ **安全性與服務條款重要提醒**
>
> 1. **僅限 Private Repository 個人自用**：Workflow 執行時會啟用 `--dangerously-skip-permissions`。若在 Public Repo 或允許陌生人建立 Issue／留言的 Repo 使用，可能透過 Prompt Injection 讀取 `~/.gemini/antigravity-cli/antigravity-oauth-token` 進而盜用你的個人 Google Antigravity 憑證。
> 2. **嚴禁多人共用訂閱額度**：Google Antigravity 條款禁止將個人訂閱額度提供多人共用／分攤（Account Sharing / Pooling），亦禁止將 OAuth Token 抽離給非官方代理（Proxy）或第三方工具使用。本範本僅透過官方未修改的 `agy` 執行 Headless Mode，請限本人使用。
> 3. **雲端 IP 風險**：在 GitHub-hosted Runner（`ubuntu-latest`）執行會透過雲端機房 IP 使用個人 `refresh_token` 換發憑證。若需長期高頻使用或追求最高穩定度，建議改用下方的 [Self-hosted Runner 替代方案](#進階建議self-hosted-runner-替代方案)。

## 取得 AGY_OAUTH_TOKEN

### 步驟（Linux / WSL）

1. 若本機先前曾使用 GCP 專案登入過 `agy`，請先執行 `agy` 並輸入 `/logout` 登出（並確認 `~/.gemini/antigravity-cli/settings.json` 中沒有殘留 `gcp` 設定）。
2. 在終端機執行：

```bash
agy -p "hello"
```

3. 瀏覽器會跳出 Google 帳號授權頁面。

> ⚠️ **重要：請選擇「Google OAuth」（使用個人 Google 帳號登入）**，**不要**選擇「Use a Google Cloud Project」。

4. 授權完成後，AGY 會將憑證寫入以下路徑：

```text
~/.gemini/antigravity-cli/antigravity-oauth-token
```

5. 取得 Token 內容：

```bash
cat ~/.gemini/antigravity-cli/antigravity-oauth-token
```

### 步驟（macOS）

macOS 會將 Token 儲存在 Keychain。先以個人 Google 帳號完成登入後，在終端機執行以下指令，輸出的 JSON 即為 `AGY_OAUTH_TOKEN`：

```bash
security find-generic-password -s gemini -a antigravity -w \
  | sed 's/^go-keyring-base64://' \
  | base64 -d \
  | python3 -m json.tool
```

### 步驟（Windows）

Windows 版 `agy` 會把 OAuth 憑證存在系統的 Credential Manager（`gemini:antigravity`），不會產生 `antigravity-oauth-token` 檔案。請先完成登入，再用 PowerShell 匯出 JSON。

1. 在 PowerShell 執行 `agy`，完成 Google 授權。

> ⚠️ **重要：請選擇「Google OAuth」（使用個人 Google 帳號登入）**，**不要**選擇「Use a Google Cloud Project」。

2. 在 PowerShell 貼上以下指令（一次貼上整行），輸出即為 `AGY_OAUTH_TOKEN` 所需的 JSON：

```powershell
if(-not('AgyCred'-as[type])){Add-Type 'using System;using System.Runtime.InteropServices;using System.Text;public class AgyCred{[StructLayout(LayoutKind.Sequential,CharSet=CharSet.Unicode)]public struct R{public int F,T;public string N,C;public System.Runtime.InteropServices.ComTypes.FILETIME L;public int S;public IntPtr B,P,A;public string X,U;}[DllImport("advapi32.dll",CharSet=CharSet.Unicode)]public static extern bool CredRead(string t,int y,int z,out IntPtr p);[DllImport("advapi32.dll")]public static extern bool CredFree(IntPtr p);}'};$p=[IntPtr]::Zero;try{if(-not[AgyCred]::CredRead('gemini:antigravity',1,0,[ref]$p)){throw 'agy credential not found'};$r=[Runtime.InteropServices.Marshal]::PtrToStructure($p,[type][AgyCred+R]);$b=New-Object byte[] $r.S;[Runtime.InteropServices.Marshal]::Copy($r.B,$b,0,$r.S);[Text.Encoding]::UTF8.GetString($b).Trim([char]0)}finally{if($p-ne[IntPtr]::Zero){[AgyCred]::CredFree($p)|Out-Null}}
```

### 複製 JSON 到 GitHub Secret

不論使用哪個平台，輸出都會是一段 JSON，類似：

```json
{
  "auth_method": "oauth",
  "token": {
    "access_token": "ya29.a0...",
    "refresh_token": "1//0e...",
    "token_type": "Bearer",
    "expiry": "2026-..."
  }
}
```

複製**整份 JSON 內容**，設定為 GitHub Secret `AGY_OAUTH_TOKEN`。

> ⚠️ 請複製完整的 JSON，不是只有 `refresh_token` 欄位。

## 設定 GitHub Repository Secrets & Variables

前往你的 GitHub Repo → **Settings** → **Secrets and variables** → **Actions**

### Secrets（必填）

| Name | 值 | 說明 |
| --- | --- | --- |
| `AGY_OAUTH_TOKEN` | 整份 `antigravity-oauth-token` JSON 內容 | 個人 Google 帳號 AGY 認證憑證 |

### Variables（選填）

| Name | 預設值 | 說明 |
| --- | --- | --- |
| `AGY_MODEL` | `Gemini 4 Hydrogen (Medium)` | 執行時使用的模型名稱 |
| `AGY_PRINT_TIMEOUT` | `20m` | `agy -p` 執行逾時時間（例如 `15m`、`30m`） |
| `AGY_USE_G1_CREDITS` | `false` | 設為 `true` 時，Pro / Ultra 方案在訂閱額度用完後會自動改扣已購買的 AI Credits |

## 可用模型與訂閱方案對照

不同個人方案可使用不同的模型與思考等級（Thinking Budget）：

| 模型名稱 | Free / Plus / Pro 試用 | 付費 Google AI Pro | Google AI Ultra |
| --- | --- | --- | --- |
| `Gemini 4 Hydrogen (Low / Medium / High / XHigh)` | ✅ | ✅ | ✅ |
| `Gemini 4 Neon (Low / Medium / High / XHigh)` | ❌ | ✅ | ✅ |
| `Gemini 4 Carbon (Low / Medium / High)` | ❌ | ✅ | ✅ |
| `Orchestrator (Neon)` / `Orchestrator (Carbon)` | ❌ | ✅ | ✅ |
| `Claude Sonnet 5.5 (Low / Medium / High)` | ❌ | ✅（非試用） | ✅ |
| `Claude Opus 5.5 (Low / Medium / High)` | ❌ | ✅（非試用） | ✅ |

> ℹ️ Free、Google AI Plus 或標準 Google AI Pro 試用帳號建議維持預設的 `Gemini 4 Hydrogen (Medium)` 或 `Gemini 4 Hydrogen` 系列。可在 Telegram 使用 `/status` 查看目前模型，並透過切換模型選單更換。

## 進階建議：Self-hosted Runner 替代方案

如果你有一台常駐的個人電腦、NAS 或私人 VPS，建議改用 GitHub Actions **Self-hosted Runner**：

1. 在該主機安裝 `agy` 並以個人 Google 帳號執行一次 `agy` 完成登入（憑證會保存在本機 Keyring，不需匯出 `AGY_OAUTH_TOKEN`）。
2. 將該主機註冊為此 Private Repo 的 GitHub Actions Self-hosted Runner。
3. 修改 `.github/workflows/issue-N.yml`：
   - 將 `runs-on: ubuntu-latest` 改為 `runs-on: self-hosted`。
   - 移除或停用 `Setup Antigravity CLI credentials` 與 `Install Antigravity CLI`（若已在本機安裝且固定帳號登入）。

優點：
- **不需把個人 OAuth Token 放入 GitHub Secrets**。
- **固定本機環境與 IP**，不需每次重新安裝 `agy`，也較不會觸發異地 OAuth 風控。

## 常見問題

### 1. Token 過期或認證失敗怎麼辦？

AGY OAuth Token 含有 `refresh_token`，正常情況下會自動續期。若出現認證失敗：

1. 確認本機登入時選擇的是 **Google OAuth（個人帳號）**，而非 Google Cloud Project。
2. 在本機重新執行 `agy -p "hello"` 完成登入。
3. 依上述平台教學重新匯出完整 JSON，更新 GitHub Secret `AGY_OAUTH_TOKEN`。

### 2. 出現 429 額度超限錯誤

個人方案有滾動式用量上限（Google AI Pro / Ultra 為每 5 小時刷新且有每週上限；Free / Plus 為每週上限）：

- 可等待額度刷新後再重試任務。
- 若你是付費 Google AI Pro / Ultra 且已購買 AI Credits，可將 Repository Variable `AGY_USE_G1_CREDITS` 設為 `true`。
- 改用較省額度的模型（如 `Gemini 4 Hydrogen (Low)` 或 `Gemini 4 Hydrogen (Medium)`）。

### 3. 出現模型無權限或無效模型錯誤

Headless Mode（`agy -p`）在指定不支援或方案未包含的模型時會直接回傳錯誤，不會自動降級。請確認 `AGY_MODEL` 屬於你目前訂閱方案可用的模型（例如 Free / Plus 方案請使用 `Gemini 4 Hydrogen (Medium)`）。
