# Video Editing, Pacing & TikTok Retention Keywords

Kamus istilah *video editing*, tempo musik (*beat-sync*), struktur retensi TikTok, dan cara menerjemahkannya ke timeline kode Remotion (`<Series>`, `<TransitionSeries>`, `<Sequence>`).

## 1. Formula Beat-Sync (BPM ke Frame)

Jangan memotong adegan di detik acak jika memakai musik latar. Hitung panjang ketukan dalam frame:

```ts
const framesPerBeat = (60 / bpm) * fps;
```

**Tabel Referensi Cepat (@30fps):**

| Tempo Musik | 1 Beat (Quarter) | ½ Beat (Eighth-Grid) | 1 Bar (4 Beats) | Cocok Untuk |
| --- | --- | --- | --- | --- |
| **90 BPM (Warm / Lo-fi)** | `20f` (`0.67s`) | `10f` | `80f` (`2.67s`) | Story emosional, surat, kenangan LDR/Anniversary. |
| **110 BPM (Upbeat Indie)** | `16.36f` (`0.55s`) | `8.18f` | `65.45f` (`2.18s`) | Demo produk lifestyle yang ceria & ringan (`giftkuy.id`). |
| **120 BPM (Pop / SaaS)** | `15f` (`0.50s`) | `7.5f` | `60f` (`2.00s`) | Showcase fitur cepat, hook enerjik. |
| **128 BPM (Hype / Electronic)** | `14.06f` (`0.47s`) | `7.03f` | `56.25f` (`1.88s`) | Montage cepat, drop visual di awal/klimaks. |

**Aturan Emas Beat-Sync:**
- Potong adegan per **frasa (2, 4, atau 8 beats)**, bukan di setiap ketukan tunggal—memotong tiap 1 beat membuat penonton cepat lelah.
- Gunakan **eighth-grid (½ beat)** hanya untuk aksen mikro (mis. cap perangko menempel atau teks penekanan muncul).
- Bulatkan titik potong **secara kumulatif** (`Math.round(beatIndex * framesPerBeat)`), jangan bulatkan `framesPerBeat` di awal agar tidak *drift* di detik ke-20.

---

## 2. Struktur Arc & Retensi TikTok

Video TikTok tidak boleh punya tempo datar. Gunakan pola **Tension → Release**:

```text
[0-3s] HOOK / COLD OPEN  →  [3-9s] DEVELOP / DEMO  →  [9-15s] CLIMAX / PAYOFF  →  [15-20s] RESOLVE / CTA
  (Cut cepat, kontras)      (Tempo makin rapat)       (Momen "wow" terbesar)      (Hold tenang, jelas)
```

| Fase | Panjang Shot | Tujuan | Keyword Prompt |
| --- | --- | --- | --- |
| **Hook (0–3s / 0–90f)** | `18–35f` per beat | Hentikan scroll di frame pertama. Jangan mulai dari layar hitam/fade-in! | `Cold open`, `Immediate focal subject`, `Problem contrast hook`. |
| **Develop (Build-up)** | Makin memendek (`45f → 30f → 20f`) | Bangun rasa penasaran lewat ritme yang makin rapat. | `Accelerating cut rhythm`, `Build order`, `Progressive reveal`. |
| **Climax (Payoff)** | `30–45f` + aksen cepat | Tunjukkan hasil akhir paling emosional/keren tepat di *drop* musik. | `Hero payoff`, `Match cut reveal`, `Speed ramp impact`. |
| **Resolve (CTA)** | `60–90f` (Hold panjang) | Beri ruang bernapas untuk baca URL/brand sebelum video *loop*. | `Clean end card`, `Long hold`, `Seamless loop back to frame 0`. |

> **Tips Cover TikTok:** Jika tidak mengunggah thumbnail khusus, TikTok sering mengambil frame awal sebagai cover. Pastikan **Frame 0–5** sudah menampilkan subjek utama + judul besar di dalam zona aman (bukan transisi kosong).

---

## 3. Kamus Cut & Transition Keywords

Default editing profesional adalah **Hard Cut (90%)**. Gunakan transisi lain hanya jika ada motivasi visual atau arah gerak.

