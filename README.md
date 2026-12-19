# Dell Latitude 5410 — OpenCore Hackintosh EFI

![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)
![macOS](https://img.shields.io/badge/macOS-Sequoia%2015-brightgreen.svg)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro16%2C3-lightgrey.svg)
![Validated](https://img.shields.io/badge/ocvalidate-0%20Errors-success.svg)

**Dell Latitude 5410** (Intel 10. Nesil Comet Lake-U) için donanım kimlikleri ve DSDT/ACPI yapısı incelenerek hazırlanmış, `ocvalidate` ile doğrulanmış **OpenCore 1.0.8** EFI yapılandırması.

https://github.com/user-attachments/assets/423c4b65-4cf1-4622-8a4d-fe5fef680406

> [!IMPORTANT]
> **Paylaşım ve Güvenlik Uyarısı:** Bu depodaki `EFI/OC/config.plist` dosyasında `PlatformInfo → Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) alanları bilinçli olarak sıfırlanmış/örnek değerlerle bırakılmıştır. Kurulum veya Apple ID / iServices girişi öncesinde **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)** kullanarak `MacBookPro16,3` için kendi benzersiz değerlerinizi üretin.

> [!NOTE]
> Bu yapılandırma gerçek Dell Latitude 5410 donanım kayıtları (PCI, USB `RHUB`, DRM DDI portları, ALSA `codec#0`, HID tanımlayıcıları ve DSDT analizi) esas alınarak hazırlanmış ve `ocvalidate` 1.0.8 ile sıfır hatayla doğrulanmıştır. İlk kurulum sonrası donanımınıza bağlı olarak ses `layout-id` ve uyku (`S3` / `S0ix`) ayarlarının test edilmesi önerilir.

---

## Donanım Özellikleri ve Uyumluluk

| Bileşen | Donanım / Kimlik | Durum | Çözüm / Açıklama |
| :--- | :--- | :---: | :--- |
| **İşlemci (CPU)** | Intel Core i5-10310U (Comet Lake-U, 4C/8T) | ✅ Çalışıyor | `SSDT-PLUG.aml` (`\_SB.PR00`) + `AppleXcpmCfgLock` |
| **Grafik (iGPU)** | Intel UHD Graphics (`8086:9B41`) | ✅ Çalışıyor | `WhateverGreen` + `00009B3E` + 32 MB DVMT yaması |
| **Ekran & Çıkışlar** | 1080p eDP (`DDI A`), HDMI (`DDI B`), USB-C DP (`DDI C`) | ✅ Çalışıyor | `con0` (`LVDS`), `con1` (`HDMI` + Ses), `con2` (`DP`) |
| **Ses Kartı** | Realtek ALC3204 / **ALC236** (`0x10EC0236`) | ✅ Çalışıyor | `AppleALC` (`layout-id=11`, `alc-verbs=1`) |
| **Depolama** | SK hynix BC511 NVMe (`1C5C:1339`) | ✅ Çalışıyor | `NVMeFix` + `built-in` özelliği |
| **Ethernet** | Intel I219-LM (`8086:0D4E`) | ✅ Çalışıyor | `IntelMausi` |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | ⚠️ Kısmi | `itlwm` + **HeliPort** *(AirDrop/Handoff desteklenmez)* |
| **Bluetooth** | Intel AX201 Bluetooth (`8087:0026`) | ✅ Çalışıyor | `IntelBluetoothFirmware 2.5.0` + `IntelBTPatcher` + `BlueToolFixup` |
| **Touchpad** | Alps/Cirque `DELL09A0` (`0488:121F`, `I2C1`) | ✅ Çalışıyor | `VoodooI2C` + `VoodooI2CHID` + `AlpsHID` + `SSDT-I2C.aml` (APIC) |
| **Dokunmatik Ekran** | Melfas `MELF0410` (`1FD2:8002`, `I2C0`) | ✅ Çalışıyor | `VoodooI2CHID` + `SSDT-I2C.aml` (APIC kesme modu) |
| **Kart Okuyucu** | Realtek RTS525A PCIe (`10EC:525A`) | ✅ Çalışıyor | `RealtekCardReader` + `RealtekCardReaderFriend` |
| **Kamera** | Realtek Integrated Webcam HD (`0BDA:5532`) | ✅ Çalışıyor | Yerel macOS UVC sürücüsü (`HS06`) |
| **USB Portları** | 1x Type-C + 3x Type-A + Dahili Kamera & BT | ✅ Çalışıyor | `USBToolBox` + özel 10 portlu `UTBMap.kext` |
| **Parmak İzi / SmartCard** | Broadcom BCM58200 ControlVault 3 (`0A5C:5843`) | ❌ Desteklenmiyor | macOS Touch ID yalnızca T2 / Apple Silicon'da çalışır |

---

## Önerilen macOS Sürümü

- **macOS Sequoia 15 (15.x):** `MacBookPro16,3` SMBIOS'u ile ek grafik yaması (OCLP) gerektirmeden yerel Metal hızlandırma sunar ve en kararlı günlük kullanım deneyimini verir.

---

## EFI Yapısı

### ACPI (`EFI/OC/ACPI`)

| Dosya | Görevi |
| :--- | :--- |
| `SSDT-PLUG.aml` | `\_SB.PR00` üzerine `plugin-type=1` enjekte ederek yerel XCPM CPU güç yönetimini açar. |
| `SSDT-EC-USBX.aml` | Dell'in `ECDV` kontrolcüsüne dokunmadan macOS için sahte `EC` (`ACID0001`) ve `USBX` USB güç limitlerini tanımlar. |
| `SSDT-AWAC.aml` | `STAS = 1` atayarak `AWAC` saatini devre dışı bırakır ve uyumlu `RTC_` saatini etkinleştirir. |
| `SSDT-HPET.aml` | `TIMR`/`RTC`/`IPIC` IRQ yamalarıyla birlikte `HPET` için IRQ `{0, 8}` tanımlar. |
| `SSDT-PNLF.aml` | `\_SB.PCI0.GFX0.PNLF` (`APP0002`) ekran parlaklık kontrol cihazını oluşturur. |
| `SSDT-XOSI.aml` & `SSDT-OCWork_Dell.aml` | `OSID → XSID` ve `_OSI → XOSI` yamalarıyla birlikte I2C aygıtları ve Dell parlaklık tuşlarını (`ACOS=0x80`) etkinleştirir. |
| `SSDT-I2C.aml` | Dell BIOS'taki kilitli GPIO pinlerini aşmak için `\GPHD=0` ve `TPD1`/`TPL0` için APIC kesme modunu (`SBFI`) etkinleştirir (`modGRUBShell` gerekmez). |
| `SSDT-GPRW.aml` | `GPRW` (`0x6D` / `0x0D`) yamasıyla uyku sırasında USB/ağ kaynaklı anında uyanmaları engeller. |
| `SSDT-MCHC_SBUS.aml` | `AppleSMBus` ve `AppleMCHC` sürücülerinin bağlanması için `MCHC` ve `SBUS` cihazlarını ekler. |
| `SSDT-DeepIdle.aml` *(Varsayılan Kapalı)* | BIOS'ta `Low Power S0 Idle` açıkken S3 uykusu sorun çıkarırsa S0ix derin uyku için etkinleştirilebilir. |

### Kext'ler (`EFI/OC/Kexts`)

- **Temel & Güç:** `Lilu` (1.7.3), `VirtualSMC` (1.3.9), `ECEnabler` (1.0.6), `SMCBatteryManager`, `SMCProcessor`, `SMCDellSensors`, `RestrictEvents` (1.1.7)
- **Grafik & Parlaklık:** `WhateverGreen` (1.7.2), `BrightnessKeys` (1.0.4)
- **Ses:** `AppleALC` (1.9.9)
- **Giriş:** `VoodooPS2Controller` (2.3.8 — çakışmayı önlemek için yalnız `VoodooPS2Keyboard` aktif), `VoodooI2C` (2.9.1), `VoodooI2CHID`, `AlpsHID` (1.2)
- **Ağ & Bluetooth:** `IntelMausi` (1.0.9), `itlwm` (2.3.0), `IntelBluetoothFirmware` (2.5.0), `IntelBTPatcher` (2.5.0), `BlueToolFixup` (2.7.3)
- **Depolama & Kart Okuyucu & USB:** `NVMeFix` (1.1.4), `RealtekCardReader` (0.9.8), `RealtekCardReaderFriend` (1.0.5), `USBToolBox` (1.2.0), `UTBMap` (1.1 — Latitude 5410'a özel 10 port)

---

## Dell Latitude 5410 BIOS Ayarları (`1.43.0`)

Açılışta **`F2`** tuşuyla BIOS'a girin:

| Menü | Ayar | Değer |
| :--- | :--- | :--- |
| **General → Boot Sequence** | Boot List Option | `UEFI` |
| **System Configuration → SATA Operation** | SATA Mode | **`AHCI`** *(RAID On kapalı olmalı)* |
| **Secure Boot → Secure Boot Enable** | Secure Boot | **`Disabled`** |
| **Security → Absolute** | Computrace / Absolute | **`Disabled`** |
| **Security → PPT / TPM 2.0 Security** | TPM | **`Disabled`** |
| **Security → SMM Security Mitigation** | SMM Mitigation | **`Disabled`** |
| **Power Management** | Block Sleep / Wake on AC / Wake on USB-C Dock | **`Disabled`** |
| **Virtualization Support → VT for Direct I/O** | VT-d | `Enabled` kalabilir (`DisableIoMapper=True`) |

---

## Kurulum Rehberi (Ubuntu / Linux Dual-Boot Uyumlu)

1. **SMBIOS Üretin:**
   - [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) ile `MacBookPro16,3` seçip ürettiğiniz `SystemSerialNumber`, `MLB`, `SystemUUID` ve Ethernet MAC adresinizi (`ROM`) `EFI/OC/config.plist → PlatformInfo → Generic` altına girin.
2. **Disk Alanı Ayırın (Mevcut Sistemi Silmeden):**
   - Linux kullanıyorsanız Ubuntu Live USB'den **GParted** ile mevcut `ext4` bölümünü küçültüp macOS için **80–120 GB** ayrılmamış alan açın. Mevcut EFI bölümüne (`/boot/efi`) ve Linux bölümlerine dokunmayın.
3. **Kurulum USB'si Hazırlayın:**
   - FAT32 (tercihen GPT) biçimli en az 8–16 GB USB belleğin kök dizinine `EFI/` klasörünü kopyalayın.
   - OpenCore içindeki `Utilities/macrecovery/macrecovery.py` ile macOS Sequoia kurtarma imajını indirin:
     ```bash
     python3 macrecovery.py -b Mac-E7203C0F68AA0004 -m 00000000000000000 -os latest download
     ```
   - Oluşan `com.apple.recovery.boot` klasörünü USB kök dizinine yerleştirin.
   - **Kurulumda İnternet:** Online Recovery sırasında Ethernet kablosu (`IntelMausi`) doğrudan çalışır. Wi-Fi kullanacaksanız `EFI/OC/Kexts/itlwm.kext/Contents/Info.plist` içindeki `WiFiConfig → WiFi_1` bölümüne ağ adınızı ve şifrenizi ekleyin.
4. **Boot ve Kurulum:**
   - **`F12`** menüsünden USB'yi seçin → OpenCore ekranında **`Space`** → **Reset NVRAM** yapın → tekrar USB'den girip macOS kurtarma imajını başlatın.
   - **Disk İzlencesi**'nde yalnızca macOS için ayırdığınız yeni bölümü **APFS** olarak biçimlendirin ve yüklemeyi başlatın.
5. **Kurulum Sonrası:**
   - Wi-Fi yönetimi için [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) uygulamasını kurun.
   - Uyku kararlılığı için macOS Terminal'de çalıştırın:
     ```bash
     sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 tcpkeepalive 0
     ```
   - USB olmadan boot etmek için yalnızca `EFI/OC` klasörünü dahili diskinizin EFI bölümündeki `EFI/` altına kopyalayın (`EFI/ubuntu` veya `EFI/Microsoft` klasörlerini silmeyin) ve BIOS'tan `\EFI\OC\OpenCore.efi` için boot girdisi ekleyin.

---

## Sorun Giderme

- **Kulaklık jakı veya dahili mikrofon çalışmıyor:** `DeviceProperties → PciRoot(0x0)/Pci(0x1F,0x3) → layout-id` için `11` (`0B000000`) dışında sırasıyla `69` (`45000000`), `68` (`44000000`), `13` (`0D000000`) veya `15` (`0F000000`) deneyin.
- **Uyku sonrası cihaz kapanıyor veya uyanmıyor:** `config.plist → ACPI → Add` içinde `SSDT-DeepIdle.aml` girdisini `Enabled: true` yapın veya `modGRUBShell` ile `setup_var_cv Setup 0x14 0x1 0x0` uygulayarak `Low Power S0 Idle` ayarını kapatıp S3 uykusunu açın.
- **Touchpad takılıyor:** Geçici test için `AlpsHID.kext`'i devre dışı bırakıp yalnız `VoodooI2C` + `VoodooI2CHID` ile deneyin veya `boot-args`'a `-vi2c-force-polling` ekleyin.
- **Kurulum stabil olduktan sonra iGPU frekansı:** `boot-args` içine `igfxfw=2` ekleyerek Apple GuC yönetimini etkinleştirebilir, verbose metinleri gizlemek için `-v` argümanını kaldırabilirsiniz.

---

## Teşekkürler ve Kaynaklar

- [Acidanthera](https://github.com/acidanthera) (OpenCorePkg, Lilu, VirtualSMC, WhateverGreen, AppleALC, IntelMausi, VoodooPS2, NVMeFix, BrcmPatchRAM, BrightnessKeys, RestrictEvents)
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) (Comet Lake rehberi, SSDT'ler ve otomatik derlemeler)
- [OpenIntelWireless](https://github.com/OpenIntelWireless) (`itlwm`, `IntelBluetoothFirmware`, `HeliPort`)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) & [blankmac/AlpsHID](https://github.com/blankmac/AlpsHID)
- [0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader) (`RealtekCardReader`, `RealtekCardReaderFriend`)
- [1Revenger1](https://github.com/1Revenger1/ECEnabler) (`ECEnabler`) & [USBToolBox](https://github.com/USBToolBox/kext)
- Dell Latitude 5410 topluluk notları için [amane1234/Latitude-5410-Opencore](https://github.com/amane1234/Latitude-5410-Opencore)
