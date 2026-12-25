# 構建線：iPadOS 17／27 與機型（iPad／iPhone）

2026-11-13 盤點。使用者問：目前成果怎麼整理、17 和 27 的構建怎麼管、具體要建哪一個（iPad 還是 iPhone）；
答覆後使用者說「先能重現」，同一天做完：**27 現在從 git 一條指令建出 release，5566 上跑的就是那一版**（第 3 節）。
第 1–2 節是現況，第 3 節是 27 現在怎麼建、怎麼部署，第 4 節是重現過程查到的事，第 5 節是還沒做的，第 6 節是要使用者決定的事。

## 1. 兩條 OS 線

| | iPadOS 17.7.11（21H461） | iPadOS 27.0.1（24A446） |
|---|---|---|
| 機型身分 | iPad7,1／J120AP（iPad Pro 12.9" 第 2 代，A10X） | iPad17,3／J820AP（iPad Pro 13" M5） |
| 使用者空間 | arm64 | arm64e（guest 要有 PAC；三支手機都驗過可用） |
| XNU | xnu-10063，傳統 prelink | xnu-12377 加 Darwin 26 的 syscall 補丁（Darwin 26 原始碼未公開），`MH_FILESET` |
| 裝置 repo 裡的位置 | 根目錄的 `board.toml`、`scripts/`、`configs/` | `ipados27/`（schema 2，自己的 `board.toml`、`scripts/`、`patches/`） |
| 共用 | `package/`（`ipados27/package` 是指回去的連結）、fork 的 GPU userland（plugin 與 Turnip 用 `--target ios27` 分） | 同左 |
| 最後一次建置 | 10-29（kernel） | 11-13（從 git 完整建置） |
| 從零建置 | `scripts/build-droidvm-all.py` 一條指令到 `release/`，rig `fresh-deploy.sh` 部署；10-29 驗過 | `ipados27/scripts/build-droidvm-all.py` 到 `release/`，rig `deploy27.sh` 部署；11-13 在 5566 驗過（第 3 節） |
| 在跑的手機 | 沒有。5566 上留著 10-29 的 VM 目錄；5568 搬到一半 | 5566（8 Elite Gen 5）、5567（8 Gen 3） |
| 10-30 之後的開發 | 沒有 | 全部（VPU 編解碼、WebGPU／WebGL 2、第三方 App 的 3D、Apple Pencil、觸控板、序列埠、IOSurface 同步、GPU 優先權、這週的閃爍與 hang） |

10-29 的計畫（`plans/IPADOS27_BUMP.md`）寫「17 在移植期間保持可建置」。實際上 10-29 之後 17 沒有再建過；
同一段時間共用的 `package/` 有 55 個 commit、38 個檔案、約 9000 行新增。**17 現在還能不能建、能不能開機，沒有驗過。**

## 2. 來源在哪裡

### git（本機 clone → 推送處）

| 元件 | 本機 clone（分支） | 推送到 | head（11-13） | 備註 |
|---|---|---|---|---|
| UniXNU fork | `UniXNU/orgrepos/UniXNU-m1101`（`merge-up-1101`） | Droid-VM-UniXNU/UniXNU `wip/hackintosh`（11-13 起；舊名 `wip/droidvm` 停在 0f7b62a） | 0f7b62a | 上次合併上游是 11-01（407db1a）；上游 main 之後又多了 282 個 commit |
| 裝置 repo | `UniXNU/UniXNU-droidvm-main`（`main`） | `wip/hackintosh` | 見 git | 兩個 board 都在這裡 |
| AdrenoMetal（Droid-VM-UniXNU/AdrenoMetal，12-25 前叫 NativeMetal） | `orgrepos/NativeMetal-rebase` | `wip/hackintosh` | 312cde5 | fork 的 pin 相同（11-13 跟上） |
| DarwinBoot | `orgrepos/DarwinBoot-rebase` | `wip/hackintosh`（11-13 起；舊名 `wip/droidvm-virtio-gpu` 停在 eb4a095） | eb4a095 | fork 的 pin 相同（11-13 跟上，並修了一個問題，見第 4 節） |
| Adreno740（NativeAdreno） | — | — | pin 627836d | 刻意不跟上游（改寫過的驅動會打壞裝置 repo 的 text patch） |
| ArmCpu、GopFramebuffer | — | — | 5265ef1、ed08bd4 | pin 與 head 相同 |
| ownervisor、applebox（除錯 shell） | — | Droid-VM-UniXNU/ownervisor、applebox `main` | c6c8b2a、6e3b471 | 27 的 pin 在 `ipados27/feeds.toml`（11-13 加） |

其他本機 clone 是別的工作階段或舊流程留下的，**不是現在的來源**：`UniXNU-droidvm`（`wip/toybox-fold`）、
`UniXNU-droidvm-audio`（`wip/audio`，有未提交的檔案）、`UniXNU-droidvm-land`（`wip/peripherals`）、`orgrepos/UniXNU`、
`orgrepos/UniXNU-rebase`。

### build Mac 上的樹（`/Volumes/DATA/UniXNU/`）

| 目錄 | 用途 | 規則 |
|---|---|---|
| `ipados27/` | **27 的正式樹**（11-13 從 GitHub clone）。`UniXNU/` 加 `UniXNU-droidvm/`，release 在 `UniXNU/out/droidvm/ipados-27.0.1-24A446/droidvm_ipados27/release/` | 內容只靠 `git pull`／`git submodule update` 改變。建置腳本遇到有本機修改的 checkout 會拒絕 |
| `gpumerge/` | **現在實際在用的樹**（11-16 起）：iPadOS 27 與 macOS 27 都在這裡建，5566、5567 最新的 release 也在這裡 | 同上，`build-droidvm-all.py`；IPSW 用它自己的 `out/ipsw/` |
| `generations/24A446-2EE158B3/` | 現有 27 VM 用的那份 Data seed（volume UUID 2EE158B3…）、它的紀錄、Data 裡現有程式的信任紀錄（`trust/*.json`） | 現有 VM 的每次建置都讀它。在 guest 裡另外裝了 App，要把它的信任紀錄放進 `trust/` |
| （已刪）`fresh27/`、`fresh2/`、`fresh3/`、`fresh4/`、`ipados27-dev/` | 舊的 27 手動樹、17 的三次試跑、實驗樹 | 12-25 使用者同意後刪除；沒進 git 的修改備份在本機 `UniXNU/mac-trees-backup-20261225/` |
| （已刪）`fresh/`、`orgrepos/`、`audio/`、`droidvm-images/`、`UniXNU-droidvm/` | 17 的樹、21H461 的 IPSW | 12-25 使用者決定不回 17，刪除；commit 都在本機 clone 或 GitHub，沒進 git 的修改在 `UniXNU/mac-trees-backup-20261225/` |

### rig 與手機

