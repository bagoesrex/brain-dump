# Motion Physics & Camera Keywords

Kamus *keyword* animasi fisik, *easing*, *stagger*, dan pergerakan kamera yang dipahami LLM saat menulis kode Remotion (`spring()`, `interpolate()`, `Easing`).

## 1. Motion Personality (Pilih Satu per Video)

Gunakan nama *personality* ini di dalam prompt untuk mengunci karakter gerak secara keseluruhan:

| Keyword | Durasi Standar | Karakteristik Easing / Spring | Overshoot | Cocok Untuk |
| --- | --- | --- | --- | --- |
| **Premium / Editorial** | `350–600ms` (`11–18f` @30fps) | `cubic-bezier(0.4, 0, 0.2, 1)` atau `damping: 200` | `0%` | Brand surat/kado elegan, showcase produk tenang (`giftkuy.id` surat & polaroid). |
| **Playful / Tactile** | `150–300ms` (`5–9f` @30fps) | `ease-out-back` / `cubic-bezier(0.34, 1.56, 0.64, 1)` | `10–20%` | Stiker, cap perangko, reaksi tombol, kado melompat. |
| **Corporate / Clean UI** | `200–400ms` (`6–12f` @30fps) | `cubic-bezier(0.2, 0, 0, 1)` | `0–3%` | Demo UI *live preview*, input nama, kartu fitur. |
| **Energetic / Hype** | `100–250ms` (`3–8f` @30fps) | `ease-out-expo` / `damping: 8, stiffness: 240` | `15–30%` | Hook TikTok 3 detik pertama, *kinetic typography* cepat. |

---

## 2. Preset `spring()` Remotion

Di Remotion, `spring({ frame, fps, config })` mengatur akselerasi fisik otomatis dari `0` ke `1`. Sebutkan *keyword* dan angkanya di prompt agar AI tidak memakai default yang terlalu membal.

| Keyword Prompt | Config Remotion | Rasa Gerakan | Pemakaian Ideal |
| --- | --- | --- | --- |
| **Snappy UI / No-Bounce** | `{ damping: 200, stiffness: 280, mass: 0.8 }` | Cepat, presisi, berhenti bersih tanpa pantulan. | Modal, kartu UI, *live preview* URL, teks judul. |
| **Smooth Editorial** | `{ damping: 200, stiffness: 120, mass: 1.2 }` | Halus, berwibawa, pelan saat mendarat. | Transisi halaman surat, foto polaroid masuk frame. |
| **Tactile Pop / Overshoot** | `{ damping: 12, stiffness: 180, mass: 0.8 }` | Membesar sedikit melewati target lalu kembali. | Ikon kado muncul, segel lilin terbuka, badge CTA. |
| **Elastic Stamp / Bouncy** | `{ damping: 8, stiffness: 220, mass: 0.6 }` | Pantulan terasa kenyal seperti stempel atau karet. | Cap perangko/stiker, notif chat masuk. |
| **Heavy Settle** | `{ damping: 24, stiffness: 110, mass: 1.6 }` | Terasa berat dan padat saat jatuh. | Kotak kado jatuh ke meja, kartu tebal. |

**Parameter Penting untuk Prompting:**
- Di dalam `config`: `overshootClamping: true` — Memaksa spring berhenti tepat di nilai akhir (`1`) tanpa membal lewat batas (wajib untuk *progress bar* atau `opacity`).
- Di level atas `spring({ frame, fps, config, delay, durationRestThreshold })`:
  - `durationRestThreshold: 0.001` — Mencegah animasi terpotong mendadak di akhir (penting pada `springTiming()` di `<TransitionSeries>`).
  - `delay: i * 4` — Memberi efek *stagger* antar elemen tanpa harus menghitung `frame - i * 4` secara manual.

---

## 3. Kamus Easing Curves (`Easing.bezier`)

Gunakan saat gerak harus terkunci persis ke durasi frame tertentu (`interpolate(frame, [0, 15], [0, 1], { easing, extrapolateLeft: "clamp", extrapolateRight: "clamp" })`).

| Keyword | Kode Remotion | Fungsi & Kapan Dipakai |
| --- | --- | --- |
| **Ease-Out Expo (Snappy Land)** | `Easing.bezier(0.16, 1, 0.3, 1)` | Elemen masuk cepat lalu mengerem sangat halus; standar emas *headline* & UI. |
| **Ease-Out Cubic (Punchy)** | `Easing.out(Easing.cubic)` | Lebih cepat selesai di layar 30fps dibanding *expo*; bagus untuk *word punch* 5–8 frame. |
| **Ease-In Expo (Fast Exit)** | `Easing.bezier(0.7, 0, 0.84, 0)` | Elemen keluar layar dengan akselerasi cepat tanpa gerak mundur awal. |
| **Ease-In Back (Anticipation Exit)** | `Easing.bezier(0.36, 0, 0.66, -0.56)` | Elemen mundur sedikit (antisipasi) sebelum melesat keluar layar (`Easing.in(Easing.back())`). |
| **Ease-In-Out Cubic (Camera Move)** | `Easing.bezier(0.65, 0, 0.35, 1)` | Posisi berpindah di dalam layar atau gerakan kamera *push-in / pan*. |
| **Overshoot Back (Branded Pop)** | `Easing.bezier(0.34, 1.56, 0.64, 1)` | Efek pop dengan *overshoot* ~15% tanpa perlu menghitung `spring()`. |
| **Linear Loop Only** | `Easing.linear` | **Hanya** untuk rotasi piringan hitam/vinyl, *marquee* teks berjalan, atau *progress bar* audio. |

