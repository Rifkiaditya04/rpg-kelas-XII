# Project Log 112 — Kimia Kelas XII: Mission & Assessment Allocation (Tahap 2)

**Tanggal:** 2026-12-08  
**Mata Pelajaran:** Kimia SMA/MA Kelas XII — Kurikulum Merdeka (`tka-kimia`)  
**Repository / Branch:** `Rifkiaditya04/rpg-kelas-XII` / `visual-refresh`  
**Tahap:** Tahap 2 — *Mission & Assessment Allocation* (Pondasi Baru Lintas Mata Pelajaran v1.1)  
**Status Akhir:** Rancangan alokasi selesai — **STOP** menunggu persetujuan pengguna sebelum memasuki Tahap Produksi.

---

## 1. Tujuan Tahap

Menyusun arsitektur alokasi misi dan asesmen Kimia Kelas XII yang merepresentasikan seluruh cakupan 4 bab Buku Siswa (BS), seluruh subbab (termasuk `Subbab E` Bab III), dan seluruh **31 Tujuan Pembelajaran (TP)** Buku Panduan Guru (BG) secara akademis **tanpa kuota artifisial**, memisahkan domain battle vs kinerja non-battle, memetakan kebutuhan aset visual berdasarkan mekanisme aktif Matematika, serta mengikat pagar produksi dari seluruh errata terverifikasi pada Tahap 1B.

---

## 2. Dokumen Sumber yang Digunakan

1. Dokumen pondasi otoritatif: `00-PONDASI-BARU-LINTAS-MATA-PELAJARAN.md`, `00-MASTER-CONTROL-v1.1.md`, `00-MASTER-CONTROL.md`, `SOP-PRODUKSI-BANK-SOAL-BATCH-v2.0.md`, `decisions/009-content-source-and-copyright-safe-pipeline.md`.
2. Enam dokumen Kimia Tahap 1 & 1B (`KIM12-whole-book-source-inventory-v1.1.md`, `KIM12-C01` s.d. `KIM12-C04-master-source-map.md`, `KIM12-targeted-source-and-errata-verification-v1.1.md`) serta `110-...` dan `111-...` (keduanya tidak diubah).
3. Pemeriksaan *read-only* mekanisme visual Matematika pada:
   - `prototype/academic-ascension-rpg-v1.html` (`L1122–1159`, `L1674–1685`, `L2180–2188`, `L2436–2441`, `L2782–2812`)
   - `phase-3/world-2-matematika-chapter-1-misi-3-canonical-v1.1.json`
   - `phase-4-pools/matematika/pool-matematika-MAT12-C01.json`
   - `prototype/assets/matematika/ch1/bandul-redaman-deret.svg` (serta konfirmasi pola serupa di `prototype/assets/fisika/ch1..ch4/`).

---

## 3. Proses Analisis & Keputusan Alokasi

- **Cakupan TP & Subbab:** Seluruh **31 TP** (14 Bab I, 6 Bab II, 5 Bab III, 6 Bab IV) dan seluruh subbab BS (`A–E` Bab I–III, `A–G` Bab IV) berhasil ditelusuri dan dialokasikan.
- **Rancangan Misi Kandidat:** Terbentuk **15 misi kandidat** (`KIM12-C01-M01` s.d. `KIM12-C04-M15`) secara organik berdasarkan kepadatan materi dan kesatuan konsep:
  - Bab I (*Larutan & Koloid*, 14 TP): `6` misi battle (`M01–M06`) + `3` paket kinerja non-battle (`NB-01` s.d. `NB-03`).
  - Bab II (*Elektrokimia*, 6 TP): `3` misi battle (`M07–M09`) + `2` paket non-battle (`NB-04` s.d. `NB-05`).
  - Bab III (*Gugus Fungsi dalam Senyawa Karbon*, 5 TP): `3` misi battle (`M10–M12`) + `1` paket non-battle (`NB-06`). **`Subbab E` (`BS 135–138`) dijaga eksplisit pada misi `KIM12-C03-M12` (`TP 3.05`).**
  - Bab IV (*Makromolekul Organik*, 6 TP): `3` misi battle (`M13–M15`) + `1` paket non-battle (`NB-07`).