- 在用：`UniXNU/droidvm-5566-27`、`droidvm-5567-27`（27）。5566 的 `rig.env` 已指向正式樹與現在的 clone；5567 的還沒改
  （它上面的部署還等使用者決定）。
- 17 留下的：`droidvm-5566`、`droidvm-5568`、`droidvm-fresh`、`droidvm`（最後這個指向已刪除的 VM）。
- 手機上 VM 目錄裡的 `release.json` 就是「這支手機跑的是哪一版」：fork、裝置 repo、每個 submodule 的 commit，Mesa 與
  metal2vulkan 的 pin，seed，plugin 與各檔案的雜湊。
- 5566 上 27 的 VM 用的韌體檔在 **17 的 VM 目錄**裡（`DroidVM/UniXNU/edk2-virtio-gpu.fd`）：那個目錄不能整個刪。

## 3. 27 現在怎麼建、怎麼部署

在 Mac 的正式樹：

```
cd /Volumes/DATA/UniXNU/ipados27
git -C UniXNU pull && git -C UniXNU submodule update --init --recursive && git -C UniXNU-droidvm pull
cd UniXNU-droidvm
python3 ipados27/scripts/build-droidvm-all.py --unique-chip-id <rig 的 chip id> \
    --generation /Volumes/DATA/UniXNU/generations/24A446-2EE158B3
```

或者在 rig 裡一條指令（建置加部署）：`./deploy27.sh --build`。

- **步驟**：setup（defconfig、fetch、IPSW 成員、解密）→ policies（owner 金鑰、OS／SystemOS 原始磁碟與簽過的 root policy）
  → package（UniXNU.efi、DarwinBoot.efi）→ tools（arm64e 的除錯 shell 與工具）→ plugin（Turnip、metal2vulkan、AdrenoMetal）
  → data（seed）→ kernel（含 fileset 的人工配對，再 prelink）→ trust → payload（開機碟）→ release。
  從空的 clone 到 release 約 15 分鐘（IPSW 用 `--ipsw-cache` 從舊樹複製時）。
- **每一步記下它是用什麼建的**（各 checkout 的 commit、本機修改的摘要、seed、chip id）；`git pull` 之後跑同一條指令，
  只有輸入變了的步驟會重跑。setup、policies、新的 Data seed 只跑一次。
- **兩種建置**：kernel 用 seed 的 volume UUID 掛 Data，手機上的 Data store 存的是相對於 seed 的變更。所以
  - 現有的 VM：`--generation DIR`，沿用它當初的 seed；
  - 全新的 VM：不加，腳本會做一份新的 seed（新的 UUID，裡面是這次建的 plugin 與工具），要配新的 Data store。
    rig 端是 `deploy27.sh --new-vm 來源rig 名稱`，在一個新的 rig 目錄裡跑：手機上開新目錄（開機碟、`release.json`、
    空的 Data store），VM 透過 daemon 的 IPC 建立，設定抄自現有 27 VM 的 rig（新的 id、名稱、目錄、網卡）；
    不動其他 VM，也不改 App 的 `vms.json`。唯讀的 OS／SystemOS 磁碟預設共用現有 VM 的（先在手機上對雜湊）。
- **部署**（`tools/rig/deploy27.sh`）：先拿 `release.json`，不乾淨、chip id 不對、seed 不對就拒絕；每個檔案對雜湊；
  把 release 的 plugin 推進執行中 guest 的 Data（先留下被換掉的檔案）；檢查 hugepage 池再停機；把手機上原本的開機碟
  留在 `out/previous27`；推新的開機碟和 `release.json`；更新符號；開機、印健康狀態。`--rollback` 把上一張開機碟和
  plugin 放回去。
- **11-13 的驗證，全新 VM**（5566）：實驗樹回到已推送的 head 後不加 `--generation` 完整建置（新 seed 53067C2A…、
  新的 chip id），`deploy27.sh --new-vm` 開出新 VM：Data 掛上新的 store、SpringBoard 連同 widget 與桌布正常顯示
  （Metal plugin 在運作）、網路正常、ssh 可用（seed 裡的 dropbear）、guest 裡 plugin 的雜湊等於 release 的。
  測完已關機並從 daemon 移除，主要的 VM 開回來；它的目錄（3.4 GB）還在手機上。
- **11-13 的驗證，現有 VM**（5566）：正式樹建的 release（fork 0f7b62a、裝置 repo 634d2e2）用 `deploy27.sh` 部署，開機正常、
  網路與 ssh 正常、guest 裡的 plugin 雜湊等於 release 的、Metal Check 通過（0 failures）、合成器重啟 30 次 0 次 host GPU hang。

舊的手動流程（scp 進 `fresh27`、暫存腳本）不再使用；那 22 支暫存腳本的副本還在 rig 的 `droidvm-5566-27/build27/`，只當參考。

## 4. 重現過程查到的事

**舊樹的原始碼等於 git。** 逐項比對 `fresh27` 的內容與已推送的 commit：

- fork 的工作樹等於 5143df6（當時的 head）；裝置 repo 的 `package/` 與 `ipados27/` 等於 77bb46b
  （只有 Data seed 腳本少一個偏好設定、信任腳本的註解不同、rig 工具較舊）。
- ArmCpu 是 Mac 上一個本機目錄（`local.toml` 覆寫），內容等於 pin 5265ef1；DarwinBoot 的建置目錄等於 c3ff6e4；
  打過補丁的 Mesa 原始碼兩棵樹完全相同。
- 新舊 kernel：`__TEXT_EXEC`、`__DATA`、`__DATA_CONST` 大小相同，符號數相同（91017），fileset 配對數相同
  （16847 個函式、1371 個資料、18 個 stub）；只有字串段差 1230 bytes（路徑長度）。
- 新舊 Turnip：565 個編譯指令相同，只有一個目的檔不同——Mesa 產生的 ir3 編碼器，敘述順序跟著 Python 的雜湊種子變。
  建置腳本現在固定種子。

**但「照 git 建」有四個地方本來走不通，舊樹因為留著舊產物所以沒發現：**

1. **host 版 Turnip 建不起來**（11-06 加的 Mach-O 後處理也套到 host 版，而 host 版沒有那個結構）。已修（fork 299058d）。
2. **host 模擬編不過**：fork 把 Adreno740 刻意停在舊 commit，SMMU kit 的 pin 卻往前走了，兩邊介面對不上。
   plugin 建置原本一定要 host 模擬錄一段「重播」資料，舊樹一直在用 10 月的舊目的檔。那段重播測的是 NativeAdreno
   自己的 GPU 核心，DroidVM 的 guest（virtio GPU）用不到，27 的 plugin 現在不帶它（fork 299058d，預設行為沒變）。
