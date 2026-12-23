<p align="center">
  <img src="assets/app-icon/procraft-1024.png" alt="ProCraft 應用程式圖示：黑底白框中從暖色漸層至冷色的畫筆" width="128">
</p>

<h1 align="center">ProCraft</h1>

<p align="center">
  <a href="README.md">English</a> · <b>繁體中文</b>
</p>

<p align="center">
  <b>一款適用於 Android 平板、Windows 與 Linux 的開源繪圖應用程式，搭載自研 Rust 核心引擎與 GPU 渲染器：Android 採用 Kotlin / Jetpack Compose 介面，桌面版則以 egui 呈現相同介面。</b><br>
  從零打造的感壓筆刷、具混合模式的圖層、影像調整、選取與變換、逐格動畫以及 3D 繪製功能。
</p>

<p align="center">
  <a href="https://github.com/bearcraft-studios/procraft/releases"><img src="https://raw.githubusercontent.com/Kunzisoft/Github-badge/main/get-it-on-github.png" alt="從 GitHub 下載" height="60"></a>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/bearcraft-studios/procraft"><img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="從 Obtainium 下載" height="60"></a>
  <a href="https://discord.gg/AbYsjXU8rj"><img src="docs/images/discord-badge.svg" alt="加入 Discord 社群" height="60"></a>
</p>

<p align="center">
  <a href="https://discord.gg/AbYsjXU8rj"><img alt="Discord: 加入社群" src="https://img.shields.io/badge/Discord-join%20the%20community-5865F2?style=flat&logo=discord&logoColor=white"></a>
  <img alt="Rust 引擎" src="https://img.shields.io/badge/engine-Rust-lightblue?style=flat&logo=rust&logoColor=white">
  <img alt="GPU 渲染器: wgpu" src="https://img.shields.io/badge/renderer-wgpu-lightblue?style=flat">
  <img alt="Kotlin 與 Jetpack Compose" src="https://img.shields.io/badge/UI-Kotlin%20%C2%B7%20Jetpack%20Compose-blue?style=flat">
  <img alt="最低需求: Android 8 (API 26)" src="https://img.shields.io/badge/min-Android%208%20%28API%2026%29-blue?style=flat">
  <img alt="目標版本: Android 16 (API 36)" src="https://img.shields.io/badge/target-Android%2016%20%28API%2036%29-blue?style=flat">
  <img alt="授權條款: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue?style=flat">
  <img alt="桌面版: Windows 與 Linux" src="https://img.shields.io/badge/desktop-Windows%20%C2%B7%20Linux-blue?style=flat">
  <img alt="狀態: beta" src="https://img.shields.io/badge/status-beta-lightblue?style=flat">
</p>

<p align="center">
  <sub>從 <a href="https://github.com/bearcraft-studios/procraft/releases">Releases</a> 下載：Android 平板請選擇 <code>arm64.apk</code>（<code>legacy-armeabi-v7a.apk</code> 僅供較舊的 32 位元平板使用，<code>x86_64.apk</code> 適用於搭載 Intel 或 AMD 晶片的 Chromebook），或透過 Obtainium 接收更新；Windows 請選擇 <code>windows-x64</code> 的 <code>.msi</code> 安裝程式或免安裝 <code>.zip</code>（<code>windows-arm64</code> 僅適用於 Snapdragon 等 ARM 筆電，一般電腦執行會提示「此應用程式無法在您的電腦上執行」）；Linux 提供 <code>.AppImage</code>、<code>.deb</code> 或 <code>.tar.gz</code>（影片與 PDF 功能需系統安裝 <code>ffmpeg</code> 與 <code>poppler-utils</code>），NixOS 亦可直接使用 <a href="#在-nixos-上安裝">專屬套件</a>；iPad 則提供 <code>ipados-unsigned.ipa</code> 並透過側載工具安裝（<a href="#在-ipad-上安裝">安裝說明</a>）。</sub>
</p>

