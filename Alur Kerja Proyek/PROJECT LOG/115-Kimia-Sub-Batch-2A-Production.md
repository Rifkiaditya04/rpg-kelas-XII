# Project Log 115 — Kimia Kelas XII: Produksi Sub-Batch 2A (Bab III: Gugus Fungsi dalam Senyawa Karbon)

**Tanggal:** 2026-12-09  
**Mata Pelajaran:** Kimia SMA/MA Kelas XII — Kurikulum Merdeka (`tka-kimia`)  
**Repository / Branch:** `Rifkiaditya04/rpg-kelas-XII` / `visual-refresh`  
**Tahap:** Tahap 3 — Produksi Sub-Batch 2A (`KIM12-C03-M10` s.d. `KIM12-C03-M12`)  
**Landasan:** Pondasi Baru Lintas Mata Pelajaran v1.1 (`Base-Plus-Overlay v1.1`, *Decision 009* clean-room authoring, tanpa kuota artifisial)  
**Status Akhir:** Produksi & QA terarah Sub-Batch 2A **SELESAI** — **STOP** sebelum **Sub-Batch 2B (`M13–M15`)** dan sebelum audit akademis independen otomatis.

---

## 1. Cakupan Produksi Sub-Batch 2A (`KIM12-C03`)

Seluruh 3 misi Bab III (*Gugus Fungsi dalam Senyawa Karbon*) sesuai `KIM12-mission-and-assessment-allocation-v1.1.md` telah diproduksi menggunakan arsitektur **Base-Plus-Overlay v1.1** (`canonical-v1.0.json` $\to$ `v1.1-revisions.json` $\to$ `canonical-v1.1.json`), disinkronkan penuh ke Phase 4 pool `pool-kimia-KIM12-C03.json`, dilengkapi **2 aset SVG fungsional** dan paket asesmen Non-Battle `KIM12-C03-non-battle-assessments-v1.1.md`.

| Misi | Slug Phase 3 | Topik Kompetensi (`Subbab`) | Jml Butir | Alasan Kecukupan Jumlah Butir | Distribusi Bloom | Kunci | Media SVG | TP Terliput | Rujukan Cetak BS / BG |
|---|---|---|---:|---|---|---|---:|---|---|
| `KIM12-C03-M10` | `world-6-kimia-chapter-3-misi-10` | Identifikasi Gugus Fungsi, Sifat Fisis, Isomer Gugus Fungsi, & Tata Nama IUPAC (`Subbab A–C`) | `5` | Mengukur pengenalan 3 gugus pada molekul polifungsional SVG, analisis tren titik didih vs interaksi antarmolekul seri 3-karbon (`C₃H₈O`), isomer gugus fungsi sederhana (`C₄H₈O₂`, tanpa stereoisomer), tata nama IUPAC rantai berbelok berprioritas `Tabel 3.3`, dan penamaan ester (*alkil alkanoat*). | `C2: 2, C3: 2, C4: 1` | `B, C, D, A, C` | `2` ref | `TP 3.01, TP 3.02, TP 3.03` | `BS 110–121` / `BG 110–113, 117–123` |
| `KIM12-C03-M11` | `world-6-kimia-chapter-3-misi-11` | Reaksi Spesifik pada Gugus Fungsi (`Subbab D`) | `5` | Membedakan kondisi pelarut substitusi vs eliminasi, prediksi alkena tersubstitusi aturan Zaitsev pada SVG, reduksi gugus karbonil (`LiAlH₄` aldehida vs keton), skema 2-tahap selektivitas oksidasi **PCC vs `KMnO₄/H⁺`**, serta deduksi data uji aman (`lakmus`, `Fehling`, `K₂Cr₂O₇`). | `C2: 1, C3: 2, C4: 2` | `B, C, A, D, A` | `2` ref | `TP 3.04` | `BS 115, 122–129` / `BG 114, 124, 130, 134` |
| `KIM12-C03-M12` | `world-6-kimia-chapter-3-misi-12` | Senyawa Organik Penting, Jalur Pembuatan, & Manfaat (`Subbab E + aplikasi D`) | `4` | Menjamin ketercakupan eksplisit **Subbab E BS (`135–138`)**: kegunaan & risiko toksisitas (`metanol, aseton, fenol, formaldehida, gliserol`), esterifikasi perisa buah, komparasi transesterifikasi biodiesel vs saponifikasi, serta penyetaraan reaksi industri metanol (*syn gas*) & etanol. | `C2: 1, C3: 1, C4: 2` | `B, A, C, D` | `0` ref | `TP 3.05` | `BS 130–138` / `BG 110, 114, 124, 132` |
| **Total** | **3 Misi (9 JSON Phase 3)** | **3 Kompetensi (`KIM12-C03-A/B/C`)** | **`14`** | **Tanpa kuota seragam; selaras alokasi** | **`C2: 4, C3: 5, C4: 5`** | **`A:4, B:3, C:4, D:3`** | **`4` ref (`2` file)** | **5/5 TP Bab III (`A–E`)** | **Terlacak penuh** |

