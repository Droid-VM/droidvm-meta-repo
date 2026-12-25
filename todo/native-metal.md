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

## 在 KGSL 主機上跑需要的處理（12-25 實測出來的）

- **晶片編號的末位元組**是改版號。5567 的舊 crosvm 把它清成 0（`0x43051400`），上游驅動完全比對就拒絕。驅動開裝置時換算成認得的編號；
  840 除外，它的末位元組分得出 3 slice 與 2 slice。
- **750 上有兩個暫存器受 KGSL 保護**：`TPL1_DBG_ECO_CNTL1`（0xb602）與 `RB_UNKNOWN_8E79`。上游在每個 context 的第一個 command buffer 都寫，
  CP 立刻停機（手機 dmesg：`CP | Protected mode error | WRITE | addr=0x0b602`），KGSL 停用那個 context，整個介面是黑的。KGSL 自己會設，驅動跳過。
  保護表可以從 KGSL 的錯誤快照讀出來（`CP_PROTECT_REG`，0x850 起），跟傾印的指令串比對：750 寫的 238 個暫存器只有這兩個被擋。
- **畫布格式**：QuartzCore 在虛擬裝置上會選半浮點畫布，每幀要 CPU 轉換，顏色也偏淡。跟 AdrenoMetal 一樣讓 backboardd 用 BGRA8；
  寫的是 QuartzCore 的資料，只在共享快取 UUID 相符（24A446）時才寫，換 iPadOS 版本要補位址（`NativeMetalRenderServer.h`）。
- 線性紋理列寬沒對齊 64：840 上原本拒絕，現在跟 750 一樣，唯讀用途用一份對齊的影本。
- framebuffer 旋轉值 4 跟 1 同方向（MetalCheck 第 29 項，Apple 的驅動也是這樣），上游當成 3。
- **RB 的靜態暫存器（0x8e00–0x8eff，含 CCU 的兩個）**在 750 上只能在 BR 執行緒寫。上游在兩條執行緒都開著時寫，BV 沒有這段暫存器，
  每個 command buffer 都報一次 `AHB bus error, CP_RL_ERROR_DETAILS_0:0x10008eXX`，而且只報第一個。改成切到 BR 之後才寫，跟我們的 Turnip 一樣
  （fork 6905269、07b97ba）。
- **空的 command buffer 也要等前面的 completed handler**（fork 393c28e，MetalCheck 第 43 項）：GFXBench 結束時等最後一個 command buffer，接著釋放
  semaphore；驅動太早返回就會在 libdispatch 當掉（`Semaphore object deallocated while in use`）。
- **貼圖更新不必等 GPU 做完**（fork cbf5cc8，MetalCheck 第 44 項）：上游只在 750 上把「共用、唯讀、邊長 2 的次方、≥128 KiB」的貼圖壓縮存放，
  `replaceRegion` 因此變成一次 GPU 複製加同步等待。GFXBench Manhattan 每幀更新一張，43 ms 裡有 29 ms 在等。所有工作走同一個 ring、依送出順序執行，
  所以等到「已送出」就夠；IOSurface 的貼圖（別的行程有自己的 ring）與暫存超過 64 MiB 時仍等完成。

- **同時在跑的工作超過 256 筆時要等，不是丟掉**（fork d3c1ef7）：上游直接回錯誤（`InflightLimitExceeded`），那筆 command buffer 就沒有畫。
  840 上 GFXBench ALU2 開頭丟了六十多筆。現在到 240 筆就先等最舊的一筆。

- **分塊繪圖要有 bin preamble**（fork 13158bd）：KGSL 會在兩個 tile 之間搶佔（L1 preemption，`skipsaverestore`），切回來時不還原
  非 context 的暫存器，靠 `CP_SET_AMBLE`（type 1）登記的一段指令補回來。Turnip 每個 pass 都登記，上游沒有，於是切回來後用的是別人留下的值：
  750 上 GFXBench ALU2 跑 40 秒，KGSL 報滿 80 次分頁錯誤。補上後輪流各跑：有 4 次都是 0，沒有 3 次都是 80。
  `NATIVE_METAL_NO_BIN_PREAMBLE=1` 可以關掉來對照；發射器測試會逐一核對每個 pass 的那段內容。
