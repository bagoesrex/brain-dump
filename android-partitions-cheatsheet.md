# Android Partitions - Cheat Sheet

## 1. Anatomi Dasar

- Android memakai **GPT partition table**. Nama partisi diakses lewat symlink:

```bash
adb shell ls -l /dev/block/by-name/          # mapping nama → /dev/block/sdX / mmcblk0pX
adb shell ls -l /dev/block/platform/*/by-name/  # device lama
```

- Partisi sistem biasanya **read-only** (ext4/erofs) dan diverifikasi **AVB** (Android Verified Boot) lewat `vbmeta`.
- Sejak Android 10, banyak partisi sistem dibungkus dalam satu partisi fisik **`super`** (dynamic partitions).
- Sejak Android 11, update memakai **virtual A/B** (snapshot COW di userdata).

```bash
adb shell cat /proc/partitions    # daftar partisi fisik + ukuran
adb shell lsblk                   # pohon block device
adb shell df -h                   # filesystem yang ter-mount + sisa space
adb shell mount | grep -E "system|vendor|data"
```

---

## 2. Peta Partisi Utama

### Sistem & Boot

| Partisi | Isi / Fungsi | Jika Rusak |
| --- | --- | --- |
| `boot` | Kernel + ramdisk (A/B lama; juga recovery ramdisk sejak Android 10). Android 13+ GKI: kernel + boot ramdisk. | Bootloop. **Target patch Magisk di Android ≤ 12.** |
| `init_boot` | Ramdisk generik (Android 13+, device GKI). | Bootloop. **Target patch Magisk di Android 13+** (Pixel 7+, dsb). |
| `vendor_boot` | Kernel + vendor ramdisk (GKI, Android 13+). | Bootloop / driver hilang. |
| `recovery` | Recovery mode (device A-only / non-GKI). | Tidak bisa masuk recovery; sistem tetap boot. |
| `dtbo` | Device tree overlay (panel, hardware variant). | Layar blank / bootloop. |
| `vbmeta`, `vbmeta_system`, `vbmeta_vendor` | Metadata AVB: hash & signature rantai boot. | "Your device is corrupt" / bootloop. |
| `system` | OS utama AOSP (read-only). | Tidak boot. |
| `system_ext` | Ekstensi sistem dari AOSP/OEM. | Fitur sistem hilang / bootloop. |
| `product` | App & overlay khas produk. | Fitur produk hilang. |
| `vendor` | HAL & driver dari SoC/OEM (Project Treble). | Bootloop / hardware tidak jalan. |
| `odm` | Kustomisasi OEM di atas vendor. | Sama seperti vendor. |
| `super` | Wadah dynamic partitions: `system`, `system_ext`, `product`, `vendor`, `odm`. | Semua partisi logis hilang. |
| `cache` | Cache OTA (A-only lama). | Jarang masalah di device baru. |
| `misc` | Bootloader Control Block (perintah reboot ke recovery/bootloader). | Reboot aneh / masuk recovery terus. |
| `logo` / `splash` | Boot logo (nama beda per OEM). | Kosmetik saja. |

### Data & Identitas (SENSITIF)

| Partisi | Isi / Fungsi | Jika Rusak / Di-flash Sembarangan |
| --- | --- | --- |
| `userdata` | Data user + enkripsi (FBE). Wipe = factory reset. | Data hilang (memang tujuannya). |
| `metadata` | Metadata enkripsi (vold/FBE). | Data terenkripsi tidak terbaca → device minta factory reset. |
| `persist` | Kalibrasi sensor, MAC WiFi/BT, data pabrik. | **Sensor & MAC hilang permanen.** Hanya bisa pulih dari backup device itu sendiri. |
| `modem` | Firmware baseband. | Tidak ada sinyal / IMEI tidak terbaca. |
| `modemst1`, `modemst2`, `fsg` (Qualcomm) | Data NV/IMEI. | **IMEI hilang.** Tidak bisa diperbaiki dengan flash biasa. |
| `efs` (Samsung) | IMEI, serial, data radio. | **IMEI hilang.** Wajib backup sebelum modding. |
| `nvram`, `nvdata`, `nvcfg`, `protect1/2` (MediaTek) | Identitas device, IMEI, WiFi. | IMEI/MAC hilang; sebagian bisa pulih lewat tool MTK + backup. |
| `frp` | Factory Reset Protection (anti-curi). | Erase bisa membuka bypass FRP — risiko keamanan. |
| `keystore` / `keymaster` | Attestation keys (Play Integrity, Widevine). | Banking/DRM app menolak jalan. |

### Rantai Bootloader (JANGAN DISENTUH)