3. **除錯 shell 的來源沒有 pin**：ownervisor、applebox 在 Mac 上是沒有 git 的目錄。現在 pin 在 `ipados27/feeds.toml`。
4. **git 上的 DarwinBoot 在 5566 開不了機。** c3ff6e4 的 CPU 叢集規則（「由高到低標成 P，直到超過一半」）只在 5567
   （8 Gen 3）跑過；5566（8 Elite Gen 5）一直用 11-03 的舊二進位檔，部署腳本每次都把它「放回去」。照 git 建出來的
   開機碟在 5566 上把六顆 vCPU 全標成 P，kernel 在 launchd 啟動時停 20 秒，然後 launchd 死掉。換回舊規則就正常，
   確認是這一條。已修：最低一級 capacity 永遠留作 E（DarwinBoot eb4a095，5566 驗過；8 Gen 3 的分法不變）。
   **還沒查的**：vCPU 的 capacity 全部相同時 DarwinBoot 仍然全標 P，這個 kernel 很可能一樣開不了；沒試。

另外兩個小發現：27 開機碟裡的 UniXNU.efi 一直是 17 那棵樹 10-29 建的（現在每次從 fork 建）；
Data seed 的紀錄把 OS 映像檔名寫成 `lsdiag`（變數被迴圈蓋掉，已修）。

**還沒解決的（原第 4 節的其餘各點）：**

- **17 的狀態不明。** 10-29 之後沒建過，共用的 `package/` 多了 55 個 commit。見 5.1。
- **跟機型／build 綁定的資料散在多處**：`fileset-reviewed.json`、`legacy-display-24A446.json`、`hid-device-24A446.json`、
  profile 的 `original-classes.json`、QuartzCore 的 text fixup、trust、root policy、Data seed 都對著「24A446 的 iPad17,3」。
  換 OS 版本或換機型，每一樣都要重做。（11-21：QuartzCore 的 text fixup 改成建置時從該版的 shared cache 找，不再綁版本，
  見 [vmpkg-pipeline.md](vmpkg-pipeline.md) 第 11 節；trust、root policy、Data seed 本來就是每次建置產生的。）
- **二進位不是逐位元可重現**：路徑會寫進去（兩棵樹建出的 plugin 雜湊不同）。驗證靠 `release.json` 的 commit 與上機測試。
- **PROGRESS 的第 1、3、4 節還是 17 時代的內容**（本機路徑、建置表）。

## 5. 建議

### 5.1 一條主線，一條凍結

- **主線＝iPadOS 27（iPad17,3，24A446）。** 開發、測試、之後要給人用的版本都只有它。
- **17 停了（12-25 使用者決定），Mac 上的樹已刪。** 要回到 17 得從 git 重建，21H461 的 IPSW 要重新下載。理由：
  - 我們手上能跑 DroidVM 的三支手機都有 PAC，沒有「只能跑 17」的機器。
  - 27 上 arm64（非 arm64e）的程式也能跑（裝置 repo 8ea1e33、d85806a），17 沒有獨有的相容性。
  - 記憶體需求一樣：5567 的 27 VM 是 5120 MB、1024×1366 @1x，跟 17 的設定相同（池子不夠那次 4608 MB 也開過）。
  - 留著的代價是每個 kernel 端改動要建兩次、開兩次機，Data seed 和 trust 也各一套。
- 如果想保留回到 17 的可能，折衷是「只檢查能不能建」：獨立一棵 Mac 樹，每次推送階段編 17 的 kernel 和 plugin，
  不上機。先要花一次工把現在的 HEAD 修到能建（工作量未知，見第 1 節）。

### 5.2 讓 27 能從 git 重現——11-13 做完

fork 的 pin 跟上、Mac 開了只用 git 的正式樹、流程收進裝置 repo、部署留紀錄、實驗另開一棵樹、全新 VM 的路：
都做了也上機驗過，見第 2、3 節。剩下的：

1. 5567 的 `rig.env` 與部署（等使用者決定要不要把這幾天的修正裝上 5567／5568）。
2. Metal Check 這類測試 App 不在 seed 裡（要另外推進 guest）；新 VM 上還沒跑過它。
3. 舊樹與測試留下的東西的清理（5.4）。

### 5.3 機型：留在 iPad

**建議只建 iPad，而且就是現在的 iPad17,3／24A446。**

- **上游主線只有 iPadOS 的 profile。** UniXNU main 的 27 只有 `ipados-27.0.1-24A446`（iPad17,3），登記的 365 個裝置裡
  47 個用它，我們是其中之一：上游對這個 kernelcache 做的 fileset、prelink、補丁我們直接受益。
  iPhone 的 profile（24A446 的 iPhone17,1／17,2／17,4）只在社群的裝置 repo 裡（登記了 7 個），各養各的。
- **我們做的東西是 iPad 的用法。** 系統游標加觸控板、Apple Pencil、實體鍵盤、視窗化 App、外接螢幕、橫向，
  iPhone 上沒有系統游標、沒有 Pencil、沒有多視窗。DroidVM 的操作介面（外接螢幕、鍵盤、滑鼠）對的是 iPad。
- **畫面尺寸。** iPadOS 接受我們給的 1024×1366、1032×1376 @1x 和 2048×2732 @2x（都驗過）。iPhone 的版面綁特定機型的
  screen class：上游 aston 的紀錄裡，面板換算成 421×927 點、對不上 iPhone17,2 的 440×956，第一次開機就報
  「unsupported screen class」。VM 可以把虛擬面板設成剛好那個尺寸，但那是 @3x（iPhone 16 Pro 是 1206×2622），
  像素是我們 @1x iPad 的 2.2 倍；能不能像 iPad 一樣降到 @1x，沒試過。
- **iPhone 多出電信堆疊。** 沒有基頻時 CommCenter 那一串怎麼反應，我們沒試過，是風險。

iPhone 在同一個 build 上**做得起來**，這點上游已有證據：aston（OnePlus Ace 3，SM8550 原生）以 iPhone17,2 的身分跑 iOS 27，
紀錄寫到開得了設定、GPU 在動；它還記了一件省工的事：iPhone17,2 的 dyld shared cache 裡 QuartzCore 的程式碼與 iPad 24A446
那份位址相同。其他幾個（shennong、cupid、asteroids 的 iPhone 目標）還在開機或設定階段。

iPhone 能給的：

- **填滿手機螢幕。** 5566 的面板是 1272×2772，iPad 的 3:4 畫面直放橫放都只佔 61%；最瘦長的 iPad（mini）也只到 70%。
- 不必換身分就有 GNSS；有震動（iPad 沒有）；手機版 App 是原生版面。

成本：同一個 build（24A446），XNU 原始碼與補丁可共用；上游 asteroids 的紀錄顯示 iPhone17,4 的 kernelcache 裡比對過的
32 個 kext 版本與 iPad17,3 相同，class 的 fixture 可以用腳本重映射。但第 4 節第 4 點的資料大多要重做或重映射，ADT 要從
iPhone 的 DeviceTree 重套我們全部的修改，Data seed 重做，然後整張功能表重驗一次；之後是永久的第二條線。