| Keyword | Arti & Efek | Kapan Dipakai | Kode / Trik di Remotion |
| --- | --- | --- | --- |
| **Hard Cut** | Potong langsung tanpa efek overlap. | Pergantian beat cepat, antar scene kontras. | `<Series>` / `<TransitionSeries.Sequence>` tanpa `<Transition>`. |
| **Cut on Action** | Memotong tepat di puncak gerakan (saat objek masih bergerak). | Membuat sambungan dua shot terasa tak terlihat. | Potong saat kartu mencapai kecepatan maksimum (`frame` tengah spring), lanjutkan arah gerak di scene berikutnya. |
| **Match Cut** | Dua shot dihubungkan oleh bentuk, posisi, atau warna objek yang sama. | "Klik tombol / ketuk segel" → langsung berubah jadi layar berikutnya. | Elemen A di akhir Scene 1 dan elemen B di awal Scene 2 berbagi koordinat & ukuran awal yang sama. |
| **Whip Pan** | Kamera menyapu super cepat ke samping dengan blur kuat. | Transisi energi tinggi dari "masalah" ke "solusi". | `slide({ direction: 'from-right' })` berdurasi `8–12f` + `blur()` / `motionBlur`. |
| **J-Cut (Audio Leads)** | Suara adegan berikutnya masuk duluan `4–12f` sebelum gambarnya berganti. | Menarik perhatian penonton sebelum cut visual terjadi. | `<Audio from={cutFrame - 8}>` untuk SFX kertas/ketukan sebelum Scene baru. |
| **L-Cut (Audio Trails)** | Suara/musik adegan sebelumnya terus mengalir `12–24f` masuk ke adegan baru. | Menghaluskan pergantian dari demo ke CTA penutup. | Biarkan `<Audio>` scene A melewati batas durasi visualnya. |
| **Light Leak / Flash Overlay** | Kilatan cahaya hangat di atas titik potong tanpa memendekkan durasi. | Nuansa nostalgia, kado romantis, foto polaroid. | `<TransitionSeries.Overlay durationInFrames={18}>` berisi efek cahaya. |
| **Crossfade / Dissolve** | Dua gambar saling memudar. | **Hanya** untuk tanda waktu berlalu atau transisi tenang (hindari di *kinetic type* cepat karena membuat dua teks bertumpuk buram). | `<TransitionSeries.Transition presentation={fade()} />`. |

---

## 4. Keyword Demo Produk & SaaS UI

Screen recording mentah di HP hampir selalu gagal karena teks terlalu kecil dan kursor bergerak tanpa fokus. Gunakan teknik *rebuilt/directed UI* berikut:

| Keyword | Konsep | Kenapa Efektif di TikTok |
| --- | --- | --- |
| **Split View (Before vs After)** | Layar dibagi atas-bawah (di 9:16) atau *swap* cepat: cara lama yang membosankan vs produk kita. | Penonton langsung paham nilai produk dalam < 2 detik (mis. chat WA panjang tenggelam vs amplop GiftKuy). |
| **Signal Zoom / Punch-In** | Tampilkan UI utuh sebentar (`~20–30f`), lalu *zoom* halus ke satu tombol/input kunci. | Menjaga teks UI tetap terbaca besar di layar smartphone tanpa membuat mata bingung. |
| **Focus Pull (Depth Isolation)** | Elemen latar di-`blur(6px)` dan di-dim `opacity: 0.4`, hanya satu kartu/tombol yang tajam. | Memaksa mata penonton mendarat tepat di titik yang diinginkan. |
| **Build Order** | Komponen UI dirakit satu per satu sesuai urutan user memakai fitur (Input nama → Preview berubah → Buka kado). | Mengubah fitur statis menjadi cerita sebab-akibat. |
| **Cursor Glide & Click Ripple** | Kursor meluncur dengan *ease-in-out*, berhenti `4f`, mengecil `scale 0.85` (klik) + lingkaran *ripple* membesar dan memudar. | Memberi tanda interaksi yang jelas pada video tanpa suara (*mute autoplay*). |
| **Speed Ramp (Time-Remap)** | Gerak cepat `100%+` menuju momen penting, melambat ke `25%` tepat di titik klimaks, lalu snap kembali ke `100%`. | Memberi bobot dramatis pada momen pembukaan atau *impact*. |

---

## 5. Pemetaan Istilah NLE ke Komponen Remotion

```tsx
import { TransitionSeries, springTiming } from "@remotion/transitions";
import { slide } from "@remotion/transitions/slide";
import { fade } from "@remotion/transitions/fade";

// Contoh: 2 scene dengan transisi spring yang tidak terpotong di ujung
<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={75}>
    <HookScene />
  </TransitionSeries.Sequence>
  <TransitionSeries.Transition
    presentation={slide({ direction: "from-bottom" })}
    timing={springTiming({
      config: { damping: 200 },
      durationInFrames: 18,
      durationRestThreshold: 0.001,
    })}
  />
  <TransitionSeries.Sequence durationInFrames={120}>
    <ProductRevealScene />
  </TransitionSeries.Sequence>
</TransitionSeries>
```

> **Catatan Durasi `<TransitionSeries>`:** Transisi memendekkan total durasi video sebesar `durationInFrames` milik transisi (karena dua scene berjalan bersamaan saat transisi). Jika total durasi harus persis `600 frames`, kompensasikan pada durasi masing-masing scene atau gunakan `<TransitionSeries.Overlay>` yang tidak memotong durasi.