- **一個 IB 最多 1048575 dword**（KGSL）：超過就接下一個（fork aad9d12），WebGPU 幾千個 draw 的 pass 會碰到。
- **RGB9E5 貼圖的精確複製要當成 32 位元整數搬**（fork 3555b39，MetalCheck 第 48 項）：750 的 2D 引擎拿 `FMT6_9_9_9_E5_FLOAT` 當目的格式時不會做完，
  KGSL 報 `GPU hang detected` 並停用整個 context，之後那個 App 的配置全失敗。GFXBench Aztec 載入光照探針（RGB9E5 立方圖）時每次都中。
  上游在「清除」時已知道要換成 `R32_UINT`，複製漏了；Turnip 兩個都換（`tu_clear_blit.cc` 的 `copy_format`）。
  找法：KGSL 快照裡的 IB 位址 → 傾印的指令串 → 2D 複製的目的格式。先讀一次 `/sys/class/kgsl/kgsl-3d0/snapshot/dump` 才會收下一份新的。
- **virtio-gpu 的 slot 用完時要自己收**（device 7900517，核心）：有 fence 的送出做完後，slot 要等送出的那個 client 來看 fence 才還。256 個 slot 全是
  「做完了沒人收」時，`post()` 在等一個不會來的完成；該來收的執行緒又卡在 `post()` 手上的位址空間鎖。840 上 Aztec 8 次有 5 次因此停 60 秒
  （分數從 88 掉到 4–8 fps）。現在找不到 slot 就先把各 client 已完成的收掉，收不到才等。計數器 `droidvm_virtio_gpu_slot_collects`（次數、收到的筆數）。
- **幾千個 buffer 的一幀**（fork 8418233、290214d）：`useResources:` 的清單記下來，第三次起一次送完；batch 裡沒人寫的位元組，讀取不再逐筆記到危害追蹤
  （跟暴力對照實作逐步比對過）；heap 不再每個子 buffer 都進一次祖先清單。

## WebGPU

Safari 的 WebGPU 走 NativeMetal 需要三樣東西，都在 fork 裡：

- 家族回答：WebKit 要 Apple4 以上才開 WebGPU。
- 整數函式 `addsat`、`mulhi`、`max3` 等（MetalCheck 第 45 項）：WebKit 每個 indexed draw 前的索引檢查用 `addsat`，缺了就整個畫布黑掉。
- **indirect command buffer**（fork b9a643e，MetalCheck 第 47 項）：WebKit 的 render bundle 就是它。CPU 編的命令記在 CPU 端，執行時用 encoder 自己的
  方法重播；另外每個命令有一筆 64 bytes 的紀錄（`air_to_nir/icb_layout.h`）給著色器改。著色器改過而還沒跑完時用 indirect draw 讀紀錄，跑完就收回 CPU 端。
  其餘的用法見下面「indirect command buffer」一節。

## 怎麼測、怎麼換

- 外掛放 `/private/var/ngpu/addons/<名字>.bundle`，用 `/System/Library/Extensions/<名字>.bundle` 載入；系統不准從 `/private/var` 映射程式碼。
  Metal 只載入核心登記的 `NativeAdrenoMetal.bundle`，旁邊的 `NMTest.bundle`／`M2VTest.bundle` 不影響系統。
- 同一次開機比較兩個外掛：`nm-gpubench --bundle PATH`、MetalCheck 的環境變數 `METALCHECK_BUNDLE=PATH`（device 6e173ce）。
- rig：`plugin-swap.sh put|update|nm|m2v|status`、`bench-pair.sh`（交錯跑）、`gpu-cycles.py`（用 KGSL 的 `gpu_clock_stats` 算每幀 GPU 週期，不受調頻影響）。
- 新的 cdhash 要先進 Mac 的 `generations/24A446-*/trust/native-metal-fork-20261225.json`，重做開機碟（`gpumerge/trust-both.sh`），再重開 VM。
- 傾印指令串：`NATIVE_METAL_DUMP_BATCH_MIN=0 NATIVE_METAL_DUMP_BATCH_MAX=400 NATIVE_METAL_DUMP_PM4_DIR=目錄`；App 只能寫自己的容器，
  目錄放在 `/private/var/mobile/Containers/Data/Application/<UUID>/tmp/` 下。分塊繪圖的內容在 `.ib2`（fork 7a4b70b 起）。

## 現況（12-26）

兩台都用 NativeMetal 當系統外掛（fork 433b99f；核心是 device 1a974c8 那次建的），metal2vulkan 留在旁邊的 `M2VTest.bundle`。
退回去：rig 裡 `./plugin-swap.sh m2v`，再 `./deploy27.sh --keep-plugin 300`。