---

## 2. Kepatuhan Batas Materi, Pagar Errata, & Keselamatan Lab

- **Batas Isomer `M10`:** Isomer dibatasi ketat pada **isomer gugus fungsi dan struktur sederhana** (`M10-Q03`, `C₄H₈O₂`: etil etanoat vs asam butanoat) sesuai persetujuan alokasi dan cakupan `BS 115–116`, tanpa stereoisomer atau isomer optik.
- **Jaminan Cakupan `Subbab E` (`M12`):** `Subbab E` BS (`135–138`) yang absen pada tabel Skema JP BG diamankan melalui 4 butir terstruktur pada `KIM12-C03-M12` (`TP 3.05`).
- **Penegakan Pagar Errata Bab III (`E-04`, `E-17`, `E-18`, `E-19`):**
  1. **`E-04` (`BG 134`):** `M11-Q04` (Skema II SVG) menegaskan bahwa oksidasi alkohol primer `3-metil-1-butanol` dengan pereaksi ringan anhidrat **`PCC`** berhenti pada aldehida (**`3-metilbutanal`**), bukan asam karboksilat (`asam 3-metilbutanoat` baru terbentuk oleh oksidator kuat berair `KMnO₄/H⁺`).
  2. **`E-17` (`BS 116 Tabel 3.2`):** Seluruh pasangan struktur dan nama pada SVG maupun opsi soal (`metanol`, `etanol`, `etil metil eter`, `dietil eter`, `Senyawa P`, `Senyawa Q`) konsisten 100%.
  3. **`E-18` (`BS 136`):** `M12-Q04` menggunakan persamaan setara sintesis metanol dari gas sintesis $\text{CO}(g) + 2\text{H}_2(g) \to \text{CH}_3\text{OH}(g)$ dan menolak klaim tak setara `CO₂ + 2H₂ -> CH₃OH`.
  4. **`E-19` (`BG 110`):** Seluruh rujukan metadata memakai penomoran resmi Buku Siswa (**Bab III**, `Tabel 3.1–3.4`, `Gambar 3.1–3.7`).
- **Keselamatan Lab & Decision 009:** Tidak ada soal battle yang meminta siswa mencampur bahan berbahaya. Kompetensi praktik lab basah (`Aktivitas 3.4`, `3.6`, `3.7` berbahan metanol/$\text{H}_2\text{SO}_4$ pekat/diklorometana, dan reagen `BG 130–131`) dipisahkan secara tegas ke paket Non-Battle `KIM12-NB-06` (`KIM12-C03-non-battle-assessments-v1.1.md`).

---

## 3. Aset Visual SVG & Paket Non-Battle

- **Aset SVG Baru (`prototype/assets/kimia/ch3/`):**
  1. `struktur-gugus-fungsi-iupac.svg` (`M10-Q01`, `M10-Q04`) — Panel A (**Struktur I**: `Senyawa P`, `H–C(=O)–CH₂–CH(OH)–CH₂–C(=O)–OCH₃` dengan sorotan gugus `(1)`, `(2)`, `(3)`) dan Panel B (**Struktur II**: `Senyawa Q` berantai induk bengkok 6 karbon `asam 3-hidroksi-4-metilheksanoat`).
  2. `skema-reaksi-gugus-fungsi.svg` (`M11-Q02`, `M11-Q04`) — Panel A (**Skema I**: eliminasi `2-bromo-2-metilbutana` dengan `KOH/etanol, Δ` menuju dua kandidat alkena Zaitsev/Hofmann) dan Panel B (**Skema II**: transformasi 2-tahap `(CH₃)₂CH–CH₂–CH₂–Cl` $\to$ `Y` $\to$ `Z₁` [`PCC`] vs `Z₂` [`KMnO₄/H⁺`]).