所以：**iPad 是主線；iPhone 現在不開。** 先完成 5.2，讓「加一個機型」變成加一個 profile 目錄加一組資料，而不是再手養一棵樹。
之後如果手機當 host 的體驗重要，iPhone 值得一個限時的試作：在 5566 以 iPhone17,x 開到 SpringBoard，看卡在哪、
@3x 的負擔多大，再決定要不要變成第二條線。

iPad 之內的兩個小選項，都還沒驗：

- **蜂巢版身分（iPad17,4／J821AP）**：iPadOS 的 locationd 只對蜂巢機型啟動 GNSS（17 上已查明），TODO 5 的 iPadOS 那一半要靠它。
  同一個 IPSW；要不要換 kernelcache 沒查。
- **OS 版本**：留在 24A446，上游換 pin 時再跟。每換一版，第 4 節第 4 點的資料全部重做。

### 5.4 清理（刪東西，要使用者點頭）

- Mac：12-25 刪了 `fresh27/`、`fresh2/`、`fresh3/`、`fresh4/`、`ipados27-dev/`（檔案大多是 APFS 複本，`du` 的數字比實際釋放的大很多）。
  同一天使用者再同意刪 17 的全部樹、`vmpkg/`，`/Volumes/DATA/scratch` 只留 iPadOS 27 的逆向資料（`dsc24A446`、`re-vpu`、`va27`、`qc27`、`mg27`、`cfscan.py`）
  和 GFXBench 安裝檔（`gfxipa/gfx.ipa`；原始碼在 GitHub `Droid-VM-UniXNU/gfxbench`）。DATA 可用空間 282 → 496 GB。
- 手機 5566：17 的 VM 目錄（27 的韌體檔在裡面，不能整個刪）、27 目錄裡 11-02 的舊 Data 備份與兩個舊開機碟、
  11-13 測試用新 VM 的目錄 `DroidVM/UniXNU27fresh`（3.4 GB；VM 已從 daemon 移除）。
- 本機：舊 rig 與舊 clone 先不動（`UniXNU-droidvm-audio` 有未提交、未追蹤的檔案，不是這個工作階段的）。
  rig `droidvm-5566-27/out/` 裡這次留下的測試用開機碟（`droidvm-disk.*.img`）、測試新 VM 用的 rig 目錄
  `droidvm-5566-27f` 可以刪。

## 6. 要使用者決定

1. 17：凍結（建議）／只檢查能不能建／繼續完整維護。
2. iPhone：現在不做（建議）／限時試作／現在就開一條線。
3. 5.4 的清理做不做。
4. 5567／5568 要不要裝這一版（release 的部署腳本已經有了；5567 目前是 11-11 的開機碟加較舊的 plugin）。

## 7. `macOS` 分支併入 `wip/hackintosh`（11-13）

使用者要把目前的工作都收進 `wip/hackintosh`；`macOS` 分支是另一位開發者平行做的 macOS 27 guest（host 端同時帶著他的 Windows
線：KMS 接管面板、WDDM）。**host 端已合併、建置並在 8 Elite Gen 5 的手機上用 iPadOS 27 回歸過；guest 端的合併方式見
[kernel-unify.md](kernel-unify.md)。**

**分支名。** 11-13 起 UniXNU fork 與 DarwinBoot 也推 `wip/hackintosh`（舊名 `wip/droidvm`、`wip/droidvm-virtio-gpu` 停在當天的
commit，沒刪）；Mac 兩棵建置樹的 fork 已改追這個分支。其餘 repo 本來就是。

**macOS 27 與 iPadOS 27 的 kernel。** 同一份原始碼（xnu-12377.121.6，`ac9718f`，arm64e，同一個機型設定），不是同一個 kernel：
macOS 編譯時加 `-DXNU_TARGET_OS_OSX`、補丁是另一套、連結的是 macOS 自己的 Apple kext。二進位不共用。

### host 端合併結果

| repo | 做了什麼 | `wip/hackintosh` |
|---|---|---|
| crosvm | 合併 `macOS`（27 個 commit）：msm_vidc 直通解碼、KMS 接管面板、WebRTC 顯示輸出、AAudio callback 輸出、PCI MSI（`--mbi-spis`）、`--virtio-mmio-edge-irq`、xHCI MSI-X、half-float scanout。衝突 1 處（`cmdline.rs`）；virtio-mmio console 補上 edge 選項。另加 3 個 commit：libdatachannel 可進 `com.android.virt`、音訊緩衝環、解碼多後端 | edddd58cc |
| virtio-media | 快轉 1 個 commit（解碼 buffer 走 dma-buf、display delay） | d509294 |
| virglrenderer | 合併 `macOS`（10 個 commit，含 WDDM 資源佈局、EGL dma-buf、逐佇列 KGSL timestamp 與拆分送出、頻率下限）。`drm2kgsl_renderer.c` 衝突 6 處 | 2529a9f7 |
| Virtualization | 補上 crosvm 需要、但那條線沒發布的三個編碼器函式（`android_video_enc_create`／`_set_bitrate`／`_get_name`） | 3b4e0cc1a |
| edk2-gunyah | 快轉 1 個 commit（MADT 的 GIC MSI Frame），建置通過 | a7903f0 |
| gunyah_host_mod | 快轉 2 個 commit（GKI 6.6 用的獨立模組 `gunyah_halt_poll`），**這邊沒建** | 6d8ef2f |
| App | 解碼後端選項（見下） | dbe1b52 |
| meta | `1-1_patch_aosp_tree.sh`：建置前替 AOSP 的 boringssl 開 `libcrypto_static` 的可見性與 APEX（WebRTC 要） | 見 git |

沒合的：NativeMetal 的 `macOS`（5 個 commit，無衝突，屬 guest 端，等一起驗證）、UniXNU-droidvm 的 `macOS`（`DroidVMGpu.cpp`
的 publish-only 版，和我們的衝突）、UniXNU 的 `macOS`（10-31 的舊分支）、DroidVM-Prebuilts 的 `macOS`（二進位）。
NativeAdreno 的 6 個已經都在。

合併時解掉的語意衝突：
- virglrenderer：我們讓 guest 拿到含 fuse byte 的 chip id，那條線假設已去掉；Adreno 830 的 IB 上限改成遮掉該 byte 再比。
  guest 的 fault count 用那條線的 `kgsl_query_faults`；「guest 佇列不進第二個 KGSL ringbuffer」保留我們的；stream check 改用
  拆分後最後一塊的 timestamp。
- crosvm 音訊：那條線把輸出改成 data callback 加緩衝環（為低延遲設計）；建置樹裡另一個工作階段未提交的修改把預設改成省電
  模式。省電模式下系統一次取 1922 個 frame，緩衝環只有 1920 個，iPadOS guest 開機 70 秒內丟了 341 次。改成緩衝環至少放得下
  三次取用、等待時間跟著取用量走之後不再丟。**聲音是否正常只看了日誌，沒有用耳朵確認。**

