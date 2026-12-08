# Remotion Prompting Playbook

Panduan menyusun prompt untuk menghasilkan komponen video Remotion yang sinematik, deterministik, dan aman di layar TikTok (9:16).

## Formula Prompt 6 Bagian

Agar LLM tidak menghasilkan animasi linear generik atau layout yang tertutup UI TikTok, susun prompt dengan urutan berikut:

| Bagian | Isi yang Harus Ada | Contoh Singkat |
| --- | --- | --- |
| **1. Brief & Mood** | Jenis video, produk, durasi total, 1 *Motion Personality* (`Playful` / `Premium` / `Corporate` / `Energetic`). | `Video demo produk 20s (600f @30fps) untuk giftkuy.id, mood Warm & Tactile-Premium.` |
| **2. Canvas & Safe Zone** | Resolusi, FPS, dan batas margin elemen penting. | `1080x1920 (9:16), 30fps. Konten teks & CTA wajib di dalam x:120..780, y:240..1260.` |
| **3. Motion Language** | 1 keluarga *easing*, durasi dasar, gaya transisi, dan ritme *stagger*. | `Spring snappy {damping: 200, stiffness: 260} untuk UI, hard cut antar-scene.` |
| **4. Constants-First** | Instruksikan AI menaruh semua teks, warna, timing detik/frame di konstanta paling atas. | `Deklarasikan THEME, TIMING_SEC, dan COPY sebagai konstanta di atas file.` |
| **5. Beat Sheet / Scene** | Urutan scene per rentang detik/frame dengan 1 aksi *hero* per scene. | `0-2.5s Hook chat; 2.5-9s Ritual segel; 9-16s Polaroid flip; 16-20s CTA.` |
| **6. Guardrails** | Larangan teknis Remotion agar kode langsung valid dan tidak *flicker*. | `Hanya useCurrentFrame() + interpolate/spring. Dilarang CSS transition/setTimeout.` |

---

## Template Prompt Induk (Siap Pakai)

```text
Buatkan komponen Remotion TypeScript untuk video TikTok demo produk [NAMA_PRODUK].

SPESIFIKASI KANVAS:
- Resolusi: 1080x1920 (9:16), FPS: 30, Durasi: [X] detik ([X*30] frames).
- TikTok Safe Zone: semua teks, logo, dan UI kunci wajib berada di dalam area aman (margin atas 240px, bawah 660px, kiri 120px, kanan 300px untuk area bawah y>=840).

MOTION LANGUAGE:
- Personality: [Premium / Playful / Energetic / Corporate].
- Gunakan constants-first: deklarasikan COLORS, TIMING, dan COPY di bagian atas file.
- Animasi fisik: gunakan spring({ frame, fps, config }) untuk objek UI/produk dan interpolate() dengan Easing.bezier() + extrapolateLeft/Right: "clamp" untuk fade/mask.
- Terapkan Motion Hierarchy: 1 elemen Hero per shot, elemen Support masuk staggered (delay 3-5 frames), background hanya ambient drift pelan.
- Sisipkan hold discipline minimal 12-18 frames diam agar teks terbaca.

STRUKTUR TIMELINE:
- Scene 1 (0s - 2.5s): [Hook visual + 1 kalimat pendek]
- Scene 2 (2.5s - ...): [...]

ATURAN TEKNIS REMOTION:
- Wajib gunakan useCurrentFrame() dan useVideoConfig() di komponen terkecil yang membutuhkan.
- Gunakan properti CSS terpisah (`scale`, `translate`, `rotate`) untuk animasi 2D daripada string `transform`. Khusus rotasi 3D (`rotateX`/`rotateY`), gunakan `transform: "perspective(800px) rotateY(...)"` atau sintaks `rotate: "y 180deg"`.
- DILARANG menggunakan CSS transition, @keyframes, kelas animasi Tailwind, atau setTimeout/setInterval.
- Untuk teks inline per kata/huruf di dalam <Sequence>, wajib gunakan layout="none".
- Untuk transisi antar scene di <TransitionSeries>, JANGAN beri layout="none" pada <TransitionSeries.Sequence>.
```

---

## Wajib vs Dilarang di Remotion

