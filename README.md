# Draft Link｜Windows 安裝與手機配對

用手機接受《英雄聯盟》對戰、邀請好友、選角與鎖定。Windows 電腦執行連接器，手機掃 QR Code 後用瀏覽器操作。一般 Wi-Fi 可以直接配對；要在行動網路操作或在 iPhone 鎖屏時收到「找到對戰」，請完成下方的 Tailscale HTTPS 設定。

**Windows x64 最新版為 1.5.2。** [下載 LeagueRemote.exe](https://github.com/Liam-dawg/draft-link/releases/latest/download/LeagueRemote.exe) · [1.5.2 更新內容與 SHA-256](https://github.com/Liam-dawg/draft-link/releases/tag/v1.5.2)

初次使用請雙擊執行檔，在電腦配對頁核對版本。更新時請等本場結束，從 Windows 系統匣選「結束 League Remote」，開啟新版，再重新開啟手機上的 Draft Link。原有配對和訂閱可沿用。想在遊戲載入時收到提醒，請到 **設定 → 背景通知** 開啟預設關閉的 **對戰已開始**。

從 1.4.12 升級後，可以在手機查看好友私訊、單場戰績和遊戲中看板。這次也修正了[競技場 3×6](#配對後玩競技場) 的禁用錯位、空白邀請鍵與排隊頭像，並縮短電腦檢查對戰與邀請的間隔。

已經下載的人可以直接看圖操作。[家中 Wi-Fi 配對](#家中-wi-fi-配對) · [手機開啟 Tailscale](#手機開啟-tailscale) · [找到 Admin console 和 DNS](#admin-console) · [手機開啟 Draft Link 與鎖屏通知](#手機開啟-draft-link-與鎖屏通知)

## 把這段話交給能操作 Windows 的 AI

> 請讀取 https://raw.githubusercontent.com/Liam-dawg/draft-link/main/README.md ，在這台 Windows 電腦依「下載、驗證、啟動」安裝最新版 Draft Link，核對 SHA-256 和執行檔版本。我要用手機接收鎖屏通知，請一併檢查並安裝 Tailscale。遇到帳號登入、管理員核准、手機通知權限，或需要對照兩端配對碼時，請告訴我現在要在哪一台裝置按什麼。完成後回報版本、安裝路徑、HTTPS 和測試通知的結果。

## 下載、驗證、啟動

在 Windows x64 的 PowerShell 執行。這段會從本專案的正式 Release 取得版本及 GitHub 記錄的 SHA-256，把核對過的檔案存放在 `%LOCALAPPDATA%\Draft Link\<版本>\LeagueRemote.exe`。同一版本可重複執行。手機端和 Windows 連接器已包含在這個檔案內。

```powershell
$ErrorActionPreference = 'Stop'
$repo = 'Liam-dawg/draft-link'
$release = Invoke-RestMethod "https://api.github.com/repos/$repo/releases/latest"
$tag = [string]$release.tag_name
if ($release.draft -or $release.prerelease -or $tag -notmatch '^v[0-9]+\.[0-9]+\.[0-9]+$') {
  throw '無法辨識正式版本。請查看此專案的 Releases。'
}
$assets = @($release.assets | Where-Object { $_.name -ceq 'LeagueRemote.exe' })
if ($assets.Count -ne 1 -or $assets[0].digest -notmatch '^sha256:[0-9a-fA-F]{64}$') {
  throw '找不到唯一的 Windows 執行檔及 SHA-256。'
}
$version = $tag.Substring(1)
$url = "https://github.com/$repo/releases/download/$tag/LeagueRemote.exe"
if ($assets[0].browser_download_url -cne $url) { throw '下載來源與發行版本不符。' }
$hash = $assets[0].digest.Substring(7)
$folder = Join-Path $env:LOCALAPPDATA "Draft Link\$version"
$exe = Join-Path $folder 'LeagueRemote.exe'
[void][IO.Directory]::CreateDirectory($folder)
if (!(Test-Path -LiteralPath $exe)) {
  $part = Join-Path $folder ([guid]::NewGuid().ToString() + '.download')
  try {
    Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile $part
    if ((Get-FileHash -LiteralPath $part -Algorithm SHA256).Hash -ne $hash) { throw '下載檔 SHA-256 不符。' }
    [IO.File]::Move($part, $exe)
  } finally {
    if (Test-Path -LiteralPath $part) { Remove-Item -LiteralPath $part }
  }
}
if ((Get-FileHash -LiteralPath $exe -Algorithm SHA256).Hash -ne $hash) { throw '現有檔案與 Release 的 SHA-256 不符。' }
if ((Get-Item -LiteralPath $exe).VersionInfo.ProductVersion -ne $version) { throw '執行檔版本與 Release 不符。' }
Write-Output "已核對 Draft Link $version：$exe"
```

接著在**同一個 PowerShell 視窗**執行以下命令。若舊版正在使用，請先打完這場，再從 Windows 系統匣選「結束 League Remote」。之後重跑此段即可開啟新版本，沿用原本的配對和通知訂閱。

```powershell
$running = @(Get-Process -Name LeagueRemote -ErrorAction SilentlyContinue)
if ($running.Count -eq 0) {
  Start-Process -FilePath $exe -ArgumentList '--background','--open' -WindowStyle Hidden
} elseif ($running.Path -contains $exe) {
  Write-Output '此版本已在執行。請按兩下系統匣圖示開啟配對頁。'
} else {
  Write-Output '新版已下載。請先從系統匣結束正在使用的版本，再執行此段。'
}
```

在電腦按兩下系統匣圖示，配對頁上的「版本」應與剛核對的版本相同。開啟 LoL 客戶端並登入後，頁面會顯示遊戲連線狀態。要先練習，可在結束正式連接器後執行 `& $exe --demo`，模擬模式使用獨立的配對資料。

## 手機連線

**家中 Wi-Fi** 可以先用下方三步完成配對。電腦可接網路線，手機連到同一台路由器的 Wi-Fi。**行動網路或 iPhone 鎖屏通知**需要 HTTPS，請直接從「手機開啟 Tailscale」開始，設定好再掃 HTTPS 的 QR Code。圖中的六碼與位址都是教學示例，操作時請看自己的電腦畫面。

### 家中 Wi-Fi 配對

1. **在 PC 找到配對頁。** 啟動 LeagueRemote.exe。在 Windows 右下角時鐘旁展開隱藏圖示，按兩下連接器圖示，或按右鍵選「顯示配對與連線狀態」。看到 **DRAFT LINK、QR Code、連線狀態** 就是這一頁。登入 LoL 後，「英雄聯盟」一列應顯示「已連線」。
2. **用手機掃自己的 PC。** 在 PC 的 QR Code 下方核對網址。若有多個位址，家用 Wi-Fi 選家中網卡的 **HTTP**；已設定 Tailscale 則選 **HTTPS**。選完會換一張 QR Code。打開手機的「相機」對著螢幕，點辨識出的連結。連一次家用 Wi-Fi 後，未來若改走 HTTPS，請重新掃該網址的碼。
3. **回 PC 核對並允許。** 手機出現「等待電腦允許配對」，PC 同時會出現「允許手機配對」。核對**這次申請**的六位數字，在兩分鐘內按 PC 的「允許」。保持手機網頁開著，PC 的「手機」一列應變成「已連線」。如果手機先要求輸入**配對碼**，才需要輸入 QR Code 下方的六碼英數並點「連接電腦」；之後照常核對雙方的**比對碼**。

![PC 配對頁的 HTTP 與 HTTPS 選項；切換後掃畫面上的 QR Code](install-images/01-pc-pairing.png)

![配對申請示例：手機和 PC 顯示相同的六位比對碼，允許按鈕在 PC 上](install-images/02-pairing-approval.png)

### 手機開啟 Tailscale

1. **先在 PC 登入。** 在 Windows 安裝 Tailscale 1.72 以上，從系統匣 Tailscale 圖示選「Log in」，在瀏覽器完成登入。AI 可用 `winget list --id Tailscale.Tailscale --exact` 檢查，缺少時用 `winget install --id Tailscale.Tailscale --exact --source winget` 安裝。看到系統匣選單顯示 **Connected** 再繼續。[Windows 官方安裝說明](https://tailscale.com/docs/install/windows)
2. **再打開手機上的 Tailscale App。** iPhone 可從下方的 App Store 連結取得 Tailscale，裝好後在商店點「打開」，或在主畫面下滑搜尋 Tailscale。首次啟動按 **Get Started**，依提示允許加入 VPN 設定，登入和 PC 相同的私人 Tailscale 網路。打開 App 裡的連線開關，確認狀態顯示 **Connected／已連線**，裝置清單看得到自己的 PC。Android 從 Google Play 安裝後同樣連線並允許 VPN。[iPhone App Store](https://apps.apple.com/tw/app/tailscale/id1470499037) · [Android Google Play](https://play.google.com/store/apps/details?id=com.tailscale.ipn) · [iPhone 安裝指引](https://tailscale.com/docs/install/ios)
3. **讓 Tailscale 保持連線。** 可以切換到相機、Safari 或 Draft Link。稍後接收「找到對戰」的開關位於 **Draft Link → 設定 → 背景通知**。

![兩個手機入口：開 Tailscale 建立 VPN 連線；配對後開主畫面的 Draft Link 使用連接器](install-images/06-phone-apps.png)

### Admin console

在 Windows 右下角的 **Tailscale** 圖示按右鍵，將游標移到**已登入的帳號**那一列，從展開的子選單點 **Admin console…**。瀏覽器開啟管理後台後，在左側展開 **Network**，點 **DNS**，再往下捲到 **MagicDNS** 和 **HTTPS Certificates**。也可以直接從管理員帳號開啟 DNS 頁。[開啟 DNS 設定](https://login.tailscale.com/admin/dns)

| DNS 頁面顯示的按鈕 | 現在要做什麼 |
| --- | --- |
| **Enable MagicDNS** 或 **Enable HTTPS** | 該項尚未啟用。按 Enable 並確認。首次簽發會將這台 PC 的完整 DNS 名稱登錄在公開憑證透明度紀錄。 |
| **Disable MagicDNS…** 和 **Disable HTTPS…** | 兩項都已啟用，保留原狀。直接回 Draft Link 的 PC 配對頁按「重新檢查」。 |

![Windows 帳號子選單的 Admin console 入口，以及 Network → DNS 內兩項已啟用的按鈕示意](install-images/05-admin-console.png)

若自己的帳號看得到選項但無法變更，請私人網路的管理員完成這一步。[Tailscale HTTPS 官方說明](https://tailscale.com/docs/how-to/set-up-https-certificates)

### 從電腦取得 HTTPS 配對網址

1. 回到 **Draft Link 電腦配對頁 → Tailscale 遠端 HTTPS**。按「重新檢查」，條件就緒後按「設定 Tailscale HTTPS」。看到設定已儲存並提示重啟時，從系統匣選「結束 League Remote」，再開啟同一個執行檔。
2. 重新載入配對頁，確認 QR Code 下方選中 **HTTPS**，網址以 `https://` 開頭並含自己的 `.ts.net` 網域與埠號。手機開著 Tailscale 後重新掃這張碼，在 PC 核對六位比對碼按「允許」。若曾經用 HTTP 配對，這次 HTTPS 也需要核准。

![PC 的 Tailscale 遠端 HTTPS 區塊，顯示重新檢查與設定 Tailscale HTTPS 按鈕](install-images/03-tailscale-https.png)

### 手機開啟 Draft Link 與鎖屏通知

1. **iPhone 建立主畫面圖示。** 需要 iOS 16.4 以上。用 **Safari** 開啟上一步的 HTTPS 網址，點「分享」；部分版面要先點頁面選單再選「分享」。往下點「加入主畫面」，若出現「打開為網頁 App」請開啟，再點「加入」。找不到「加入主畫面」時，在分享選單底部的「編輯動作」加入它。[Apple 圖文步驟](https://support.apple.com/zh-tw/guide/iphone/iphea86e5236/ios)
2. **從主畫面點 Draft Link。** 切回主畫面，開啟剛新增的圖示。若看到等待配對，就在 PC 核對新申請。點 Draft Link 內的設定齒輪，找到「背景通知」，開啟「找到對戰」，在系統詢問時點「允許」。看到 **通知已連結**，且 PC 的「找到對戰已啟用」至少一台，表示已完成訂閱。Android 可在支援 Web Push 的瀏覽器中從同一個 HTTPS 網址允許通知。[iPhone 主畫面 Web Push 說明](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
3. **選擇提醒時機。** 三項通知可單獨開啟，電腦配對頁會分別顯示啟用的裝置數。開啟「收到大廳邀請」後，可點通知回到首頁或大廳查看邀請者，再接受或拒絕。
4. **想知道何時回電腦，請開啟「對戰已開始」。** 手動或自動接受後，等選角結束、遊戲開始載入，電腦才會發出這則通知。如果客戶端略過載入階段，會在進入遊戲時提醒。同場重連不會重送。只想收到開局提醒也可以。
5. **實測收件。** 點「發送測試推播」，看到已排程就鎖屏。測試會等 10 秒才送出，正式提醒沒有這段等待。請在手機確認收到「Draft Link 測試通知」。再關掉手機 Wi-Fi，保留 Tailscale 連線，開 Draft Link 確認大廳狀態會更新。正式排隊時，PC 需保持喚醒且開著 LoL 與連接器。

![手機設定示範，背景通知包含找到對戰、收到大廳邀請和對戰已開始，下面可發送測試推播](install-images/04-phone-notifications.png)

## 配對後玩競技場

1. 在手機首頁打開「選擇遊戲模式」，點 **其他模式**，選擇電腦目前開放的競技場佇列，例如 **競技場 3×6**（每隊 3 人，共 6 隊），再按「開始」。
2. 在大廳點 **邀請好友**，按鈕會顯示剩餘空位。人多時可展開完整名單。隊長按「尋找對戰」後，排隊畫面會保留電腦已提供的頭像、等級與單排段位。找到對戰後，在手機按「接受」。進入選角後先看「我的小隊」，需要時再展開「其他小隊」。
3. **輪到你禁用時**，點開英雄面板，點一位英雄的頭像，再按畫面底部的 **禁用**。如果面板顯示正在讀取，保持開啟即可，收到 PC 的可禁用名單後會自動顯示。
4. **輪到你挑選時**，從本局可選英雄中點選並鎖定。有提供人氣英雄時，手機會標出對應英雄。想玩隨機英雄可點 **勇氣之選**，再手動確認鎖定。等手機顯示電腦已確認，英雄會在載入對局時揭曉。

## 有一關沒過時

| 現在卡在哪裡 | 先到哪裡檢查 |
| --- | --- |
| AI 無法操作本機或 Windows 沒有 WinGet | 手動下載本頁的 Windows 執行檔與 Tailscale 官方安裝程式，再從「手機連線」繼續。 |
| 家用 Wi-Fi 掃碼後網頁開不起來 | 核對兩端在同一個家用網路、PC 程式仍在跑。避開會隔離裝置的訪客 Wi-Fi。多張網卡時換回家用網卡的 HTTP 位址，重新掃碼；再確認 Windows 私人網路防火牆允許連接器。 |
| 手機出現「等待配對已逾時」或 PC 找不到剛才的碼 | 手機按「重新申請配對」，以最新一筆申請的六位比對碼核對。PC「手機」已連線但「英雄聯盟」尚未連線時，開啟並登入電腦的 LoL 客戶端。 |
| 外出後打不開或 PC 只有 HTTP | 在手機 **Tailscale App** 確認已連線並看得到 PC，再看 Admin console 的兩項 DNS 設定。回 PC 按「重新檢查」並依提示重啟。手機應開啟 HTTPS 來源的 Draft Link 圖示。若仍連不上，請管理員核對手機到 PC 該 HTTPS 埠的存取權與防火牆規則。 |
| PC 顯示「找到對戰已啟用 0 台」 | iPhone 從 HTTPS 的 **Draft Link 主畫面圖示** 開啟「設定 → 背景通知」，確認系統通知權限與「找到對戰」開關，再重測。 |
| 好友邀請時沒看到提醒 | 在 LoL 首頁或大廳請好友發出一筆新邀請。核對 PC「大廳邀請已啟用」的裝置數與「最近操作」裡該次邀請的投遞結果。若已受理，請查看 iPhone 通知中心、鎖定畫面與橫幅設定，以及當時的專注模式。 |
| 找到對戰有通知，開局卻沒收到 | 確認 PC 為 1.5.2 或以上，重新開啟主畫面的 Draft Link，在「設定 → 背景通知」另行開啟「對戰已開始」。若提示手機通知程式尚未更新，請按「重新檢查」。PC 要從選角時就保持連線。最近操作的耗時只計到推播服務回覆，手機橫幅可能稍晚出現。 |
| 已排程卻沒跳通知 | 看 PC「最近操作」。顯示 HTTP 404／410 時，在手機重新連結訂閱。已受理時，檢查該主畫面 App 的通知權限、鎖定畫面與專注模式；測試能收但正式對戰漏收時，比對 PC 版本及「找到對戰」那筆投遞紀錄。 |

給 AI 的驗收回報只需列出版本、安裝位置、配對是否成功、HTTPS 是否就緒及手機實際收件結果。QR Code、含 `#k=` 的網址、通知訂閱和配對設定檔請保留在本人裝置。

本軟體衍生自 aimen08 的 League Remote。League Remote is not endorsed by Riot Games and does not reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc. [上游專案與 MIT 授權](https://github.com/aimen08/league-remote/blob/main/LICENSE) · [隨附元件授權](https://github.com/Liam-dawg/draft-link/blob/main/THIRD-PARTY-NOTICES.txt)
