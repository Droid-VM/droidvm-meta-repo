# 併入 Droid-VM 主線（12-24）

使用者 12-23：「同步一下主分支，看看哪些已經合進去了哪些還沒」，接著「繼續」。
主線指 Droid-VM 各 repo 的 `droidvm`（App 是 `master`），我們的是 `wip/hackintosh`。每個 repo 合併前都打了 tag `pre-main-merge-1224`。

## Host repo

| Repo | 狀態 |
|---|---|
| virglrenderer 9dfeacc0、Virtualization 62bda328c、gunyah_host_mod 54c0cc0、mesa 176effd8700、guest-additions 4a9faa2 | 已併、已推 |
| crosvm ecd68666d | 已併、本地 commit，未推 |
| edk2-gunyah f5e93c7 ＋ 47ac8dc | 已併、本地 commit，未推 |

5566 上用同一組合併版驗過：

- iPadOS 27：開機、畫面、網路正常；MetalCheck 41/42（第 30 項是已知的）；Aztec 26.7 fps（原本約 27.3）；VPU 解碼 H.264 254 fps、HEVC 350 fps。
- Ubuntu 26.04（受保護 VM）：開機；USB 鍵盤逐鍵正確；USB 光碟整片 837 MB 的 SHA-256 與手機上的檔案相同；vkmark 2785。
- Windows 11：開到桌面，約 70 秒後手機沒有回應，見下。

### 主線韌體的缺陷：受保護 VM 找不到開機裝置

主線的 crosvm 在 VM 有 PCI 顯示卡、沒有 simplefb 時，多給 64 MB 當開機畫面，放在 virtio-gpu 的 BAR4，不寫進 `/memory`。
但 Gunyah 的資源管理器在受保護 VM 啟動時會用所有交給 VM 的區塊重寫 `/memory`，這 64 MB 又回來了。韌體把它當 RAM，
PciHostBridgeDxe 要加同一段位址時衝突而斷言失敗，結果一個 PCI 裝置都沒有，停在「No bootable option or device was found」。
偽非保護 VM（Windows、iPadOS）由 shim 寫 `/memory`，不受影響。

修正 edk2 47ac8dc：從韌體所在的 RAM 區塊切掉這段，複製 `/memory` 時也不留。這是主線本身的問題，值得送回主線。

- 新的 crosvm 一定要配同時期的韌體：舊韌體會把第二個 64 位元 PCI 視窗當成唯一一個，一樣找不到裝置。App 兩個一起更新。
- 韌體一定要用 `-DPCI_CAM_MODE=FALSE` 編（`3_build_edk2.sh` 就是），直接跑 `build.sh` 編出來的一樣開不了機。
- 查的方法：`EDK2_TARGET=DEBUG ./build.sh -DPCI_CAM_MODE=FALSE`，訊息在 VM 的序列埠。

## 5566 沒有回應

12-24 19:20:16 啟動 Windows 11 VM，19:21 桌面正常，19:21:26 起 adb 與 ping 都不通，8 分鐘後仍沒回來（正常重開機約 1 分鐘）。
手機當時已開機 39 天。當下送了 Ctrl+Shift+Esc 給 Windows，準備關機。

- Windows 這台沒綁核、沒有 GPU，合併帶進的 CPPC、BAR4 畫面等新路徑都不會走到；從程式碼看不出是合併造成的，也還不能排除。
- 手機回來後先存 `/sys/fs/pstore`，再決定要不要用舊 crosvm 對照（備份 `usr/bin/crosvm.bak-1c676eb1`、韌體 `edk2-gunyah.fd.bak-premerge1224`）。

## 開機凍住（手機開機時間）

Gunyah 直接給 guest 手機的計數器，所以 guest 的開機時間就是手機的開機時間。XNU 叫醒被節流執行緒的計時器用 `(int)(目標 - 現在)` 毫秒計算；
最低一級還沒讀過的磁碟，目標是 0，手機開機滿 24.86 到 49.71 天時這個值溢位成正數（第 39 天時是 10.5 天後）。
被節流的執行緒全部睡住，先是 logd，接著所有會寫 log 的程式。5566 當天是第 39 天。

device a932c08：iPadOS 的時基也從 0 開始（macOS 本來就是），並加 XNU 補丁 `droidvm-io-throttle-overflow.patch`。
新核心開過 1 次，節流表的起點正常，25 分鐘沒凍住。還要多開幾次，並補測音訊、VPU、觸控。
手機若重開過，開機天數歸零，舊的錯誤就不會再出現，之後的開機只能驗有沒有退步；要重現得在核心把時基起點往後加 39 天。

## lsd 反覆重啟

新核心那次開機後 02:36–02:41（guest 時間）App 都打不開：三個 KaleidoscopePoster 各 513 MB，jetsam 以 highwater 殺掉 lsd；
lsd 重啟後約每 30 秒在存完資料庫時死掉，直到自己好。12-22 舊核心的 log 也有 lsd 重啟，看起來是原本就有的。
空閒記憶體還有 2.4 GB 時是誰殺的，沒查到。

## USB 功能移植到主線

主線的 daemon 已改寫成 C++（DroidVM-Daemon）、介面多了 webui，我們 12-22／12-23 的兩個功能重做了一份，都在本地分支 `wip/usb-input-cdrom`：

- App：worktree `DroidVM-master`，兩個 commit（從 d4e1a362 分出），gitlink 還沒更新。
- daemon d52db00：`USB_CDROM` 匯流排、xHCI 的 USB 鍵鼠；crosvm 太舊不支援時退回 VirtIO CDROM 並警告；QEMU 用 usb-storage。
- webui c02f874。

測試：App 24 項、webui 347 項、daemon 的 vm_config 與 vm_inventory 在手機上跑，全過。
crosvm 要送的是 c0d5acce2、ac326faa2、8aef8d98c、bedb970d0。送 PR 前要先問使用者。