| Aspek | Wajib / Disarankan | Dilarang / Hindari | Alasan Teknis |
| --- | --- | --- | --- |
| **Driver Animasi** | `useCurrentFrame()` + `interpolate()` / `spring()` | CSS `transition`, `@keyframes`, Tailwind `animate-*` | Remotion merender frame secara acak/paralel; animasi berbasis waktu browser tidak sinkron. |
| **Timer** | Hitung frame dari `frame` & `fps` | `setTimeout`, `setInterval`, `requestAnimationFrame` | Menyebabkan *flicker* dan hasil render non-deterministik. |
| **Clamping** | `{ extrapolateLeft: "clamp", extrapolateRight: "clamp" }` | `interpolate()` tanpa *clamp* | Nilai bisa tembus < 0 atau > 1 dan merusak `opacity` / `scale`. |
| **Transform CSS** | `scale`, `translate`, `rotate` inline di `style` (2D); `transform: "perspective(...) rotateX/Y(...)"` untuk 3D | String `transform` untuk 2D atau properti fiktif `rotateX`/`rotateY` | Properti terpisah lebih mudah diedit di Studio; `rotateX`/`rotateY` bukan properti CSS standalone yang valid. |
| **Performa Render** | Panggil `useCurrentFrame()` di komponen daun (*leaf*) | Panggil `useCurrentFrame()` di root lalu oper ke seluruh tree | Mencegah re-render komponen statis di setiap frame. |
| **Aset Lokal** | `staticFile("images/seal.webp")` + `<Img>` / `<CanvasImage>` | Path relatif `./assets/...` atau `<img>` biasa | `<img>` HTML standar bisa terpotong sebelum aset selesai dimuat saat render headless. |
| **Sequence Teks** | `<Sequence layout="none">` untuk kata/huruf inline | `<Sequence>` default (`<div>` block) | Mencegah setiap kata turun menjadi baris baru (*block layout*). |
| **TransitionSeries** | `<TransitionSeries.Sequence>` tanpa `layout="none"` | `<TransitionSeries.Sequence layout="none">` | Deprecated dan error di Remotion v5; scene transisi harus *absolutely positioned*. |

---

## Checklist Direction Sebelum Render Final

Sebelum render MP4 penuh, cek hasil render *still frame* di 3 titik tiap scene (awal masuk, puncak diam/*settled*, dan keluar):

```bash
npx remotion still CompositionId out/check-hook.png --frame=15
npx remotion still CompositionId out/check-mid.png --frame=120
npx remotion still CompositionId out/check-cta.png --frame=540
```

1. **Aturan 1 Fokus:** Apakah di satu frame cuma ada 1 hal utama yang bergerak? Jika 2+ teks & UI bergerak bersamaan, beri jarak *stagger*.
2. **Keterbacaan Mobile:** Apakah teks masih terbaca dalam sekali lirik pada lebar layar HP? (Minimal `42–56px` untuk body/caption, `72–110px` untuk hook di kanvas `1080×1920`).
3. **Hold Discipline:** Apakah teks berhenti diam minimal `0.4–0.8 detik` (`12–24 frames`) sebelum cut?
4. **TikTok Overlay Check:** Apakah headline, tombol CTA, dan stiker tidak tertimpa tab atas (`0..240px`), caption bawah (`1260..1920px`), atau kolom tombol kanan (`x>780, y>840`)?
5. **Konsistensi Personality:** Tidak mencampur gaya `Energetic` (bounce ekstrem) dan `Premium` (lambat lembut) dalam satu video tanpa alasan dramatik.

---

## Referensi Lanjutan di Folder Ini

- [motion-physics-keywords.md](./motion-physics-keywords.md) — Kamus *keyword* `spring()`, *easing*, *stagger*, kamera, & `@remotion/noise`.
- [video-editing-pacing.md](./video-editing-pacing.md) — Istilah editing, BPM-to-frame, retensi TikTok, & `<TransitionSeries>`.
- [typography-and-look.md](./typography-and-look.md) — *Kinetic typography*, warna OKLCH, pencahayaan, & `@remotion/effects`.
- [giftkuy-tiktok-blueprints.md](./giftkuy-tiktok-blueprints.md) — Safe zone `1080×1920`, aset `giftkuy.id`, & 3 blueprint prompt siap pakai.