| Platform | Partisi | Risiko |
| --- | --- | --- |
| **Qualcomm** | `xbl`, `abl`, `tz`, `hyp`, `aop`, `devcfg`, `keymaster`, `cmnlib`, `cmnlib64`, `mdtp`, `rpm`, `pmic` | Salah satu rusak → **hard brick**, hanya bisa pulih lewat EDL (9008). |
| **MediaTek** | `preloader`, `lk`, `md1img`, `scp`, `sspm`, `spmfw`, `gz`, `tee` | `preloader` rusak → **hard brick**, butuh SP Flash Tool. |
| **Samsung** | `sboot` / `bootloader`, `param`, `up_param` | Hard brick; pemulihan hanya via Odin (mode download). |

**Aturan:** jangan pernah flash partisi bootloader chain kecuali sedang memulihkan device dengan firmware **persis sama** (model + region + versi).

---

## 3. A/B (Seamless Updates)

Device A/B punya dua slot: `_a` dan `_b`. OTA ditulis ke slot non-aktif, lalu slot ditukar saat reboot.

```bash
fastboot getvar current-slot                  # slot aktif (a / b)
adb shell getprop ro.boot.slot_suffix         # _a / _b
fastboot --set-active=a                       # ganti slot aktif
adb shell bootctl get-current-slot            # cek via bootctl (Android 11+)
adb shell bootctl set-active-boot-slot 1      # slot 0 = a, 1 = b (butuh root)
```

| Aturan | Keterangan |
| --- | --- |
| Flash ke slot aktif saja | `fastboot flash boot boot.img` otomatis ke slot aktif pada banyak device, tapi aman eksplisit: `fastboot flash boot_a boot.img`. |
| Modifikasi sistem = dua slot | Kalau ingin modifikasi berlaku setelah update, flash juga ke slot lain (`boot_a` + `boot_b`). |
| Recovery ada di `boot` | Device A/B tidak punya partisi `recovery` terpisah. |
| Jangan campur slot | Boot dari slot `a` dengan `vbmeta` slot `b` yang beda versi → bootloop. |

---

## 4. Dynamic Partitions (`super`)

Android 10+ membungkus partisi sistem ke dalam **satu partisi fisik `super`**. Ukuran tiap partisi logis fleksibel (bisa di-resize), tapi total tidak boleh melebihi ukuran `super`.

```bash
adb shell lpdump                 # daftar logical partition + ukuran di super (butuh root)
adb shell dmctl list             # mapping device-mapper aktif (butuh root)
adb shell ls /dev/block/mapper/  # block device logical partition (system, vendor, ...)
adb shell getprop ro.boot.dynamic_partitions   # 1 = dynamic partitions aktif
```

**Flash partisi logis wajib lewat fastbootd (userspace), bukan bootloader:**

```bash
fastboot reboot fastboot              # masuk fastbootd
fastboot getvar is-userspace          # harus "yes"
fastboot flash system system.img      # baru bisa flash logical partition
fastboot delete-logical-partition product_a
fastboot create-logical-partition product_a 1048576   # ukuran dalam KB
fastboot resize-logical-partition system_a 4294967296
fastboot reboot
```

**Unpack/pack `super` di PC (Linux):**

```bash
lpunpack super.img out/               # pecah jadi system.img, vendor.img, dst.
lpmake --metadata-size 65536 --super-name super --device super:... --partition system:readonly:...:...
```

---

## 5. Virtual A/B & Snapshot

Android 11+ memakai **virtual A/B**: tidak ada slot fisik kedua. Update OTA ditulis sebagai **snapshot copy-on-write (COW)** di `userdata`, lalu di-*merge* saat reboot.

| Istilah | Arti |
| --- | --- |
| `cow` | File/partisi snapshot perubahan saat OTA. |
| Merge | Penggabungan snapshot ke partisi dasar setelah update sukses. |
| Rollback | Update gagal → snapshot dibuang, kembali ke versi lama. |

```bash
adb shell snapshotctl dump        # status snapshot & merge (butuh root)
adb shell getprop ro.virtual_ab.enabled
```

- Pesan "snapshot merge in progress" saat boot itu normal setelah update.
- Jangan wipe `userdata` saat merge berjalan — update bisa setengah jadi.

---

## 6. Inspeksi Partisi

```bash
# Ukuran & tipe partisi
fastboot getvar partition-size:boot
fastboot getvar partition-type:system
fastboot getvar all | grep -i partition

# Dump partisi dari bootloader (platform-tools terbaru)
fastboot fetch boot boot-dump.img

# Cek hash / verifikasi image vs partisi (hati-hati: hanya baca)
adb shell sha256sum /dev/block/by-name/boot

# Filesystem & mount
adb shell df -h
adb shell mount | grep -E "ext4|f2fs|erofs"
```

---

## 7. Backup & Restore Partisi

**Backup wajib sebelum modding** (minimal `persist`, `modemst*`/`efs`, `nvram`, dan `boot`):

