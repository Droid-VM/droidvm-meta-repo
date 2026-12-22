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
- 沒試過：VNC 匯出的螢幕（來源有接，沒實測）、多螢幕、外接的實體鍵鼠。WinPE 見下一節：12-23 修掉 MSI-X 之前是不會動的。

**同時修掉**：Windows 重開機後 VM 有時沒回來。simplefb 顯示執行緒沒人停，`exit()` 期間鎖到已銷毀的 mutex 而 abort，結束碼變成當機，
daemon 就不重開。改成結束前先停它（crosvm ac326faa2）；修正前 2 次重開有 1 次沒回來，修正後連續 4 次都回來。安裝過程會重開好幾次。

## 已完成：USB 光碟機（12-23）

- **為什麼**：原本的光碟是 virtio-scsi。韌體有驅動，所以安裝 ISO 能開機、能進安裝畫面（boot.wim 整個載進記憶體），但進去之後 ISO 和
  驅動 ISO 都看不到。WinPE 26100 實測：`list disk` 是空的，USB 光碟兩片都在。
- **App**：磁碟的匯流排選「USB CDROM」（`disks[].bus = USB_CDROM`）。選 .iso 仍預設 CDROM。沒有 xHCI 卡時存檔會擋下來；從別處來的設定
  沒有 xHCI 就退回 VirtIO 光碟。QEMU 後端用 `usb-storage`（沒實測）。
- **crosvm**：`--usb-cdrom PATH[,lock=BOOL]`，最多 16 片，是同一個 USB 裝置（high speed、Bulk-Only）的不同 LUN，佔 1 個 port、1 個 slot。
  `devices/src/usb/backend/storage_backend/`：`bulk_only.rs` 是傳輸順序，`cdrom.rs` 是光碟命令（依大小當 CD 或 DVD，可退片、可載回），
  映像由自己的執行緒讀，不卡住同一個事件迴圈上的鍵鼠。沒有 swiotlb 的受保護 VM 沒有 USB，改給 virtio-scsi 光碟。
- **驗證（5566）**：
  - UEFI 從 Alpine 3.25 ARM64 的 ISO 開機，guest 讀回整片的 SHA-256 與官方相同；退片、載回、使用中鎖住都對。
  - Windows 11：`D:`、`E:` 兩片，複製 412 MB 雜湊相同，約 196 MB/s。Linux 每次請求只有 120 KB：螢幕亮 102 MB/s、螢幕關（CPU 384 MHz）50 MB/s。
    改成 SuperSpeed 請求會變大（實測 1 MB 請求 845 MB/s），目前不需要。
  - WinPE（這台 Windows 的 WinRE，10.0.26100.1）：兩片都看得到，USB 鍵鼠可用。
- **開機順序**：韌體會先試可開機的 USB 光碟，再試硬碟。

**同時修掉：WinPE 裡 USB 全都不動**。WinPE 用一次 32 位元寫入（連同能力 id）打開 MSI-X，crosvm 只收「offset 2、長度 2」的寫法，所以 xHCI 的
中斷沒開，USB 裝置一個都不出現；一般的 Windows 與 Linux 是 16 位元寫入，看不出來。crosvm 8aef8d98c。12-22 版的 USB 鍵鼠在安裝程式裡因此
是不會動的。

## 官方驅動可以直接用（12-23 實測）

Fedora 的 `virtio-win-0.1.302`（`viostor/w11/ARM64`，簽章者 Microsoft Windows Hardware Compatibility Publisher）在 WinPE 裡 `drvload` 成功，
看得到 40 GB 的 virtio-blk 硬碟，寫檔也成功（只核對大小）。VM 是 `--protected-vm-pseudo-unprotected`。所以在這種 VM 上安裝不必用我們自己改過、
測試簽章的 viostor。真正受保護的 VM（要走 rdmapool）沒試，應該還是要我們的版本。
ISO 留在 5566 的 `/storage/emulated/0/DroidVM/virtio-win-0.1.302.iso`。

## 還缺什麼

1. **用官方 ARM64 安裝 ISO 從頭裝一次**：手機和主機上都沒有這個 ISO（主機上的是 x64），等使用者提供。預期流程：安裝 ISO 與 virtio-win.iso 都掛
   USB CDROM、勾 USB 鍵鼠、硬碟用 VIRTIO；選硬碟時從 `viostor\w11\ARM64` 載入驅動。
2. **Windows 11 的硬體檢查**：TPM 2.0 與 Secure Boot，VM 沒有。安裝時 `Shift+F10` 寫 `HKLM\System\Setup\LabConfig` 的 `BypassTPMCheck`、
   `BypassSecureBootCheck`（`win11-arm64-image-builder` 的 autounattend 就是這樣做），或把 autounattend.xml 放在驅動光碟的根目錄。都還沒試。
3. **裝好之後**：官方 virtio-win 沒有音效、共享記憶體池與關機橋接（viosnd、rdmapool、pvmpower 是我們的），要用到仍得裝測試簽章的驅動。
   官方 NetKVM、vioinput 在我們的 VM 上沒試過。

## 建置備註

共用主機沒有 swap，`2_build_crosvm.sh` 在 ninja（3.9 GB）與 rustc（6 GB）同時在的時候被 OOM 砍掉兩次。改法：
`prebuilts/build-tools/linux-x86/bin/ninja -f out/combined-aosp_arm64.ninja -t commands crosvm_device_only` 取出命令，自己依序跑
devices → arch → aarch64 → crosvm → strip，尖峰少約 4 GB。可用記憶體不到 8 GB 時 devices 這步仍會被砍，先停掉自己的 Gradle daemon。
