# Antigravity Personal 範本

在 GitHub Actions 執行 Antigravity CLI（`agy`），直接使用**個人 Google 帳號的 Antigravity 訂閱額度**（Free、Google AI Plus、Google AI Pro 或 Google AI Ultra），不需要建立 GCP 專案。

> ⚠️ **使用提醒**
> - **僅限私人專案（Private Repo）個人自用**，請勿公開專案或多人共用同一個個人帳號額度。
> - 企業／學校 Google Workspace 帳號預設不包含個人訂閱額度。

## 取得 AGY_OAUTH_TOKEN

### 前置條件

- 個人 Google 帳號（如 `@gmail.com`）
- 本機已安裝 Antigravity CLI（`agy`）

### 步驟（Linux / WSL）

1. 若本機先前曾用 GCP 專案登入過 `agy`，請先執行 `agy` 並輸入 `/logout` 登出。
2. 在終端機執行：

```bash
agy -p "hello"
```

3. 瀏覽器會跳出 Google 帳號授權頁面。

> ⚠️ **重要：請選擇「Google OAuth」（個人 Google 帳號）**，**不要**選擇「Use a Google Cloud Project」。

4. 登入完成後，憑證會存放在：

```text
~/.gemini/antigravity-cli/antigravity-oauth-token
```

5. 取得完整內容：

```bash
cat ~/.gemini/antigravity-cli/antigravity-oauth-token
```

> 💡 WSL 使用者可直接執行 `cat ~/.gemini/antigravity-cli/antigravity-oauth-token | clip.exe` 複製到剪貼簿。

### 步驟（macOS）

先以**個人 Google 帳號（Google OAuth）**完成登入後，在終端機執行以下指令（最後加上 `| pbcopy` 可直接複製到剪貼簿）：

```bash
security find-generic-password -s gemini -a antigravity -w \
  | sed 's/^go-keyring-base64://' \
  | base64 -d \
  | python3 -m json.tool
```

### 步驟（Windows）

Windows 版 Antigravity 登入後通常會將憑證存在系統的認證管理員（`gemini:antigravity`），不一定會產生實體檔案。

1. 在 PowerShell 執行 `agy`，完成 Google 授權。

> ⚠️ **重要：請選擇「Google OAuth」（個人 Google 帳號）**，**不要**選擇「Use a Google Cloud Project」。

2. 在 PowerShell 貼上以下整行指令按 Enter，即可輸出完整內容（最後加上 `| Set-Clipboard` 可直接複製到剪貼簿）：

```powershell
if(-not('AgyCred'-as[type])){Add-Type 'using System;using System.Runtime.InteropServices;using System.Text;public class AgyCred{[StructLayout(LayoutKind.Sequential,CharSet=CharSet.Unicode)]public struct R{public int F,T;public string N,C;public System.Runtime.InteropServices.ComTypes.FILETIME L;public int S;public IntPtr B,P,A;public string X,U;}[DllImport("advapi32.dll",CharSet=CharSet.Unicode)]public static extern bool CredRead(string t,int y,int z,out IntPtr p);[DllImport("advapi32.dll")]public static extern bool CredFree(IntPtr p);}'};$p=[IntPtr]::Zero;try{if(-not[AgyCred]::CredRead('gemini:antigravity',1,0,[ref]$p)){throw 'agy credential not found'};$r=[Runtime.InteropServices.Marshal]::PtrToStructure($p,[type][AgyCred+R]);$b=New-Object byte[] $r.S;[Runtime.InteropServices.Marshal]::Copy($r.B,$b,0,$r.S);[Text.Encoding]::UTF8.GetString($b).Trim([char]0)}finally{if($p-ne[IntPtr]::Zero){[AgyCred]::CredFree($p)|Out-Null}}
```

> 💡 若你的電腦已產生 `C:\Users\<你的使用者名稱>\.gemini\antigravity-cli\antigravity-oauth-token`，也可以直接用記事本開啟並全選複製。

### 複製完整內容作為 `AGY_OAUTH_TOKEN`

不論哪個平台，輸出都會是一段完整的 JSON，類似：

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

請從最開頭的 `{` 到最結尾的 `}` **整份完整複製**，作為 `AGY_OAUTH_TOKEN` 的值貼上。

> ⚠️ 不要只複製 `refresh_token` 或 `"token"` 後面那段，也不要多貼多餘的反引號或說明文字。