---

## 4. Keyword Fisik & 12 Prinsip Animasi untuk UI/Produk

Masukkan istilah berikut ke prompt agar animasi terasa "bernyawa", bukan sekadar geser koordinat:

| Keyword | Mekanisme di Kode | Contoh Visual |
| --- | --- | --- |
| **Anticipation (Antisipasi)** | Gerakan kecil berlawanan `2–4 frames` (`60–120ms`) sebelum aksi utama. | Segel lilin mengecil `scale: 1 -> 0.92` selama `3f` sebelum *pop* terbuka `1.08 -> 1`. |
| **Overshoot & Settle** | Melewati target `5–15%` lalu kembali ke titik istirahat. | Kartu polaroid membesar ke `1.06` lalu duduk tenang di `1.0`. |
| **Follow-Through & Overlap** | Elemen anak mendarat `2–4 frames` lebih lambat dari induknya. | Amplop berhenti dulu di tengah, pita & bayangannya menyusul `3f` kemudian. |
| **Secondary Motion** | Reaksi kecil elemen sekitar saat objek utama bergerak. | Saat kado mendarat, bayangan di bawah mengecil/gelap dan partikel bunga bergoyang. |
| **Arc Motion (Gerak Melengkung)** | Menggerakkan `translateX` dan `translateY` dengan kurva *easing* berbeda (atau `Math.sin`). | Kartu polaroid terbang masuk sambil berputar tipis `-6deg -> 2deg` membentuk busur. |
| **Staggered Cascade** | Elemen daftar/grid muncul berurutan dengan selisih `2–3 frames` (`40–80ms`). | 3 gelembung chat atau 4 ikon momen muncul satu per satu, total selesai `< 24f` (`0.8s`). |
| **The 1/3 Rule** | Jangan geser elemen > 1/3 lebar/tinggi layar tanpa perubahan `scale`/`opacity`, dan maksimal 1/3 elemen bergerak bersamaan. | Menghindari kesan "slide PowerPoint/template". |
| **Continuous Drift / Float** | Gerak melayang pelan setelah masuk agar frame tidak terasa mati (*dead freeze*). | `1 + frame * 0.002` untuk *slow push*, atau `@remotion/noise` `noise2D(seed, idx, frame * 0.02)`. |

---

## 5. Keyword Pergerakan Kamera (2D, 2.5D & Depth)

Aturan utama: **satu arah kamera per shot** (jangan gabungkan *push-in + pan + rotate* sekaligus).

| Keyword Kamera | Implementasi Remotion | Efek Psikologis |
| --- | --- | --- |
| **Slow Dolly Push-In** | Wrapper kanvas di-`scale` dari `1.0 -> 1.08` selama `45–90f` (`Ease-In-Out`). | Membangun keintiman & fokus ke detail (mis. saat membaca surat). |
| **Dolly Pull-Back (Reveal)** | `scale` dari `1.25 -> 1.0` saat cut masuk, menyingkap konteks penuh. | Menunjukkan fitur kecil ternyata bagian dari satu HP/halaman utuh. |
| **Camera Pan / Whip Pan** | `translateX` cepat lintas scene + *motion blur* / `zoomBlur()`. | Perpindahan energi tinggi antar 2 adegan berbeda (mis. dari chat ke GiftKuy). |
| **3-Layer Depth Parallax** | Pisahkan Z-layer dengan kecepatan gerak berbeda: Background `0.2x`, Midground `0.6x`, Foreground `1.2x` (+ blur tipis). | Membuat aset 2D datar (kertas kraft, perangko, polaroid) terasa berdimensi ruang. |
| **2.5D Perspective Tilt** | `transform: "perspective(1000px) rotateX(...) rotateY(...)"` (`-8deg` ke `+8deg`) dengan `transformStyle: "preserve-3d"`. | Memutar kartu polaroid bolak-balik atau memiringkan mockup HP agar terlihat mahal. |
| **Organic Handheld / Micro-Jitter** | `@remotion/noise` `noise2D('x', 0, frame * 0.02) * 6` (px). | Memberi nuansa hangat/organik; jaga pengali waktu `<= 0.05` agar tidak bergetar kasar. |

---

## Contoh Snippet: Anticipation + Spring + Float

```tsx
const frame = useCurrentFrame();
const { fps } = useVideoConfig();

// 1. Anticipation dip di frame 0..4 (1.0 -> 0.92)
const dip = interpolate(frame, [0, 4], [1, 0.92], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});

// 2. Pop spring mulai frame 4
const pop = spring({
  frame: Math.max(0, frame - 4),
  fps,
  config: { damping: 11, stiffness: 200, mass: 0.7 },
});

// 3. Ambient float pelan setelah mendarat
const floatY = Math.sin(frame * 0.06) * 4;
```