<p align="center">
  <img src="assets/app-icon/procraft-pocket-256.png" alt="ProCraft Pocket 圖示：深米色方塊上帶有黑框的同款畫筆" width="56" align="absmiddle">&nbsp;&nbsp;
  <b>ProCraft Pocket</b>
</p>

<p align="center">
  <img src="docs/images/switch-interface.jpg" alt="在手機上從完整介面切換到 Pocket 介面的步驟：1. 點選上方工具列的操作（扳手圖示）；2. 開啟偏好設定分頁並點選最後一列的介面（目前顯示完整）；3. 在選單中選擇 Pocket" width="80%">
</p>

<p align="center">
  <a href="#繪畫">繪畫</a> ·
  <a href="#圖層與顏色">圖層與顏色</a> ·
  <a href="#調整與變換">調整與變換</a> ·
  <a href="#操作">操作</a> ·
  <a href="#計畫功能">計畫功能</a> ·
  <a href="#建置說明">建置說明</a>
</p>

<br>

<p align="center">
  <img src="docs/images/demo.webp" alt="在 ProCraft 中從空白畫布以自然節奏繪製 Dusk 的過程：從筆刷庫選取柔和噴槍並調整大小、以經典選色方塊取色、拖放填滿靛藍天空並以紫、洋紅、橘與金色分層噴繪、新增光暈與太陽圖層、繪製並填滿兩層山丘、勾勒松樹與飛鳥、噴繪星光並以泛光增添亮度，最後展開包含七個圖層的圖層面板" width="100%">
  <br>
  <sub><b>Dusk</b>，於 Lenovo Legion Tab 上從空白畫布繪製：展示筆刷庫、選色器、圖層管理、自動貼合正圓並填色的太陽、填色山丘、松樹以及帶泛光效果的星點。約 1 分 20 秒；<a href="docs/images/demo.mp4">完整影片</a>（MP4，2 分 21 秒）以接近真實速度展示所有選單。每一筆均為帶有壓感與緩入緩出的觸控筆筆畫，由 <a href="tools/showcase">展示腳本</a> 自動重播。</sub>
</p>

<br>

<p align="center">
  <img src="docs/images/canvas.jpg" alt="畫布上完成的 Dusk 作品：從深靛藍過渡至紫、洋紅、橘與金黃的天空、散發柔光的太陽、飛鳥、兩層覆蓋深色松林的紫色山丘與點點星光；頂部為作品集與各類工具，側邊為大小與不透明度滑桿以及復原與重做按鈕" width="100%">
  <br>
  <sub>畫布介面：上方集中工具列、側邊配置大小與不透明度滑桿，將整個螢幕空間留給創作。</sub>
</p>

<br>

## 繪畫

<table>
<tr>
<td width="50%"><img src="docs/images/brushes.jpg" alt="在 Dusk 上方開啟的筆刷庫：左側為素描、著墨、繪圖、繪畫（已選取）、水彩、書法、噴槍、噴漆、炭筆、紋理與抽象等筆刷組，右側顯示繪畫組各支筆刷的筆觸預覽"><br><sub>筆刷庫：內建十一組自製筆刷，每支皆提供即時筆觸預覽。</sub></td>
<td width="50%"><img src="docs/images/studio.jpg" alt="圓形筆刷的筆刷工作室：左側包含從筆畫路徑到關於此筆刷的各分頁，中間為形狀分頁的形狀來源與輸入方式設定，右側為可測試壓感的試畫區"><br><sub>筆刷工作室：涵蓋筆畫路徑、穩定化、收尖、形狀、顆粒、渲染、濕混、顏色動態等設定，並可於試畫區即時測試。</sub></td>
</tr>
</table>

<br>

## 筆刷檔案相容性

可透過檔案管理器選擇「以 ProCraft 開啟」，或在筆刷庫中點選 **+ › 從檔案新增** 來匯入筆刷。

