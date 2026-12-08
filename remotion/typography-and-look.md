# Kinetic Typography, Lighting & Tactile Look Keywords

Kamus *keyword* animasi teks (*kinetic typography*), warna perseptual OKLCH, pencahayaan, serta tekstur *cut-paper / kraft* yang cocok untuk konten modern dan estetika `giftkuy.id`.

## 1. Aturan Emas Kinetic Typography (Khusus Layar HP)

1. **Cuts over Tweens:** Untuk hook cepat, mengganti kata secara tegas di pergantian beat (*hard cut* + *punch-in* 4–5 frame) jauh lebih terbaca daripada *crossfade* yang membuat dua kata bertumpuk buram.
2. **Satu Fokus per Beat:** Maksimal 1–4 kata per *shot* di hook TikTok. Jangan animasikan dua blok teks berjauhan di saat bersamaan.
3. **Rule of Last-Word Hold:** Kata atau frasa terakhir dalam rangkaian kinetik ditahan **2× hingga 4× lebih lama** agar pesan utama menancap.
4. **Ukuran & Tracking Mobile (`1080×1920`):**
   - Display Hook: `76–112px`, `lineHeight: 1.05–1.15`, `letterSpacing: -0.02em`.
   - Subheadline / Label UI: `40–54px`, `lineHeight: 1.25–1.35`.
   - Body Surat (di dalam mockup): `28–36px`, `lineHeight: 1.5`.

---

## 2. Kamus Teknik Animasi Teks (Remotion Ready)

| Keyword Prompt | Cara Kerja (CSS / Remotion) | Nuansa & Kapan Dipakai |
| --- | --- | --- |
| **Line Mask Rise** | Parent `overflow: hidden`; child bergerak `translate: "0 110%" -> "0 0%"` dengan `Ease-Out Expo`. | Paling bersih, mewah, standar editorial & judul produk. |
| **Word Punch-In** | Skala masuk cepat `1.35 -> 1.0` (atau `0.33 -> 1.0`) dalam `5f` (`Easing.out(Easing.cubic)`), lalu *slow push* `1 + frame * 0.002`. | Hook TikTok bertempo cepat, penekanan kata per ketukan. |
| **Word Stagger Reveal** | Pecah kalimat per kata, bungkus `<Sequence from={i * 4} layout="none">`, tiap kata `spring()` naik `24px` + fade. | Tagline 4–6 kata yang mengalir hangat dan ritmis. |
| **Liquid Clip-Path Wipe** | `clipPath: inset(0 100% 0 0)` dianimasikan ke `inset(0 0% 0 0)`. | Mengungkap teks atau URL tanpa menggeser posisi huruf. |
| **Blur-In (Focus Pull)** | `filter: blur(12px) -> blur(0px)` + `opacity: 0 -> 1` selama `12–15f`. | Kalimat puitis, transisi masuk ke halaman surat atau kenangan. |
| **Typewriter + Blink Cursor** | `text.slice(0, visibleCount)` + blok kursor berkedip tiap `6–8f`. | Meniru pengetikan nama penerima di input `giftkuy.id/untuk-...`. |
| **3D Flip / RotateX** | `transform: "perspective(800px) rotateX(75deg -> 0deg)"` (atau CSS `rotate: "x 75deg -> 0deg"` + `perspective: 800`) dengan `transformOrigin: "bottom"`. | Penggantian kata dinamis (*carousel*: "Ulang Tahun" → "Anniversary" → "Wisuda"). |
| **Marker Highlight / Underline Draw** | Kotak warna aksen di belakang teks dengan `scaleX: 0 -> 1` (`transformOrigin: "left"`) atau SVG `strokeDashoffset`. | Menyorot 1 kata kunci penting di tengah kalimat surat. |
| **Variable Font Weight Morph** | Interpolasi `fontVariationSettings: '"wght" 300' -> '"wght" 800'` (khusus *variable font*). | Memberi penekanan kata tanpa mengubah ukuran atau posisi layout. |
| **Scramble / Cipher Reveal** | Mengacak karakter awal dengan PRNG deterministik (`random(seed)` dari `remotion`), lalu mengunci huruf satu per satu. | Efek *tech/reveal* misterius sebelum link personal muncul. |

