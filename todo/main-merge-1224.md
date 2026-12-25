# 併入 Droid-VM 主線（12-24）

使用者 12-23：「同步一下主分支，看看哪些已經合進去了哪些還沒」，接著「繼續」。
主線指 Droid-VM 各 repo 的 `droidvm`（App 是 `master`），我們的是 `wip/hackintosh`。每個 repo 合併前都打了 tag `pre-main-merge-1224`。

## Host repo

| Repo | 狀態 |
|---|---|
| virglrenderer 9dfeacc0、Virtualization 62bda328c、gunyah_host_mod 54c0cc0、mesa 176effd8700、guest-additions 4a9faa2 | 已併、已推 |
| crosvm ecd68666d、edk2-gunyah f5e93c7 ＋ 47ac8dc | 已併、已推 |
| 12-25 再併一次：crosvm 834d5b7e5（主線多 9 個 commit）、edk2-gunyah 6b43d70 | 已併、已推，5566 已換上 |

12-25 那組在 5566 上驗過：iPadOS 27 開機、MetalCheck 只有已知的第 30 項沒過；Ubuntu（受保護）USB 鍵盤、滑鼠、光碟整片雜湊正確；Windows 11 到桌面並正常關機。

5566 上用同一組合併版驗過：

- iPadOS 27：開機、畫面、網路正常；MetalCheck 41/42（第 30 項是已知的）；Aztec 26.7 fps（原本約 27.3）；VPU 解碼 H.264 254 fps、HEVC 350 fps。
- Ubuntu 26.04（受保護 VM）：開機；USB 鍵盤逐鍵正確；USB 光碟整片 837 MB 的 SHA-256 與手機上的檔案相同；vkmark 2785。
- Windows 11：開到桌面，工作管理員正常，跑 12 分鐘以上，從裡面正常關機。

測 Windows 時手機「失聯」11 分鐘（19:21–19:32）是連線問題，不是手機：rig 用的位址是遠端站點的轉送點，ping 不到的是它；手機沒重開、log 沒斷。
下次失聯先等，並看回來後的 `uptime`，不要當成 host 當機。

### 主線韌體的缺陷：受保護 VM 找不到開機裝置

主線的 crosvm 在 VM 有 PCI 顯示卡、沒有 simplefb 時，多給 64 MB 當開機畫面，放在 virtio-gpu 的 BAR4，不寫進 `/memory`。
但 Gunyah 的資源管理器在受保護 VM 啟動時會用所有交給 VM 的區塊重寫 `/memory`，這 64 MB 又回來了。韌體把它當 RAM，
PciHostBridgeDxe 要加同一段位址時衝突而斷言失敗，結果一個 PCI 裝置都沒有，停在「No bootable option or device was found」。
偽非保護 VM（Windows、iPadOS）由 shim 寫 `/memory`，不受影響。

修正 edk2 47ac8dc：從韌體所在的 RAM 區塊切掉這段，複製 `/memory` 時也不留。PR：Droid-VM/edk2-gunyah#16。

12-25 發現主線的新 crosvm 把它蓋掉了：de5f04356 起只有 `VmImage::Bios`（`--bios`）才配這塊記憶體，而 DroidVM（App 與新 daemon 都是）
把韌體當核心映像傳，所以 App 開的 UEFI VM 現在全部沒有 BAR4 開機畫面，Windows 也是。受保護 VM 因此不用修正也開得了機（5566 實測，
guest 裡沒有 BAR4）。這看起來不是主線的本意，已寫在 PR 裡；條件一改對，這個修正就又需要了。

- 新的 crosvm 一定要配同時期的韌體：舊韌體會把第二個 64 位元 PCI 視窗當成唯一一個，一樣找不到裝置。App 兩個一起更新。
- 韌體一定要用 `-DPCI_CAM_MODE=FALSE` 編（`3_build_edk2.sh` 就是），直接跑 `build.sh` 編出來的一樣開不了機。
- 查的方法：`EDK2_TARGET=DEBUG ./build.sh -DPCI_CAM_MODE=FALSE`，訊息在 VM 的序列埠。

## 開機凍住（手機開機時間）

Gunyah 直接給 guest 手機的計數器，所以 guest 的開機時間就是手機的開機時間。XNU 叫醒被節流執行緒的計時器用 `(int)(目標 - 現在)` 毫秒計算；
最低一級還沒讀過的磁碟，目標是 0，手機開機滿 24.86 到 49.71 天時這個值溢位成正數（第 39 天時是 10.5 天後）。
被節流的執行緒全部睡住，先是 logd，接著所有會寫 log 的程式。5566 當天是第 39 天。

device a932c08：iPadOS 的時基也從 0 開始（macOS 本來就是），並加 XNU 補丁 `droidvm-io-throttle-overflow.patch`。
新核心在手機開機第 39 天（正好在會出事的範圍內）開了 4 次，每次 10–25 分鐘，都沒凍住；MetalCheck 41/42（只有已知的第 30 項）、
觸控、Safari 放音（每秒 200 個週期、xrun 0）、VPU 編碼都正常。已推送。
手機若重開過，開機天數歸零，舊的錯誤就不會再出現，之後的開機只能驗有沒有退步；要重現得在核心把時基起點往後加 39 天。

## lsd 反覆重啟

新核心那次開機後 02:36–02:41（guest 時間）App 都打不開：三個 KaleidoscopePoster 各 513 MB，jetsam 以 highwater 殺掉 lsd；
lsd 重啟後約每 30 秒在存完資料庫時死掉，直到自己好。12-22 舊核心的 log 也有 lsd 重啟，看起來是原本就有的。
空閒記憶體還有 2.4 GB 時是誰殺的，沒查到。之後查了兩次開機，沒有再出現重啟迴圈（其中一次 lsd 在開機約 2 分鐘時重啟過一次）。

## USB 功能移植到主線

主線的 daemon 已改寫成 C++（DroidVM-Daemon）、介面多了 webui，我們 12-22／12-23 的兩個功能重做了一份。
使用者 12-25 同意後送出，分支都是 `feat/usb-input-cdrom`：

| PR | 內容 |
|---|---|
| Droid-VM/crosvm#38 | 4 個 commit，疊在 288ca0701 上，結尾的樹與 `wip/hackintosh` 834d5b7e5 相同 |
| Droid-VM/DroidVM-Daemon#11 | `USB_CDROM` 匯流排、xHCI 的 USB 鍵鼠；crosvm 沒有這些選項時退回 VirtIO 並警告，所以可以先併 |
| Droid-VM/DroidVM-WebUI#2 | 編輯器的兩個選項 |
| Droid-VM/DroidVM#148 | App 的兩個 commit，不動 gitlink；要等前三個併入後再更新 pin 與 prebuilts |
| Droid-VM/edk2-gunyah#16 | 上面的韌體修正 |

- 測試：webui 350 項、daemon 的 vm_config 與 vm_inventory（手機上跑）、crosvm 在 5566 實機。新 daemon 還沒實際開過帶這兩個選項的 VM。
- 主線自己的問題：App d4e1a362 配 webui 主線 e70e7d3 編不過（`contract:check`：webui 的型別比 App 的 `contracts/webui/openapi.json` 新），
  沒有我們的改動也一樣。更新 webui 的 pin 時要一起更新那個檔。
- 編 App 主線時 webui 用它釘住的 7b90289。
