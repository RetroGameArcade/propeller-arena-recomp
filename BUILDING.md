# 從原始碼建置 / Building

本 repo 採「上游參照＋本專案修改」組成：引擎本體不在此重複收錄，
而是指向上游的確切版本，加上本專案的 builder、seeds 與包裝檔案。
這同時是 GPL v2 對應原始碼的取得方式：出貨 exe 由下列上游版本
建置，本專案的修改全部收錄於本 repo（見 `CHANGES.md`）。

## 上游（對應原始碼）

1. PocketLucho Star Wars Racer Recompilation，commit `0695ba49`：
   https://github.com/PocketLucho/Star-Wars-Racer---Recompilation
2. Flycast，由上游 `dreamcast/setup.sh` 釘版 commit `7adbf3ca`
   （執行 setup.sh 會抓取該版本並套用上游 patch）：
   https://github.com/flyinghead/flycast

## 建置步驟（概要）

1. Clone 上游 repo 並切到 commit `0695ba49`。
2. 依上游文件執行 `dreamcast/setup.sh`（抓取 Flycast `7adbf3ca`、
   套 patch），以 CMake 建置引擎（Windows 版以 mingw-w64 交叉編譯，
   Spout 影像路由停用）。
3. 把本 repo 的 `builder/`、`package/` 檔案放入發行目錄
   （`BUILD_GAME.bat` 與 `emu.cfg` 在根目錄，CHD 放 `dreamcast\`）。
4. 使用者端：自備 `Propeller Arena (USA) (Proto).chd`，
   執行 `BUILD_GAME.bat`——它下載 llvm-mingw
   （`llvm-mingw-20251104-ucrt-x86_64`，驗證 SHA256），
   以 `builder/seeds_pa.txt`（49,158 筆位址種子）從你的 CHD
   產生並編譯 `swrdc_game.dll`。

## 注意

- seeds 僅為程式碼位址清單，不含遊戲資料；生成的區塊原始碼與
  `swrdc_game.dll` 含遊戲衍生內容，請勿散布。
- 本 repo 不含遊戲映像檔或 BIOS；引擎使用 HLE BIOS。
