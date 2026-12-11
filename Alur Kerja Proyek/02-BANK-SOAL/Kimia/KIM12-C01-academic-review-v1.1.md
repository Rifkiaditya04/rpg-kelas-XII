# KIM12-C01 — Pemeriksaan Akademis Terarah (*Independent Academic Review*) Sub-Batch 1A

**Cakupan:** 26 butir soal `canonical-v1.1.json` (`KIM12-C01-M01` s.d. `KIM12-C01-M06`), 2 aset SVG, dokumen Non-Battle `KIM12-C01-non-battle-assessments-v1.1.md`, dan keterlacakan `14 TP` Bab I (*Larutan dan Koloid*)  
**Landasan:** Pondasi Baru Lintas Mata Pelajaran v1.1 (`00-PONDASI-BARU-LINTAS-MATA-PELAJARAN.md`), `SOP-PRODUKSI-BANK-SOAL-BATCH-v2.0.md`, Decision 009  
**Mode:** `READ-ONLY` — Pemeriksaan akademis independen tanpa mengubah berkas kanonikal, overlay, baseline, Phase 4, runtime, aset, maupun Master Control.  
**Tanggal:** 2026-12-08

> [!NOTE]
> **Pembaruan Status Pasca-Revisi (2026-12-08):** Ke-1 temuan `REVISION_REQUIRED` (`KIM12-C01-M01-Q02`) dan 4 catatan `MINOR` (`M02-Q01`, `M05-Q01`, `M06-Q03`, `M06-Q04`) pada laporan baseline ini telah ditindaklanjuti melalui revisi terarah dan verifikasi QA ulang (`26/26 PASS`, `0 errors`). Rincian sebelum–sesudah terdokumentasi di [KIM12-C01-targeted-revision-v1.1.md](file:///d:/Disk%20D/PROJECT%20GAME/Proyek%20Game%20Kelas%20XII/rpg-kelas-XII/Alur%20Kerja%20Proyek/02-BANK-SOAL/Kimia/KIM12-C01-targeted-revision-v1.1.md).

---

## 1. Ringkasan Eksekutif

Pemeriksaan akademis independen dilakukan terhadap seluruh **26 butir soal** pada enam berkas `canonical-v1.1.json` (`M01–M06`), lengkap dengan perbandingan terhadap berkas baseline `canonical-v1.0.json`, overlay `v1.1-revisions.json`, Master Source Map Bab I (`KIM12-C01-master-source-map.md`), laporan errata PDF (`KIM12-targeted-source-and-errata-verification-v1.1.md`), dokumen alokasi misi (`KIM12-mission-and-assessment-allocation-v1.1.md`), teks serta halaman cetak resmi Buku Siswa (`Kimia_BS_KLS_XII.md` & `Kimia_BS_KLS_XII.pdf` hlm. `11, 25–26, 32–34, 50, 55–58`) dan Buku Panduan Guru (`Kimia_BG_KLS_XII.md`).

| Klasifikasi Status | Jumlah Butir | Daftar ID Butir |
|---|---:|---|
| **`PASS`** | **`21`** | `M01-Q01, M01-Q03, M01-Q04`, `M02-Q02, M02-Q03, M02-Q04, M02-Q05, M02-Q06`, `M03-Q01, M03-Q02, M03-Q03, M03-Q04`, `M04-Q01, M04-Q02, M04-Q03, M04-Q04`, `M05-Q02, M05-Q03, M05-Q04`, `M06-Q01, M06-Q02` |
| **`MINOR`** | **`4`** | `M02-Q01`, `M05-Q01`, `M06-Q03`, `M06-Q04` |
| **`REVISION_REQUIRED`** | **`1`** | `M01-Q02` |
| **`HOLD`** | **`0`** | — |
| **Total** | **`26`** | **Seluruh 26 butir diperiksa tuntas** |

**Kesimpulan Kelayakan:** Sub-Batch 1A memiliki cakupan `14/14 TP` yang utuh, orisinalitas *clean-room* penuh (tanpa salinan soal buku teks), nihil redundansi antarmisi, kepatuhan penuh terhadap seluruh pagar errata Bab I (`E-01`, `E-02`, `E-07` s.d. `E-12`), serta dua aset SVG berakurasi tinggi. Namun, karena terdapat **1 temuan substantif kimia (`REVISION_REQUIRED`) pada `KIM12-C01-M01-Q02`** (ketidakakuratan fasa berair `(aq)` bagi $\text{AlCl}_3(s) + \text{Cl}^-(aq) \to [\text{AlCl}_4]^-(aq)$), Sub-Batch 1A **belum layak dinyatakan selesai final** sampai butir `M01-Q02` direvisi dan disahkan ulang secara terarah.

---

## 2. Hasil Pemeriksaan Seluruh 26 Butir Soal

Setiap butir dinilai terhadap 13 kriteria pemeriksaan akademis: (1) kebenaran konsep kimia, (2) ketepatan reaksi & stoikiometri, (3) perhitungan/satuan/asumsi, (4) kunci jawaban, (5) ketunggalan opsi benar, (6) kualitas distraktor, (7) kejelasan stem, (8) pembahasan, (9) kesesuaian TP, (10) ketepatan `cognitive_level` & `difficulty`, (11) referensi & halaman BS/BG, (12) `source_basis` & `provenance`, dan (13) non-redundansi.

### 2.1 Tabel Evaluasi Lengkap Per Butir

| ID Soal | TP & Topik | Bloom / Diff | Kunci | Ringkasan Verifikasi Substansi, Matematis, & Sumber | Status |
|---|---|---|---|---|---|
| `KIM12-C01-M01-Q01` | `TP 1.01` | `C2` (`easy`) | `B` | Kesetimbangan amfiprotik $\text{H}_2\text{PO}_4^-$ dengan $\text{NH}_3$ dan $\text{H}_3\text{O}^+$ setara atom dan muatan; pasangan konjugasi tepat; opsi tunggal benar; `BS 10` & `BG 24, 32-33` sesuai. | **`PASS`** |
| `KIM12-C01-M01-Q02` | `TP 1.01` | `C3` (`medium`) | `D` | **Masalah fasa reaksi:** tertulis `AlCl₃(s) + Cl⁻(aq) → [AlCl₄]⁻(aq)` dan opsi `B` menyebut *"dalam air"*. Secara kimia, $\text{AlCl}_3$ dalam media air `(aq)` langsung terhidrolisis membentuk $[\text{Al(H}_2\text{O)}_6]^{3+}$/spesi asam dan tidak membentuk $[\text{AlCl}_4]^-(aq)$ stabil. Catatan Bloom: petunjuk pasangan elektron di stem membuat beban riil cenderung `C2` (`understand`). | **`REVISION_REQUIRED`** |
| `KIM12-C01-M01-Q03` | `TP 1.02` | `C4` (`medium`) | `A` | Urutan asam okso $\text{HBrO}_3 > \text{HBrO}_2 > \text{HBrO} > \text{HIO}$ sesuai data $\text{p}K_a$ dan dua variabel struktur (`EN` atom pusat & jumlah O terminal); analisis 2 faktor tepat `C4`; `BS 13-14`, `BG 26, 34-35` valid. | **`PASS`** |
| `KIM12-C01-M01-Q04` | `TP 1.02` | `C3` (`medium`) | `C` | Pengenceran $50\ \text{mL}\ \text{Ba(OH)}_2\ 0{,}01\ \text{M} + 450\ \text{mL}$ air ($V_{\text{tot}}=500\ \text{mL}$): $n(\text{OH}^-)=1{,}0\ \text{mmol} \implies [\text{OH}^-]=2\times 10^{-3}\ \text{M} \implies \text{pH}=11+\log 2$. Distraktor `3-log 2` (lupa $14-\text{pOH}$) dan `11` (lupa valensi 2) sangat diagnostik. `BS 14-17`, `BG 26, 36-38` akurat. | **`PASS`** |
| `KIM12-C01-M02-Q01` | `TP 1.03` | `C3` (`easy`) | `B` | Perhitungan asam benzoat $0{,}25\ \text{M}$ ($K_a=6{,}4\times 10^{-5}$): $[\text{H}^+]=\sqrt{16\times 10^{-6}}=4{,}0\times 10^{-3}\ \text{M}$, $\alpha=1{,}6\%$ ($\alpha<5\%$ valid). **Catatan minor:** `BG 44` sudah masuk `C.2` sehingga rujukan BG lebih tepat `27, 39-43`; juga butir menanyakan `[H⁺]` & `α` (prasyarat langsung `pH`, belum menanyakan nilai `pH` akhir `TP 1.03`). | **`MINOR`** |
| `KIM12-C01-M02-Q02` | `TP 1.04` | `C2` (`easy`) | `D` | Hidrolisis parsial $\text{NH}_4\text{Br}$: $\text{NH}_4^+ + \text{H}_2\text{O} \rightleftharpoons \text{NH}_3 + \text{H}_3\text{O}^+$ ($\text{Br}^-$ tidak terhidrolisis). Opsi `C` dengan klausul *"tanpa menghasilkan H⁺ bebas"* menutup potensi ambiguitas hidrolisis air. `BS 22-24`, `BG 27, 44-45` tepat. | **`PASS`** |
| `KIM12-C01-M02-Q03` | `TP 1.04` | `C3` (`medium`) | `C` | Pencampuran tepat ekivalen $50\ \text{mL HA}\ 0{,}20\ \text{M} + 50\ \text{mL KOH}\ 0{,}20\ \text{M}$ ($[\text{A}^-]=0{,}10\ \text{M}$, $K_a=10^{-5}$): $[\text{OH}^-]=10^{-5}\ \text{M}$, $\text{pOH}=5{,}00$, $\text{pH}=9{,}00$. Distraktor `5,00` efektif menguji **Erratum E-02** (`BG 58-59`). | **`PASS`** |
| `KIM12-C01-M02-Q04` | `TP 1.05` | `C4` (`medium`) | `A` | Diagnosis 4 campuran memisahkan secara tegas buffer (`1`: $10\ \text{mmol HCOOH} + 10\ \text{mmol HCOO}^-$), hidrolisis (`2`), sisa asam kuat (`3`), dan sisa basa kuat (`4`). `BS 25-26`, `BG 28, 45-46` akurat. | **`PASS`** |
| `KIM12-C01-M02-Q05` | `TP 1.05` | `C4` (`hard`) | `D` | Buffer $15\ \text{mmol CH}_3\text{COOH} + 5\ \text{mmol CH}_3\text{COONa}$ ditambah $5\ \text{mmol NaOH}$ menghasilkan $10\ \text{mmol} / 10\ \text{mmol}$, $[\text{H}^+]=1{,}8\times 10^{-5}\ \text{M}$, $\text{pH}=5-\log 1{,}8$. Volume awal tidak memengaruhi rasio $n_a/n_k$. `C4` tepat (stoikiometri reaksi komponen + buffer). | **`PASS`** |
| `KIM12-C01-M02-Q06` | `TP 1.05` | `C4` (`medium`) | `B` | Hiperventilasi menurunkan $\text{CO}_2$, menggeser $\text{CO}_2+\text{H}_2\text{O} \rightleftharpoons \text{H}_2\text{CO}_3 \rightleftharpoons \text{H}^++\text{HCO}_3^-$ ke kiri, menurunkan $[\text{H}^+]$, dan menaikkan pH darah (alkalosis). Merujuk tepat ke `BS 25-26` (`Aktivitas 1.4`) & `BG 28, 45`. | **`PASS`** |
| `KIM12-C01-M03-Q01` | `TP 1.06` | `C3` (`medium`) | `B` | Reaksi valid $\text{BaCl}_2 + \text{Na}_2\text{SO}_4 \to \text{BaSO}_4(s) + 2\text{NaCl}$ (mematuhi **Erratum E-01**, menolak $\text{CaCl}_2(s)$): $10\ \text{mmol Na}_2\text{SO}_4$ habis membentuk $2{,}33\ \text{g BaSO}_4$ dan $[\text{Ba}^{2+}]$ sisa $= 5/200 = 0{,}025\ \text{M}$ ($K_{sp}$ tidak menggeser angka 3 AP). `BS 27-30`, `BG 28, 46-47` akurat. | **`PASS`** |
| `KIM12-C01-M03-Q02` | `TP 1.06` | `C3` (`easy`) | `A` | Titrasi diprotik $20{,}0\ \text{mL H}_2\text{SO}_4$ oleh $30{,}0\ \text{mL NaOH}\ 0{,}20\ \text{M}$: $2\cdot M_a \cdot 20{,}0 = 0{,}20 \cdot 30{,}0 \implies M_a = 0{,}15\ \text{M}$. Distraktor `0,30 M` (lupa valensi 2) & `0,60 M` relevan. `BS 29-34`, `BG 28, 46-48` tepat. | **`PASS`** |
| `KIM12-C01-M03-Q03` | `TP 1.08` | `C4` (`medium`) | `C` | Analisis kurva titrasi `25,0 mL HA 0,10 M + NaOH 0,10 M`: pH awal $3{,}00$ ($\alpha<1$), setengah ekivalen $(12{,}5\ \text{mL}; \text{pH}=5{,}00 \implies K_a=10^{-5})$, ekivalen $(25{,}0\ \text{mL}; \text{pH}=\mathbf{8{,}85})$ eksak dari hidrolisis $[\text{A}^-]=0{,}050\ \text{M}$ ($[\text{OH}^-]=\sqrt{5\times 10^{-11}}=7{,}07\times 10^{-6}\ \text{M}$). SVG & teks cocok 100%; patuh **E-11**. | **`PASS`** |
| `KIM12-C01-M03-Q04` | `TP 1.08` | `C5` (`hard`) | `D` | Evaluasi 4 indikator pada kurva `HA–NaOH`: Fenolftalein (`8,2–10,0`) tepat memeluk bagian curam sekitar ekivalen `8,85`, sedangkan Metil jingga (`3,1–4,4`) berubah terlalu dini di daerah penyangga ($V \approx 0{,}3–5{,}0\ \text{mL} < 12{,}5\ \text{mL}$). Label `C5` layak pada batas evaluasi prosedural (lihat Seksi 4). | **`PASS`** |
| `KIM12-C01-M04-Q01` | `TP 1.09` | `C3` (`easy`) | `A` | Kesetimbangan $\text{Fe(OH)}_2(s) \rightleftharpoons \text{Fe}^{2+}+2\text{OH}^-$ dengan $s=1{,}0\times 10^{-5}\ \text{M}$: $K_{sp}=4s^3=4{,}0\times 10^{-15}$. Distraktor menguji jebakan $s^2$, $2s^3$, dan $27s^4$. `BS 35-36`, `BG 29, 47` akurat. | **`PASS`** |
| `KIM12-C01-M04-Q02` | `TP 1.10` | `C3` (`medium`) | `D` | Pencampuran $50\ \text{mL BaCl}_2\ 4{,}0\times 10^{-4}\ \text{M} + 50\ \text{mL Na}_2\text{SO}_4\ 2{,}0\times 10^{-5}\ \text{M}$ dalam $100\ \text{mL}$: $[\text{Ba}^{2+}]=2{,}0\times 10^{-4}\ \text{M}$, $[\text{SO}_4^{2-}]=1{,}0\times 10^{-5}\ \text{M}$, $Q_{sp}=2{,}0\times 10^{-9} > K_{sp}(1{,}1\times 10^{-10}) \implies$ mengendap. Distraktor `8,0e-9` menarget lupa pengenceran $2\times$. `BS 36-37` (dengan nilai $K_{sp}$ valid), `BG 29` akurat. | **`PASS`** |
| `KIM12-C01-M04-Q03` | `TP 1.09` | `C3` (`medium`) | `B` | Kelarutan $\text{AgCl}$ ($K_{sp}=1{,}8\times 10^{-10}$) dalam $\text{CaCl}_2\ 0{,}010\ \text{M}$: $[\text{Cl}^-]=0{,}020\ \text{M} \implies s = 1{,}8\times 10^{-10}/0{,}020 = 9{,}0\times 10^{-9}\ \text{mol/L}$ (aproksimasi $s \ll 0{,}020$ valid). Menguji faktor $2\ \text{Cl}^-$ secara bersih. `BS 36-37`, `BG 29` akurat. | **`PASS`** |
| `KIM12-C01-M04-Q04` | `TP 1.11` | `C4` (`hard`) | `C` | $\text{Mg(OH)}_2$ ($K_{sp}=1{,}8\times 10^{-11}$) pada buffer $\text{pH}=12$ ($[\text{OH}^-]=10^{-2}\ \text{M}$ tetap): $s=1{,}8\times 10^{-11}/10^{-4}=1{,}8\times 10^{-7}\ \text{M}$; penambahan asam menetralkan $\text{OH}^-$ sehingga kesetimbangan bergeser ke kanan (kelarutan naik). Distraktor `B` membedakan ketetapan $K_{sp}$ vs kelarutan $s$. `BS 35-37`, `BG 29` tepat. | **`PASS`** |
| `KIM12-C01-M05-Q01` | `TP 1.12` | `C2` (`easy`) | `C` | Perbandingan titik didih & $\Delta P$: urea $0{,}20\ m$, glukosa $0{,}30\ m$, $\text{NaCl}\ 0{,}20\ m\ (0{,}40\ m)$, $\text{MgCl}_2\ 0{,}15\ m\ (0{,}45\ m)$ dengan asumsi disosiasi sempurna $\implies \text{MgCl}_2$ terbesar. **Catatan minor:** halaman kunci BG Subbab D adalah `BG 49–51` (bukan `48–50`, karena `48` masih akhir `C.6`); `C2` bersifat konservatif terhadap perkalian cepat $m \cdot i$ (`C2/C3`). | **`MINOR`** |
| `KIM12-C01-M05-Q02` | `TP 1.12` | `C3` (`medium`) | `A` | Urea $6{,}0\ \text{g}$ ($0{,}10\ \text{mol}$) dalam **$250\ \text{g}$ air** ($0{,}25\ \text{kg}$): $m=0{,}40\ \text{mol/kg}$, $\Delta T_f=0{,}40\times 1{,}86=0{,}744^\circ\text{C} \implies T_f=-0{,}744^\circ\text{C}$. Patuh penuh **Erratum E-10** (massa pelarut eksplisit, $K_f/K_b$ tepat, tanda minus terjaga). `BS 45-47`, `BG 30, 50-51` tepat. | **`PASS`** |
| `KIM12-C01-M05-Q03` | `TP 1.12` | `C3` (`medium`) | `D` | Infus glukosa isotonik $500\ \text{mL}$ ($\pi=7{,}38\ \text{atm}$, $300\ \text{K}$, $R=0{,}082$): $M=7{,}38/24{,}6=0{,}30\ \text{M} \implies 0{,}15\ \text{mol}=27{,}0\ \text{g}$ (realistis mendekati sediaan dekstrosa 5% klinis). `BS 50-51`, `BG 31, 51` tepat. | **`PASS`** |
| `KIM12-C01-M05-Q04` | `TP 1.12` | `C4` (`hard`) | `B` | Pembacaan diagram fasa $P–T$: pada $1\ \text{atm}$, segmen $K–L$ adalah $\Delta T_f$, segmen $M–N$ adalah $\Delta T_b$, kurva cair–gas bergeser ke bawah akibat penurunan tekanan uap jenuh, dan $T_1 < T_0$. Konsisten 100% dengan `diagram-fasa-koligatif.svg` dan `BS 42, 49-50` (`Gambar 1.16`). | **`PASS`** |
| `KIM12-C01-M06-Q01` | `TP 1.13` | `C2` (`easy`) | `B` | Profil optik (efek Tyndall), kestabilan sedimentasi, dan penyaringan bertingkat (kertas biasa vs membran ultra) membedakan secara presisi larutan (`X`), koloid (`Y`), dan suspensi (`Z`). `BS 52-53` (`Tabel 1.4`), `56`, `BG 32, 51-53` tepat. | **`PASS`** |
| `KIM12-C01-M06-Q02` | `TP 1.13` | `C2` (`easy`) | `D` | Kabut (cair dalam gas = aerosol cair) dan mentega (tetesan air dalam matriks lemak padat = emulsi padat) sesuai `Tabel 1.5` `BS 54` & `BG 32, 52`. Distraktor menukar fasa terdispersi–medium secara pedagogis. | **`PASS`** |
| `KIM12-C01-M06-Q03` | `TP 1.13` | `C4` (`medium`) | `A` | Sol $\text{Fe(OH)}_3$ positif dikoagulasikan paling kuat oleh anion bervalensi terbesar: $\text{Na}_3\text{PO}_4 > \text{Na}_2\text{SO}_4 > \text{NaCl}$ ($\text{PO}_4^{3-} > \text{SO}_4^{2-} > \text{Cl}^-$; hidrolisis basa $\text{PO}_4^{3-}$ makin mendukung koagulasi tanpa mengubah urutan). **Catatan minor:** aturan *Schulze-Hardy* adalah perluasan konseptual dari prinsip adsorpsi & koagulasi `BS 56-57` (bukan tertulis eksplisit di BS), perlu ditegaskan pada `source_basis`. | **`MINOR`** |
| `KIM12-C01-M06-Q04` | `TP 1.13` | `C3` (`medium`) | `C` | Hidrolisis $\text{FeCl}_3$ (`2`) adalah kondensasi (ion/molekul larutan $\to$ agregat koloid), sedangkan penggerusan belerang (`1`), peptisasi $\text{Al(OH)}_3$ (`3`), dan busur Bredig kawat Au padat (`4`) berada di jalur dispersi. Opsi `D` terbantahkan tegas karena menyebut pengembunan *"ion logam terlarut"*. **Catatan minor:** rujukan `BS 58` perlu mencantumkan `Aktivitas 1.16` sebagai jembatan rincian metode pembuatan. | **`MINOR`** |

---

## 3. Rincian Temuan (`REVISION_REQUIRED`, `MINOR`, `PASS`, `HOLD`)

### 3.1 `REVISION_REQUIRED` (1 Butir)

- **ID Soal:** `KIM12-C01-M01-Q02`
- **Bukti:** Pada `world-6-kimia-chapter-1-misi-1-canonical-v1.1.json`, stem menampilkan persamaan `AlCl₃(s) + Cl⁻(aq) → [AlCl₄]⁻(aq)` dengan wujud berair `(aq)`, serta opsi pengecoh `B` merujuk ketidakmunculan ion H⁺/OH⁻ *"dalam air"*.
- **Alasan Akademis:** Meskipun $\text{AlCl}_3$ memang merupakan asam Lewis kuat dan membentuk $[\text{AlCl}_4]^-$ bersama ion $\text{Cl}^-$, reaksi tersebut hanya berlangsung dalam pelarut **non-air/aprotik** (mis. garam leburan atau diklorometana/SOCl₂), **bukan** dalam larutan berair `(aq)`. Dalam air, $\text{AlCl}_3(s)$ segera terhidrasi/terhidrolisis eksotermis menjadi $[\text{Al(H}_2\text{O)}_6]^{3+}(aq)$ dan melepaskan HCl/ion hidronium, sehingga $[\text{AlCl}_4]^-(aq)$ tidak eksis secara stabil dalam larutan berair. Selain itu, karena stem sudah menyebutkan secara gamblang bahwa atom Al memiliki 3 pasangan elektron ikatan dan $\text{Cl}^-$ memiliki PEB, kognisi yang dituntut siswa lebih dekat ke `C2` (*understand* — mencocokkan definisi ke keterangan eksplisit) kecuali petunjuk distribusi elektron di stem dihilangkan agar menjadi `C3`.
- **Tingkat Dampak:** **Sedang–Tinggi** (mengandung ketidakakuratan wujud zat `(aq)` secara faktual kimia).
- **Rekomendasi Perbaikan:**
  1. Ganti skenario reaksi dengan sistem Lewis yang benar-benar sah sesuai wujudnya, misalnya:
     - pembentukan ion kompleks akua/amina yang sah di air: `Cu²⁺(aq) + 4NH₃(aq) → [Cu(NH₃)₄]²⁺(aq)` atau `Al(OH)₃(s) + OH⁻(aq) → [Al(OH)₄]⁻(aq)` (`BS 9`), **atau**
     - pertahankan `AlCl₃ + Cl⁻ → [AlCl₄]⁻` dengan menghapus label `(aq)` serta menyatakan reaksi berlangsung di **pelarut non-air anhidrat** / fasa leburan-gas (sekaligus menyesuaikan teks pengecoh `B` dan catatan pembahasan).
  2. Jika tetap memberikan informasi pasangan elektron bebas di dalam stem, pertimbangkan menyelaraskan `cognitive_level` menjadi `understand` (`C2`), atau hapus petunjuk PEB tersebut jika ingin mempertahankan `apply` (`C3`).

### 3.2 `MINOR` (4 Butir — Redaksional / Dokumentasi Sumber)

1. **`KIM12-C01-M02-Q01`**
   - **Bukti:** `source.teacher_guide.pages` tertulis `"27, 39-44"`, sedangkan `Kimia_BG_KLS_XII.md` menempatkan panduan & kunci `Subbab C.1` pada `BG 39–43` (`BG 44` memulai `Subbab C.2`); stem menanyakan `[H⁺]` dan `α` tanpa meminta konversi akhir ke `pH` (target tekstual `TP 1.03`).
   - **Dampak:** Rendah (hitungan dan kunci benar mutlak).
   - **Rekomendasi:** Koreksi metadata menjadi `"27, 39-43"`. (Opsional: tidak wajib mengubah stem bila alokasi kesetimbangan asam lemah dirasa sudah cukup mewadahi `TP 1.03`).
2. **`KIM12-C01-M05-Q01`**
   - **Bukti:** `source.teacher_guide.pages` tertulis `"29-31, 48-50"`, padahal kunci/tindak lanjut `Subbab D` berada pada `BG 49–51` (`BG 48` masih penutup `C.6`). Label `C2` (`understand`) konservatif atas pengurutan nilai $m \cdot i$.
   - **Dampak:** Rendah (konten soal dan kunci tepat).
   - **Rekomendasi:** Rapikan metadata menjadi `"29-31, 49-51"` jika berkas overlay/kanonis dibuka untuk perbaikan `M01-Q02`.
3. **`KIM12-C01-M06-Q03`**
   - **Bukti:** `BS 56–57` (`BS_pdf_070–071.png`) hanya menyajikan adsorpsi $\text{H}^+$ pada sol $\text{Fe(OH)}_3$ dan konsep koagulasi elektrolit tanpa menjabarkan hukum valensi ion lawan (*Schulze-Hardy*).
   - **Dampak:** Rendah (secara sains benar dan sesuai pendalaman `Aktivitas 1.15` / `BG 52`).
   - **Rekomendasi:** Tambahkan catatan di `source_basis.authoring_statement` bahwa aturan valensi ion lawan merupakan aplikasi lanjutan prinsip adsorpsi–koagulasi `BS 56–57`.
4. **`KIM12-C01-M06-Q04`**
   - **Bukti:** `BS 58` (`BS_pdf_072.png`) memaparkan prinsip dispersi vs kondensasi secara umum dan mengarahkan penelusuran metode rinci pada `Aktivitas 1.16`. Selain itu, busur Bredig (`4`) secara fisis menguapkan logam padat menjadi atom yang kemudian mengembun menjadi sol logam (sehingga sering disebut metode gabungan dispersi-kondensasi dengan bahan awal makroskopis padat).
   - **Dampak:** Rendah (kunci `C` tunggal dan opsi `D` keliru tegas karena menyebut *"ion logam terlarut tanpa pemecahan logam padat"*).
   - **Rekomendasi:** Cantumkan `Aktivitas 1.16` di `concept_reference` BS hlm. `58` dan tambahkan satu klausa pada pembahasan bahwa busur Bredig berawal dari elektrode logam padat (bukan pengembunan ion terlarut).

### 3.3 `PASS` (21 Butir) & `HOLD` (0 Butir)

Seluruh 21 butir selain 5 butir di atas dinyatakan **`PASS`** karena lolos verifikasi konsep kimia, penyetaraan reaksi, ketelitian aritmetika, ketunggalan kunci, kekuatan distraktor diagnostik, ketepatan halaman BS/BG, kejujuran Bloom, serta kepatuhan *Decision 009*. Tidak ada butir berstatus **`HOLD`**.

---

## 4. Pemeriksaan Khusus Fokus M02–M06 dan Media SVG

### 4.1 Fokus `M02` (Asam/Basa Lemah, Hidrolisis, Buffer, pH vs pOH)
- Pembedaan ketiga sistem teruji tegas melalui `M02-Q01` (ionisasi parsial asam benzoat), `M02-Q02` & `M02-Q03` (hidrolisis kation $\text{NH}_4^+$ dan hidrolisis anion $\text{A}^-$), serta `M02-Q04`, `M02-Q05`, dan `M02-Q06` (diagnosis campuran buffer, stoikiometri buffer + NaOH, serta buffer bikarbonat darah).
- **Kepatuhan Erratum E-02 (`BG 58–59`):** Pada `M02-Q03`, $[\text{OH}^-] = 1{,}0\times 10^{-5}\ \text{M}$ dikonversi secara tepat menjadi $\text{pOH} = 5{,}00$ lalu $\text{pH} = 14 - 5{,}00 = 9{,}00$; nilai $5{,}00$ sengaja ditempatkan sebagai distraktor `A` untuk mendeteksi kekeliruan yang dahulu muncul di kunci BG.

### 4.2 Fokus `M03` (Stoikiometri Titrasi, Kurva, Indikator, & Kelayakan `C5` pada `M03-Q04`)
- **Stoikiometri (`M03-Q01`, `M03-Q02`):** $\text{BaSO}_4(s)$ valid menggantikan $\text{CaCl}_2(s)$ (**Erratum E-01**); perhitungan valensi 2 asam diprotik $\text{H}_2\text{SO}_4$ akurat ($0{,}15\ \text{M}$).
- **Interpretasi Kurva (`M03-Q03`):** Titik awal (`pH 3,00`), setengah ekivalen (`12,5 mL; pH 5,00`), dan ekivalen (`25,0 mL; pH 8,85`) cocok secara matematis eksak terhadap $25{,}0\ \text{mL HA}\ 0{,}10\ \text{M}$ ($K_a = 1{,}0\times 10^{-5}$) + $\text{NaOH}\ 0{,}10\ \text{M}$ ($\text{pH}_{\text{eq}} = 14 - \frac{1}{2}\text{p}K_w + \frac{1}{2}\text{p}K_a + \frac{1}{2}\log[\text{A}^-] = 8{,}8495 \approx 8{,}85$).
- **Kelayakan Label `C5` pada `M03-Q04`:**
  - Butir menuntut peserta didik: (a) menimbang kelayakan 4 indikator (`Metil jingga 3,1–4,4`, `Metil merah 4,4–6,2`, `Bromotimol biru 6,0–7,6`, `Fenolftalein 8,2–10,0`) terhadap kriteria presisi daerah lonjakan kurva di sekitar `pH 8,85`, (b) menolak opsi `C` yang memilih indikator benar (*Fenolftalein*) dengan justifikasi palsu, serta (c) mengevaluasi konsekuensi dan letak galat eksperimen jika memakai *Metil jingga* (perubahan warna terlalu dini pada daerah penyangga sebelum `12,5 mL`, tepatnya di $V \approx 0{,}3–5{,}0\ \text{mL}$).
  - **Penilaian:** Label **`evaluate` (`C5`) dapat dipertahankan secara sah** sebagai *evaluating/critiquing experimental method & error* pada ambang `C4/C5` (terlebih hanya `1` dari `26` soal sehingga bebas gejala inflasi). Catatan transparansi: bila kriteria `C5` dibatasi secara sangat ketat hanya untuk penilaian data mentah eksperimen beranomali, maka `M03-Q04` berada di perbatasan atas `C4/C5`.

### 4.3 Fokus `M04` ($K_{sp}$, $Q_{sp}$, Pangkat Stoikiometri, Ion Senama, & Efek pH)
- Keempat soal bebas cacat perhitungan: $\text{Fe(OH)}_2$ memakai $4s^3$ (`Q01`), $Q_{sp}$ $\text{BaSO}_4$ memperhitungkan pengenceran volume total $50+50=100\ \text{mL}$ (`Q02`), ion senama $\text{AgCl}$ dalam $\text{CaCl}_2$ memperhitungkan $[\text{Cl}^-] = 2 \times 0{,}010\ \text{M}$ (`Q03`), dan kelarutan $\text{Mg(OH)}_2$ dalam buffer $\text{pH}=12$ menerapkan $[\text{OH}^-]^2 = (10^{-2})^2$ konstan disertai pergeseran Le Chatelier saat pengasaman (`Q04`).

### 4.4 Fokus `M05` (Sifat Koligatif, Massa Pelarut, Tanda Suhu, & Diagram Fasa)
- `M05-Q02` mencantumkan massa pelarut murni eksplisit (`250 g air`), membedakan $K_f = 1{,}86$ dari $K_b = 0{,}52$, dan menjaga tanda negatif $T_f = -0{,}744^\circ\text{C}$ (**Erratum E-10**). `M05-Q01` dan `M05-Q03` akurat secara stoikiometri partikel dan satuan Kelvin/liter.

### 4.5 Fokus `M06` (Klasifikasi, Sifat, Koagulasi, & Pembuatan Koloid)
- Klasifikasi larutan–koloid–suspensi (`Q01`) dan kabut/mentega (`Q02`) akurat penuh terhadap `BS 52–54`. Mekanisme koagulasi sol positif $\text{Fe(OH)}_3$ (`Q03`) dan identifikasi hidrolisis kondensasi (`Q04`) akurat secara sains, dengan catatan minor dokumentasi perluasan dari `BS 56–58` (`Aktivitas 1.15–1.16`).

### 4.6 Pemeriksaan Kedua Aset Media SVG
1. **`prototype/assets/kimia/ch1/kurva-titrasi-asam-lemah.svg`**
   - **Sumbu & Skala:** Sumbu Y (`pH 0–14`, `y = 290 - 17·pH`) dan sumbu X (`0–40 mL`, `x = 80 + 11·V`) proporsional linier. Garis acuan `pH = 7` berada di `y = 171` (tepat tengah).
   - **Titik Penting & Kurva:** Titik awal (`0 mL; pH 3,00` di `x=80, y=239`), titik setengah ekivalen (`12,5 mL; pH 5,00` di `x=218, y=205`), dan titik ekivalen (`25,0 mL; pH 8,85` di `x=355, y=140`) terplot presisi di atas lintasan kurva dengan penanda `Daerah Penyangga` (`5–20 mL`) dan rentang lengkap sebelum–tepat–sesudah ekivalen (`0–40 mL`, **Erratum E-11**).
   - **Keterbacaan & Fallback:** Kontras teks tinggi pada latar `#090d16`, tanpa tumpang-tindih label; `media.alt` pada `M03-Q03` dan `M03-Q04` memuat angka kunci lengkap bila gambar gagal dimuat. **Status Media: `PASS`.**
2. **`prototype/assets/kimia/ch1/diagram-fasa-koligatif.svg`**
   - **Sumbu & Batas Fasa:** Sumbu `P (atm)` dan `T (°C)`, wilayah `PADAT`, `CAIR`, `GAS`, garis padat–cair bergradien negatif khas anomali air, dan titik tripel larutan `T₁` berada di kiri-bawah titik tripel air `T₀` (`(185, 240)` vs `(215, 225)`).
   - **Titik Potong `1 atm` (`y = 145`):** Titik `K` (`174, 145`), `L` (`206, 145`), `M` (`385, 145`), `N` (`430, 145`) tepat terletak pada perpotongan garis `1 atm` dengan masing-masing kurva kesetimbangan air murni (biru solid) vs larutan nonelektrolit (kuning putus-putus). Catatan visual minor: ujung atas kurva cair–gas di kanan atas berada di belakang kotak legenda buram (`x=330..578, y=45..91`), namun tidak menutupi wilayah `K, L, M, N`, `T₀`, `T₁`, maupun label fasa.
   - **Kesesuaian Soal & Fallback:** Identik dengan pertanyaan dan pembahasan `M05-Q04`; istilah `Tekanan Otomatis` (**Erratum E-07**) tidak muncul; `media.alt` mendeskripsikan urutan `K–L–M–N` lengkap. **Status Media: `PASS`.**

---

## 5. Distribusi Bloom & Verifikasi Cakupan 14 TP

### 5.1 Distribusi Bloom & Tingkat Kesulitan (26 Butir)

| Level Bloom (`cognitive_level`) | Jumlah Saat Ini (`v1.1`) | Catatan Pemeriksaan Akademis |
|---|---:|---|
| `C1` (`remember`) | `0` | Wajar: seluruh butir menuntut pemahaman konsep, kalkulasi, atau analisis, bukan hafalan mentah. |
| `C2` (`understand`) | `5` (`6` jika `M01-Q02` diturunkan ke `C2`) | Jujur dan sesuai pada `M01-Q01`, `M02-Q02`, `M05-Q01` (`C2/C3`), `M06-Q01`, `M06-Q02`. |
| `C3` (`apply`) | `12` (`11` jika `M01-Q02` menjadi `C2`) | Mencakup seluruh perhitungan langsung dan klasifikasi berbasis aturan (`M01-Q04`, `M02-Q01/Q03`, `M03-Q01/Q02`, `M04-Q01/Q02/Q03`, `M05-Q02/Q03`, `M06-Q04`). |
| `C4` (`analyze`) | `8` | Terverifikasi analitis (multi-faktor, diagnosis campuran, grafik/diagram, pergeseran kesetimbangan, koagulasi). |
| `C5` (`evaluate`) | `1` | `M03-Q04` sah pada evaluasi pemilihan indikator & dampak galat (ambang `C4/C5`). |
| `C6` (`create`) | `0` *(di Battle)* | `TP 1.14` pembuatan produk koloid dialokasikan tepat ke Non-Battle `KIM12-NB-03`. |
| **Total** | **`26`** | Tingkat kesulitan: `easy = 8`, `medium = 14`, `hard = 4`. |

### 5.2 Audit Ketercakupan 14 Tujuan Pembelajaran (TP Bab I)

| Kode TP | Deskripsi Singkat BG (`hlm. 24`) | Jalur Asesmen | Butir Pengukur | Status Keterukuran |
|---|---|---|---|---|
| `TP 1.01` | Sifat & konsep asam basa | Battle `M01` + Non-Battle `NB-01` | `M01-Q01`, `M01-Q02`* (+ `NB-01` indikator alam) | Terukur (*`M01-Q02` butuh revisi `(aq)`*) |
| `TP 1.02` | Kekuatan & pH asam basa kuat | Battle `M01` | `M01-Q03`, `M01-Q04` | Terukur penuh |
| `TP 1.03` | pH pada asam basa lemah | Battle `M02` | `M02-Q01` | Terukur (`[H⁺]` & `α`; selangkah ke pH) |
| `TP 1.04` | pH pada garam / hidrolisis | Battle `M02` | `M02-Q02`, `M02-Q03` | Terukur penuh |
| `TP 1.05` | pH pada larutan penyangga | Battle `M02` | `M02-Q04`, `M02-Q05`, `M02-Q06` | Terukur penuh |
| `TP 1.06` | Besaran stoikiometri dalam larutan | Battle `M03` | `M03-Q01`, `M03-Q02` | Terukur penuh |
| **`TP 1.07`** | Mempraktikkan titrasi asam basa | **Non-Battle `NB-02`** | Rubrik praktik titrasi duplo + kurva | Terjaga di Non-Battle (sah) |
| `TP 1.08` | Menganalisis kurva titrasi asam basa | Battle `M03` | `M03-Q03`, `M03-Q04` | Terukur penuh (dengan SVG kurva) |
| `TP 1.09` | Kelarutan & hasil kali kelarutan | Battle `M04` | `M04-Q01`, `M04-Q03` | Terukur penuh |
| `TP 1.10` | Prediksi pengendapan ($Q_{sp}$ vs $K_{sp}$) | Battle `M04` | `M04-Q02` | Terukur penuh |
| `TP 1.11` | Hubungan pH dengan kelarutan/$K_{sp}$ | Battle `M04` | `M04-Q04` | Terukur penuh |
| `TP 1.12` | Jumlah zat terlarut & sifat koligatif | Battle `M05` | `M05-Q01`, `M05-Q02`, `M05-Q03`, `M05-Q04` | Terukur penuh (termasuk diagram $P–T$) |
| `TP 1.13` | Konsep, jenis, sifat, pembuatan koloid | Battle `M06` | `M06-Q01`, `M06-Q02`, `M06-Q03`, `M06-Q04` | Terukur penuh |
| **`TP 1.14`** | Membuat produk koloid | **Non-Battle `NB-03`** | Rubrik proyek produk koloid (`C6`) + keselamatan | Terjaga di Non-Battle (sah) |

---

## 6. Temuan Sumber, Provenance, & Konsistensi Overlay

1. **Integritas `v1.0` $\to$ `v1.1-revisions` $\to$ `canonical-v1.1`:** Seluruh 6 misi identik antara `canonical-v1.1.json` dan hasil overlay `v1.1-revisions.json`; perubahan redaksional antara `v1.0` dan `v1.1` tercatat hanya pada perbaikan spasi `M02-Q01` dan kalibrasi Bloom `M01-Q03` (`C3->C4`) serta `M03-Q04` (`C4->C5`) dengan justifikasi eksplisit.
2. **Orisinalitas (*Decision 009*):** Pemeriksaan silang terhadap seluruh `Contoh`, `Ayo Berlatih`, `Tabel 1.2–1.5`, serta `Ayo Cek Pemahaman` Bab I (`BS 11–64`, `BG 37–59`) mengonfirmasi bahwa tidak ada satu pun butir yang menyalin soal buku teks; seluruh pasangan senyawa, angka konsentrasi, nilai $K_a/K_{sp}$, kurva titrasi, dan diagram fasa disusun orisinal.
3. **Catatan Ketepatan Halaman & Cakupan Sumber:**
   - Rujukan BS `10–58` selaras dengan subbab yang diuji (`M01–M06`), termasuk penghindaran galat $\text{CaCl}_2(s)$, `pH = pOH`, serta $K_f/K_b$/tanda minus $T_f$.
   - Dua perincian halaman BG pada `M02-Q01` (`39-44` vs `39-43`) dan `M05-Q01` (`48-50` vs `49-51`) serta penegasan perluasan konsep `Aktivitas 1.15–1.16` pada `M06-Q03` dan `M06-Q04` berstatus `MINOR`.

---

## 7. Rekomendasi Tindak Lanjut (Menunggu Persetujuan Pengguna)

Sesuai instruksi mode `READ-ONLY`, **tidak ada satu pun berkas produksi atau repository yang diubah**. Jika Anda menyetujui temuan laporan ini, langkah revisi terarah yang disarankan sebelum menutup Sub-Batch 1A adalah:

1. **Wajib (`REVISION_REQUIRED`):** Perbaiki persamaan dan konteks reaksi asam–basa Lewis pada `KIM12-C01-M01-Q02` melalui lapisan `v1.1-revisions.json` $\to$ `canonical-v1.1.json` $\to$ `pool-kimia-KIM12-C01.json` agar tidak mencantumkan pembentukan `[\text{AlCl}_4]^-(aq)` di dalam air (dan selaraskan label `C2`/`C3` sesuai bentuk akhir stem).
2. **Opsional Bersamaan (`MINOR`):** Rapikan rujukan halaman BG pada `M02-Q01` (`27, 39-43`), `M05-Q01` (`29-31, 49-51`), serta catatan sumber `Aktivitas 1.15–1.16` pada `M06-Q03` dan `M06-Q04`.
3. Setelah revisi kecil tersebut diverifikasi, **Sub-Batch 1A siap dinyatakan selesai final** dan pekerjaan dapat berlanjut ke **Sub-Batch 1B (Bab II: Elektrokimia)**.
