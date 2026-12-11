# Project Log 116 — Kimia Kelas XII: Produksi Sub-Batch 2B (Bab IV: Makromolekul Organik)

**Tanggal:** 2026-12-09  
**Mata Pelajaran:** Kimia SMA/MA Kelas XII — Kurikulum Merdeka (`tka-kimia`)  
**Repository / Branch:** `Rifkiaditya04/rpg-kelas-XII` / `visual-refresh`  
**Tahap:** Tahap 3 — Produksi Sub-Batch 2B (`KIM12-C04-M13` s.d. `KIM12-C04-M15`)  
**Landasan:** Pondasi Baru Lintas Mata Pelajaran v1.1 (`Base-Plus-Overlay v1.1`, *Decision 009* clean-room authoring, tanpa kuota artifisial)  
**Status Akhir:** Produksi & QA terintegrasi Sub-Batch 2B **SELESAI** — **STOP** menunggu pemeriksaan akademis independen serta evaluasi pengguna.

---

## 1. Cakupan Produksi Sub-Batch 2B (`KIM12-C04`)

Seluruh 3 misi Bab IV (*Makromolekul Organik*) sesuai `KIM12-mission-and-assessment-allocation-v1.1.md` telah diproduksi dengan arsitektur **Base-Plus-Overlay v1.1** (`canonical-v1.0.json` $\to$ `v1.1-revisions.json` $\to$ `canonical-v1.1.json`), disinkronkan penuh ke Phase 4 pool `pool-kimia-KIM12-C04.json`, disertai **3 aset SVG fungsional** dan paket asesmen kinerja Non-Battle `KIM12-C04-non-battle-assessments-v1.1.md`.

