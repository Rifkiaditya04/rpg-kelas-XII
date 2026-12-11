# KIM12-C02 — Catatan Revisi Minor Terkendali (*Targeted Revision & Closure*) Sub-Batch 1B

**Mata Pelajaran:** Kimia SMA/MA Kelas XII — Kurikulum Merdeka (`tka-kimia`)  
**Cakupan:** 2 butir `MINOR` pada Sub-Batch 1B (`KIM12-C02-M09-Q03` dan `KIM12-C02-M09-Q05`) berdasar [KIM12-C02-academic-review-v1.1.md](file:///d:/Disk%20D/PROJECT%20GAME/Proyek%20Game%20Kelas%20XII/rpg-kelas-XII/Alur%20Kerja%20Proyek/02-BANK-SOAL/Kimia/KIM12-C02-academic-review-v1.1.md)  
**Arsitektur:** Base-Plus-Overlay v1.1 (`canonical-v1.0.json` *immutable* $\to$ `v1.1-revisions.json` $\to$ `canonical-v1.1.json` $\to$ `pool-kimia-KIM12-C02.json`)  
**Tanggal:** 2026-12-09  
**Status Akhir:** **2/2 butir menjadi `PASS`**; seluruh **14/14 butir Sub-Batch 1B** tersinkron dengan validasi **`0 errors, 0 warnings`** — **Sub-Batch 1B CLOSED**.

---

## 1. Rincian Revisi Dua Butir Target

### 1.1 `KIM12-C02-M09-Q03` (`MINOR` $\to$ **`PASS`**)
- **Tetap Dipertahankan:** ID `KIM12-C02-M09-Q03`, kunci **`D`**, konsep inti kompetisi reduksi kation logam vs air, level kognitif **`evaluate` (`C5`)**, rujukan `BS 94 (Tabel 2.2), 98, 100` & `BG 69-70, 106-108`.
- **Perubahan Spesifik:**
  - **Stem:** Menegaskan asumsi larutan berair **netral** (tanpa pengasaman berlebih) serta penyederhanaan **pendekatan termodinamika** yang mengabaikan *overpotensial* kinetik.
  - **Pembahasan:** Menjelaskan secara eksplisit bahwa potensial reduksi air bergantung pada pH—membedakan pendekatan **`−0,414 V` pada pH 7** vs nilai standar **`−0,83 V` pada pH 14** (`[OH⁻] = 1 M`, `Tabel 2.2`)—tanpa mengklaim `−0,83 V` berlaku universal, sekaligus menegaskan pengabaian faktor kinetik/*overpotensial* hidrogen dan mempertahankan validitas tunggal kunci `D` ($\text{Ca}^{2+} = -2{,}87\ \text{V} \ll -0{,}83\ \text{V} < -0{,}414\ \text{V} < \text{Ni}^{2+} = -0{,}25\ \text{V} < \text{Bi}^{3+} = +0{,}30\ \text{V}$).

### 1.2 `KIM12-C02-M09-Q05` (`MINOR` $\to$ **`PASS`**)
- **Tetap Dipertahankan:** ID `KIM12-C02-M09-Q05`, kunci **`B`**, diagram `skema-baterai-li-ion.svg` (`PASS`, tidak diubah), label material elektrode `Grafit (−)` dan `Oksida (+)`, serta level kognitif **`analyze` (`C4`)**.
- **Perubahan Spesifik:**
  - **Pembahasan:** Menambahkan penjelasan eksplisit bahwa selama siklus *discharge* (Mode I) `Grafit (−)` berfungsi sebagai anode (oksidasi $\text{LiC}_6$) dan `Oksida (+)` sebagai katode (reduksi $\text{CoO}_2$), sedangkan saat *charge* (Mode II) arah reaksi berbalik sehingga **peran fungsional anode dan katode ikut bertukar** (`Oksida (+)` bertindak sebagai anode tempat oksidasi $\text{LiCoO}_2$ dan `Grafit (−)` sebagai katode tempat reduksi/interkalasi balik $\text{C}_6$), sementara **identitas material elektrode tetap** (`Grafit` tetap terminal negatif, `Oksida Kobalt` tetap terminal positif).

---

## 2. Verifikasi Integritas, Invariansi, & Status Akhir

- **Baseline `canonical-v1.0.json` (`M07, M08, M09`):** Terverifikasi byte-per-byte **tidak berubah**.
- **12 Butir `PASS` Lainnya (`M07-Q01..Q04`, `M08-Q01..Q05`, `M09-Q01/Q02/Q04`) & 3 SVG & `NB-04`/`NB-05`:** Terverifikasi **tidak berubah**.
- **Sinkronisasi Phase 3 $\leftrightarrow$ Phase 4:** `misi-9-v1.1-revisions.json` $\to$ `misi-9-canonical-v1.1.json` $\to$ `pool-kimia-KIM12-C02.json` tersinkron penuh (`node qa_kimia_sb1b.js`: **`14` butir, `0 errors, 0 warnings`**; `git diff --check` bersih).
- **Status Sub-Batch 1B:** **`CLOSED`** (`14/14 PASS`).
