# Project Log 113 — Kimia Kelas XII: Produksi Sub-Batch 1A (Bab I: Larutan dan Koloid)

**Tanggal:** 2026-12-08  
**Mata Pelajaran:** Kimia SMA/MA Kelas XII — Kurikulum Merdeka (`tka-kimia`)  
**Repository / Branch:** `Rifkiaditya04/rpg-kelas-XII` / `visual-refresh`  
**Tahap:** Tahap 3 — Produksi Sub-Batch 1A (`KIM12-C01-M01` s.d. `KIM12-C01-M06`)  
**Landasan:** Pondasi Baru Lintas Mata Pelajaran v1.1 (`Base-Plus-Overlay v1.1`, *Decision 009* clean-room authoring, tanpa kuota artifisial)  
**Status Akhir:** Produksi & QA terintegrasi Sub-Batch 1A **SELESAI** — **STOP** sebelum Bab II / Sub-Batch 1B untuk evaluasi dan persetujuan pengguna.

---

## 1. Cakupan Produksi Sub-Batch 1A (`KIM12-C01`)

Seluruh 6 misi kandidat Bab I (*Larutan dan Koloid*) pada `KIM12-mission-and-assessment-allocation-v1.1.md` telah diproduksi menggunakan mekanisme **Base-Plus-Overlay v1.1** (`canonical-v1.0.json` → `v1.1-revisions.json` → `canonical-v1.1.json`) dan disinkronkan penuh ke Phase 4 pool `pool-kimia-KIM12-C01.json`, beserta paket rubrik Non-Battle dan 2 aset SVG fungsional.

| Misi | Slug Phase 3 | Topik Kompetensi | Jumlah Butir | Distribusi Bloom Terverifikasi | Kunci Jawaban | Media SVG | TP Terliput |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| `KIM12-C01-M01` | `world-6-kimia-chapter-1-misi-1` | Teori Asam-Basa & Asam/Basa Kuat | `4` | `C2`: 1, `C3`: 2, `C4`: 1 | `B, D, A, C` | `0` | `TP 1.01, TP 1.02` |
| `KIM12-C01-M02` | `world-6-kimia-chapter-1-misi-2` | Asam/Basa Lemah, Hidrolisis Garam & Penyangga | `6` | `C2`: 1, `C3`: 2, `C4`: 3 | `B, D, C, A, D, B` | `0` | `TP 1.03, TP 1.04, TP 1.05` |
| `KIM12-C01-M03` | `world-6-kimia-chapter-1-misi-3` | Stoikiometri Larutan, Kurva Titrasi & Indikator | `4` | `C3`: 2, `C4`: 1, `C5`: 1 | `B, A, C, D` | `2` | `TP 1.06, TP 1.08` |
| `KIM12-C01-M04` | `world-6-kimia-chapter-1-misi-4` | Kelarutan, $K_{sp}$, Ion Senama & Efek pH | `4` | `C3`: 3, `C4`: 1 | `A, D, B, C` | `0` | `TP 1.09, TP 1.10, TP 1.11` |
| `KIM12-C01-M05` | `world-6-kimia-chapter-1-misi-5` | Sifat Koligatif Larutan & Diagram Fasa $P–T$ | `4` | `C2`: 1, `C3`: 2, `C4`: 1 | `C, A, D, B` | `1` | `TP 1.12` |
| `KIM12-C01-M06` | `world-6-kimia-chapter-1-misi-6` | Sistem Koloid: Jenis, Sifat & Pembuatan | `4` | `C2`: 2, `C3`: 1, `C4`: 1 | `B, D, A, C` | `0` | `TP 1.13` |
| **Total** | **6 Misi (18 JSON Phase 3)** | **6 Kompetensi (`A–F`)** | **`26`** | **`C2: 5, C3: 12, C4: 8, C5: 1`** | **`A: 6, B: 7, C: 6, D: 7`** | **`3` ref (`2` file)** | **12 TP Battle (+ 2 TP Non-Battle = 14/14 TP)** |

---

## 2. Profil Kualitas Akademis & Keseimbangan

- **Distribusi Level Kesulitan:** `easy = 8`, `medium = 14`, `hard = 4` (total `26` butir).
- **Distribusi Bloom Organik (tanpa kuota artifisial):**
  - `understand` (`C2`): `5` butir
  - `apply` (`C3`): `12` butir
  - `analyze` (`C4`): `8` butir
  - `evaluate` (`C5`): `1` butir (`KIM12-C01-M03-Q04` — evaluasi pemilihan indikator berdasar daerah lonjakan kurva titrasi asam lemah–basa kuat)
  - `create` (`C6`): Dialokasikan ke jalur Non-Battle `KIM12-NB-03` (`TP 1.14` proyek pembuatan produk koloid).
- **Orisinalitas (*Clean-Room Authoring* — Decision 009):** Seluruh 26 butir disusun orisinal menggunakan konteks, angka stoikiometri, pasangan reaksi, serta grafik buatan mandiri tanpa menyalin soal atau tabel latihan dari Buku Siswa maupun sumber berhak cipta lainnya.

---

## 3. Penegakan Pagar Errata Ilmiah Tahap 1B