- **Paket Non-Battle ([KIM12-C03-non-battle-assessments-v1.1.md](file:///d:/Disk%20D/PROJECT%20GAME/Proyek%20Game%20Kelas%20XII/rpg-kelas-XII/Alur%20Kerja%20Proyek/02-BANK-SOAL/Kimia/KIM12-C03-non-battle-assessments-v1.1.md)):**
  - `KIM12-NB-06`: Audit komposisi gugus fungsi produk rumah tangga/kosmetik (`Aktivitas 3.4`), uji terbatas aman/data simulasi (`Aktivitas 3.6` & `BG 130`), serta studi alternatif pengganti `Aktivitas 3.7` / `BG 131` disertai protokol keselamatan bahan mudah terbakar/korosif.

---

## 4. Hasil QA Terarah & Status Berkas / Git

- **Distribusi Tingkat Kesulitan (`14` Butir):** `easy = 4`, `medium = 8`, `hard = 2`.
- **QA Terarah Sub-Batch 2A (`node qa_kimia_sb2a.js`):** **LULUS (`0` errors, `0` warnings)** — `14` butir unik, seluruh `v1.0`, `v1.1-revisions`, `canonical-v1.1`, dan Phase 4 `pool-kimia-KIM12-C03.json` sinkron penuh; `5/5 TP` Bab III terliput; bebas stereoisomer di `M10`; `2` aset SVG tervalidasi.
- **Berkas Baru Sub-Batch 2A:**
  - `phase-3/world-6-kimia-chapter-3-misi-{10,11,12}-{canonical-v1.0,v1.1-revisions,canonical-v1.1}.json` (9 berkas)
  - `phase-4-pools/kimia/pool-kimia-KIM12-C03.json` (1 berkas)
  - `prototype/assets/kimia/ch3/struktur-gugus-fungsi-iupac.svg`, `skema-reaksi-gugus-fungsi.svg` (2 berkas)
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C03-non-battle-assessments-v1.1.md` (1 berkas)
  - `Alur Kerja Proyek/PROJECT LOG/115-Kimia-Sub-Batch-2A-Production.md` (1 berkas — log ini)
- **Berkas Dijaga Tidak Tersentuh:** `00-MASTER-CONTROL-v1.1.md`, Log `110–114`, seluruh berkas Sub-Batch 1A & 1B, runtime `prototype/academic-ascension-rpg-v1.html`, dan tiga berkas terlindungi `missions/*.json`.
- **Status Git:** Tanpa `git add`, `commit`, `push`, `reset`, `restore`, maupun `clean`; seluruh artefak baru berstatus `untracked` pada branch `visual-refresh`.

---

## 5. Titik Berhenti Wajib

Produksi **Sub-Batch 2A (Bab III: Gugus Fungsi dalam Senyawa Karbon — `M10–M12`)** selesai dan berhenti di sini untuk menunggu evaluasi dan arahan pengguna terkait pemeriksaan akademis independen terarah atas `M10–M12` sebelum melanjutkan ke **Sub-Batch 2B (`M13–M15`)**.

---

## 6. Penutupan Resmi Sub-Batch 2A (2026-12-09)

- **Hasil Pemeriksaan Akademis Independen ([KIM12-C03-academic-review-v1.1.md](file:///d:/Disk%20D/PROJECT%20GAME/Proyek%20Game%20Kelas%20XII/rpg-kelas-XII/Alur%20Kerja%20Proyek/02-BANK-SOAL/Kimia/KIM12-C03-academic-review-v1.1.md)):**
  - Dari **14 butir soal battle** (`M10: 5`, `M11: 5`, `M12: 4`): **`14/14 PASS`**, `0 MINOR`, `0 REVISION_REQUIRED`, `0 HOLD` (nol revisi diperlukan).
  - **Cakupan:** **5/5 TP Bab III** (`TP 3.01–3.05`) dan **5/5 Subbab BS (`A–E`, hlm. `109–138`)** tercakup penuh (termasuk `Subbab E` pada `M12`).
  - **Integritas & Media:** Phase 3 (`canonical-v1.0.json`, `v1.1-revisions.json`, `canonical-v1.1.json`) $\leftrightarrow$ Phase 4 (`pool-kimia-KIM12-C03.json`) sinkron penuh (`errs=0`); 2 aset SVG (`struktur-gugus-fungsi-iupac.svg`, `skema-reaksi-gugus-fungsi.svg`) berstatus **`PASS`**; paket Non-Battle `KIM12-NB-06` (`KIM12-C03-non-battle-assessments-v1.1.md`) berstatus **`PASS`**.
- **Pembaruan Dokumentasi Penutupan:**
  - `Alur Kerja Proyek/00-MASTER-CONTROL-v1.1.md` diperbarui pada **Seksi 36**.
  - Seluruh artefak produksi Sub-Batch 2A dipertahankan utuh tanpa perubahan.
- **Status Akhir Sub-Batch 2A:** **`CLOSED` (`14/14 PASS`)**.