本機測試：發射器 7xx／830／840 三種都過；Rust 的測試都過。兩台手機上 MetalCheck（device 4d83ccf）52 項：51 過、1 跳過（第 30 項要列寬不是 64 的倍數，這個 GPU 不支援）。

| 測試（離螢幕 fps） | 750 m2v | 750 NativeMetal | 840 m2v | 840 NativeMetal |
|---|---|---|---|---|
| Aztec normal | 16.1／14.9 | 86.8／85.5 | 70.6／68.6 | 88–92，手機變熱、CPU 壓到 1.0–1.4 GHz 時最低 66 |
| Manhattan 3.1 | 26.2 | 83.8 | 74.5 | 115.9 |
| ALU2 | 369.1 | 439.9 | 362.1 | 469.4 |
| Car Chase（tessellation） | 約 8 | 67.5 | 50–55 | 80.8（CPU 壓到 1.0–1.1 GHz 時 73–79） |

840 的 Aztec、兩台的 Manhattan 與 ALU2 是前一版外掛（ae894a8）量的，之後的改動只有下面的 surface 登記。

840 的介面流暢度（`ui-fps.py`，兩邊平均時脈都約 1.6 GHz；括號是每幀的 vCPU 毫秒）：

| | 主畫面換頁 | 設定捲動 | 開關 App |
|---|---|---|---|
| metal2vulkan | 51.5（42） | 57（36） | 27（72） |
| NativeMetal，修正前（ae894a8） | 47.5（28.5） | 42.5（23.5） | 26.5（56） |
| NativeMetal，現在（六輪平均） | 52.0（29） | 57.9（22） | 32.7（46.6） |

手機的 CPU 上限會自己在 1.0–4.6 GHz 之間變，比較時一定要記平均時脈。GFXBench 的 fps＝score ÷ 64.3 秒；`frame_count` 不是那段的幀數。

### 合成器每幀都在等 GPU（12-26 修好）

NativeMetal 有一條給 macOS 螢幕截圖用的規則：命令緩衝區畫到沒人持有的線性 IOSurface 時，commit 要等 GPU 做完。iPadOS 給螢幕的幀正好也是這種
surface，所以 backboardd 每幀都同步等。現在外掛把每個命令緩衝區用到的 IOSurface 登記給核心（0x7200+11，跟 metal2vulkan 用的同一個），
核心回答「IOSurfaceLock 會等」時就不再套那條規則。`NATIVE_METAL_DISABLE_SURFACE_USES=1` 可關掉登記。

### IOSurfaceLock 從 11-14 起沒在等 GPU（12-26 修好，device 35b3641）

11-14 把 GPU 與顯示拆成 kext 之後，`droidvm_user_client_trap_hook` 在 kext 裡變成自己的一份弱定義，跟 XNU 讀的那份不是同一個，
所以 CPU 讀寫 surface 時完全沒等 GPU，兩個外掛都一樣。現在 kext 直接引用 XNU 的變數，`kc_native.py` 遇到核心也有定義的弱變數會報錯。
MetalCheck 第 49 項專測這件事（在 Apple 的 Mac GPU 上也過）。代價：小行星約慢 6 %（同一次執行交替開關 `droidvm_surface_wait_ms`：14.7 對 15.7 fps）。

### tessellation（12-26，fork 3196338）

Adreno 硬體自己做分割：Metal 的 post-tessellation 頂點函式編成硬體的 domain shader，前面放一段固定的 hull shader 從 factor buffer 讀半浮點係數。
MetalCheck 第 50 項有 64 種畫法，每個點的位置跟 Apple GPU 對照。GFXBench Car Chase 離螢幕：840 80.8 fps（metal2vulkan 50–55），750 67.5 fps（約 8）。
拒絕的用法（建 pipeline 時回錯誤）：post-tessellation 函式用 `[[base_instance]]`、每實例步進不是 1、動態 stride；ICB 裡沒有 patch 命令。

### 延伸範圍 10 位元格式（XR10，12-26，fork 2257e88）