| 檔案格式 | 解析方式 | 外掛引擎支援 |
|---|---|---|
| `.brush`、`.brushset`、`.brushlibrary` | 原樣完整讀取並保留所有設定，可於筆刷工作室編輯 | 不需要 |
| `.abr`（Photoshop） | 將筆尖、紋理與動態參數轉換為 ProCraft 筆刷 | 尚未支援 |
| `.gbr`、`.gih`、`.vbr`（GIMP） | 將筆尖（包含筆管各圖層影像與產生式筆刷形狀）轉換為 ProCraft 筆刷 | 尚未支援 |
| `.kpp`、`.bundle`（Krita） | 轉換為 ProCraft 筆刷 | **Krita tools** 外掛：以 Krita 原生方式渲染，並附帶專屬 Krita 筆刷工作室 |
| `.sut`、`.sutg`（Clip Studio Paint） | 轉換為 ProCraft 筆刷；加密保存的紋理會以預覽圖匯入 | 尚未支援 |
| ibisPaint 筆刷 QR 碼圖片（`.png`、`.jpg`），透過 **從檔案新增** 匯入 | 將每個 QR 碼的參數轉換為圓頭 ProCraft 筆刷；因 QR 碼本身不含圖片，圖樣與紋理不會一併匯入 | 尚未支援 |

<sub>由其他軟體檔案轉換而成的筆刷會盡可能在 ProCraft 引擎內還原原本質感；透過外掛引擎則可直接依該軟體原方式渲染。外掛預設關閉，需於「操作 › 外掛」中啟用。</sub>

<br>

## 圖層與顏色

<table>
<tr>
<td width="50%"><img src="docs/images/layers.jpg" alt="在 Dusk 上方開啟的圖層面板：七個圖層各自帶有縮圖、混合模式縮寫與顯示核取方塊，最下方為背景色"><br><sub>完整圖層系統：支援混合模式、不透明度、鎖定透明度、剪裁遮色片、遮色片與圖層群組。超出 GPU 容量的圖層會自動壓縮保存，即使包含數百個圖層的作品也能流暢開啟與繪製。</sub></td>
<td width="50%"><img src="docs/images/colour.jpg" alt="顏色面板的色輪分頁：外圈色相環搭配中央飽和度與亮度圓盤、目前與上一個顏色，以及經典、色彩和諧、數值與調色盤分頁"><br><sub>顏色面板：提供色輪、經典、色彩和諧、數值（含十六進位色碼）與調色盤。</sub></td>
</tr>
</table>

<br>

## 調整與變換

<table>
<tr>
<td width="50%"><img src="docs/images/adjust.jpg" alt="對 Dusk 天空圖層套用色相、飽和度、亮度調整：色相調至 40% 使天空上緣轉藍、地平線轉粉，下方為色相、飽和度與亮度滑桿"><br><sub>即時預覽天空圖層的色相、飽和度、亮度調整。另支援色彩平衡、曲線、漸層對應、各類模糊、雜訊、銳化、泛光、故障效果、半色調、色差、液化與仿製，可套用於整個圖層或以筆刷局部繪製。</sub></td>
<td width="50%"><img src="docs/images/transform.jpg" alt="對太陽圖層使用翹曲變換：太陽上方顯示帶角落控制點的網格，下方工具列提供自由變形、等比例、扭曲與翹曲，以及進階網格、水平翻轉、垂直翻轉、旋轉 45°、符合畫布大小、雙線性內插與重設"><br><sub>變換工具：支援自由變形、等比例、扭曲與翹曲，並具貼齊輔助。選取範圍：支援自動、徒手、矩形與橢圓，並提供羽化功能。</sub></td>
</tr>
</table>

<br>

## 操作

