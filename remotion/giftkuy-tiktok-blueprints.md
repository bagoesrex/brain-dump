# GiftKuy.id — TikTok Safe Zones & Prompt Blueprints

Referensi spesifik untuk memproduksi video demo produk **`giftkuy.id`** (*Interactive Digital Gift Studio*) di TikTok (`1080×1920`, 9:16).

---

## 1. Peta Safe Zone TikTok (`1080×1920`)

Berdasarkan template resmi TikTok In-Feed (diskalakan 1.5× dari kanvas template `720×1280` ke `1080×1920`):

```text
+------------------------------------------+ y = 0
|        TOP BAR (Tab For You/Following)   | 240 px (aman lintas Reels/Shorts: 288 px)
+----+--------------------------------+----+ y = 240
|    |                                |    |
|120 |   ZONA UTAMA AMAN (840 x 600)  |120 |  <- Taruh Hook, Headline, Harga, Logo di sini
| px |   x: 120..960, y: 240..840     | px |
|    |                                |    |
+----+-----------------------+--------+----+ y = 840
|    |                       | KOLOM  |    |
|120 |  ZONA BAWAH AMAN      | TOMBOL |300 |  <- Like, Comment, Bookmark, Share, Sound Disc
| px |  (660 x 420)          | KANAN  | px |     (hindari teks/CTA di x > 780 saat y > 840)
|    |  x: 120..780          |        |    |
+----+-----------------------+--------+----+ y = 1260
|                                          |
|   CAPTION, USERNAME, SOUND MARQUEE       | 660 px (caption panjang/anchor bisa makan hingga 812–1014 px!)
|   (y: 1260..1920)                        |
+------------------------------------------+ y = 1920
```

| Zona | Nilai Pixel (`1080×1920`) | Aturan Penempatan Konten GiftKuy |
| --- | --- | --- |
| **Top Margin** | `240 px` (`288 px` jika cross-post Reels/Shorts) | Jangan taruh badge "giftkuy.id" atau judul di atas `y = 240`. |
| **Bottom Margin** | `660 px` (`y: 1260..1920`); jika caption > 2 baris / anchor bisa makan `820–1014 px` | Background/kertas kraft boleh penuh sampai bawah, tapi **teks & CTA wajib berhenti di `y <= 1220` (atau `y <= 1100` jika memakai caption panjang/anchor)**. |
| **Left & Right Margin** | `120 px` tiap sisi | Hindari elemen terpotong layar HP lengkung/rounded corner. |
| **Right Button Rail** | `300 px` dari kanan mulai `y = 840` ke bawah | Geser posisi UI mockup / kartu polaroid sedikit ke kiri (`x: 120..780`) atau taruh di atas `y = 840`. |
| **Cross-Platform Box** | `x: 120..780`, `y: 288..1248` | Satu kotak paling aman untuk TikTok, IG Reels, dan YouTube Shorts sekaligus. |

---

## 2. Terjemahan Identitas Visual `giftkuy.id` ke Motion

Gunakan konstanta & *keyword* berikut di setiap prompt agar video konsisten dengan tampilan website `giftkuy.id`:

| Aspek Brand | Detail Produk Asli (`giftkuy.id`) | Keyword Prompting & Nilai Visual |
| --- | --- | --- |
| **Tagline & Core Story** | *"Hadiah digital yang bisa dirasakan, bukan cuma dibaca."* Kontras dengan chat ucapan yang cepat tenggelam. | `Warm tactile digital gift`, `Problem-swap narrative` (chat dingin tenggelam → ritual surat personal). |
| **Palet Warna** | Kertas kraft hangat, krim kertas surat, merah segel lilin/pita, marigold emas, tinta cokelat gelap. | `bgPaper: "#F6EFE4"`, `kraft: "#DFC9A6"`, `waxRed: "#B9322C"`, `inkDark: "#2A1F1A"`, `marigold: "#E5A032"`. |
| **Tipografi** | Editorial serif hangat (headline miring di kata kunci seperti *istimewa*, *bermakna*, *tersenyum*) + sans bersih untuk UI. | `Editorial serif (Playfair Display / Newsreader) italic accent` + `Clean geometric sans (Plus Jakarta Sans / Inter)`. |
| **Aset & Objek Ikonik** | Kotak kado kraft berpita merah, amplop segel lilin merah, lipatan surat kraft, polaroid ganda berpita merah, kaset retro & vinyl, kue ultah, perangko pos, kunci marigold. | `Cut-paper tactile style`, `3-layer parallax`, `soft paper grain overlay`, `warm drop shadow`. |
| **Alur Produk (Anatomi)** | 1) Ritual Membuka (ketuk segel lilin) → 2) Surat Berhalaman → 3) Polaroid + Catatan Belakang + Lagu → 4) Link Privat (`giftkuy.id/untuk-nadia`) & Live Preview tanpa login. | `4-step interactive flow`, `tactile tap anticipation`, `2.5D polaroid flip`, `live URL preview`. |

