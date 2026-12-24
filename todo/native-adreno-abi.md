# NativeAdreno 介面（0x4147）接到 drm2kgsl

上游 UniXNU 的新 Metal 外掛（UniXNU/NativeMetal，不經 metal2vulkan）只會說 NativeAdreno 自己的 ABI
（`NativeAdrenoABI.h`，IOKit 開啟類型 `0x4147`），不是 msm。這一層讓 VM 核心接受這個 ABI，把它翻成現有的 msm 命令，
host（crosvm、drm2kgsl）完全不改。

## 做法

- 檔案：device repo `package/DroidVMNativeAdreno.cpp`（翻譯）、`package/DroidVMVirtioGpu3D.cpp`（多一個「在已備好的頁上建 blob」的入口）、
  `scripts/build-droidvm-gpu.py`（編進同一個 GPU kext）；NativeAdreno fork 的 `NativeAdrenoPublish.cpp` 加五個弱符號掛接點
  （`droidvm_adreno_open/call/memory/close/free`），板子有提供就由板子服務行程的 0x4147 連線，不掛 NativeAdreno 的核心物件。
- 一條連線＝一個 DRM context，全部走 `droidvm_virtgpu_call`，所以顯示端等 GPU 工作的規則、統計、關閉時的收尾都共用。

| ABI 方法 | 變成 |
|---|---|
| BoAlloc／BoImport | 只備頁（行程內的新頁，或釘住呼叫者的頁） |
| BoCpuMap ＋ IOConnectMapMemory64 | 同一份頁的 write-back 映射；可以早於 BoMap |
| BoMap（位址由 client 給） | GEM_NEW ＋ guest blob |
| Submit（最多 160 個 buffer，含上游的 scoped import 描述） | GEM_SUBMIT |
| WaitFence | ring fence；跨佇列仍是一條遞增序列 |
| GetStatus | msm shmem 的 async_error ＋ global_faults |
| GetDeviceInfo | capset；UBWC swizzle／macrotile 是 0 時補 6／1 |
| SetPriority（17） | 換到對應優先級的 submitqueue，等佇列空了才換；high／realtime 帶 deadline 旗標 |
| Note（18） | 收下不處理 |
| SubmitManifest 等（19–21） | 不提供、也不在 Query 旗標宣告（host 匯入是 IO-coherent，不需要快取維護） |

- 0x4147 連線上直接呼叫 virtgpu 方法（0x7200 起）會被拒絕，只放行板子自己的 display hold 與 IOSurface 存取；否則使用者能關掉核心正在用的 shmem。

## 怎麼切換、怎麼看

- 單一程式：環境變數 `TU_DARWIN_VIRTGPU=0`，我們的 Turnip 就走 0x4147；整個系統：guest 的 `/private/var/ngpu/debug/env` 放同一行，重開機。
- `gfxprobe adreno [秒]`：照上游 NativeMetal 的順序直接測 ABI（先 CPU 映射後給位址、匯入、150 個 buffer、優先權切換、使用中釋放、
  該拒絕的情況、四執行緒、帶著工作關閉連線）。
- `peek.py --q droidvm_adreno_methods 384`：每個方法的次數與累計微秒（以方法編號排，各兩個 u64）。
- `peek.py --q droidvm_adreno_stats 64`：現有連線、開過的連線、配置、匯入、給位址、送出、換優先級、拒絕；`droidvm_adreno_last_refusal` 是最後一次拒絕的方法與狀態。

## 驗證（12-23，5566／Adreno 840）

測試用的是我們的 Turnip 走 0x4147，還沒有用真正的 NativeMetal 跑過。

- `gfxprobe adreno` 全部通過；四執行緒、每輪重用剛釋放的位址，40 秒 11833 輪零錯。
- MetalCheck 41/42，兩條路徑結果相同。沒過的是第 30 項：外掛 11-16 起把線性紋理最小對齊回答成 64，測試找不到「非 64 對齊」的列寬可測。
- 整個系統（合成器、小工具、App）都走 0x4147 開機並操作 8 分鐘：約 1.3 萬次送出，0 拒絕、0 逾時，畫面與預設路徑相同。
  被沙盒擋住、讀不到 `debug/env` 的行程（如 AegirPoster）仍走 0x4149。
