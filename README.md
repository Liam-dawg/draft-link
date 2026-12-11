# Draft Link｜Windows 安裝與手機配對

用手機接受《英雄聯盟》對戰、邀請好友、選角與鎖定。Windows 電腦執行連接器，手機掃 QR Code 後用瀏覽器操作。一般 Wi-Fi 可以直接配對；要在行動網路操作或在 iPhone 鎖屏時收到「找到對戰」，請完成下方的 Tailscale HTTPS 設定。

在 Windows x64 電腦手動安裝時，下載最新版的 **LeagueRemote.exe**，儲存在自己找得到的資料夾，雙擊啟動。Release 頁可核對版本及 SHA-256。[下載最新版 Windows 執行檔](https://github.com/Liam-dawg/draft-link/releases/latest/download/LeagueRemote.exe) · [最新版說明](https://github.com/Liam-dawg/draft-link/releases/latest)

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

**只用家中 Wi-Fi 時**，將手機與 PC 連到同一個私人網路。用手機相機掃 PC 配對頁的區域網路 QR Code，對照兩端六位碼，在 PC 點「允許」。排隊與選角時保持連接器開啟。

**要用行動網路或鎖屏通知時**，請依序完成以下步驟。每位朋友使用自己的 PC、自己的手機和自己的 Tailscale 帳號。

1. **Windows 安裝 Tailscale。** 在「已安裝的應用程式」查找 Tailscale。AI 可用 `winget list --id Tailscale.Tailscale --exact` 檢查。若尚未安裝，執行 `winget install --id Tailscale.Tailscale --exact --source winget`；同意安裝提示後，從系統匣 Tailscale 選「Log in」，由本人在瀏覽器登入。連接器需要 Tailscale 1.72 以上。[Windows 官方安裝說明](https://tailscale.com/docs/install/windows)
2. **手機加入同一個私人網路。** 從 App Store 或 Google Play 安裝 Tailscale，用與 PC 相同的帳號登入並允許 VPN 連線。在手機 Tailscale 裡確認看得到自己的 PC、兩端皆已連線。[Tailscale 官方下載](https://tailscale.com/download)
3. **開啟 HTTPS 憑證。** 用自己的 Tailscale 管理員帳號開啟 DNS 頁，啟用 **MagicDNS** 與 **HTTPS Certificates**。首次簽發後，這台 PC 的完整 Tailscale DNS 名稱會出現在公開憑證透明度紀錄。請本人確認後啟用。[開啟 DNS 管理頁](https://login.tailscale.com/admin/dns) · [Tailscale HTTPS 說明](https://tailscale.com/docs/how-to/set-up-https-certificates)
4. **在 PC 取得 HTTPS QR Code。** 打開 Draft Link 配對頁，在「Tailscale 遠端 HTTPS」依序按「重新檢查」、「設定 Tailscale HTTPS」。看到設定已儲存後，從系統匣選「結束 League Remote」，再開啟同一個執行檔，重新載入配對頁。確認選到 `https://…ts.net:3443` 的網址，手機再掃它的 QR Code。請以畫面實際顯示的埠號為準。
5. **手機配對並允許通知。** 在 PC 核對手機顯示的六位比對碼，在兩分鐘內按「允許」。iPhone 需 iOS 16.4 以上，在 Safari 點「分享 → 加入主畫面」，從新增的 Draft Link 圖示打開；若再次要求配對，回到 PC 核對。在手機的「設定 → 背景通知」開啟「找到對戰」，允許系統通知。Android 可透過支援 Web Push 的瀏覽器開啟同一個 HTTPS 網址並允許通知。[iPhone 主畫面 Web Push 說明](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
6. **驗收鎖屏及跨網。** 手機按「發送測試推播」並立刻鎖屏，約 10 秒後應看到「Draft Link 測試通知」。再關 Wi-Fi、保持手機 Tailscale 已連線，從同一個圖示確認大廳狀態會更新。正式排隊前保持 PC 喚醒、連接器和 LoL 開啟。收到「找到對戰」後，點通知回到手機頁按「接受」。

## 有一關沒過時

| 看見的情況 | 下一步 |
| --- | --- |
| AI 無法操作本機，或電腦沒有 WinGet | 使用上方的 Windows 執行檔與 Tailscale 官方下載連結，安裝後從手機連線步驟繼續。 |
| PC 只顯示 HTTP 或無法取得憑證 | 確認 PC 已登入 Tailscale、DNS 頁的兩個開關已啟用。回配對頁按「重新檢查」，依畫面提示處理。設定完成後須完整重啟連接器。 |
| 掃碼後手機連不上 | 確認掃的是這台 PC 的 HTTPS QR、兩端 Tailscale 在線且同一網路。若受限於 tailnet 存取規則或 Windows 防火牆，請管理員核對手機能否連到畫面所列的 HTTPS 埠。 |
| PC 顯示「找到對戰已啟用 0 台」 | 在手機從 HTTPS 主畫面圖示開啟，核對已配對、「找到對戰」已開及系統通知權限，再按「發送測試推播」。 |
| PC 顯示推播服務已受理，鎖屏仍沒有提示 | 檢查該主畫面 App 的系統通知、鎖定畫面顯示與專注模式。測試通知成功但正式對戰提醒失敗時，核對 PC 版本並查看配對頁「最近操作」中的「找到對戰」投遞結果。 |

給 AI 的驗收回報只需列出版本、安裝位置、配對是否成功、HTTPS 是否就緒及手機實際收件結果。QR Code、含 `#k=` 的網址、通知訂閱和配對設定檔請保留在本人裝置。

本軟體衍生自 aimen08 的 League Remote。League Remote is not endorsed by Riot Games and does not reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc. [上游專案與 MIT 授權](https://github.com/aimen08/league-remote/blob/main/LICENSE) · [隨附元件授權](https://github.com/Liam-dawg/draft-link/blob/main/THIRD-PARTY-NOTICES.txt)