### 還沒驗證的

- Linux guest 只做了基本回歸（同一支手機的 Ubuntu VM：開機、桌面、xHCI 列舉、Vulkan 正常，dmesg 沒有錯誤）；那台 VM 沒有音訊與
  視訊裝置，所以合進來的音訊輸出與 MediaCodec 解碼在 Linux guest 上沒測到。Windows guest 完全沒測（xHCI、游標、MSI-X 時機）。
- virglrenderer 合進來的「頻率下限」（每 250 ms 視窗內送出夠多就把 GPU 鎖在最高頻，`NCTX_PWR_CONSTRAINT`）對所有 guest 生效：
  Ubuntu 的 vkmark vertex 從約 2100 分變成 4517 分。耗電與溫度的影響沒量；iPadOS 合成器的 deadline 佇列不在這個視窗裡。
- macOS guest（這邊沒有 macOS VM）；KMS 接管、WebRTC 輸出、`--mbi-spis` 沒有跑過，只確認建得起來。
- virglrenderer 合進來的拆分送出：Adreno 830 上超過 82 個 IB 的 submission 會在任意 IB 邊界切開。我們 11-13 修的 GPU hang
  就是 guest 在 command buffer 中間切 submission 造成的，所以 8 Elite（Adreno 830）上跑 iPadOS guest 之前要先確認這條路。
- 建置樹裡那份未提交的音訊修改（另一個工作階段的）仍未提交；合併時拿掉了它與合併後基底重複的兩個宣告，原樣與調整後的
  diff 都存在 rig 的 `out/` 裡。

### 11-17 補合（使用者：「Host 功能都合併完了嗎？」→「好」）

再拿每個 repo 的所有分支跟 `wip/hackintosh` 比一次（GitHub compare，SHA 對不上的再 `git cherry` 比內容）。11-16 之後 macOS 線
又推了幾個 host commit，加上 App `dev` 分支兩個，這次都收了：

| repo | 收進來的 | `wip/hackintosh` |
|---|---|---|
| crosvm | macOS 線 a569df4ba：GPU 畫面自己出圖後，simplefb 的 boot 畫面沒人讀的 tick 不再整片刷 cache（作者量 macOS 登入畫面該執行緒 3.2%→0.2% 核心）。合併 commit | c69de01da |
| edk2-gunyah | 快轉 7 個：上游 PR #5（PrePi 選韌體所在的 RAM bank、排除獨立 framebuffer）、PPTT（cpu-map 的分群、`capacity-dmips-mhz` 排成效率等級、共用的最外層 cache）、`VIRTIO_GPU_ENABLE` 建置開關（預設不變）；另一個 MBI commit 和 a7903f0 patch-id 相同 | ee11a29 |
| DroidVM-Prebuilt-Root | 快轉 2 個：GKI 6.6 用的 `gunyah-halt-poll-gki-6.6.ko` 與 match.json（作者量 Windows 4K 隨機 +30–70%）；bot 已更新 DroidVM-Prebuilts（4253f07b11） | f7c6ce8 |
| App | cherry-pick lateautumn233 `dev` 的 c3dcc50（原生顯示依 VM 設定的刷新率向面板要模式）、dc204f3（iptables 的跳轉在 daemon 重啟後只掛一次＋BridgeForwardingTest） | c361aa6 |

沒收的：gunyah_host_mod 623f8e7（作者版的 `msm_prime`，和我們 4e6d10a 同一功能，會衝突；我們的有 kCFI 檢查）。不屬於 macOS 線、
沒動的：App 的 `webui`（192 個 commit：WebUI＋設定改走 daemon 服務，配套 DroidVM-Daemon／DroidVM-WebUI）與 leehe-byte 在它上面的
UVC 攝影機。其餘分支（crosvm 的 drm／wingpu／wip/vpu／backup、App master 的 22 個、virglrenderer、virtio-media、mesa、gfxstream、
Virtualization）內容都已在。

**5566 驗證**（App r337、新 crosvm、App 目錄的 edk2 換 ee11a29，舊檔 `.bak-a7903f0`；四台都是 App 自動帶 `--mbi-spis 64`）：

| guest | 結果 |
|---|---|
| iPadOS 27 | 主畫面、Data、GPU 11 clients 0 逾時、網路、音訊 clients 2，這次開機 0 個新 crash；App 依 VM 的 120 Hz 向面板投 120 Hz 的票 |
| macOS 27 | 鎖屏航拍在動、登入到桌面（Finder、系統設定、Dock） |
| Ubuntu | 新韌體版本字串、MBI、MSI 39 個、ssh、systemd running（走 device tree，PPTT 不影響它） |
| Windows 11 | 原設定：開到桌面、連網，工作管理員「4 插槽、4 核、L2 48 MB」。暫時設 `cpu_affinity 0=2:1=3:2=6:3=7`（App 自動帶 capacity 與兩個 cluster）：開到桌面，變成「1 插槽、4 核、L2 24 MB」＝PPTT 生效。測完設定還原 |

- iptables：daemon 連重啟兩次，每條 droidvm 跳轉都只有一條。
- simplefb 的改動沒有做前後對照：macOS 走 virtio-gpu 顯示，沒有 simplefb 執行緒；Windows 用 simplefb，但沒量那個執行緒。

**陷阱（Windows）**：
- App 的「停止」（`vm_stop`）對 crosvm 是 `Exit`，等於拔電源。Windows 開機一兩分鐘內被這樣停掉，下次開機就進修復環境
  （WinRE「Choose your keyboard layout」），看起來像是新設定害的。要比較 Windows 的開機結果，先讓它自己關機。
- crosvm 的 `powerbtn`，Windows 不理；可以從工作管理員的「執行新工作」下 `shutdown /s /t 0` 關機，crosvm 隨即結束。
- Windows 自己關機那次，10 秒後池子只回到 2048/3072（少約 1000 頁，orphan 0）；下一次 `vm.sh start` 用 acquire=3 補滿了。
  只看到這一次，原因沒查。

### 11-19 再確認（使用者：「先幫我確認 host 功能是不是都合併過來了（包含 macOS 功能新開發的功能）」）

**原始碼：都在。** 這次不限日期，Droid-VM 下每個 host repo 的每個分支都跟 `wip/hackintosh`（沒有的就跟預設分支）比：

- 各 repo 的 `macOS` 分支（macOS 線的 host 分支）相對 `wip/hackintosh` 都是 ahead 0：crosvm、virglrenderer、virtio-media、
  v4l2r、edk2-gunyah、DroidVM-Prebuilt-Root、mesa、gfxstream、NativeMobileDisplay。例外兩個都不用收：gunyah_host_mod 623f8e7
  （作者版 `msm_prime`，和我們的 4e6d10a 同功能）；DroidVM-Prebuilts d0df25b50（bot 由同一個 Prebuilt-Root f7c6ce8 產的，
  manifest 和 `wip/hackintosh` 的逐位元相同）。