> **Performa & Layout Inline:** Saat memecah kalimat per kata/karakter di Remotion, gunakan `<span style={{ display: "inline-block" }}>` dan wajib tambahkan `layout="none"` pada `<Sequence>` agar kata tidak pecah menjadi baris terpisah. Untuk kalimat panjang (> 40 karakter), animasikan per kata atau per baris agar preview Studio tidak berat.

---

## 3. Kamus Warna, Tekstur & Pencahayaan

### Warna & Gradien (OKLCH, Bukan sRGB Polos)
- **Aturan Palet:** Batasi ke **1 warna utama + 1 aksen + 2–3 netral bernuansa hangat/dingin** (hindari abu-abu mati `#808080`; campur sedikit warna kertas/krem atau biru malam).
- **Interpolasi Warna:** Saat memprompt gradien atau perubahan warna latar, minta LLM menggunakan ruang warna `oklch` (`linear-gradient(in oklch, ...)` atau `interpolateColors`) agar transisi warna tidak melewati titik tengah abu-abu kusam.
- **Tactile Paper Gradient:** Latar terasa lebih mahal jika berupa *radial mesh gradient* lembut + tekstur noise halus `3–5%` opacity (mencegah *color banding* saat kompresi MP4 TikTok).

### Keyword Tekstur, Cahaya & Kedalaman (`@remotion/effects`)

Remotion memiliki paket `@remotion/effects` yang bisa dipasang langsung ke `<Img>`, `<CanvasImage>`, `<Video>`, atau ke `<HtmlInCanvas>` yang membungkus elemen HTML:

| Keyword Visual | Fungsi `@remotion/effects` / Teknik | Efek yang Dihasilkan |
| --- | --- | --- |
| **Kraft / Paper Grain** | `paper()` atau `noise()` + overlay SVG turbulence `opacity: 0.04`. | Memberi tekstur serat kertas fisik pada latar krem dan menghindari kompresi flat. |
| **Tactile Cut-Paper Edge** | `tear()` atau `roughenEdges()` + `dropShadow()`. | Membuat tepi kertas surat atau stiker terlihat seperti guntingan/sobekan kertas nyata. |
| **Warm Vignette** | `vignette()` | Menggelapkan sudut layar secara halus agar mata terkunci ke amplop/HP di tengah. |
| **Nostalgic Light Leak** | `lightLeak()` (bagus di `<TransitionSeries.Overlay>`) | Kilatan cahaya hangat amber/merah di antara cut foto polaroid. |
| **Depth of Field / Selective Focus** | `blur()` / `regionBlur()` | Memburamkan elemen latar atau chat lama saat fokus berpindah ke kado. |
| **3D Page Turn** | `pageTurn()` (memerlukan WebGPU renderer) | Efek membalik halaman surat fisik secara realistis. |
| **Soft Studio Shadow** | `dropShadow()` / berlapis CSS `boxShadow` halus (`0 20px 50px rgba(45,25,15,0.14)`). | Memisahkan kartu surat, segel lilin, dan polaroid dari permukaan meja/kertas. |

### Urutan Grading Warna (Jika Memakai Post-Processing)
Selalu terapkan urutan: **Exposure/Brightness → Contrast → Saturation/Vibrance → Split-Tone** (mis. shadow hangat cokelat tua + highlight krem keemasan) → **Vignette**.

---

## Contoh Snippet: Word Punch-In + Highlight Draw (Inline Style)

```tsx
const frame = useCurrentFrame();

const punchScale = interpolate(frame, [0, 5], [1.32, 1], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
  easing: Easing.out(Easing.cubic),
});

const highlightScaleX = interpolate(frame, [6, 18], [0, 1], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
  easing: Easing.bezier(0.16, 1, 0.3, 1),
});
```