| Misi | Slug Phase 3 | Topik Kompetensi (`Subbab`) | Jml Butir | Alasan Kecukupan Jumlah Butir | Distribusi Bloom | Kunci | Media SVG | TP Terliput | Rujukan Cetak BS / BG |
|---|---|---|---:|---|---|---|---:|---|---|
| `KIM12-C04-M13` | `world-6-kimia-chapter-4-misi-13` | Monomer–Unit Ulang, Polimerisasi Adisi vs Kondensasi, & Klasifikasi (`Subbab A–C`) | `5` | Mengukur pembedaan monomer tak jenuh vs unit ulang jenuh PTFE (beratom `F`), perhitungan derajat polimerisasi `n` polistirena (`156.000/104 = 1.500`), neraca massa kondensasi poliamida + `H₂O` vs adisi, deduksi monomer poliester alifatik dari unit ulang, serta klasifikasi multi-kriteria (anorganik polisiloksan, semisintetik, kopolimer SBR). | `C2: 2, C3: 2, C4: 1` | `B, C, D, A, B` | `2` ref | `TP 4.01, TP 4.02, TP 4.03, TP 4.04` | `BS 147–155, 158, 160, 162` / `BG 136–139, 144–152` |
| `KIM12-C04-M14` | `world-6-kimia-chapter-4-misi-14` | Arsitektur Rantai, Sifat Termal, Plastik Komersial, & Lingkungan (`Subbab D–E`) | `4` | Mengukur analisis arsitektur rantai linier (`HDPE`) vs bercabang (`LDPE`) vs ikatan silang (`Bakelit`), pembedaan termoplastik–termoset–elastomer, aplikasi & risiko halogen kode resin `1–7`, serta evaluasi kritis (`C5`) kebijakan kantong *biodegradable*/*photodegradable* di TPA tertimbun + 3R. | `C2: 1, C3: 1, C4: 1, C5: 1` | `D, A, C, B` | `1` ref | `TP 4.02, TP 4.04, TP 4.05` | `BS 155–166` / `BG 139–141, 151–156` |
| `KIM12-C04-M15` | `world-6-kimia-chapter-4-misi-15` | Polimer Alam & Biopolimer Organik (`Subbab F–G`) | `4` | Menegaskan batas lipida sebagai biomolekul **non-polimer**, menganalisis orientasi ikatan `1,4-α` (pati) vs `1,4-β` (selulosa), identifikasi ikatan peptida (`–C(=O)–NH–`) & mekanisme denaturasi protein pada dipeptida, serta identifikasi nukleotida **DNA** (`deoksiribosa + Timin`) vs **RNA** (`ribosa + Urasil`) tanpa materi pengayaan. | `C2: 1, C3: 1, C4: 2` | `C, D, A, B` | `2` ref | `TP 4.04, TP 4.06` | `BS 167–175` / `BG 142–143, 156, 168` |
| **Total** | **3 Misi (9 JSON Phase 3)** | **3 Kompetensi (`KIM12-C04-A/B/C`)** | **`13`** | **Tanpa kuota seragam; meliput seluruh cakupan inti** | **`C2: 4, C3: 4, C4: 4, C5: 1`** | **`A:3, B:4, C:3, D:3`** | **`5` ref (`3` file)** | **6/6 TP Bab IV (`A–G`)** | **Terlacak penuh** |

---

## 2. Kepatuhan Batasan Materi, Pagar Errata, & Keselamatan

- **Pengecualian Materi Pengayaan (`Pengayaan 1–3`, `BS 176–185`):** Sesuai keputusan alokasi yang disetujui, materi pengayaan (*Anemia Sel Sabit*, *Uji Karbohidrat Molisch/Benedict/Barfoed/Bial/Seliwanoff/Iodin*, dan *Uji Protein Biuret/Ninhidrin*) tidak dimasukkan ke dalam soal reguler `M13–M15`.
- **Penegakan Pagar Errata Bab IV (`E-05`, `E-06`, `E-20`):**
  1. **`E-05` (`BS Gbr 4.14(b), hlm. 162`):** `M13-Q01` dan Panel A `monomer-unit-ulang-polimer.svg` menggambar unit ulang PTFE tersusun penuh atas atom fluor (`–[–CF₂–CF₂–]ₙ–`), tidak mengulangi gambar keliru beratom `H`.
  2. **`E-06` (`BG 152`):** `M14-Q01` dan `arsitektur-rantai-polimer.svg` menegaskan bahwa `LDPE` dan `HDPE` keduanya adalah polimer **polietilena** (monomer etena), bukan polipropilena.
  3. **`E-20` (`BS 167, 175; BG 136, 162–163`):** `M15-Q01` menegaskan lipida/lemak bukan polimer (`BS 167`); `M15-Q04` dan Fragmen II `fragmen-biopolimer.svg` memisahkan secara tegas basa **DNA** (`A, T, G, C`, deoksiribosa) vs **RNA** (`A, U, G, C`, ribosa); rujukan metadata memakai penomoran subbab resmi BS (`Subbab A–G`, **Bab IV**).
- **Pemisahan Non-Battle & Keselamatan (`KIM12-NB-07`):** Kompetensi audit kode plastik `1–7` rumah tangga, perancangan sistem pengelolaan sampah terpilah, proyek diet makromolekul harian (`BS 173`), serta larangan pembakaran plastik (`PVC`/`PTFE`) dan larangan praktikum mandiri reagen berbahaya `Pengayaan 2–3` ditempatkan di [KIM12-C04-non-battle-assessments-v1.1.md](file:///d:/Disk%20D/PROJECT%20GAME/Proyek%20Game%20Kelas%20XII/rpg-kelas-XII/Alur%20Kerja%20Proyek/02-BANK-SOAL/Kimia/KIM12-C04-non-battle-assessments-v1.1.md).

---

## 3. Aset Visual SVG & Paket Non-Battle

- **Aset SVG Baru (`prototype/assets/kimia/ch4/`):**
  1. `monomer-unit-ulang-polimer.svg` (`M13-Q01, M13-Q03`) — Panel A (fragmen jenuh PTFE beratom `F` + sorotan unit ulang `[–CF₂–CF₂–]ₙ`) & Panel B (skema kondensasi poliamida pelepasan `[OH] + [H] → H₂O`).
  2. `arsitektur-rantai-polimer.svg` (`M14-Q01`) — Perbandingan 3 arsitektur: Polimer I (`Linier rapat / HDPE polietilena`), Polimer II (`Bercabang renggang / LDPE polietilena`), Polimer III (`Ikatan silang kovalen 3D / Bakelit–Melamin`).
  3. `fragmen-biopolimer.svg` (`M15-Q03, M15-Q04`) — Fragmen I (dipeptida glisilalanina dengan sorotan `Ikatan X` peptida `–C(=O)–NH–`) & Fragmen II (unit monomer nukleotida DNA: `PO₄³⁻` + `Deoksiribosa [2′-H]` + `Timin (T)`).
- **Paket Non-Battle ([KIM12-C04-non-battle-assessments-v1.1.md](file:///d:/Disk%20D/PROJECT%20GAME/Proyek%20Game%20Kelas%20XII/rpg-kelas-XII/Alur%20Kerja%20Proyek/02-BANK-SOAL/Kimia/KIM12-C04-non-battle-assessments-v1.1.md)):** `KIM12-NB-07` (`TP 4.05`, `TP 4.06`).

---

## 4. Hasil QA Terintegrasi & Status Berkas / Git

- **Distribusi Tingkat Kesulitan (`13` Butir):** `easy = 4`, `medium = 8`, `hard = 1`.
- **QA Sub-Batch 2B (`node qa_kimia_sb2b.js`):** **LULUS (`0` errors, `0` warnings)** — `13` butir unik, seluruh `v1.0`, `v1.1-revisions`, `canonical-v1.1`, dan Phase 4 `pool-kimia-KIM12-C04.json` sinkron penuh; `6/6 TP` Bab IV terliput; nol kebocoran materi `Pengayaan 1–3`; `3` aset SVG tervalidasi.
- **Berkas Baru Sub-Batch 2B:**
  - `phase-3/world-6-kimia-chapter-4-misi-{13,14,15}-{canonical-v1.0,v1.1-revisions,canonical-v1.1}.json` (9 berkas)
  - `phase-4-pools/kimia/pool-kimia-KIM12-C04.json` (1 berkas)
  - `prototype/assets/kimia/ch4/monomer-unit-ulang-polimer.svg`, `arsitektur-rantai-polimer.svg`, `fragmen-biopolimer.svg` (3 berkas)
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C04-non-battle-assessments-v1.1.md` (1 berkas)
  - `Alur Kerja Proyek/PROJECT LOG/116-Kimia-Sub-Batch-2B-Production.md` (1 berkas — log ini)
- **Berkas Batch Sebelumnya & Dilindungi Tetap Utuh:** seluruh berkas Sub-Batch 1A (`CLOSED`), Sub-Batch 1B (`CLOSED`), Sub-Batch 2A (`CLOSED`), Log `110–114`, runtime `prototype/academic-ascension-rpg-v1.html`, dan tiga laporan terlindungi `missions/*.json`.
- **Status Git:** Tanpa `git add`, `commit`, `push`, `reset`, `restore`, maupun `clean`; seluruh artefak Sub-Batch 2B berstatus `untracked` pada branch `visual-refresh`.

---

## 5. Titik Berhenti Wajib

Produksi **Sub-Batch 2B (Bab IV: Makromolekul Organik — `M13–M15`)** selesai dan berhenti di sini menunggu **pemeriksaan akademis independen terarah** atas `M13–M15` serta evaluasi pengguna.

---

## 6. Penutupan Resmi Sub-Batch 2B (2026-12-11)

- **Hasil Pemeriksaan Akademis Independen ([KIM12-C04-academic-review-v1.1.md](file:///d:/Disk%20D/PROJECT%20GAME/Proyek%20Game%20Kelas%20XII/rpg-kelas-XII/Alur%20Kerja%20Proyek/02-BANK-SOAL/Kimia/KIM12-C04-academic-review-v1.1.md)):**
  - Dari **13 butir soal battle** (`M13: 5`, `M14: 4`, `M15: 4`): **`13/13 PASS`**, `0 MINOR`, `0 REVISION_REQUIRED`, `0 HOLD` (tanpa temuan revisi).
  - **Cakupan:** **6/6 TP Bab IV** (`TP 4.01–4.06`) dan **7/7 Subbab inti BS (`A–G`, hlm. `145–175`)** terukur penuh (bebas kebocoran materi `Pengayaan 1–3`).
  - **Distribusi Bloom & Kesulitan Terverifikasi:** `C2 = 4`, `C3 = 4`, `C4 = 4`, `C5 = 1`; `easy = 4`, `medium = 8`, `hard = 1`; kunci `A:3, B:4, C:3, D:3`.
  - **Integritas & Media:** Phase 3 (`canonical-v1.0.json`, `v1.1-revisions.json`, `canonical-v1.1.json`) $\leftrightarrow$ Phase 4 (`pool-kimia-KIM12-C04.json`) sinkron `13/13` (`errs=0`); ketiga aset SVG (`monomer-unit-ulang-polimer.svg`, `arsitektur-rantai-polimer.svg`, `fragmen-biopolimer.svg`) berstatus **`PASS`**; paket Non-Battle `KIM12-NB-07` berstatus **`PASS`**.
- **Pembaruan Dokumentasi Penutupan:**
  - `Alur Kerja Proyek/00-MASTER-CONTROL-v1.1.md` diperbarui pada **Seksi 37**; seluruh berkas produksi Sub-Batch 2B, Sub-Batch 1A–2A, dan laporan audit dipertahankan utuh.
- **Status Akhir Sub-Batch 2B:** **`CLOSED` (`13/13 PASS`)** — menuntaskan seluruh 4 sub-batch Kimia Kelas XII (**67 butir / 15 misi / 31 TP / `4` pool Phase 4: `1A 26/26 PASS`, `1B CLOSED (14)`, `2A CLOSED (14)`, `2B CLOSED (13)`**). Berhenti menunggu arahan pengguna.