```bash
# Backup partisi via root (dd)
adb shell su -c "dd if=/dev/block/by-name/persist of=/sdcard/persist.img"
adb pull /sdcard/persist.img

# Backup boot
adb shell su -c "dd if=/dev/block/by-name/boot of=/sdcard/boot.img"
adb pull /sdcard/boot.img

# Restore (HATI-HATI: dd ke partisi yang salah = brick)
adb push persist.img /sdcard/
adb shell su -c "dd if=/sdcard/persist.img of=/dev/block/by-name/persist"
```

- Simpan backup di luar HP + catat model, region, dan versi firmware.
- Backup dari device lain **tidak akan cocok** untuk partisi identitas (IMEI, MAC, kalibrasi).
- TWRP: menu Backup → pilih `Boot`, `System Image`, `Vendor Image`, `Persist`, `EFS` (jika ada).

---

## 8. Mapping Cepat: Tugas → Partisi

| Tujuan | Partisi | Catatan |
| --- | --- | --- |
| Root Magisk (Android ≤ 12) | `boot` | Patch `boot.img` stok dengan app Magisk, lalu flash. |
| Root Magisk (Android 13+ GKI) | `init_boot` | Patch `init_boot.img`, flash ke `init_boot`. |
| Custom kernel | `boot` (+ `vendor_boot`/`dtbo` tergantung device) | Ikuti instruksi kernel; jangan campur versi. |
| Custom recovery | `recovery` (A-only) / `boot` (A/B) | Device A/B: recovery = ramdisk di boot. |
| Disable verity/verification | `vbmeta` | `fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img` — turunkan keamanan. |
| Ganti boot logo | `logo` / `splash` | Nama beda per OEM (Xiaomi: `logo`). |
| Factory reset | `userdata` + `metadata` | `fastboot -w` sudah mencakup keduanya. |
| Perbaiki sensor/MAC | `persist` | **Hanya** dari backup device sendiri. |
| Perbaiki IMEI/sinyal | `modem` + `modemst*`/`fsg` (QCOM) atau `nvram`/`nvdata` (MTK) | Dari backup device sendiri; bukan dari device lain. |

---

## 9. Kesalahan Umum

| Gejala | Penyebab & Solusi |
| --- | --- |
| Bootloop setelah flash `boot` di Android 13+ | Salah target — device GKI butuh `init_boot`. Flash balik `boot` stok, patch `init_boot`. |
| `FAILED (remote: 'partition table doesn't exist')` | Nama partisi salah atau dynamic partition — masuk fastbootd (`fastboot reboot fastboot`). |
| `FAILED (remote: 'size too large')` | Image lebih besar dari partisi. Cek `fastboot getvar partition-size:<nama>`. |
| "Your device is corrupt" setelah modifikasi | `vbmeta` tidak cocok. Flash `vbmeta` stok; atau disable verity (risiko keamanan). |
| Sensor mati / MAC berubah acak | `persist` terhapus/ter-flash. Hanya pulih dengan backup asli. |
| IMEI hilang / "No SIM" | `modemst`/`fsg`/`efs` rusak. Butuh backup asli; jangan coba-coba flash dari device lain. |
| Reboot selalu masuk recovery | `misc`/BCB menyimpan perintah lama — `fastboot erase misc` atau flash ulang. |
| Data hilang setelah flash `metadata` | Kunci enkripsi FBE hilang — data tidak bisa dipulihkan. |
| Downgrade firmware ditolak | Anti-rollback (rollback index di `vbmeta`) — firmware lama diblokir permanen. |
| Flash `super` dari region lain | Bootloop / tidak ada sinyal — pakai firmware sesuai model + region. |

---

## 10. Catatan per Vendor

| Vendor | Tool / Partisi Khas | Catatan |
| --- | --- | --- |
| **Google Pixel** | `init_boot` (13+), `fastboot fetch` | Paling bersih untuk belajar; EDL tidak publik. |
| **Qualcomm (umum)** | EDL 9008 + firehose programmer | Satu-satunya jalan pulih dari hard brick. |
| **MediaTek** | SP Flash Tool + scatter file; `preloader`, `nvram`, `nvdata` | Jangan pernah flash `preloader` tanpa backup. |
| **Samsung** | Odin (AP/BL/CP/CSC); `efs`, `param` | Tidak ada fastboot; `efs` wajib backup. |
| **Xiaomi** | fastboot ROM (`flash_all`), `cust`, anti-rollback (ARB) | Cek ARB sebelum downgrade. |

---

## Checklist Aman Sebelum Modding

- [ ] Sudah tahu model, region, dan versi firmware persis?
- [ ] Sudah backup `persist` (dan `modemst*`/`efs`/`nvram` jika bisa)?
- [ ] Sudah tahu device ini A/B atau A-only, dan GKI atau bukan?
- [ ] Image yang di-flash berasal dari firmware **model + region yang sama**?
- [ ] Sudah catat slot aktif sebelum flash?
- [ ] Punya jalan pulih (firmware stok lengkap / EDL / Odin / SP Flash Tool)?