Seluruh catatan errata Bab I dari `KIM12-targeted-source-and-errata-verification-v1.1.md` dipatuhi dalam naskah soal dan pembahasan:
1. **`E-01` (Reaksi Pengendapan Garam Halida):** Tidak menggunakan $\text{CaCl}_2(s)$ sebagai endapan; butir pengendapan (`M03-Q01`) menggunakan pasangan valid yang membentuk endapan $\text{BaSO}_4(s)$.
2. **`E-02` (Hidrolisis $\text{NH}_4\text{F}$):** Butir hidrolisis garam basa (`M02-Q02`, garam $\text{CH}_3\text{COONa}$) menghitung $[\text{OH}^-] \rightarrow \text{pOH} \rightarrow \text{pH} = 14 - \text{pOH}$ secara eksplisit sehingga tidak mengulang kekeliruan $\text{pH} = \text{pOH}$.
3. **`E-07` s.d. `E-09` ($K_{sp}$ & Kelarutan):** Stoikiometri disosiasi $\text{Fe(OH)}_2$ ($K_{sp} = 4s^3$), pencampuran $Q_{sp}$ vs $K_{sp}$ memperhitungkan pengenceran volume total, dan ion senama $\text{AgCl}$ dalam $\text{CaCl}_2$ memperhitungkan $2\ \text{mol Cl}^-$ per mol $\text{CaCl}_2$.
4. **`E-10` s.d. `E-12` (Koligatif & Koloid):** Penentuan $T_f$ larutan urea menyatakan massa pelarut eksplisit (`250 g air`) dan bertanda negatif ($T_f = -0,744\,^\circ\text{C}$); diagram fasa $P–T$ memisahkan titik tripel pelarut murni vs larutan dengan garis tekanan normal $1\ \text{atm}$; sifat koagulasi koloid (`M06-Q03`) konsisten menggunakan valensi anion $\text{PO}_4^{3-} > \text{SO}_4^{2-} > \text{Cl}^-$ untuk sol bermuatan positif $\text{Fe(OH)}_3$.

---

## 4. Aset Visual & Asesmen Non-Battle

- **Aset SVG Baru (`prototype/assets/kimia/ch1/`):**
  1. `kurva-titrasi-asam-lemah.svg` — kurva titrasi $25{,}0\ \text{mL}$ $\text{HA}\ 0{,}10\ \text{M}$ ($K_a = 1{,}0 \times 10^{-5}$) oleh $\text{NaOH}\ 0{,}10\ \text{M}$ dengan penanda $\text{pH awal} = 3{,}00$, titik setengah ekivalen ($12{,}5\ \text{mL}$; $\text{pH} = 5{,}00$), daerah penyangga, dan titik ekivalen ($25{,}0\ \text{mL}$; $\text{pH} = 8{,}85$). Direferensikan oleh `M03-Q03` dan `M03-Q04`.
  2. `diagram-fasa-koligatif.svg` — diagram fasa $P–T$ air murni (biru solid) dan larutan nonelektrolit (kuning putus-putus) beserta titik potong tekanan $1\ \text{atm}$ berlabel `K`, `L`, `M`, `N`. Direferensikan oleh `M05-Q04`.
- **Dokumen Non-Battle:** `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C01-non-battle-assessments-v1.1.md` mencakup:
  - `KIM12-NB-01` — Praktik Indikator Bahan Alam + peringatan keselamatan bahan rumah tangga (termasuk larangan mencampur hipoklorit dengan asam).
  - `KIM12-NB-02` — Praktik Titrasi Asam-Basa (`TP 1.07`) + protokol keselamatan buret/asam-basa.
  - `KIM12-NB-03` — Proyek Pembuatan Produk Koloid (`TP 1.14`, ranah `C6`) + prioritas opsi pangan aman & protokol $\text{NaOH}$ jika memilih sabun.

---

## 5. Hasil Verifikasi & Berkas Terkait

- **Skrip QA Terintegrasi (`node qa_kimia_sb1a.js`):** **LULUS (`0` errors, `0` warnings)** — memverifikasi seluruh 18 file Phase 3 JSON, determinisme `v1.0 + v1.1-revisions == canonical-v1.1`, sinkronisasi 100% `pool-kimia-KIM12-C01.json` (`26` butir), keunikan ID dan opsi, distribusi kunci/Bloom, keterlacakan 14/14 TP (`12` battle + `2` non-battle), validitas struktur XML SVG, dan kepatuhan pagar errata.
- **Berkas Dibuat / Diperbarui:**
  - `phase-3/world-6-kimia-chapter-1-misi-{1..6}-{canonical-v1.0,v1.1-revisions,canonical-v1.1}.json` (18 file)
  - `phase-4-pools/kimia/pool-kimia-KIM12-C01.json` (1 file)
  - `prototype/assets/kimia/ch1/kurva-titrasi-asam-lemah.svg` & `diagram-fasa-koligatif.svg` (2 file)
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C01-non-battle-assessments-v1.1.md` (1 file)
  - `Alur Kerja Proyek/PROJECT LOG/113-Kimia-Sub-Batch-1A-Production.md` (1 file — log ini)
- **Berkas Dijaga Tidak Tersentuh:** `00-MASTER-CONTROL-v1.1.md`, Log `110–112`, `prototype/academic-ascension-rpg-v1.html`, `missions/*.json`, `phase-4-pools/competency_map.json`, dan seluruh berkas mapel lain.

---

## 6. Langkah Berikutnya

Produksi **Sub-Batch 1A (Bab I: Larutan dan Koloid)** berhenti di sini. Menunggu evaluasi dan persetujuan pengguna sebelum melanjutkan ke **Sub-Batch 1B (Bab II: Elektrokimia — `KIM12-C02-M07` s.d. `M09`)**.