- macOS-DroidVM（`macOS` 分支）文件引用的 host commit：crosvm 14084603f、938e2e70d、9c63a289d、a62d621d9、b7960bae6、d7fdd3079、
  fe24182b6，virtio-media d509294 都是 `wip/hackintosh` 的祖先；crosvm b4f3cf04d（k27/TODO.md 的 USERPTR 單段映射）是 rebase 前的
  編號，同一改動是 9da9b17d1，在 `wip/hackintosh`；24af265 是 macOS-DroidVM 自己的 commit（guest 開機參數），不是 App。
- 11-17 之後沒有新的 macOS 線 host commit；舊分支（11-13 以前）的內容 11-17 已比過。

**沒合，不屬於 macOS 線（要使用者決定）**：App `dev`／`webui`（226 個 commit，WebUI＋daemon 服務化，配套 DroidVM-Daemon、
DroidVM-WebUI）；leehe-byte 的 UVC 攝影機（11-18 晚又推到 DroidVM-Daemon `dev`：`--uvc-camera`、VPU 開關、大頁對帳死鎖），它要的
crosvm 28054c77 不在 Droid-VM/crosvm 的任何分支，只以二進位存在 DroidVM-Prebuilts 的 `feat/uvc-vpu`；外部 PR：App #95（Android
觸控板擷取）、#93（daemon fd 重複 close）、#92（Windows SAC 換行），crosvm #12（rutabaga 資源 reset，Windows WDDM 線）。

**打包：沒跟上。** App 首次執行解開的 runtime 是 DroidVM-Prebuilt-Root `manual-build/` 裡手動放的二進位，`wip/hackintosh` 上：

| 檔案 | 最後更新 | 缺什麼 |
|---|---|---|
| `usr/bin/crosvm` | 10-27 e6302e457（crosvm 0f2db62ae） | `--mbi-spis`、`--virtio-mmio-snd`／`-console`／`-media`、震動、磁力計、觸控筆，11-13 合進來的 macOS 線（msm_vidc 直通、WebRTC、xHCI MSI-X、AAudio callback），11-18 的電池搬家與 BAR 修正 |
| `libvirglrenderer.so`、`libvulkan_freedreno.so` | 09-02 | drm2kgsl 之後的全部（優先權修正、11-13 合併） |
| `edk2-gunyah.fd` | 09-09 | MBI 用的空間（App 因此不開 MSI，已知）、PPTT |
| `udmabuf-gki-*.ko` | 08-28 | `msm_prime`（msm_vidc 直通） |

`wip/hackintosh` 建的 APK 配這份 payload，MMIO 模式有音效卡時會把 `--virtio-mmio-snd` 交給不認得它的 crosvm。5566 能跑是因為 crosvm、
edk2、host Turnip 都是手動換的。另外 App 在 MMIO 模式不會自動加 `--virtio-mmio-media`（5566 的 VM 是 extra_options 帶的）。

### VPU 多後端

host 選後端，guest 自己適配。crosvm 的 `--virtio-media kind=decoder,backend=(mediacodec,auto,msm-vidc)`，App 的圖形頁「解碼後端」。

- 結構：MediaCodec 永遠在；「直通驅動」是 SoC 自己的 V4L2 codec 驅動，一個驅動＝實作 `DirectDriver` 加 `DRIVERS` 表裡一行
  （`android_codec_backend/direct.rs`），第一個是 Qualcomm 的 msm_vidc。聯發科、Pixel 之後照這個加，App 那邊加一個列舉值。
- `mediacodec`（預設，不帶 key 也是它）；`msm-vidc`：驅動接受的 session 全走直通，不接受的退回 MediaCodec；`auto`：host 有
  直通驅動時，只把「要求依解碼順序輸出」的 session 給它，其餘走 MediaCodec。舊的 `vidc=true` 等於 `backend=msm-vidc`。
- **guest 怎麼適配（11-13 晚）**：iPadOS 的 VideoToolbox host 收進 macOS 線的視訊補丁（device 0596720..96e8c1f，保留原作者），
  每個 session 開頭用 display-delay 控制項要求「解碼順序」：MediaCodec 後端沒有這個控制項→照顯示順序；直通驅動接受→解碼
  順序（Apple 的 VM host 也是這樣給幀）。host 只在直通驅動接得了這個編碼格式時才答應（crosvm `set_display_delay` 帶格式），
  答應了卻開不起來時 guest 改用顯示順序重開一次（device a229647）。緩衝區一律是 guest 自己的記憶體（USERPTR），兩種後端都能用。
- 直通要把 guest 的緩衝區做成 dma-buf：`/dev/udmabuf` 在 Android 上是 root 的 0600，media helper 以 App uid 執行打不開，
  所以由還是 root 的 VMM 先開好再把 fd 交給 helper（`--udmabuf-fd`）。
- macOS 線的削幀（0008）與時間層略過會把每條影片壓到約 30 fps，改成開機參數 `droidvm-vt-thin-us`（預設 0＝不削；
  macOS 線設 31000 就是它原本的行為）。
- 音訊與視訊的傳輸層改成中斷（macOS 線 0005／0013），ADT 的 `droidvm,intid` 與 `gic-spi` 兩種名字都認，沒有中斷屬性的
  （iPadOS 17 的靜態 ADT）退回輪詢（device 2cd4c8e）。