六種格式（`BGR10_XR`、`BGRA10_XR`、QuartzCore 用的雙平面那種，各有 sRGB 版）。貼圖在 GPU 上是半浮點；以 IOSurface 為底的另有一份半浮點副本，
第一個讀它的 command buffer 之前先解碼，畫完在 command buffer 結束、發出事件、呈現或複製之前編碼回去。編碼＝round(x × 510 + 384)，限制在 0–1023。
MetalCheck 第 51 項的編碼值與取樣結果跟 Apple GPU 對照。Adreno 寫半浮點時是截斷，剛好落在兩個編碼交界的值可能少 1，測試容許差一個編碼。
天文桌布的 AegirPoster 不再當掉（原因是 `supportsExtendedXR10Formats` 答 NO，QuartzCore 對 CAMetalLayer 丟例外）。

### indirect command buffer 的其餘用法（12-26，fork 433b99f）

- 每個 ICB 的 GPU 端是 64 bytes 標頭加每個命令 64 bytes 的紀錄；行程裡有著色器會設 pipeline 或 buffer 時，再多一塊放這些狀態（`icb_layout.h`）。
- **只有 GPU 知道內容時，等著色器跑完才編碼**：render pass 先收集起來，送出那個 command buffer 時走到這一段，等 GPU 做完前面的工作，把紀錄收回 CPU 端，
  編進一個小的 command buffer 接著送。代價是一次等 GPU。CPU 已經知道是什麼命令、只有參數被改的（WebKit 的 render bundle）仍走原本的 indirect draw，不等。
- 這樣一次補齊：compute 命令、著色器設定 pipeline／buffer／threadgroup memory／barrier、GPU 決定的執行範圍、著色器第一次編的 draw。
- 還是不支援：ICB 裡的 patch 與 mesh 命令、著色器裡的 `copy_command`；compute 命令的 stage-in 區域會被忽略。
- 行程第一個用 GPU 範圍的 pass 也要對：pass 一旦開始編碼就不能再等 GPU，所以每建一個 render 用的 ICB，之後 64 個有執行 ICB 的 pass 都先收集、到結尾才編碼；
  用到 GPU 範圍就延後，沒用到就立刻照原樣編，不等 GPU。之後回到直接編碼，WebKit 的穩定狀態不受影響。
- 剩一個只差一幀的情況：頂點函式在同一個 render pass 裡編出 CPU 從沒見過的命令、那個 pass 接著就執行它（WebKit bundle 裡的 `drawIndexedIndirect`）。
  行程裡第一次出現時那個命令不會畫，下一幀起正常。

### guest 的 `logd` 卡死（12-25 在 5567 看到一次，之後兩台共二十多次開機沒再出現）

當時的 stackshot 有使用者堆疊：開機後 433 秒，`com.apple.logd.syslog` 與 `com.apple.logd.eventlog` 兩條佇列同時停在 `logd` 自己的 `dispatch_sync`
（logd+0x3758，等 firehose 的 IO 排空佇列），之後 15 分鐘沒有任何執行緒在跑那個佇列；`logd` 的其他工作 8 秒前還在動。
所有要寫 log 的程式排在它後面，新程式就起不來。跟 GPU 外掛無關，也不是 12-24 修的那個 I/O 節流溢位（手機當時才開機半天）。
剩三種可能：佇列被 suspend、喚醒遺失、排隊了但核心沒給執行緒。rig 的 `logd-state.py` 會把佇列的狀態字與等待者的事件值讀出來，
下次發生時**先跑它再重開**，就能分辨。

### 還缺的

- **小行星再快一點**：高時脈時每幀約 40 ms 是兩段接力的 CPU。WebKit 的 WebGPU 執行緒約 25 ms（重播 5000 個 draw、`useResources`、commit 時的 UBO 複製），
  送出執行緒約 14 ms，一半在 `resolve_and_pin_leases`（逐筆走 336 bytes 的資源表，都是 cache miss）。
- **guest 的 `logd` 卡死**：只看過一次，等再發生時用 `logd-state.py` 判斷，見上面。
- **「fence waits timed out」是誤報**（5567 每次開機 1–5 次；兩台跑 GFXBench 離螢幕時每十幾秒漲約 30）：給 NativeMetal 的轉接層每 100 ms 醒一次再繼續等，
  每段到期都被算成一次逾時。GPU 滿載、幀在排隊時單筆等超過 100 ms 很正常，KGSL 那邊沒有任何當機紀錄。device 核心已改成只算真正放棄的等待，並記下行程與 fence，下次重建核心時帶進去。
- **830（5568）**：程式碼都在，等使用者說可以再上。
- 上游的 ObjC 主機測試在 Mac 上會 SIGBUS，沒改過的上游也一樣。
