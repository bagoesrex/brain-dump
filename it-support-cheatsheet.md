# IT Support Professional - Cheat Sheet

## 1. Alur Kerja & Triage Tiket

1. **Terima tiket** → balas pertama cepat (first response), tanya 3 hal: *siapa, apa yang dicoba, sejak kapan*.
2. **Klasifikasi prioritas**: P1 (bisnis berhenti / banyak user) > P2 (satu user terblokir) > P3 (request/permintaan biasa).
3. **Gather info**: screenshot error, pesan error persis (copy-paste), kapan terakhir jalan, ada perubahan apa (update, app baru, ganti password).
4. **Isolasi dulu, baru perbaiki** — cek apakah 1 user atau semua user; beda root cause.
5. **Dokumentasi** langkah yang dicoba + hasilnya; update tiket sebelum close.
6. **Eskalasi** kalau >15–30 menit tanpa kemajuan atau butuh akses admin/server.

- Jangan pernah reset/ wipe sebelum backup data user.
- Jangan bypass kebijakan keamanan (disable antivirus, firewall, MFA) hanya supaya cepat.

## 2. Troubleshooting Windows

| Tools / CMD | Fungsi |
| --- | --- |
| `win + r` → `taskmgr` | Cek proses, startup, performa (CPU/RAM/Disk) |
| `eventvwr.msc` | Event Viewer, cari error waktu kejadian |
| `perfmon /rel` | Reliability Monitor (error harian) |
| `msinfo32` | Info sistem & hardware |
| `devmgmt.msc` | Device Manager, cek driver |
| `services.msc` | Startup/stop service |
| `ncpa.cpl` | Network Connections |
| `appwiz.cpl` | Program & Features |
| `control` | Control Panel |
| `shutdown /r /t 0` | Restart langsung (0 detik) |
| `shutdown /s /t 0` | Matikan langsung |

```cmd
:: Cek sistem & disk
systeminfo
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
chkdsk C: /f /r

:: Proses & service yang bermasalah
tasklist | findstr chrome
taskkill /PID 1234 /F

:: Perbaikan update Windows (jika update selalu gagal)
net stop wuauserv
ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
net start wuauserv
```

- **PC lambat**: cek Disk/CPU di Task Manager (sering 100% karena HDD tua atau update), disable startup tidak penting, cek free space disk, ubah ke SSD jika memungkinkan.
- **Bootloop / layar biru**: catat kode error (mis. `CRITICAL_PROCESS_DIED`), coba SFC/DISM, cek RAM dengan `mdsched.exe`.
- **App crash**: Windows + R → buka app via `appwiz.cpl` repair, atau jalankan ulang setelah reboot. Cek Event Viewer.
- **`sfc` / `DISM`**: jalankan CMD sebagai Administrator.

## 3. Jaringan Dasar (Layered Check)

Urutan cek dari yang paling dekat:

1. **Physical**: kabel lan, lampu port, Wi-Fi nyala?
2. **IP**: `ipconfig /all` — dapat IP `169.254.x.x` = DHCP gagal.
3. **Ping**: `ping 127.0.0.1` → `ping <gateway>` → `ping 8.8.8.8` → `ping google.com`
   - 127.0.0.1 gagal = stack TCP/IP rusak
   - Gateway gagal = masalah LAN/Wi-Fi
   - 8.8.8.8 ok tapi google.com gagal = DNS
4. **Lanjut sesuai layer yang gagal**.

```cmd
ipconfig /all
ipconfig /flushdns
ipconfig /release
ipconfig /renew
ping -t 8.8.8.8
tracert google.com
pathping google.com
nslookup google.com 1.1.1.1
netstat -ano | findstr :443
arp -a
```

```powershell
# Tes port (menggantikan telnet)
Test-NetConnection google.com -Port 443

# Reset jaringan Windows (butuh admin, lalu restart)
netsh winsock reset
netsh int ip reset
```

- `nslookup domain` tanpa server = pakai DNS saat ini; bandingkan dengan `1.1.1.1` untuk tahu DNS lokal bermasalah.
- `ping -t` = terus-menerus (Ctrl+C berhenti). Paket loss <1% wajar di Wi-Fi, tapi >2% patut dicurigai.
- Cek `ipconfig /all` untuk DNS server yang dipakai; ganti sementara ke `1.1.1.1` / `8.8.8.8` untuk uji.
- Wi-Fi lemah: cek RSSI di `netsh wlan show interfaces`, pindah channel atau pakai kabel untuk troubleshooting.

## 4. Printer & Peripheral

| Masalah | Solusi |
| --- | --- |
| Print masuk antrian tapi tidak keluar | Restart Print Spooler (lihat cmd di bawah) |
| Printer offline | Cek Wi-Fi/kabel, power cycle printer, re-add printer |
| Print job nyangkut | Hapus file di `C:\Windows\System32\spool\PRINTERS` |
| Driver bermasalah | Uninstall driver di Device Manager → install ulang dari situs vendor |
| Scan tidak terdeteksi | Cek USB/service scanner, restart, install ulang software vendor |

```cmd
net stop spooler
del /Q /F C:\Windows\System32\spool\PRINTERS\*
net start spooler
```

- Setelah hapus antrian, print test page untuk verifikasi.
- Jangan hapus folder `PRINTERS`, hanya isinya.