---

## 3. Tiga Blueprint Prompt Siap Pakai

### Blueprint A (15 Detik / 450 Frames @30fps) — "Chat Tenggelam vs GiftKuy"
**Format:** *Problem-Swap & Split View* (Paling kuat untuk fyp/awareness cepat).

```text
Buatkan video TikTok Remotion (1080x1920, 30fps, 450 frames / 15 detik) untuk giftkuy.id.

KONSEP & PALET:
- Estetika Warm Tactile Cut-Paper: latar krim kertas #F6EFE4 dengan subtle paper grain, aksen merah segel lilin #B9322C, kertas kraft #DFC9A6, teks tinta #2A1F1A.
- Konten & CTA wajib di dalam TikTok safe zone (x: 120..780, y: 260..1220).

TIMELINE & MOTION (BPM 110, potong per frasa):
1. [0-75f / 0-2.5s] HOOK (Cold Open langsung terbaca di Frame 0):
   - Tampilkan gelembung chat abu-abu biasa bertumpuk cepat (stagger 4f): "HBD ya semoga panjang umur sehat selalu..." lalu 3 notif grup acak menimpa dan membuat chat ucapan bergeser turun & memudar (focus pull blur).
   - Headline besar di zona atas (y=300): "Ucapan tulus kok cuma lewat di chat?" (Word Punch-In 5f easeOutCubic).

2. [75-120f / 2.5-4s] MATCH CUT SWAP:
   - Whip-pan/swipe cepat dari bawah dengan efek light leak hangat; gelembung chat berubah (match cut) menjadi amplop kertas kraft bersegel lilin merah bertuliskan "Untuk Nadia — Ketuk untuk Buka".
   - Teks editorial serif: "Buat kado yang bisa *dirasakan.*" (kata "dirasakan" italic warna #B9322C + highlight draw).

3. [120-330f / 4-11s] RITUAL & PAYOFF:
   - Frame 130: kursor/indikator jari mengetuk segel lilin (anticipation scale 1 -> 0.90 selama 3f, lalu pop spring damping:10 stiffness:220 + ripple).
   - Frame 160-240: Lipatan surat editorial terbuka (Line Mask Rise untuk 2 baris pesan hangat) + slow dolly push-in (1.0 -> 1.06).
   - Frame 240-330: Dua bingkai Polaroid masuk membentuk busur (arc motion) dengan 2.5D flip memperlihatkan catatan kecil, ditemani piringan vinyl kecil berputar linear di sudut kiri bawah zona aman (x=180, y=1080) dengan equalizer 4 bar.

4. [330-450f / 11-15s] RESOLVE & CTA (Hold panjang):
   - Tampil pil URL personal: "giftkuy.id/untuk-nadia" dengan animasi ketik cepat (typewriter) untuk kata "nadia".
   - Headline penutup: "Coba live preview gratis, tanpa login." + badge "giftkuy.id" (snappy spring damping:200). Tahan diam 35 frames terakhir.

GUARDRAILS:
- Constants-first di atas file (COLORS, TIMING, COPY).
- Dilarang CSS transition/@keyframes/setTimeout. Gunakan scale/translate/rotate inline dan extrapolate clamp.
```

---

### Blueprint B (20 Detik / 600 Frames @30fps) — "Ritual Buka Kado (POV Penerima)"
**Format:** *Tactile Unboxing & Emotional Pacing* (Cocok untuk momen Ulang Tahun, Anniversary, LDR).

```text
Buatkan komponen Remotion (1080x1920, 30fps, 600 frames / 20 detik) bertema POV membuka hadiah digital giftkuy.id.

MOTION LANGUAGE:
- Personality: Warm & Tactile-Editorial (gabungan Smooth Editorial spring damping:200 stiffness:120 untuk surat/foto + Tactile Pop damping:12 stiffness:180 untuk segel & perangko).
- 3-Layer Depth Parallax: background kertas kraft + pola titik halus (0.2x), midground amplop/surat (0.6x), foreground perangko pos & kelopak bunga poppy (1.2x).
- Safe Zone: seluruh teks dan elemen interaktif di x:120..780, y:260..1220.

TIMELINE:
1. [0-90f / 0-3s] HOOK:
   - Frame 0 langsung menampilkan kotak kado kraft berpita merah di tengah atas (y=460) + teks atas: "POV: Kamu dikirimin 1 link rahasia." (Line Mask Rise).
   - Tangan/cursor mengetuk tutup kotak (anticipation 3f) → kotak membuka dengan spring pop.

2. [90-240f / 3-8s] LAYER 1 — RITUAL SEGEL LILIN:
   - Amplop kraft dengan segel lilin merah muncul (damping:14).
   - Label step di atas: "01 · Ketuk segel perlahan".
   - Saat segel diketuk di frame 150, segel pecah/terbuka → light leak overlay hangat 16f.

3. [240-420f / 8-14s] LAYER 2 — SURAT BERHALAMAN & SOUNDTRACK:
   - Label: "02 · Surat & lagu pilihan".
   - Lembaran surat kertas krem muncul dengan blur-in focus pull; 3 baris kalimat muncul staggered per baris (delay 8f).
   - Audio wave / kaset retro kecil berputar di kiri atas kartu surat, menandakan lagu pengiring aktif.

4. [420-525f / 14-17.5s] LAYER 3 — POLAROID FLIP:
   - Label: "03 · Balik kenangan".
   - Kartu polaroid berputar 2.5D (rotateY 0deg -> 180deg) menampilkan foto kenangan di depan dan tulisan tangan tanggal di belakang.

5. [525-600f / 17.5-20s] CTA:
   - Link privat muncul: "giftkuy.id/untuk-[nama]" + "Bikin versimu sekarang di giftkuy.id". Hold 30 frames terakhir.

ATURAN KODE:
- Gunakan <TransitionSeries> untuk perpindahan antar scene (tanpa layout="none" pada TransitionSeries.Sequence).
- Panggil useCurrentFrame() di sub-komponen terkecil agar modular.
```