<p align="center">
  <img src="docs/images/actions.jpg" alt="在 Dusk 上方開啟的操作面板畫布分頁：包含裁切與調整大小、動畫輔助、頁面輔助、繪圖指引與參考開關、編輯繪圖指引、水平／垂直翻轉與畫布資訊，上方為新增、畫布、分享、影片、偏好設定與說明分頁" width="100%">
  <br>
  <sub>操作選單：插入檔案、照片與文字；畫布設定、指引與各類輔助；匯出為 PNG、JPEG、PSD、PDF、TIFF、GIF 或 MP4；每幅作品皆支援縮時錄影；並提供完整的偏好設定與手勢控制。</sub>
</p>

<br>

## 計畫功能

ProCraft 目前處於 Beta 測試階段，支援 Android 平板、桌面版（Windows 與 Linux）以及 iPad。

| 功能項目 | 狀態 |
|---|---|
| 畫布：上方工具列、側邊欄（大小、不透明度、輔助按鈕、復原、重做）、全螢幕、各類手勢（雙指縮放、旋轉、快速符合視窗、雙指／三指輕點、來回擦拭清除） | ✅ |
| 筆刷引擎：形狀與顆粒來源、筆畫路徑、穩定化、收尖、渲染與罩染、濕混、顏色動態、筆壓與傾斜；筆刷庫與筆刷工作室 | ✅ |
| 圖層：混合模式、不透明度、鎖定透明度、剪裁遮色片、遮色片、群組、合併、參考圖層；大型作品離線壓縮節省 GPU 記憶體 | ✅ |
| 顏色：色輪、經典、色彩和諧、數值與調色盤；最近使用記錄；滴管；色彩快填（拖曳顏色至畫布填色） | ✅ |
| 調整與濾鏡：每項均配專屬工具列，可套用於整個圖層或以筆刷局部繪製 | ✅ |
| 選取範圍（自動、徒手、形狀、羽化）與變換（自由變形、等比例、扭曲、翹曲、貼齊） | ✅ |
| 速創形狀、繪圖指引與繪圖輔助（2D、等距、透視、對稱）、文字工具 | ✅ |
| 動畫輔助、頁面輔助與參考視窗 | ✅ |
| 作品集：作品堆疊、新畫布預設、匯入與分享（PNG、JPEG、PSD、PDF、TIFF、GIF、MP4）、縮時錄影 | 🚧 接近完成 |
| 3D 繪製：OBJ 與 USDZ 模型、紋理集、網格繪製、燈光與環境設定 | 🚧 |
| 桌面版：Windows 與 Linux，相同介面支援滑鼠、繪圖板與鍵盤快速鍵；提供安裝程式、AppImage 與 `.deb` | 🚧 beta |
| iPad：基於共享核心引擎以 SwiftUI 打造的同款 App，支援 Apple Pencil 懸浮、輕捏與筆桿旋轉；提供未簽章 `.ipa` 供側載 | 🚧 beta |
| 外掛系統：於「操作 › 外掛」匯入 `.procraft-plugin` 檔案，預設關閉，停用後不留痕跡。支援 WGSL 濾鏡（顯示於調整）與沙盒 WebAssembly（可擴充介面、觸控偏移、色彩快填工具等）。開發指南：[docs/plugins.md](docs/plugins.md) | ✅ |
| 進階外掛能力：可修改作品的操作按鈕（執行前需授權）、獨立面板、自訂選色器渲染，以及專屬作品／圖層類型（如向量圖層） | ✅ |
| 外掛筆刷引擎：透過外掛以原軟體的引擎渲染他廠筆刷檔案並提供專屬筆刷工作室，例如 Krita tools（Krita 像素筆刷） | 🚧 |
| 畫布內外參考圖：可手動排列於畫布內與周圍、不納入實際作品，並相容 Krita 參考圖集（`.krf`），由 Krita tools 外掛提供（iPad 已可顯示，尚待補齊選取器） | ✅ |
| 手機介面：ProCraft Pocket，兩種下載版均內建並可於「偏好設定 › 介面」切換（alpha） | 🚧 |

<sub>✅ 目前可用 · 🚧 開發中 · ⬜ 尚未開始 · 🚫 暫無計畫</sub>