- App：選項與說明已在手機上看過；VM 設定鍵 `vpu_decoder_backend`，預設不改變既有 VM 的指令列。
- 5566 實測（11-13 晚，新 guest＋新 crosvm）：
  - `mediacodec`：H.264 720p 268 fps、HEVC 720p 367 fps（之前約 150），10-bit HEVC 正常，編碼 148 fps。快的原因是中斷取代
    1 ms 輪詢、緩衝區改用 guest 自己的記憶體。
  - `auto`：H.264、HEVC、10-bit 都進了 msm_vidc 直通（guest 有要求解碼順序、host 也答應），**但解出 0 幀**：crosvm 每個
    session 都回報可見區域 0x0。改成依序問 COMPOSE、CROP、再退回串流尺寸之後仍是 0x0，原因未明；已加每次查詢的日誌，
    還沒跑。
  - **陷阱：直通失敗後停 VM，hugepage 池少了約 2000 頁**（1076／3072，acquire 之後 1929，再也補不回）。手機上留著 26 個
    沒有行程持有、沒有 attachment 的 1.4 MB udmabuf：msm_vidc 在 session 關閉時沒放掉佇列裡的 CAPTURE 緩衝區。guest 的
    USERPTR 緩衝區散在 guest RAM 各處，一個 1.4 MB 緩衝區就可能釘住幾十個 2 MB 大頁，大頁模組過了寬限就放棄它們。
    已改成 msm_vidc 的 session 結束前先 STREAMOFF 兩個佇列並 REQBUFS(0)（還沒驗證）。**5566 的 VM 目前開不了，要重開手機。**
  - 在這兩點解決前，`auto`／`msm-vidc` 不要給一般 VM 用；App 預設仍是 MediaCodec。（11-15 兩點都已解決，見下。）
  - **11-14 重跑（crosvm 7aae3735f，已部署 5566）**：可見區域解決了——COMPOSE 兩種佇列都答 0x0，CAPTURE 的 CROP 答出
    640x360，現在每個 session 都有正確尺寸；但仍 0 幀（每個 access unit 都失敗）。session 結束前的 STREAMOFF＋REQBUFS(0)
    兩個佇列都回 EBUSY，沒放掉；停 VM 後池子 1197／3072，acquire 後 2196，照舊得重開手機（adb reboot 後 KernelSU 自動載入
    大頁模組，app 的 4 個模組要 `load-modules.sh`）。下一步：查 EBUSY（佇列的記憶體型別可能不是 DMABUF——bitstream 是 MMAP？）
    與 0 幀的原因（driver 的 event／錯誤碼）。每試一次直通都可能要重開手機。
- **11-15 解決：根因是 udmabuf 模組少了 macOS 線的 `msm_prime`**（gunyah_host_mod 4e6d10a、crosvm 9748c8987、device d9f71db）。
  - 不開 VM 就重現：device `tools/rig/vidcprobe.c` 在手機上以 root 照 vidc.rs 的 ioctl 順序跑，CAPTURE 用散開的 memfd 段做 udmabuf。
    第一個 CAPTURE 的 QBUF 回 EINVAL，dmesg 寫著 `mem_buf_dma_buf_exclusive_owner` 的 WARN，以及 `secure buffer mapping to
    non-secure region 8 not allowed` → `state changed to ERROR` → 之後每個 REQBUFS 都是 `inst in error state`（就是那個 EBUSY）。
    被拒的那塊 udmabuf 從此留在核心裡，沒有 attachment、沒有行程持有：這就是停 VM 後大頁池少頁的機制。同一個 session 換成
    dma-heap 緩衝區，60 幀全部解出。
  - msm_vidc 只認 Qualcomm mem_buf 匯出的 dma-buf，認不得的一律當安全緩衝區。macOS 線 11-05 也碰到同一件事（它的 k27/TODO.md：
    「手機重啟後 udmabuf 模組 msm_prime 回到 N」），它手機上的 udmabuf 模組有 `msm_prime` 開關，crosvm 的 KMS 顯示也會去開它
    （gpu_display_kms.rs `MsmPrime`，b5e309f95）。但模組那半邊從沒推上 gunyah_host_mod（macOS 分支＝我們的 wip/hackintosh 6d8ef2f），
    所以合併時拿不到。
  - 補上（6.12 build 才有）：`msm_prime=1` 時，新的 udmabuf 照 Qualcomm 自己的 heap 匯出：`mem_buf_vmperm_alloc()`（只屬 HLOS、RWX）
    ＋`mem_buf_dma_buf_export()`，map 時 pin、release 時 try_reclaim 再放 kref。結構與原型取自 OnePlusOSS/android_kernel_oneplus_sm8850
    的 mem-buf-exporter.h。陷阱：`struct mem_buf_dma_buf_ops` 是 lookup 在前、attach 在後；vmperm 的原型在 6.1（SM8650）、
    6.6（SM8750）、6.12（SM8850）三個版本都不同，原型錯了就是 CFI 硬重開。所以每個函式先比 kCFI 型別雜湊（函式入口前一個字），
    要和我們同原型函式的一致才會呼叫。5566 載入時記錄 `msm_prime: Qualcomm mem_buf found, prototypes match`。
  - crosvm：VMM（還是 root）在解碼器可能走直通（`auto`／`msm-vidc`）時打開 `msm_prime`，而且不關回去。KGSL 碰到只屬 HLOS 的
    mem_buf 緩衝區，判定為非安全、照樣匯入（它的 verify_secure_access），跟以前「認不得、跳過檢查」的結果一樣。
  - 驗證（5566）：
    - 探針：H.264 720p、HEVC 720p、10-bit HEVC（P010）都全數解出，結束的 REQBUFS(0) 回 0，沒有留下緩衝區；udmabuf 與 dma-heap
      的逐幀雜湊相同（不做 dma-buf sync，照 guest 的讀法）。
    - iPadOS 27 `backend=auto`：H.264 60/60 幀 226 fps、HEVC 60/60 198 fps、10-bit 30/30 86 fps，全部走 msm_vidc 直通；亮度和
      MediaCodec 同一列相同（10-bit 平均差 0.19）。msm_vidc 沒有拒收、沒有 WARN，每個 session 都正常關閉；停 VM 後大頁池
      3072/3072，沒有殘留的 udmabuf。同一次開機 MediaCodec 是 H.264 189 fps、10-bit 22.7 fps。短片的數字大多是開 session 的時間。
  - 部署：新模組放在手機 app 的 `usr/lib/modules/android16-6.12/`（舊的是 `.bak-1106`），本機 `gunyah_host_mod/dist/` 也換了，
    下次建 APK 就會帶上。換模組要先停 VM；舊模組的洩漏緩衝區還在的話卸不掉，只能重開手機。
  - 還沒做：6.6 與 6.1 的 `msm_prime`（原型不同，要在 5568／5567 上測）；4K／長片與 macOS guest 走直通沒測；App 預設仍是 MediaCodec。
