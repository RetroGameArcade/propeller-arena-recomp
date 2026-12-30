# 變更紀錄 / Changes

## 基礎（上游，未修改部分）

- PocketLucho `Star-Wars-Racer---Recompilation`
  （https://github.com/PocketLucho/Star-Wars-Racer---Recompilation），
  commit `0695ba49`（2026-11-21）。Dreamcast recomp 引擎：
  SH-4 靜態翻譯（blockgen）＋直譯器 fallback、builder 流程。
- Flycast，由上游 `dreamcast/setup.sh` 釘版 commit `7adbf3ca`：
  PowerVR2/AICA/Maple/VMU/光碟/BBA/DCNet 硬體層與設定介面。
  出貨 exe 的視窗標題與 UI 即 Flycast 原貌。
- 出貨 exe 本體除停用 Spout 影像路由（與遊戲無關）外，
  未修改上游引擎程式碼。

## 本專案新增/修改

- `builder/seeds_pa.txt`：Propeller Arena 翻譯種子 49,158 筆
  （僅程式碼位址，不含遊戲資料），涵蓋離線全模式、網路選單與
  登入路徑、完整一場比賽；AOT 覆蓋 misses 0（開發環境驗證）。
- `builder/build_game.ps1`：改為 Propeller Arena 包裝（CHD 位置、
  模組名 `swrdc_game.dll`）；2026-12-28 修復：以絕對路徑
  `%SystemRoot%\System32\tar.exe` 解壓編譯器，避免 PATH 上的
  MSYS2/devkitPro tar 把 `C:` 誤判為遠端主機而失敗；中斷殘留
  清理與編譯器存在驗證後才刪除下載檔。
- `builder/sdk/blk_module_game.c`：2026-12-28 補上
  `sh4_on_sleep` / `sh4_trap` 實作（語意與主程式
  `swraot_bus.c` 相同）。這兩個 SH-4 handler 不在 SwrHost
  函式表中，Linux 可由 exe 解析未定義符號，Windows DLL 必須
  自包含連結，Propeller Arena 的生成區塊有引用 SLEEP/TRAPA，
  故必須補齊。
- `package/emu.cfg`：預設開啟 BBA 與 DCNet（`EmulateBBA = yes`、
  `DCNet = yes`）、HLE BIOS（不需 Dreamcast BIOS）、
  寬螢幕 hack 關閉。
- `package/BUILD_GAME.bat`、`package/PUT_CHD_HERE.txt`：包裝檔案。

## 未包含

- 遊戲映像檔、BIOS、由遊戲產生的加速模組（`swrdc_game.dll`）
  皆不包含，也不應散布；模組由 builder 在使用者電腦上產生。
- 開發用測試工具修改（例如輸入腳本上限）不在出貨包內。