<br>

## 在 iPad 上安裝

因 iPad 無法直接從網頁安裝 App，iPad 版（[Releases](https://github.com/bearcraft-studios/procraft/releases) 中的 `procraft-<version>-ipados-unsigned.ipa`）需透過側載工具以你自己的 Apple ID 簽章安裝：

* **AltStore**（搭配 Windows 電腦或 Mac）：在電腦安裝 AltServer 並透過它於 iPad 安裝 AltStore，接著在 AltStore 的 My Apps 中點選 **+** 並選取 `.ipa`。
* **SideStore**（完成初次設定後無需電腦）：依其官方指南安裝後，在 My Apps 中點選 **+** 並選取 `.ipa`。
* **Sideloadly**（Windows 或 Mac）：將 iPad 連接電腦，把 `.ipa` 拖入 Sideloadly，輸入 Apple ID 後按 Start。

首次安裝時，iPadOS 會要求信任你的 Apple ID（設定 › 一般 › VPN 與裝置管理）；iPadOS 16 起另須開啟「開發者模式」（設定 › 隱私權與安全性）。使用免費 Apple ID 簽章的 App 每 7 天需重新簽章一次（AltStore 與 SideStore 在電腦或 App 可連線時會自動續簽），且同時最多只能安裝 3 個側載 App。

<br>

## 在 NixOS 上安裝

因 AppImage 與 `.deb` 尋找系統函式庫的路徑與 NixOS 不同，本儲存庫同時提供適用於 `x86_64` 與 `aarch64` 的 Nix flake，完整封裝最新發行版與所需相依套件（需啟用 flakes：`experimental-features = nix-command flakes`）：

* **直接執行**：`nix run github:bearcraft-studios/procraft`
* **加入系統設定**：於 flake 的 inputs 加入 `procraft.url = "github:bearcraft-studios/procraft";`，接著設定 `nixpkgs.overlays = [ procraft.overlays.default ];` 並加入 `environment.systemPackages = [ pkgs.procraft ];`
* 或透過 nixpkgs 的 `appimage-run` 執行 AppImage：`appimage-run procraft-<version>-linux-x86_64.AppImage`

<br>

## 建置說明
*只需一行 Gradle 指令即可建置整個 Android 應用程式：會自動透過 [cargo-ndk](https://github.com/bbqsrc/cargo-ndk) 編譯 Rust 引擎並產生 Kotlin 繫結。*

* 複製本儲存庫
* 確認至少保留 6 GB 可用磁碟空間
* 進入 `android` 目錄執行 `./gradlew assembleFullRelease -Pprocraft.abis=arm64-v8a`（ProCraft Pocket 請用 `assemblePocketRelease`），或以 Android Studio 開啟該資料夾後點擊 Run。
* 桌面版：於儲存庫根目錄執行 `cargo run --release -p procraft-desktop`；安裝程式與套件可透過 `packaging/windows/package.ps1`（WiX v5）與 `packaging/linux/package.sh`（nfpm、appimagetool）建置。
* iPad 版（需使用裝有 Xcode 與 XcodeGen 的 Mac）：執行 `ios/build-ipa.sh` 即可產生未簽章 `.ipa`。

建置相依工具：

<details>
  <summary>必備工具清單</summary>

  ```
      rustup，需安裝 aarch64-linux-android 與 x86_64-linux-android 目標平台
      cargo install cargo-ndk --version "^4" --locked
      Android SDK (API 37) 與 NDK 29.0.14206865
      JDK 17 或更新版本
  ```
</details>

於桌面環境執行 `cargo test --workspace` 可跑完引擎與渲染器的單元測試。

| 路徑 | 說明 |
|---|---|
| `crates/engine` | 文件結構、筆刷、筆畫幾何與畫布檢視（不依賴 GPU） |
| `crates/gpu` | wgpu 渲染器：圖層、筆畫、合成與顯示 |
| `crates/core` | 各平台在渲染器之上共用的核心邏輯：畫布工作階段、所有觸控與手勢、工具狀態（調整、變換、選取、裁切、重新著色）、作品集、預設、漸層、縮時錄影、筆刷庫檔案、圖層選單、匯出與檔名、鍵盤快速鍵，以及 Android 的 UniFFI 繫結 |
| `android` | Android 應用程式（Gradle） |
| `desktop` | Windows 與 Linux 桌面應用程式（egui） |
| `ios` | iPad 應用程式（基於 `crates/core` 的 SwiftUI） |
| `packaging` | 桌面版 Windows 安裝程式與 Linux 封裝腳本（與 release workflow 相同） |

*建置流程僅於 Windows 11 進行測試。*

## 翻譯與本地化

所有新增的應用程式標籤、輔助功能文字與提示訊息都應透過 `tr` 傳遞。若數值位置在不同語言間可能變動，請使用含編號佔位符的完整句子。請勿將儲存鍵、筆刷設定鍵與作品名稱放入翻譯表。

執行 `python tools/check_i18n.py --catalog` 可列出所有英文原文訊息。應用程式主翻譯檔位於 `crates/core/src/i18n/`，請僅修改每組配對中的第二個字串並保留所有佔位符。新增語系請於 `crates/core/src/i18n.rs` 以標準語言標籤（如 `pt-BR`）註冊；缺漏條目會回退至父語系或英文。應用程式預設跟隨系統語言，亦可於「說明 › 進階設定 › 語言」手動切換（預設為跟隨系統）。Android 端與系統「設定 › 應用程式 › ProCraft › 語言」（Android 13 以上，舊版由 AppCompat 管理）同步，平板與 Pocket 介面共用該設定；桌面版儲存於設定檔，並可透過環境變數 `PROCRAFT_LANGUAGE` 單次指定啟動語言；iPad 則使用 iOS 系統設定中的 App 語言設定。

Android 會由 `android/app/build.gradle.kts` 自動產生本地化小工具字串；iPad 則透過 `ios/localize.sh` 產生系統設定、套件與小工具字串。Pull Request 自動檢查會標記應用程式與外掛程式碼中未本地化的硬編碼文字，並核對各翻譯表的佔位符。尚未翻譯的條目會顯示英文；執行 `python tools/check_i18n.py --catalog --complete` 可列出各語系缺少的條目。

外掛翻譯請放入 manifest 的 `locales` 物件中，依「語言標籤 → 英文原文」結構對應。Manifest 內的標籤與說明文字直接以其原文作為鍵值，封裝腳本會將其寫入 `assets/procraft-locales.json`。第 2 版外掛可使用本地 `message!` 巨集標記標籤、選項與提示，含變數文字請呼叫 `ui.translate` 並傳入原文與編號數值；第 1 版外掛請使用 `kit::message!`，傳遞變數時需宣告介面版本 24 或以上。

<br>

## 授權條款

採用 [MIT](LICENSE-MIT) 或 [Apache-2.0](LICENSE-APACHE) 雙授權，可任選其一。

- **第三方素材**：應用程式內附的 Inter 字型、Lucide 圖示、燈光全景圖與第三方函式庫均列於 [NOTICE](NOTICE)。
- **所有素材來源**：包含作者、來源與授權資訊均列於 [ATTRIBUTION.md](ATTRIBUTION.md)。
- **圖示**：以向量輪廓繪製（[`tools/icons/draw_icons.py`](tools/icons/draw_icons.py)，遵循 [風格指南](docs/icons/STYLE_GUIDE.md)）。
- **展示畫作** *Dusk* 為團隊於本應用程式內原創繪製。

<br>

## 開發者備忘

提交訊息請盡量遵循 [語意化提交（Semantic Commit）](https://kapeli.com/cheat_sheets/Semantic_Commits.docset/Contents/Resources/Documents/index) 規範，使用 `feat:`、`fix:`、`chore:`、`docs:` 等前綴。