## 5. Akun & Active Directory

```powershell
# User & akun (butuh modul ActiveDirectory)
Get-ADUser -Filter * -Properties LockedOut,LastLogonDate | Where-Object LockedOut
Unlock-ADAccount -Identity "nama.user"
Search-ADAccount -LockedOut
Search-ADAccount -AccountExpired
Set-ADAccountPassword -Identity "nama.user" -Reset -NewPassword (Read-Host -AsSecureString "Password baru")
Get-ADComputer -Filter * -Property LastLogonDate | Sort-Object LastLogonDate | Select-Object -First 20
```

```cmd
whoami
whoami /all
gpupdate /force
gpresult /r
gpresult /h %USERPROFILE%\Desktop\gpresult.html
net user
```

- **Akun terkunci**: cek Event Viewer atau AD (sering karena password lama tersimpan di HP/Outlook/RDP).
- **Reset password**: user wajib ganti saat login berikutnya; jangan kirim password via chat/tiket — pakai kanal aman / tatap muka.
- **Group Policy**: `gpresult /r` untuk lihat GPO yang kena ke user/PC.
- **Shared drive tidak bisa diakses**: cek `\\server\share`, izin NTFS vs share, akun/group user, serta mapping drive.
- **Login lemot / gagal**: cek jam BIOS/Windows desync (bisa bikin Kerberos gagal), cek kabel LAN/DNS.

## 6. Remote Support

| Tools | Catatan |
| --- | --- |
| Quick Assist (`quickassist`) | Bawaan Windows 10/11, user harus approve |
| Remote Desktop (`mstsc`) | Butuh RDP diaktifkan & akses jaringan/VPN |
| AnyDesk / TeamViewer / RustDesk | Butuh izin user, cocok untuk home office |
| SSH / PowerShell Remoting | `ssh user@host`, `Enter-PSSession` |
| `\\komputer\C$` | Admin share (butuh hak admin domain/jaringan) |

- Selalu **minta izin** dan jelaskan apa yang dilakukan; jaga privacy data user.
- Saat remote: matikan screen lock sementara (atau minta user tetap di samping), dan tutup sesi setelah selesai.
- Catat tool dan durasi remote di tiket.

## 7. Email & Office

- **Outlook crash/berat**: jalankan `outlook.exe /safe`, cek add-ins, cek ukuran file OST/PST, atau buat profil baru via `control -> Mail (Microsoft Outlook)`.
- **Email tidak sync**: cek kapasitas mailbox, koneksi, password tersimpan (Windows Credential Manager), dan Outlook safe mode.
- **File Excel/Word rusak/lambat**: buka dengan `Open and Repair`, matikan add-in, cek lokasi jaringan/Syncing OneDrive.
- **Fitur halal/wajib**: cek versi Office (365 vs lisensi), sign-in akun kerja di Excel/Word.
- **Teams / Zoom**: bersihkan cache, cek device audio di setting, test kamera/mic; update client.

## 8. Hardware, Disk & Backup

```powershell
# Cek kesehatan disk (PowerShell admin)
Get-PhysicalDisk | Select-Object FriendlyName,MediaType,HealthStatus,OperationalStatus,Size

# Cek RAM
Get-CimInstance Win32_PhysicalMemory | Select-Object Manufacturer,Capacity,Speed
```

| Gejala | Cek |
| --- | --- |
| Disk 100% terus | Task Manager → cek proses; SMART disk (`Get-PhysicalDisk`); ganti SSD |
| PC mati sendiri | Suhu/overheat, kipas, PSU, event log (Kernel-Power 41) |
| RAM bermasalah | `mdsched.exe` Windows Memory Diagnostic |
| File hilang | Cek Recycle Bin, Previous Versions (`Restore previous versions`), backup/OneDrive |

- **Backup 3-2-1**: 3 copy, 2 media berbeda, 1 offsite.
- Sebelum reinstall/format: backup data user, export daftar aplikasi, simpan lisensi/kunci.
- Cek umur baterai laptop dengan `powercfg /batteryreport` (hasil di `battery-report.html`).

## 9. Keamanan & Kebiasaan Profesional

- Pakai **password manager**, aktifkan **MFA** di semua akun kerja.
- **Least privilege**: login harian pakai akun biasa, akun admin hanya saat perlu.
- Waspada phishing: cek domain pengirim, link sebelum klik, laporkan email mencurigakan — jangan diteruskan.
- Jangan kirim/kredensial lewat chat atau email; reset lewat kanal resmi.
- Simpan **BitLocker recovery key** di tempat resmi; jangan di HP pribadi admin.
- Patch rutin: Windows Update, browser, aplikasi. `winget upgrade --all` untuk update massal.
- Buat catatan perubahan (change log) untuk setiap konfigurasi server/perangkat.
- Gunakan naming convention dan dokumentasi asset; label semua kabel & device.

## 10. Soft Skills Singkat

- **Jelaskan dengan bahasa user**, bukan istilah teknis (mis. "DNS" → "buku telepon internet").
- **Beri estimasi** waktu dan kabari kalau tertunda.
- **Jangan menyalahkan user**; fokus ke solusi.
- **Close loop**: konfirmasi user bisa kerja lagi sebelum tutup tiket, lalu minta feedback.
- Saat user panik: tenangkan dulu, baru minta langkah konkret.