---

### Blueprint C (25 Detik / 750 Frames @30fps) — "3 Langkah Live Preview + 6 Momen"
**Format:** *Build Order SaaS UI Demo* (Fokus menunjukkan kemudahan kustomisasi tanpa skill desain).

```text
Buatkan video Remotion demo UI produk (1080x1920, 30fps, 750 frames / 25 detik) untuk alur kerja giftkuy.id.

MOTION LANGUAGE:
- Personality: Corporate-Warm (Snappy UI spring damping:200 stiffness:260 untuk panel UI, overshoot ringan untuk tag momen).
- Teknik demo: Build Order (1 langkah per beat) + Signal Zoom ke input nama penerima.
- Safe Zone TikTok: letakkan mockup UI di x:140..780, y:300..1200 agar tidak tertabrak tombol kanan TikTok.

TIMELINE:
1. [0-90f / 0-3s] HOOK:
   - Headline cepat (Word Punch-In): "Bikin kado web pribadi." → cut → "Cuma 3 langkah."
   - Tampilkan preview card kosong bertuliskan "Kado untuk ___" di tengah.

2. [90-300f / 3-10s] LANGKAH 1 — LIVE PREVIEW REAL-TIME:
   - Signal Zoom masuk (scale 1.0 -> 1.18, Ease-In-Out) ke kolom input "Kado untuk:".
   - Animasi Typewriter mengetik nama "Nadia" (frame 120..165).
   - Secara real-time (Build Order), kartu preview di bawahnya langsung berubah teks menjadi "Untuk Nadia" dan URL berubah menjadi "giftkuy.id/untuk-nadia" dengan badge "Live preview · Tanpa login" (stagger 4f).

3. [300-510f / 10-17s] LANGKAH 2 — PILIH MOMEN (CAROUSEL KINETIK):
   - Pull-back kamera ke skala 1.0.
   - Tampilkan tag kategori yang berganti cepat tiap 25 frames (3D Flip / Word Stagger) dengan ikon cut-paper sederhana:
     "Ulang Tahun" (kue lilin) → "Anniversary" (bunga poppy) → "LDR & Rindu" (perangko) → "Wisuda & Sahabat" (kaset & polaroid) → "Keluarga".

4. [510-645f / 17-21.5s] LANGKAH 3 — KONFIRMASI WA & KIRIM LINK:
   - Tunjukkan 3 step checklist muncul berurutan (stagger 10f):
     1. Isi template & lagu → 2. Cek live preview → 3. Konfirmasi WA & bagikan 1 link privat.

5. [645-750f / 21.5-25s] RESOLVE & CTA:
   - Fokus penuh ke tombol CTA merah #B9322C "Coba Buka Kado Preview" dengan kursor klik + ripple effect.
   - Teks: "giftkuy.id — Cek preview dulu sebelum dibagikan." Hold diam 40 frames di akhir.

ATURAN TEKNIS:
- Semua warna, durasi scene, dan teks dideklarasikan sebagai konstanta di bagian atas.
- Gunakan inline scale/translate/rotate dan clamp pada semua interpolate().
```

---

## Checklist Cepat Sebelum Prompting ke AI

- [ ] Sudah menentukan durasi dalam **detik + frame** (mis. `20s = 600f @30fps`)?
- [ ] Sudah mengunci **1 Motion Personality** agar tidak campur aduk?
- [ ] Sudah meletakkan **Hook di Frame 0–90** tanpa layar hitam/fade lambat?
- [ ] Sudah memaksa posisi teks & CTA berada di dalam **`x: 120..780, y: 240..1220`**?
- [ ] Sudah menyertakan larangan `CSS transition`, `@keyframes`, dan `setTimeout`?
