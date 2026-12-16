# Fastboot - Cheat Sheet

## Persiapan

```bash
# Cek adb & fastboot terpasang
adb version
fastboot --version

# Masuk ke bootloader dari HP menyala
adb reboot bootloader

# Atau dari kondisi mati: tahan Power + Volume Down (umum di Xiaomi/Pixel)
```

- Windows: install driver Google USB Driver / driver OEM, lalu cek `fastboot devices` (harus muncul serial + `fastboot`).
- Linux: butuh akses USB, biasanya `sudo` atau udev rules.

| Perintah | Fungsi |
| --- | --- |
| `adb devices` | Cek HP terdeteksi di mode Android |
| `fastboot devices` | Cek HP terdeteksi di mode bootloader |
| `fastboot getvar all` | Dump semua info device (slot, versi bootloader, status unlock, dll) |
| `fastboot getvar current-slot` | Cek slot aktif (A/B) |
| `fastboot getvar unlocked` | Cek status unlock (`yes` / `no`) |

## Unlock / Lock Bootloader

```bash
# Pixel & banyak device AOSP
fastboot flashing unlock
fastboot flashing unlock_critical   # hanya jika diminta, untuk partisi bootloader

# Xiaomi / Oppo / device lama
fastboot oem unlock

# Lock kembali (HATI-HATI: sistem harus 100% stok, kalau tidak HP bisa brick)
fastboot flashing lock
fastboot oem lock
```

- Unlock akan **wipe data** (factory reset).
- Cek `fastboot flashing get_unlock_ability` (Pixel) = `1` sebelum unlock.
- Sebagian device (Samsung, Huawei baru) tidak punya fastboot sama sekali — pakai Odin/Heimdall atau tidak bisa di-unlock.

## Flash Partisi

```bash
# Flash satu partisi (paling sering dipakai)
fastboot flash boot boot.img
fastboot flash recovery recovery.img
fastboot flash vbmeta vbmeta.img
fastboot flash dtbo dtbo.img
fastboot flash system system.img
fastboot flash vendor vendor.img

# Flash ke slot tertentu (device A/B)
fastboot flash boot_a boot.img
fastboot --set-active=b            # ganti slot aktif

# Boot image sementara tanpa flash (untuk test / root sementara)
fastboot boot boot.img

# Flash ROM AOSP (zip yang berisi semua img)
fastboot update rom.zip
fastboot flashall -w               # -w = wipe data dulu
```

- Ukuran image harus ≤ ukuran partisi. Error `FAILED (remote: 'size too large')` = image tidak cocok.
- Untuk Magisk/root: flash `boot.img` hasil patch Magisk, bukan boot.img stok.
- Android 10+ pakai `vbmeta` — kalau bootloop setelah modifikasi, coba `fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img` hanya bila memang perlu (risiko security).

## Wipe & Format

```bash
fastboot -w                        # Wipe userdata + cache (factory reset)
fastboot erase userdata
fastboot erase cache
fastboot erase metadata            # Hati-hati, menghapus enkripsi/metadata
fastboot format userdata           # Format ulang filesystem
```

## Reboot

| Perintah | Fungsi |
| --- | --- |
| `fastboot reboot` | Reboot normal ke Android |
| `fastboot reboot recovery` | Reboot ke recovery |
| `fastboot reboot bootloader` | Reboot balik ke bootloader |
| `fastboot reboot fastboot` | Masuk **fastbootd** (userspace, untuk flash logical partition seperti `system` di dynamic partition) |

## Troubleshooting

| Gejala | Penyebab & Solusi |
| --- | --- |
| `< waiting for any device >` | Driver belum terpasang / kabel USB 2.0 bermasalah / pakai port USB langsung ke motherboard |
| `FAILED (remote: 'not allowed')` | Bootloader masih locked — unlock dulu |
| `FAILED (remote: 'Flashing is not allowed in Lock State')` | Sama, unlock dulu |
| `FAILED (remote: 'unknown command')` | Perintah tidak didukung device — cek `fastboot getvar all` |
| `FAILED (remote: 'partition table doesn't exist')` | Nama partisi salah / device pakai dynamic partition — coba `fastboot reboot fastboot` dulu |
| HP bootloop setelah flash | Flash ulang `boot`/`vbmeta` stok, atau wipe data lewat recovery |
| `fastboot devices` kosong di Linux | udev rules / `sudo` |
| `command not found: fastboot` | Install `android-tools` / platform-tools |

## Catatan Penting

- **Relock bootloader** hanya setelah sistem kembali 100% stok (boot, vbmeta, semua partisi), kalau tidak HP brick.
- Backup dulu kalau bisa: `adb pull /sdcard/` sebelum unlock/wipe.
- Beberapa device butuh unlock code resmi dari vendor (Sony, Motorola) — `fastboot oem get_unlock_data` lalu submit ke situs vendor.
- Dynamic partition (Android 10+): `system`/`vendor` bukan partisi fisik, flash lewat **fastbootd** (`fastboot reboot fastboot`).
