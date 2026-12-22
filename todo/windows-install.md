# 用官方 ISO 安裝 Windows

使用者 12-22 的目標：App 裡掛 Windows 官方安裝 ISO 與我們的驅動 ISO，在手機上照一般流程安裝，之後不用再走 vmpkg 構建腳本。

## 已完成：USB 鍵盤滑鼠（12-22）

- **為什麼**：Windows 與它的安裝程式沒有 virtio-input 驅動，VM 開起來不能打字也不能點。xHCI 與 HID 都有內建驅動。
- **App**：xHCI 卡的「使用 USB 鍵盤滑鼠」（`peripherals[].usb_input`，只看第一個控制器，預設關）。命令列照舊給每個螢幕的
  `--input keyboard/mouse/absolute-mouse`（socket 不變），多一個 `--usb-input`。QEMU 後端本來就有 usb-tablet／usb-kbd，勾選後只是不掛
  VirtIO 鍵盤（QEMU 沒實測）。
- **crosvm**：`devices/src/usb/backend/hid_backend/`。一個 full speed 複合裝置（1d6b:0104），三個 interface：boot 鍵盤、絕對座標滑鼠、
  相對滑鼠＋媒體鍵。全 VM 一組，佔 1 個 USB 2.0 port 與 1 個 slot（crosvm 共 8 個 USB 2.0 port、16 個 slot）。
  - 各來源按住的鍵分開記，一個來源放開不會放掉另一個來源的；來源斷線就放開它按住的。
  - guest 還沒讀走的移動會合併，但不跨過按鍵變化。鍵盤燈回送給每個鍵盤來源。
  - 兩種滑鼠分成兩個 interface：Linux 會把同一個 interface 的滑鼠併成一個輸入裝置，libinput 不收同時有絕對與相對座標的裝置。
- **console**：觸控、觸控筆、觸控板仍是 VirtIO 裝置（裝了驅動才有用），所以勾了的 VM 開 console 時，觸控模式改從手寫板模式開始、觸控板
  模式改從滑鼠模式開始；不改 App 存的模式。
- **驗證（5566）**：Windows 11 裝置管理員有 1 個 HID Keyboard Device、2 個 HID-compliant mouse；打字、點按、右鍵、滾輪、相對移動、大寫燈。
  Linux 7.0（受保護 VM，走 swiotlb）三個 evdev 裝置，座標與音量鍵正確。edk2 的開機選單與 UEFI Shell 可以用它打字。
- **限制**：絕對座標只有一組，多螢幕時不分是哪個螢幕點的，Windows 會對到主螢幕，其他螢幕要用滑鼠模式。鍵盤一次最多 6 個一般鍵
  （boot 鍵盤的格式）。
- 沒試過：真正的 Windows 安裝程式（WinPE，手邊沒有 ISO）、VNC 匯出的螢幕（來源有接，沒實測）、多螢幕。

**同時修掉**：Windows 重開機後 VM 有時沒回來。simplefb 顯示執行緒沒人停，`exit()` 期間鎖到已銷毀的 mutex 而 abort，結束碼變成當機，
daemon 就不重開。改成結束前先停它（crosvm ac326faa2）；修正前 2 次重開有 1 次沒回來，修正後連續 4 次都回來。安裝過程會重開好幾次。

## 還缺什麼

1. **安裝媒體**。crosvm 能給的磁碟是 virtio-blk、virtio-scsi（App 的光碟就是這個）、pmem，WinPE 沒有 VirtIO 驅動。韌體讀得到 ISO，但進了
   安裝程式後 ISO 與驅動 ISO 應該都看不到，「載入驅動程式」也就沒有地方可以載。
   建議：在同一個 xHCI 上模擬 USB 大量儲存裝置（Bulk-Only，唯讀光碟）。一個裝置兩個 LUN 放安裝 ISO 與驅動 ISO，只佔一個 port；
   edk2-gunyah 已帶 `UsbMassStorageDxe`，Windows 有 usbstor／cdrom。SCSI 命令可以沿用 crosvm `devices/src/virtio/scsi/` 的，
   傳輸與取消的寫法沿用 `hid_backend/`。
   另一條是 NVMe（目的磁碟也不用驅動），要做的東西多得多。
2. **目的磁碟的驅動**：安裝時從驅動 ISO 載 viostor，之後才看得到 virtio-blk 磁碟。
3. **驅動簽章**：現在的 Windows VM 開著測試模式。安裝環境預設不收測試簽章的驅動，要用正式簽章的 viostor，或改安裝映像的開機設定。
   還沒查哪些現成的 ARM64 驅動有正式簽章。
4. **Windows 11 的硬體檢查**：TPM 2.0 與 Secure Boot。VM 現在沒有，繞過檢查或用 LTSC 的作法沒試。

## 建置備註

共用主機沒有 swap，`2_build_crosvm.sh` 在 ninja（3.9 GB）與 rustc（6 GB）同時在的時候被 OOM 砍掉兩次。改法：
`prebuilts/build-tools/linux-x86/bin/ninja -f out/combined-aosp_arm64.ninja -t commands crosvm_device_only` 取出命令，自己依序跑
devices → arch → aarch64 → crosvm → strip，尖峰少約 4 GB。