- 效能：固定工作量（MetalCheck 41 項）兩邊一樣（中位數比 1.01）。GFXBench ALU2 都頂到 60 fps。Aztec Normal 平均 25.1 對預設的 27.3 fps
  （各 7、5 次，範圍重疊；當時手機把 CPU 壓在 1.0–2.2 GHz）。
- 沒漏記憶體：連跑四次 40 秒壓測、約 19 萬個 BO，核心 wired 維持 2.23–2.29 GB，連線數歸零。
- 途中修掉一個：WaitFence／GetStatus 原本要等連線鎖，會被 BoFree（等 host 回應，平均 0.5 ms）卡住，Aztec 慢約 22%；現在用獨立的鎖。

## 還沒做

- **真正的 NativeMetal**：main 只認 Adreno 740／750，要在 5567（750）上跑，要先問使用者。12-24 使用者說「如果 native 性能更好就直接切換」。
  iOS 27 版已建好，不需要 Metal Toolchain：Mac `/Volumes/DATA/UniXNU/native-upstream/UniXNU/build/native-metal-plugin-ios27/NativeAdrenoMetal.bundle`
  （UniXNU 6a8a363 釘的 NativeMetal 7b8620c；main 的 349bfcf 多了 iOS 沙盒下 shader 快取的修正）。比效能用它的 `tools/nm-gpubench`、MetalCheck、GFXBench。
  已知缺的：沒有 tessellation、沒有 display hold 與 IOSurface 同步。
- 上游外掛沒有我們的 display hold 與 IOSurface ticket：合成器的 swap 會退回「等所有行程的 GPU 工作」，IOSurfaceLock 不會等 GPU。
- Aztec 剩下的約 8% 差距沒查；固定工作量看不出差，先放著。
- 沒接 status page（`STAT`）、記憶體壓力旗標只看最後一次配置有沒有成功。
- build-droidvm-gpu.py 對 NativeAdreno 核心的暫存補丁（32 個 slot、KGSL proxy 掛接、保留頁）現在沒有連線會用到；拿掉之後，
  把 pin 從 627836d 換到 fork 的 `wip/hackintosh` 頭會簡單很多。

## 途中看到的既有問題（跟這一層無關）

- **metal2vulkan 載入時卡死**：App 執行緒停在 `render/deferral.rs` 的 `wait_for_room`，而 `metal2vulkan-lowering` 執行緒在等工作，兩邊同一時刻睡著，像是漏了喚醒。
  GFXBench `metal_driver2` 走預設路徑 8 次卡 3 次，12-18 的舊核心也是 8 次卡 3 次；Aztec 也會。程式碼看不出漏洞，要查是 metal2vulkan、Rust std 的
  condvar，還是 guest 核心的 ulock。重現：rig 跑 `gfx-suite.sh metal_driver2` 幾次；卡住時 `spindump PID 1 10 -file F`，再用外掛的 dSYM `atos`。
  12-24 在新核心上第 5 次又卡，現場查了：App 等的條件變數 L=0x4042a00、S=U=0x4042900，lowering 等的 L=0xbe00、S=U=0xbd00，
  也就是開始等待之後沒有任何人發過喚醒，不是核心把喚醒弄丟。worker 其實已把批次全拿走（每批兩次 `notify_all`），照程式碼不可能發生，
  除非 guest 裡 mutex 的互斥或記憶體可見性偶爾失效（未證實；locationd 的卡死也可能是同一件事）。
  `gfxprobe cvstress 組數 秒數`（device repo，未提交）用純 pthread 重做同一套交接，不碰 Metal，用來證實或排除；Mac 上已編好，還沒在手機上跑。
- **AegirPoster（桌布）abort**：log 是 Turnip 的 `dwv: method 3 failed: 0xe00002c2` 接 `device refused: OutOfMemory`，走預設路徑，核心沒有拒絕，
  所以是使用者空間判定位址超出範圍。推測（未驗證）：同一行程同時開兩個 Vulkan instance，靜態的 `dwv` 被第二條連線蓋掉，兩者的位址區段不同。
- **MetalCheck 第 30 項**：最小對齊是 64 時應該 SKIP 而不是 FAIL；它一敗，`--benchmark` 與 `--stress-seconds` 都不會跑。