- **Prinsip Tanpa Kuota & Bloom:** Tidak ditetapkan kuota butir tetap per misi/bab; rentang estimasi awal (`3–6` butir per misi) diturunkan dari kedalaman materi. Label Bloom `C1–C5` disesuaikan dengan tuntutan kognitif riil MCQ, sedangkan `C6` (pembuatan produk koloid, perakitan sel, perancangan sistem pengelolaan limbah plastik, proyek diet) dan praktik lab basah dialokasikan ke jalur **Non-Battle** (`NB-01` s.d. `NB-07`).

---

## 4. Hasil Pemeriksaan Battle/Non-Battle & Kebutuhan Visual

- **Pemisahan Keselamatan & Kinerja:** Praktikum titrasi (`TP 1.07`), pembuatan produk koloid (`TP 1.14`), perakitan sel Volta & demo elektrolisis (`TP 2.03`), serta aktivitas berbahan berisiko (`Aktivitas 3.7` metanol/$\text{H}_2\text{SO}_4$ pekat/diklorometana, reagen `BG 131`, uji karbohidrat/protein pekat `Pengayaan 2–3`) dipisahkan ke jalur **Non-Battle** dengan aturan keselamatan eksplisit.
- **Mekanisme Visual Matematika (`Read-Only`):** Renderer `prototype/academic-ascension-rpg-v1.html` merender objek `media` (`{ type: "image", src, alt, caption }`) di `#battle-question-media` secara terpisah di bawah teks soal, mengambil file dari `assets/${q.media.src}` (`prototype/assets/<mapel>/ch<N>/*.svg`), memiliki aturan responsif mobile (`max-height: 160px` pada `<= 768px`), dan fallback `.quiz-media-fallback` berbasis `media.alt` via `img.onerror`. Tidak diperlukan perubahan renderer/runtime.
- **Kebutuhan SVG Kimia:** Diidentifikasi **9–10 aset SVG fungsional** lintas `ch1` s.d. `ch4` (kurva titrasi, diagram fasa $P–T$, diagram submikroskopik elektrolit, skema sel Volta/elektrolisis dengan sumber DC `+`/`-`, opsional baterai Li-ion, struktur skeletal IUPAC, skema reaksi gugus fungsi, diagram monomer–unit ulang polimer, arsitektur rantai polimer, fragmen biopolimer).

---

## 5. Temuan, Batasan, & Daftar Berkas

- **Batasan Wajib:** Hukum Faraday kuantitatif elektrolisis ($W = \frac{eIt}{F}$, $96.500\ \text{C mol}^{-1}$) **tidak** dimasukkan sebagai cakupan buku; seluruh 20 catatan errata/ambiguitas (`E-01` s.d. `E-20`) dari `KIM12-targeted-source-and-errata-verification-v1.1.md` diikat sebagai pagar produksi.
- **File Dibuat:**
  1. `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-mission-and-assessment-allocation-v1.1.md`
  2. `Alur Kerja Proyek/PROJECT LOG/112-Kimia-Mission-and-Assessment-Allocation.md`
- **File Tidak Tersentuh:** `00-MASTER-CONTROL-v1.1.md`, `110-...`, `111-...`, dokumen mapel lain, kode runtime/renderer, maupun tiga protected reports di `missions/`.

---

## 6. Rekomendasi Tahap Berikutnya

Menunggu persetujuan pengguna atas rancangan 15 misi kandidat, 7 paket non-battle, peta kebutuhan 9–10 aset SVG, serta 5 poin keputusan terbuka pada Seksi 8 dokumen alokasi (suasana basa redoks `M07`, batas `Pengayaan` Bab IV pada `M15`, batas isomer pada `M10`, dan opsi pemecahan `M02` bila kepadatan soal menuntut). Setelah disetujui, direkomendasikan produksi **Batch 1 (Sub-Batch 1A: Bab I `M01–M06`, lalu Sub-Batch 1B: Bab II `M07–M09`)** diikuti **Batch 2 (Sub-Batch 2A: Bab III `M10–M12`, lalu Sub-Batch 2B: Bab IV `M13–M15`)**.