- **11-15 編碼器也有直通後端**（crosvm ba887a2d3、device 9483b31 `tools/rig/vencprobe.c`、app 15b15c9）。
  - crosvm：`--virtio-media kind=encoder` 吃和解碼器同一個 `backend=`。`HwEncoderBackend`（direct_enc.rs）裡永遠有 MediaCodec，
    `auto`（這台手機有的直通驅動）或指名的驅動擋在前面：驅動接得下的 session（vidc_enc.rs：H.264、HEVC，VBR 或 CBR）給驅動，
    其餘以及 STREAMON 時被驅動拒絕的給 MediaCodec。guest 看到的編碼器完全一樣，所以 `auto` 不需要 guest 配合。
  - msm_vidc 編碼器的規矩（探針在 5566 量的）：coded size 與 bitstream 的 sizeimage 跟著 `S_FMT(OUTPUT)` 走，要重讀；兩個 queue
    都沒有 MMAP，原始幀和 bitstream 都用我們的 dma-heap 緩衝區；NV12 列寬對齊 128，色度從 `sizeimage / bytesperline * 2/3` 列開始
    （高度對齊 32）；參數集一律接在第一個關鍵幀前面，`HEADER_MODE_SEPARATE` 由 crosvm 自己切；STREAMON 後每個 CAPTURE 緩衝區
    會先空著還回來一次；`ENC_CMD_STOP` 以空的 LAST 結束，`STREAMOFF`＋`STREAMON(OUTPUT)`＋`ENC_CMD_START` 之後能接著編。
    碼率控制看時間戳差（`TIME_DELTA_BASED_RC` 預設開），所以給驅動的時間戳照 session 的幀率排，出來再對回 guest 的。
  - 每幀原始畫面複製一次進驅動的排列、每個編好的幀複製一次出來：guest 記憶體不進驅動，解碼器那個 udmabuf 被扣住的問題不會發生，
    也不需要 `msm_prime`（6.6／6.1 照樣能用，沒測）；VMM 只多給 helper camera 群組。
  - 探針（不開 VM）：H.264／HEVC 360p～1080p 與 1000x562 PSNR 46–50 dB，碼率照設定（6 Mbps→5.9、10 Mbps CBR→9.3）；drain 後的
    第二輪 60/60。
  - iPadOS 27（5566，編解碼都 `auto`）：VideoToolbox 7 個編碼 session（H.264／HEVC 720p、1080p，1000x562，30–60 幀）全走 msm_vidc、
    每幀都出；拉回 PC 解碼對照重算的原圖 PSNR 38–43 dB（碼率是 2 Mbps 預設）；解碼 suite 照樣直通；停 VM 後池子 3072/3072。
    720p H.264 編碼 105 fps、1080p 51 fps，數字含 guest CPU 畫每一幀的時間，不是編碼器的上限。
  - 碼率：guest 那半邊還是 2 Mbps 預設，因為 VideoToolbox 的設定根本沒送到 host（`esup` 沒列 AverageBitRate 等，見
    [audio-media.md](audio-media.md#11-02-videotoolbox-編碼器不吃-app-設定)）。host 這邊直通後端的碼率控制（含執行中改碼率）已經
    會原樣送到硬體，補 guest 那邊就會生效。
  - App：「編碼後端」選項在解碼後端下面（`vpu_encoder_backend`），選 MediaCodec 時不加 key；單元測試 11/11。
- **11-15 驗收**（5566；crosvm 075cf8164、device 10acf21、app r334 15b15c9 裝上手機）。
  - App：APK 從原本的工作目錄建（它 11-13 裝上的那份就含另一個 session 未提交的 GPU 即時優先權改動，照舊不變；payload 與手機上的
    逐位元相同，所以 crosvm 不會被 App 重新解開蓋掉），裝完重啟 daemon。編輯畫面兩個選項都出得來、選單三項、說明跟著換（沒存）。
    Ubuntu VM 只靠 App 的設定（`vpu_enabled`＋兩個 backend key），daemon 產生的命令列是 `kind=decoder,…,backend=auto` 與
    `kind=encoder,…,backend=auto`。
  - iPadOS 27，三種設定：
    - mediacodec／mediacodec：720p／1080p 編碼、解碼 suite 都過；4K H.264／HEVC 編碼卡住（session 開了不再出幀，90 s 後被砍；
      MediaCodec 後端原有問題，直通沒有）；600 幀 1080p 編碼 374 出 226 失敗（見下面 guest 佇列）；10-bit 解碼一次 1/30、一次 30/30。
    - msm-vidc／msm-vidc：全過。
    - auto／auto（含大型測試）：全過——4K H.264／HEVC 編碼 60/60（約 33 fps）、4K H.264 與 10-bit HEVC 解碼 120/120（117／70 fps，
      MediaCodec 是 57／47）、900 幀 1080p 解碼 900/900（362 fps，MediaCodec 269）、600 幀 1080p 編碼 600/600。
  - 修了一個問題：msm_vidc 的編碼器在幀編好時**不叫醒 poll**（vencprobe -L 一次一幀：100 ms 逾時就是每秒 9.8 幀，1 ms 是 1080p
    157 fps），crosvm 原本每 20 ms 才看一次，guest 送得少時就是每幀等 20 ms；600 幀的編碼因此塞滿 guest 的 64 幀佇列，第 127 幀
    失敗。解碼器會叫醒，但不是每個緩衝區都叫（vidcprobe -d -L：100 ms 是 236 fps，1 ms 是 1400）。現在兩邊都是驅動手上有工作時
    1 ms、沒有時 100 ms（編碼器 500 ms 沒進展就不再 1 ms，免得丟幀的驅動讓它一直轉）。
  - Linux guest（Ubuntu，ffmpeg v4l2m2m）：直通編碼 H.264／HEVC 300/300、PSNR 46 dB、碼率照 ffmpeg 要的 4 Mbps；MediaCodec
    編碼只出 264／262 幀（ffmpeg 只配 4 個 bitstream 緩衝區，就是 D78 的殘留），所以 PSNR 對不齊。解碼走 MediaCodec，每幀都解出
    （裸 Annex B 檔沒有時間戳，ffmpeg 預設把同為 0 的幀丟掉，要 `-fps_mode passthrough` 才數得到）。解碼器指名 `msm-vidc` 時 Linux
    解不出來：ffmpeg 用 MMAP 的 host 緩衝區，直通驅動寫不進去，session 結束——App 的說明就是這樣寫的，`auto` 會把它交給 MediaCodec。
  - macOS：解碼器設 `auto` 開機，登入卡在轉圈（那次開機沒有任何解碼 session，跟解碼器無關；換回原設定重開就登得進去）。Safari
    播 test-videos.co.uk 的 720p H.264 正常，但 crosvm 一個解碼 session 都沒有：macOS 的 Safari 沒走 paravirt 解碼器，所以直通在
    macOS 上還驗不到（要先讓 macOS 的 VideoToolbox 選它）。
  - 還開著的：
    - guest（DroidVMVTHost）的編碼佇列 64 幀滿了，`efrm` 直接回 -12911，VideoToolbox 就結束 session；應該讓呼叫者等。直通夠快
      已經碰不到，MediaCodec 或比 App 慢的編碼器還會。要改 guest 核心，手機上的 iPadOS 是 Mac 開發樹的 dirty build，這次沒動。
    - `auto` 跑完 4K／長片停 VM 後大頁池少 2 和 8 頁（MediaCodec 與一般測試都是整的）；不開 VM 的探針解 4K 後 udmabuf 立刻放掉，
      重現不了；acquire=3 補得回來，vm.sh start 也會自己補。
    - MediaCodec 後端 4K 編碼卡住，原因未查。
    - 同樣 2 Mbps，msm_vidc 的 VBR 在 guest 的簡單畫面上只用到約 1.3 Mbps（MediaCodec 用滿），畫質低 6–11 dB；探針的 testsrc2
      照設定（6 Mbps→5.9）。
