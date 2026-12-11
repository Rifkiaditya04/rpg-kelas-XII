# KIM12-C01 — Laporan Koreksi Terarah (*Controlled Revision & Targeted QA*) Sub-Batch 1A

**Mata Pelajaran:** Kimia SMA/MA Kelas XII — Kurikulum Merdeka (`tka-kimia`)  
**Cakupan Koreksi:** 5 butir teridentifikasi (`1 REVISION_REQUIRED`, `4 MINOR`) pada Sub-Batch 1A (`M01–M06`) berdasarkan [KIM12-C01-academic-review-v1.1.md](file:///d:/Disk%20D/PROJECT%20GAME/Proyek%20Game%20Kelas%20XII/rpg-kelas-XII/Alur%20Kerja%20Proyek/02-BANK-SOAL/Kimia/KIM12-C01-academic-review-v1.1.md)  
**Arsitektur:** Base-Plus-Overlay v1.1 (`canonical-v1.0.json` *immutable* $\to$ `v1.1-revisions.json` $\to$ `canonical-v1.1.json` $\to$ `pool-kimia-KIM12-C01.json`)  
**Tanggal:** 2026-12-08  
**Status Akhir:** **5/5 butir target menjadi `PASS`**; seluruh **26/26 butir Sub-Batch 1A** sinkron dengan QA terarah **`0 errors, 0 warnings`**.

---

## 1. Status Akhir Kelima Butir yang Direvisi

| ID Butir | Status Awal Review | Status Pasca-Revisi | Ringkasan Koreksi |
|---|---|---|---|
| `KIM12-C01-M01-Q02` | `REVISION_REQUIRED` | **`PASS`** | Reaksi $\text{AlCl}_3(s) + \text{Cl}^-(aq) \to [\text{AlCl}_4]^-(aq)$ diganti menjadi kompleksasi valid dalam air $\text{Cu}^{2+}(aq) + 4\text{NH}_3(aq) \to [\text{Cu(NH}_3)_4]^{2+}(aq)$; `source_basis` ditandai transparan sebagai `APPLICATION` (perluasan dari `BS 11`); Bloom dikalibrasi jujur **`C3 -> C2`** (`apply -> understand`). |
| `KIM12-C01-M02-Q01` | `MINOR` | **`PASS`** | Rujukan halaman BG dikoreksi dari `27, 39-44` ke **`27, 39-43`** (`BG 44` memulai `C.2`); batas pengukuran `[H⁺]` & `α` (`Subbab C.1`) sebagai besaran langsung sebelum `pH` dijelaskan eksplisit pada `explanation` dan `source_basis` (konversi `pH` tetap terukur di `M02-Q03`, `M02-Q05`). Kompetensi & `C3` tetap. |
| `KIM12-C01-M05-Q01` | `MINOR` | **`PASS`** | Rujukan halaman BG dikoreksi dari `29-31, 48-50` ke **`29-31, 49-51`** (`BG 48` penutup `C.6`); label Bloom **`C2`** (`understand`) dipertahankan secara sadar dan terjustifikasi karena perkalian ringan $m \cdot i$ hanya mendukung perbandingan konseptual antarlarutan. |
| `KIM12-C01-M06-Q03` | `MINOR` | **`PASS`** | Stem menambahkan landasan prinsip penetralan muatan koloid oleh ion elektrolit agar objektif; `explanation` dan `source_basis` menegaskan `BS 56–57` membahas adsorpsi $\text{H}^+$ & koagulasi elektrolit secara umum, sedangkan pemeringkatan valensi ion lawan (*Schulze-Hardy*) merupakan `APPLICATION` lanjutan dalam kerangka `Aktivitas 1.15 / TP 1.13`. |
| `KIM12-C01-M06-Q04` | `MINOR` | **`PASS`** | Rujukan `BS 58` dilengkapi eksplisit dengan **`Aktivitas 1.16`** dan kategori `APPLICATION`; pembahasan menjelaskan secara akurat mekanisme **busur Bredig** (loncatan listrik bertegangan tinggi menguapkan logam emas padat lalu uap logam mengembun di air dingin, **bukan** pengembunan ion logam terlarut); opsi `D` dipastikan keliru tunggal terhadap `C`. |

---

## 2. Rincian Perubahan Sebelum $\to$ Sesudah & Bukti Sumber

### 2.1 `KIM12-C01-M01-Q02` (`REVISION_REQUIRED` $\to$ `PASS`)
- **Sebelum:** Menggunakan persamaan `AlCl₃(s) + Cl⁻(aq) → [AlCl₄]⁻(aq)` dengan keterangan wujud `(aq)` dan opsi `B` menyebut *"dalam air"*, berlabel `skill/cognitive_level: apply` (`C3`), `support_category: CORE_CONCEPT`.
- **Alasan Akademis:** $\text{AlCl}_3$ bereaksi/terhidrolisis irreversibel dalam air menghasilkan $[\text{Al(H}_2\text{O)}_6]^{3+}$ sehingga $[\text{AlCl}_4]^-(aq)$ tidak stabil dalam media air. Selain itu, karena stem sudah memberi petunjuk posisi pasangan elektron bebas dan orbital kosong, proses kognitif aktual adalah `understand` (`C2`), bukan `apply` (`C3`).
- **Sesudah:**
  - **Stem baru:** Pembentukan ion kompleks tetraaminatembaga(II) berwarna biru tua dalam larutan berair tanpa perpindahan proton: `Cu²⁺(aq) + 4NH₃(aq) → [Cu(NH₃)₄]²⁺(aq)`, dengan informasi PEB atom N pada $\text{NH}_3$ dan orbital kosong pada $\text{Cu}^{2+}$.
  - **Opsi & Kunci:** `D` (*Cu²⁺ = asam Lewis akseptor PEB, NH₃ = basa Lewis donor PEB membentuk ikatan kovalen koordinasi*), dengan pengecoh `A, B, C` diselaraskan bersih tanpa menyebut klaim keliru mengenai wujud dalam air.
  - **Bloom & Source:** `skill`/`cognitive_level` diubah **`apply` (`C3`) $\to$ `understand` (`C2`)** (`tka_alignment.competency` di Phase 4 pool turut disinkronkan menjadi `"understanding"`); `support_category` diubah menjadi `"APPLICATION"` dengan catatan transparan bahwa $[\text{Cu(NH}_3)_4]^{2+}$ merupakan perluasan aplikasi yang valid atas konsep donor–akseptor PEB pada `BS hlm. 11` (`BG hlm. 24, 33`).

### 2.2 `KIM12-C01-M02-Q01` (`MINOR` $\to$ `PASS`)
- **Sebelum:** `source.teacher_guide.pages = "27, 39-44"`, `source_basis.concept_reference.teacher_guide = "... 27, 39-44"`.
- **Alasan & Bukti Sumber:** Berdasarkan pemeriksaan `Kimia_BG_KLS_XII.md`, bagian `Subbab C.1` berakhir di `BG 43` dan `BG 44` sudah memuat `Ayo Berlatih Sub bab C 2` (hidrolisis).
- **Sesudah:** Rujukan BG diubah ke **`27, 39-43`**. Stem, opsi (`B: [H⁺] = 4,0 × 10⁻³ M dan α = 1,6%`), kunci, dan level `C3` (`easy`) dipertahankan tetap agar pengukuran unik besaran `α` & batas aproksimasi `Subbab C.1` (`BS 19–21`) tidak hilang, sementara `explanation` dan `source_basis` memperjelas batas pengukuran `[H⁺]` dan `α` sebelum konversi logaritmik `pH` (`pH = 3 − log 4 ≈ 2,40`).

### 2.3 `KIM12-C01-M05-Q01` (`MINOR` $\to$ `PASS`)
- **Sebelum:** `source.teacher_guide.pages = "29-31, 48-50"`.
- **Alasan & Bukti Sumber:** Pada `Kimia_BG_KLS_XII.md`, `BG 48` berisi penutup `Subbab C.6` (`Ksp`), sedangkan panduan dan kunci `Subbab D` berada pada **`BG 49–51`**.
- **Sesudah:** Rujukan BG diubah ke **`29-31, 49-51`**. Level `C2` (`understand`, `easy`) dipertahankan sesuai evaluasi ulang bahwa perkalian ringan $m \cdot i$ hanya membandingkan jumlah partikel efektif secara konseptual (`m·i` sebagai konsep, bukan penerapan rumus kuantitatif $\Delta T_b / \Delta P$).

### 2.4 `KIM12-C01-M06-Q03` (`MINOR` $\to$ `PASS`)
- **Sebelum:** Menyebut `BS hlm. 56–57` sebagai rujukan langsung urutan koagulasi `Na₃PO₄ > Na₂SO₄ > NaCl` dengan `support_category: CORE_CONCEPT` / `APPLICATION`.
- **Alasan & Bukti Sumber:** Halaman PDF `BS 56–57` (`BS_pdf_070.png`, `BS_pdf_071.png`) hanya membahas adsorpsi $\text{H}^+$ pada sol $\text{Fe(OH)}_3$ dan koagulasi elektrolit secara umum tanpa menuliskan aturan valensi *Schulze-Hardy*.
- **Sesudah:** Stem menambahkan penjelas objektif *"Berdasarkan prinsip penetralan muatan koloid oleh ion elektrolit..."*; `explanation`, `provenance`, dan `source_basis` (`support_category: APPLICATION`) menegaskan secara transparan bahwa pemeringkatan daya koagulasi berdasarkan valensi ion lawan (*prinsip Schulze-Hardy*) merupakan **aplikasi lanjutan `Aktivitas 1.15 / TP 1.13`** di atas konsep dasar `BS 56–57` (`BG 32, 52`), serta mencatat efek hidrolisis basa $\text{PO}_4^{3-}$ yang konsisten menjaga urutan `Na₃PO₄ > Na₂SO₄ > NaCl`.

### 2.5 `KIM12-C01-M06-Q04` (`MINOR` $\to$ `PASS`)
- **Sebelum:** Pembahasan melabeli `(4)` busur Bredig singkat sebagai `(dispersi)` tanpa menjelaskan penguapan logam $\to$ pengembunan uap logam, dan rujukan `BS 58` belum menyebut `Aktivitas 1.16`.
- **Alasan & Bukti Sumber:** Halaman PDF `BS 58` (`BS_pdf_072.png`) memaparkan konsep umum *dispersi* dan *kondensasi*, lalu menugaskan penelusuran contoh rinci ke **`Aktivitas 1.16`**.
- **Sesudah:** `source`, `explanation`, `provenance`, dan `source_basis` (`APPLICATION`) mencantumkan **`BS hlm. 58 (Aktivitas 1.16)`** (`BG 32, 52`). Pembahasan menegaskan bahwa busur Bredig menguapkan atom dari **kawat logam emas padat** lalu uap logam mengembun di air dingin membentuk partikel koloid—berbeda tegas dari klaim keliru opsi `D` (*"mengembunkan ion logam terlarut secara langsung tanpa pemecahan logam padat"*), sehingga hanya `C` yang benar.

---

## 3. Verifikasi Integritas Arsitektur, Non-Mutasi `PASS`, & QA Terarah

- **Immutabilitas `canonical-v1.0.json`:** Terverifikasi byte-per-byte bahwa seluruh **6 berkas `canonical-v1.0.json` (`M01–M06`) tidak berubah**.
- **Invariansi 21 Butir `PASS`:** Skrip revisi memverifikasi `JSON.stringify` sebelum vs sesudah untuk seluruh **21 butir `PASS`** (`M01-Q01/Q03/Q04`, `M02-Q02..Q06`, `M03-Q01..Q04`, `M04-Q01..Q04`, `M05-Q02..Q04`, `M06-Q01/Q02`) — **100% identik tanpa perubahan karakter**. Berkas `M03` dan `M04` tidak disentuh sama sekali.
- **Sinkronisasi `v1.1-revisions.json` $\leftrightarrow$ `canonical-v1.1.json` $\leftrightarrow$ Phase 4 Pool:**
  - `node qa_kimia_sb1a.js` lulus penuh dengan **`26` butir kanonikal, `0` warnings, `0` errors**.
  - **Distribusi Bloom Final Sub-Batch 1A (26 butir):** `C2` (`understand`) = **`6`**, `C3` (`apply`) = **`11`**, `C4` (`analyze`) = **`8`**, `C5` (`evaluate`) = **`1`** *(pergeseran tunggal hanya `M01-Q02`: `C3 -> C2`)*.
  - **Distribusi Kesulitan Final:** `easy = 8`, `medium = 14`, `hard = 4`.
  - **Distribusi Kunci Jawaban Final:** `A = 6`, `B = 7`, `C = 6`, `D = 7`.
- **Kesimpulan Kelayakan:** Setelah seluruh `1 REVISION_REQUIRED` dan `4 MINOR` terselesaikan menjadi **`26/26 PASS`**, **Kimia Sub-Batch 1A (`KIM12-C01-M01` s.d. `M06`) kini layak dinyatakan selesai final**.
