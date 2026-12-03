# Antigravity Personal 範本

在 GitHub Actions 執行 Antigravity CLI（`agy`），直接使用**個人 Google 帳號的 Antigravity 訂閱額度**（Free、Google AI Plus、Google AI Pro 或 Google AI Ultra），不需要建立 GCP 專案。

> ⚠️ **使用提醒**
> - **僅限私人專案（Private Repo）個人自用**，請勿公開專案或多人共用同一個個人帳號額度。
> - 企業／學校 Google Workspace 帳號預設不包含個人訂閱額度。

## 一鍵在 Telegram 登入個人 Google 帳號（推薦）

不需在本機安裝 `agy`，也不需手動尋找本機 Credential Manager / Keychain 中的憑證檔案，全程在 Telegram 聊天視窗即可完成：

1. 在 Telegram 執行 `/templates`，選擇 **Antigravity Personal** 完成範本安裝。
2. 安裝完成後，Bot 會顯示 **「🔐 開始登入 Google 帳號」** 按鈕，點擊即可啟動雲端登入環境（約需 15～30 秒）。
3. 收到 **「🔗 前往 Google 登入」** 連結後，點擊並在瀏覽器選擇你的**個人 Google 帳號**（如 `@gmail.com`）完成授權。
4. 複製網頁最後顯示的授權碼（Authorization Code），直接貼回 Telegram 聊天視窗送出。
5. 系統會**立即自動刪除你貼上的授權碼訊息**，並在背景換發憑證後自動寫入你的私人 Repo Secret `AGY_OAUTH_TOKEN`。

> 💡 **日後需要重新登入或更換 Google 帳號？**
> 直接在 Telegram 輸入 `/agy_login`，即可隨時重新執行上述一鍵登入流程並更新 `AGY_OAUTH_TOKEN`。

---

<details>
<summary>手動匯出 AGY_OAUTH_TOKEN（備用方式）</summary>

如果需要在本機登入後再手動貼上完整 JSON（例如點擊「📝 改用手動貼上 Token」或自行在 GitHub Secrets 設定 `AGY_OAUTH_TOKEN`），可依系統平台取得憑證 JSON：

### 前置條件

- 個人 Google 帳號（如 `@gmail.com`）
- 本機已安裝 Antigravity CLI（`agy`）

### Linux / WSL

1. 若先前曾以 GCP 專案登入過 `agy`，請先執行 `agy` 並輸入 `/logout` 登出。
2. 在終端機執行 `agy -p "hello"`，並選擇 **「Google OAuth」（個人 Google 帳號）**（不要選 `Use a Google Cloud Project`）。
3. 登入完成後，印出並複製完整憑證內容（WSL 可加上 `| clip.exe` 複製到剪貼簿）：

```bash
cat ~/.gemini/antigravity-cli/antigravity-oauth-token
```

### macOS

先以個人 Google 帳號（Google OAuth）完成登入後，執行以下指令取得完整 JSON（加上 `| pbcopy` 可直接複製）：

```bash
security find-generic-password -s gemini -a antigravity -w \
  | sed 's/^go-keyring-base64://' \
  | base64 -d \
  | python3 -m json.tool
```

### Windows

Windows 版 Antigravity 登入後通常會將憑證存在系統的認證管理員（`gemini:antigravity`）。以 `agy` 完成 **Google OAuth**（個人帳號）登入後，在 PowerShell 貼上以下整行指令即可輸出完整 JSON（加上 `| Set-Clipboard` 可直接複製）：

```powershell
if(-not('AgyCred'-as[type])){Add-Type 'using System;using System.Runtime.InteropServices;using System.Text;public class AgyCred{[StructLayout(LayoutKind.Sequential,CharSet=CharSet.Unicode)]public struct R{public int F,T;public string N,C;public System.Runtime.InteropServices.ComTypes.FILETIME L;public int S;public IntPtr B,P,A;public string X,U;}[DllImport("advapi32.dll",CharSet=CharSet.Unicode)]public static extern bool CredRead(string t,int y,int z,out IntPtr p);[DllImport("advapi32.dll")]public static extern bool CredFree(IntPtr p);}'};$p=[IntPtr]::Zero;try{if(-not[AgyCred]::CredRead('gemini:antigravity',1,0,[ref]$p)){throw 'agy credential not found'};$r=[Runtime.InteropServices.Marshal]::PtrToStructure($p,[type][AgyCred+R]);$b=New-Object byte[] $r.S;[Runtime.InteropServices.Marshal]::Copy($r.B,$b,0,$r.S);[Text.Encoding]::UTF8.GetString($b).Trim([char]0)}finally{if($p-ne[IntPtr]::Zero){[AgyCred]::CredFree($p)|Out-Null}}
```

> 💡 若本機已產生 `C:\Users\<你的使用者名稱>\.gemini\antigravity-cli\antigravity-oauth-token`，也可直接以記事本開啟並全選複製。

不論哪種方式，請從開頭的 `{` 到結尾的 `}` **整份完整複製**（不要只複製 `refresh_token`，也不要包含反引號）。

</details>
