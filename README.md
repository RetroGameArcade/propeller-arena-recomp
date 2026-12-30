# Propeller Arena Recomp

把 Sega AM2 的 Dreamcast 空戰遊戲《Propeller Arena》（2001 年取消發售、
後來流出的完成度約 98% 版本）以靜態重新編譯（static recompilation）
方式移植到 PC 的非官方專案。遊戲 SH-4 程式碼被翻譯成原生 PC 程式碼
執行，Dreamcast 硬體（PowerVR2 圖形、AICA 音效、Maple 輸入、VMU、
寬頻網路）由軟體模擬——不是原始碼移植。

引擎基礎是 PocketLucho 的 Star Wars Racer Recompilation
（Dreamcast recomp 引擎）加上 Flycast 的硬體層與介面（GPL v2，
見 `LICENSE`、`CHANGES.md` 與 `THIRD-PARTY-NOTICES.txt`）。
所以視窗標題與設定介面目前仍是 Flycast 的外觀。
與 SEGA 無關，非官方粉絲專案。

**本專案不含任何遊戲映像檔（CHD/GDI/CDI）、BIOS，也不含由遊戲
產生的程式碼。**你必須自備 `Propeller Arena (USA) (Proto).chd`
（Redump 版，build 2001-09-11，v1.006），加速模組
`swrdc_game.dll` 由 builder 在你的電腦上從你的映像檔產生，
請勿散布該模組。

![標題畫面](screenshots/title.png)
![遊戲畫面](screenshots/gameplay.png)
![網路選單](screenshots/network-menu.png)

（截圖為開發環境擷取；網路選單圖僅示意選單存在，連線狀態見下方
「已知問題」的誠實標示。）

## 系統需求

- 64-bit Windows 10/11
- builder 首次執行會下載約 180MB 的 llvm-mingw 編譯器，需網路
- 建議使用手把（飛行操控與遊戲內 Options 數值調整需要類比搖桿）

## 安裝（Windows）

1. 從 Releases 下載 Windows 包，解壓到可寫入的短英文路徑
   （例如 `C:\PA-Recomp`，不要放中文/空格路徑或 Program Files）。
2. 把你自己的 `Propeller Arena (USA) (Proto).chd` 複製到
   `dreamcast\` 資料夾。
3. 執行 `BUILD_GAME.bat`，等它完成（首次下載編譯器並驗證 SHA256，
   然後從你的 CHD 產生並編譯 `swrdc_game.dll`，約數分鐘）。
4. 執行 `PropellerArena-Recomp.exe`，選 `dreamcast\` 裡的 CHD 開機。
   SmartScreen 可能攔截未簽章程式：「更多資訊」→「仍要執行」。

從原始碼建置與上游對應方式見 `BUILDING.md`。

## 操作

預設鍵盤（可在 Tab 設定選單 → Controls 改鍵）：

- A 鈕 = X、B 鈕 = C、X 鈕 = S、Y 鈕 = D
- 方向鍵 = 十字鍵、Enter = Start
- F / V = L / R 扳機
- I / K / J / L = 類比搖桿 上 / 下 / 左 / 右
- **Tab = 設定選單**、Esc = 離開遊戲、F12 = 截圖

手把直接支援，建議飛行時使用。注意：Player Entry 畫面要先按 A
加入，再按 Start；只按 Start 會把加入狀態切掉。

## 連線（實驗性，尚未實機確認）

原作的網路對戰由社群以 DCNet / Dreamcast Live 形式復活，
本專案的目標是沿用原通訊協定與現有玩家互通。`emu.cfg` 已預設
開啟 BBA 與 DCNet。嘗試步驟：

1. 主選單 → Network → Handle Name Setting，設定你的名字
   （4–12 字元，會存進 VMU 存檔，並可能在伺服器上註冊、
   被其他玩家看見——請用你願意公開的名字）。
2. Network Battle Login → NOTICE 捲到底選 OKAY。

**誠實標示：開發環境（Linux VM）的 UDP 出口被擋，登入卡在
DHCP 取得 IP，尚未在真實網路環境確認能進大廳，更未驗證真人
對戰同步。**如果你測了，歡迎回報結果畫面。連線功能依賴社群
伺服器，請遵守其規則；本專案與伺服器營運方無關。

## 已知問題

- 連線登入/大廳/真人對戰同步：未在實機確認（見上）。
- 介面仍是 Flycast 外觀（標題、設定選單），尚未做自己的 UI。
- 遊戲內 Options 數值需要類比搖桿調整，鍵盤數位輸入調不動。
- 離線覆蓋誠實標示：Quick Battle（8 隊伍/8 舞台）、Championship、
  Training、Options、VMU 存讀、完整一場比賽（TIME 300→0 到
  RESULTS）已在開發環境以 AOT 模式驗證，翻譯覆蓋 misses 0；
  未覆蓋的程式碼路徑會走直譯器（較慢但可玩）。Windows 實機
  初步回報遊玩正常，完整實機報告仍在進行中。
- builder 若中途被中斷，請刪除 `builder\gen`、`builder\obj`、
  `builder\work`、`builder\tools` 後重跑；這些目錄含由你的
  映像檔產生的資料，請勿散布。

## 致謝

- PocketLucho：Star Wars Racer Recompilation 引擎，本專案的基礎
- Flycast 團隊：Dreamcast 硬體層、介面與 DCNet
- Dreamcast Live / DCNet 社群：讓原作網路對戰復活
- Redump：映像檔版本定義（僅版本識別，本專案不散布遊戲資料）

## 授權

GPL v2（見 `LICENSE`）。第三方元件與上游對應原始碼取得方式見
`THIRD-PARTY-NOTICES.txt` 與 `BUILDING.md`。遊戲本身版權屬 SEGA；
本專案不含映像檔/BIOS 或衍生遊戲程式碼，加速模組由使用者從
自備映像檔在本機產生，請勿散布。

---

## English summary

Unofficial static recompilation of Sega AM2's *Propeller Arena*
(Dreamcast, cancelled 2001) for Windows, built on PocketLucho's
Star Wars Racer Recompilation engine with Flycast's hardware layer
and UI (GPL v2). SH-4 game code is translated to native PC code;
Dreamcast hardware is software-emulated. No disc image, BIOS, or
derived game code is included — supply your own
`Propeller Arena (USA) (Proto).chd` (Redump, build 2001-09-11,
v1.006) in `dreamcast/`, run `BUILD_GAME.bat` to generate the AOT
module locally, then run the exe. Tab opens settings, Esc quits;
a gamepad is recommended. Offline modes (Quick Battle,
Championship, Training) are verified in the development
environment; online login via DCNet is experimental and **not yet
confirmed on real hardware/network** — reports welcome.

## 日本語概要

セガ AM2 のドリームキャスト用空戦ゲーム『プロペラアリーナ』
（2001年発売中止）の非公式静的再コンパイル版（Windows）。
PocketLucho の Star Wars Racer Recompilation エンジンと
Flycast のハードウェア層・UI（GPL v2）を基盤とし、SH-4 コードを
ネイティブ PC コードへ変換して実行します。ディスクイメージや
BIOS、ゲーム由来コードは含まれません。各自で用意した
`Propeller Arena (USA) (Proto).chd`（Redump、2001-09-11
ビルド、v1.006）を `dreamcast/` に置き、`BUILD_GAME.bat` で
高速化モジュールをローカル生成してから exe を実行してください。
Tab で設定、Esc で終了。ゲームパッド推奨。オフラインモードは
開発環境で検証済みですが、DCNet 経由のオンラインログインは
実験的で、実機・実ネットワークでの確認はまだです。
