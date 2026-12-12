# Firmware for USB adapters

Firmware for the USB Wi-Fi adapters whose drivers are built into the
tulip kernel (for NetHunter monitor mode and injection). Installed to
`/vendor/firmware`, where ueventd serves the kernel's fallback requests.

Taken unmodified from linux-firmware 20261019 (Arch Linux packages
linux-firmware-atheros, -mediatek and -realtek).

| Driver | Files | Licence |
| --- | --- | --- |
| ath9k_htc | htc_9271.fw, htc_7010.fw | LICENCE.open-ath9k-htc-firmware |
| carl9170 | carl9170-1.fw | GPL-2.0 (source: chunkeey/carl9170fw) |
| rt2800usb, rt73usb | rt2870.bin, rt73.bin | LICENCE.ralink-firmware.txt |
| mt7601u | mt7601u.bin | LICENCE.ralink_a_mediatek_company_firmware |
| mt76x0u, mt76x2u | mediatek/mt7610u.bin, mediatek/mt7662u*.bin | LICENCE.mediatek |
| rtl8192cu, rtl8xxxu | rtlwifi/*.bin | LICENCE.rtlwifi_firmware.txt |

zd1211rw firmware is not part of linux-firmware and is not included.
