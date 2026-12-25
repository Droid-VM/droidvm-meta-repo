# NativeMetal：一份外掛跑 Adreno 750、830、840

上游 UniXNU/NativeMetal 把 Metal 直接編成 Adreno 指令，不經過 metal2vulkan 與 Turnip。main 只認 740／750。
使用者 12-25 要同一份外掛能在 8 Gen 3（750，5567）、8 Elite（830，5568）、8 Elite Gen 5（840，5566）上跑；5568 使用者在用，先做 750 與 840。

## repo

- `Droid-VM-UniXNU/NativeMetal` 是上游的 fork，工作分支 `wip/hackintosh`，本機 `orgrepos/NativeMetal-native`。
  底是上游 main 13fdbea 加 BapiGso 的 `feat/a830`（PR #93 的內容與之後 6 個 commit；PR 本身關了，作者正拆成 9 個小 PR 重送）。
- 舊的 `Droid-VM-UniXNU/NativeMetal`（metal2vulkan 那個外掛）12-25 改名 **AdrenoMetal**，跟 fork 裡的 `drivers/AdrenoMetal` 一致。
  本機目錄還叫 `orgrepos/NativeMetal-rebase`。Mac 的 `ipados27` 樹仍寫 `Droid-VM/NativeMetal`，會正確轉到 AdrenoMetal。

## 不同代的相容層

- 有，在 `feat/a830`：指令發射器以 Mesa 的晶片世代當模板參數（A7XX／A8XX），執行時依核心回報的 chip id 選。著色器編譯走 Mesa 的 IR3，也依 chip id。
- 但它的 A8XX 數值全是 830 的。840（`0x44050a31`，3 slice，Mesa 的 a8xx_gen2）暫存器與描述子排列相同，差在 GMEM：18 MiB（830 是 12），
  sysmem 模式的 depth CCU 每個 192 KiB（830 是 256），欄位值 3 在 gen2 代表四分之三。fork 現在依 chip id 取這組值；2 slice 的 840（`0x44050a21`）照樣拒絕。
- A8XX 在 fork 裡預設開（上游預設關，編譯腳本也不帶那個開關），所以只有一份外掛。
- 傳輸：我們的核心在 selector 1 也會答 Query，外掛的自動判斷會把它當成另一種核心（只有 16 個方法、沒有 coherent 旗標）。
  改成看旗標：那種核心只會宣告 bit 0 與 bit 2，多出別的就走 tunnel。

iceland（mzakamin-hub/iceland-gpu-userland）在 840 上跑 macOS，有 204 個補丁，但底是舊版，跟 main 衝突 40 個檔案，只當 840 行為的參考。
它在 840 上修過、我們還沒有的：sysmem 繪圖讀自己的附件前要先排空（0038）、render encoder 的 memory barrier 要完整排空（0039）、CP 讀之前清 UCHE（0016）。
在 5566 上看到對應症狀再移植。

## 現況（12-25）

- 本機測試：發射器 7xx 30 項、830 39 項、840 39 項全過；Rust 與 schema 檢查全過。
- iPadOS 27 的外掛已在 Mac 編好（fork 16c4887，cdhash b572e639…），`native-upstream/UniXNU/build/native-metal-plugin-ios27-fork`。
- 核心回報的 UBWC 版本改成依晶片（device c3781e5）：750 是 4、830 是 5、840 是 6。外掛目前沒用到它。
- 換外掛要重開 VM：核心開機時就把 `addons` 疊進系統目錄，換檔案對新行程沒有作用。
