# KIM12 — Mission & Assessment Allocation v1.1 (Kimia Kelas XII)

**Mata Pelajaran:** Kimia SMA/MA Kelas XII — Kurikulum Merdeka (`tka-kimia`)  
**Repository / Branch:** `Rifkiaditya04/rpg-kelas-XII` / `visual-refresh`  
**Tahap:** Tahap 2 — *Mission & Assessment Allocation* (Pondasi Baru Lintas Mata Pelajaran v1.1)  
**Status:** Rancangan alokasi selesai — **STOP sebelum tahap produksi soal** (belum ada authoring soal, canonical/overlay JSON, Phase 4 pool, maupun pembuatan SVG).

---

## 1. Dasar dan Ruang Lingkup

### 1.1 Dokumen Otoritatif Acuan
1. `Alur Kerja Proyek/00-PONDASI-BARU-LINTAS-MATA-PELAJARAN.md` (9 prinsip lintas mapel + adaptasi Kimia L136).
2. `Alur Kerja Proyek/00-MASTER-CONTROL-v1.1.md` & `Alur Kerja Proyek/00-MASTER-CONTROL.md`.
3. `Alur Kerja Proyek/SOP-PRODUKSI-BANK-SOAL-BATCH-v2.0.md`.
4. `Alur Kerja Proyek/PROJECT LOG/decisions/009-content-source-and-copyright-safe-pipeline.md` (*clean-room authoring*).

### 1.2 Dokumen Pemetaan & Verifikasi Sumber Kimia
- Buku sumber utama: **Buku Siswa (BS)** *Kimia untuk SMA/MA Kelas XII* (`210` hlm. isi cetak / `224` PDF) dan **Buku Panduan Guru (BG)** (`202` hlm. isi cetak / `216` PDF), Kemendikbudristek 2022.
- Dokumen Tahap 1 & Tahap 1B yang dirujuk:
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-whole-book-source-inventory-v1.1.md`
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C01-master-source-map.md` (Bab I — *Larutan dan Koloid*, `14 TP`)
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C02-master-source-map.md` (Bab II — *Elektrokimia*, `6 TP`)
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C03-master-source-map.md` (Bab III — *Gugus Fungsi dalam Senyawa Karbon*, `5 TP`)
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C04-master-source-map.md` (Bab IV — *Makromolekul Organik*, `6 TP`)
  - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-targeted-source-and-errata-verification-v1.1.md`
  - Riwayat log: `110-...` dan `111-...`.
- Total ruang lingkup: **4 bab**, seluruh subbab BS (`A–E` Bab I–III, `A–G` Bab IV), dan seluruh **31 butir Tujuan Pembelajaran (TP)** resmi BG (`14 + 6 + 5 + 6`).
- Batas tahap: dokumen ini hanya menetapkan arsitektur alokasi misi battle, asesmen non-battle, kebutuhan visual, dan pagar produksi *errata*; tidak memproduksi soal, tidak mengedit Master Control/runtime, dan tidak menetapkan kuota soal seragam.

---

## 2. Prinsip Alokasi

1. **Prinsip Tanpa Kuota (*No Artificial Quotas*):** Jumlah misi per bab (6 di Bab I, 3 di Bab II, 3 di Bab III, 3 di Bab IV = **15 misi kandidat**) dan rentang estimasi butir per misi diturunkan murni dari kepadatan konsep, jumlah TP, variasi proses kognitif (konseptual, interpretasi visual/data, stoikiometri/perhitungan), serta kelayakan uji tanpa redundansi.
2. **Pemisahan Tegas Battle vs Non-Battle:**
   - **Battle (Objektif RPG):** Mengukur pemahaman konsep/submikroskopik, klasifikasi/tata nama, interpretasi diagram/grafik/tabel, prediksi berbasis prinsip, perhitungan kimia terarah, dan penalaran data/fenomena.
   - **Non-Battle (Asesmen Kinerja / Proyek / Portofolio Aman):** Menampung kompetensi praktikum basah, perancangan alat/eksperimen, observasi produk nyata rumah tangga, pembuatan produk koloid, dan proyek evaluasi diet/limbah plastik yang tidak valid diklaim terukur oleh pilihan ganda.
   - **Dual-Channel (`Battle + Non-Battle`):** Diterapkan bila satu TP memiliki sisi pemahaman konseptual/prediksi (valid di battle) sekaligus keterampilan merakit/menguji fisik (wajib non-battle), misalnya `TP 2.03` (rancangan sel elektrokimia) dan `TP 3.04` (pola reaksi vs prosedur uji basah).
3. **Pengendalian Redundansi & Variasi Kognitif:** Soal tidak boleh mengulang kompetensi yang sama hanya dengan mengganti angka atau senyawa. Penetapan Bloom `C1–C5` pada soal battle dilakukan jujur sesuai tuntutan proses berpikir nyata; `C6` (*Mencipta/Merancang produk atau percobaan nyata*) hanya ditempatkan pada jalur **Non-Battle**, dan soal hitung sederhana tidak otomatis diberi label `C4`.
4. **Keselamatan Praktikum & Pagar Errata:** Aktivitas lab berisiko tinggi (asam/basa kuat, garam logam berat, metanol toksik, $\text{H}_2\text{SO}_4$ pekat, diklorometana, $\text{Br}_2/\text{CCl}_4$, $\text{HCrO}_4$, $\text{HNO}_3$, reagen pekat uji karbohidrat/protein) dilarang menjadi prosedur praktikum battle. Seluruh `CONFIRMED_ERRATUM` dan `SOURCE_AMBIGUITY` dari laporan Tahap 1B wajib dikoreksi di tingkat fakta desain butir tanpa meniru kekeliruan BS/BG.

---

## 3. Peta Alokasi Keseluruhan (4 Bab, Seluruh Subbab BS, & 31 TP)

*Catatan penomoran TP:* Menggunakan kode penelusuran `TP <Bab>.<Nomor Urut BG>` sesuai urutan eksplisit pada halaman tujuan pembelajaran BG (`Bab I: BG 24`, `Bab II: BG 64`, `Bab III: BG 110`, `Bab IV: BG 136`).

| Bab | Subbab / Materi BS | TP Sasaran | Kompetensi yang Diukur | Bentuk Asesmen | Alasan Alokasi | Catatan Sumber |
|---|---|---|---|---|---|---|
| **Bab I** | `A. Sifat & Konsep Asam Basa`; `B. Kekuatan & pH Asam Basa` | `TP 1.01`, `TP 1.02` | Membedakan teori Arrhenius, Brønsted-Lowry (konjugat/amfoter), Lewis; menghubungkan struktur (polarisasi/asam okso) dengan kekuatan asam-basa; menentukan pH asam/basa kuat melalui $K_w$ | **Battle** (`KIM12-C01-M01`) + **Non-Battle** (`Aktivitas 1.2` indikator alami) | Teori asam-basa menjadi fondasi konseptual langsung kekuatan ionisasi dan pH asam/basa kuat; pembuatan ekstrak indikator alami butuh unjuk kerja | `BS 6–17` (PDF `20–31`); `BG 24, 25–27, 32–38` |
| **Bab I** | `C.1 Asam & Basa Lemah`; `C.2 Hidrolisis Garam`; `C.3 Larutan Penyangga` | `TP 1.03`, `TP 1.04`, `TP 1.05` | Mendiagnosis jenis sistem kesetimbangan homogen (ionisasi parsial vs hidrolisis garam vs larutan penyangga), menghitung pH tiap sistem, menganalisis mekanisme penyangga & pH darah | **Battle** (`KIM12-C01-M02`) | Ketiga sistem paling efektif diuji terintegrasi agar peserta didik dapat membedakan spesi sisa pencampuran; mencegah pengulangan soal rumus terpisah | `BS 18–26` (PDF `32–40`); `BG 24, 27–28, 39–45, 58–59` *(Pagar E-02)* |
| **Bab I** | `C.4 Stoikiometri Larutan`; `C.5 Titrasi Asam Basa` | `TP 1.06`, `TP 1.07`, `TP 1.08` | Menghitung besaran stoikiometri reaksi larutan (pereaksi pembatas/netralisasi/pengendapan valid); membaca kurva titrasi, titik ekivalen, dan memilih indikator (`TP 1.06, 1.08`); praktik titrasi fisik (`TP 1.07`) | **Battle** (`KIM12-C01-M03`: `TP 1.06, 1.08`) & **Non-Battle** (`TP 1.07`) | Keterampilan buret/titik akhir nyata (`TP 1.07`) tidak dapat diukur oleh MCQ; penalaran stoikiometri & analisis kurva (`TP 1.06, 1.08`) sangat objektif di battle | `BS 27–34, 64` (PDF `41–48, 78`); `BG 24, 28–29, 46–48` *(Pagar E-01, E-08, E-11)* |
| **Bab I** | `C.6 Kelarutan & Hasil Kali Kelarutan` ($K_{sp}$) | `TP 1.09`, `TP 1.10`, `TP 1.11` | Menghubungkan $s$ dan $K_{sp}$, memprediksi pengendapan via $Q_{sp}$ vs $K_{sp}$, menganalisis efek ion senama dan perubahan pH terhadap kelarutan | **Battle** (`KIM12-C01-M04`) | Kesetimbangan heterogen garam sukar larut memerlukan pemodelan $Q_{sp}$–$K_{sp}$ dan pengaruh pH tersendiri, berbeda dari netralisasi/titrasi | `BS 35–37` (PDF `49–51`); `BG 24, 29` *(Pagar E-09)* |
| **Bab I** | `D. Sifat Koligatif Larutan` | `TP 1.12` | Menghubungkan molalitas/fraksi mol/molaritas & faktor van 't Hoff ($i$) dengan $\Delta P, \Delta T_f, \Delta T_b, \pi$, menafsirkan diagram fasa $P–T$ & plot Raoult, aplikasi osmosis/isotonik | **Battle** (`KIM12-C01-M05`) | Memadukan pembedaan elektrolit vs nonelektrolit, interpretasi grafik/diagram fasa, dan perhitungan terarah dengan kontrol satuan pelarut | `BS 38–52` (PDF `52–66`); `BG 24, 29–31, 48–51` *(Pagar E-07, E-10)* |
| **Bab I** | `E. Koloid` | `TP 1.13`, `TP 1.14` | Membedakan larutan–koloid–suspensi, mengklasifikasikan jenis koloid, menganalisis sifat & pembuatan koloid (`TP 1.13`); membuat produk koloid & videonya (`TP 1.14`) | **Battle** (`KIM12-C01-M06`: `TP 1.13`) & **Non-Battle** (`TP 1.14` proyek) | Pemahaman jenis/sifat/pembuatan koloid tepat diuji konseptual di battle; pembuatan produk pangan/sabun (`BS 58–59`) menuntut asesmen produk | `BS 52–59` (PDF `66–73`); `BG 24, 31–32, 51–53` |
| **Bab II** | `A. Elektrolit`; `B. Reaksi Redoks` | `TP 2.01`, `TP 2.02` | Menjelaskan daya hantar berdasarkan spesi partikel/ion (kuat, lemah, nonelektrolit); menentukan biloks, oksidator/reduktor, dan menyetarakan setengah reaksi redoks | **Battle** (`KIM12-C02-M07`) + **Non-Battle** (`Aktivitas 2.1` uji daya hantar) | Representasi submikroskopik larutan & penyetaraan redoks menjadi prasyarat langsung pembacaan setengah reaksi di sel elektrokimia | `BS 65–75` (PDF `79–89`); `BG 64–66, 72–84, 98–100` *(Pagar E-03, E-14)* |
| **Bab II** | `C. Sel Elektrokimia` (Sel Volta & Sel Elektrolisis) | `TP 2.03`, `TP 2.04` | Membedakan sel Galvani/Volta vs sel elektrolisis (polaritas, kespontanan, reaksi anode/katode, aliran $e^-$ & ion, notasi sel standar, elektrolisis kualitatif $\text{CuSO}_4$ & air) serta merakit sel nyata | **Battle** (`KIM12-C02-M08`: rancangan konseptual & perbandingan) & **Non-Battle** (`TP 2.03` perakitan fisik `Aktivitas 2.2` & demo `2.4`) | Pengukuran notasi sel, peran jembatan garam, dan reaksi elektrode kualitatif valid di battle, sedangkan perangkaian alat fisik masuk kinerja | `BS 76–87` (PDF `90–101`); `BG 64, 66–68, 85–93` *(Pagar Faraday `NOT_IN_SCOPE`, E-13)* |
| **Bab II** | `D. Potensial Elektrode Standar`; `E. Aplikasi Elektrokimia` | `TP 2.05`, `TP 2.06` | Menggunakan SHE & deret $E^\circ$ untuk membandingkan kereaktifan logam, menghitung $E^\circ_{\text{sel}}$, memprediksi kespontanan & keterendapan kation elektrolisis; menganalisis `electroplating` & baterai Li-ion | **Battle** (`KIM12-C02-M09`) + **Non-Battle** (`Aktivitas 2.5` kajian STLM mobil listrik) | Perhitungan $E^\circ_{\text{sel}}$ (tanpa mengalikan koefisien) + analisis aplikasi pelapisan & baterai *charge/discharge* cocok untuk battle; kajian literatur STLM masuk portofolio | `BS 88–103` (PDF `102–117`); `BG 64, 69–71, 94–108` *(Pagar Faraday `NOT_IN_SCOPE`, E-16)* |
| **Bab III** | `A. Rantai Karbon`; `B. Gugus Fungsi`; `C. Tata Nama IUPAC` | `TP 3.01`, `TP 3.02`, `TP 3.03` | Memahami senyawa organik pada organisme/obat, mengidentifikasi 12 gugus fungsi, menjelaskan tren titik didih/kepolaran dari interaksi antarmolekul, serta memberi nama IUPAC sesuai prioritas `Tabel 3.3` | **Battle** (`KIM12-C03-M10`) + **Non-Battle** (`Aktivitas 3.4` observasi komposisi kosmetik/rumah tangga) | Menggabungkan identifikasi gugus, penalaran struktur–sifat fisis, dan penamaan IUPAC berbasis struktur visual agar tidak sekadar hafalan teks | `BS 109–121` (PDF `123–135`); `BG 110–113, 115–123` *(Pagar E-17, E-19)* |
| **Bab III** | `D. Reaksi-Reaksi Spesifik pada Gugus Fungsi` | `TP 3.04` | Mengidentifikasi dan memprediksi produk reaksi substitusi, eliminasi (Zaitsev), adisi & reduksi karbonil, oksidasi alkohol selektif (`PCC` vs kuat), uji Fehling/Tollens, esterifikasi, dan saponifikasi | **Battle** (`KIM12-C03-M11`: prediksi & analisis skema reaksi) & **Non-Battle** (`Aktivitas 3.6–3.7` / `BG 131` lab basah aman) | Mekanisme & transformasi produk reaksi organik terukur kuat secara konseptual/visual di battle; praktikum berbahan toksik/korosif dikeluarkan dari battle | `BS 122–134` (PDF `136–148`); `BG 110, 114, 124–134` *(Pagar E-04, Safety Lab)* |
| **Bab III** | `E. Beberapa Senyawa Organik Penting & Manfaatnya` *(terintegrasi jalur pembuatan dari `D`)* | `TP 3.05` | Menjelaskan manfaat, risiko toksisitas, dan jalur pembuatan industri/terapan metanol, etanol, asetaldehida, aseton, asam asetat, ester aroma buah, biodiesel, sabun, dan amina | **Battle** (`KIM12-C03-M12`) + **Non-Battle** (`BG 132` proyek/studi kasus tambahan) | **Menjamin Subbab E BS (`135–138`) tidak hilang** meskipun absen di tabel Skema JP BG; memfokuskan penerapan kimia organik dalam produk sehari-hari & industri | `BS 130–138` (PDF `144–152`); `BG 110, 132` *(Pagar E-18, E-19)* |
| **Bab IV** | `A. Pengertian & Struktur Polimer`; `B. Reaksi Polimerisasi`; `C. Jenis-Jenis Polimer` | `TP 4.01`, `TP 4.02` *(unit ulang)*, `TP 4.03`, `TP 4.04` *(klasifikasi)* | Membedakan makromolekul, monomer, unit ulang, dan derajat polimerisasi; menamai polimer; membandingkan adisi (inisiasi–propagasi–terminasi) vs kondensasi; mengklasifikasikan jenis polimer | **Battle** (`KIM12-C04-M13`) | Menghubungkan struktur monomer dan gugus fungsional (`Bab III`) dengan mekanisme pembentukan rantai makromolekul secara visual & logis | `BS 145–155` (PDF `159–169`); `BG 136–139, 144–152` *(Pagar E-05)* |
| **Bab IV** | `D. Hubungan Struktur & Sifat Polimer`; `E. Plastik` | `TP 4.02` *(arsitektur rantai)*, `TP 4.04` *(plastik)*, `TP 4.05` | Menganalisis pengaruh rantai linier, bercabang, dan ikatan silang pada sifat termal (termoplastik/termoset/elastomer); membedakan plastik komersial (`LDPE/HDPE/PVC/PS/PET/PTFE/SBR`), kode 1–7, dan risiko-manfaat degradasi plastik | **Battle** (`KIM12-C04-M14`) & **Non-Battle** (`Aktivitas 5.1` BS `162` & desain pengelolaan sampah plastik `BG 142`) | Penalaran struktur–sifat dan evaluasi dampak lingkungan plastik cocok untuk battle, sedangkan audit rumah & perancangan sistem daur ulang masuk proyek | `BS 155–166` (PDF `169–180`); `BG 136, 140–141, 151–156` *(Pagar E-05, E-06)* |
| **Bab IV** | `F. Polimer Alam`; `G. Biopolimer Organik` (+ batas `Pengayaan 1–3`) | `TP 4.04` *(polimer alam)*, `TP 4.06` | Mengidentifikasi polimer alam vs non-polimer (lipida bukan polimer); menganalisis monomer & ikatan khas karbohidrat (glikosidik, pati vs selulosa), protein (peptida, tingkat struktur/denaturasi), dan asam nukleat (nukleotida DNA/RNA) | **Battle** (`KIM12-C04-M15`) & **Non-Battle** (`Proyek Mandiri` diet `BS 173` & batasan aman `Pengayaan 2–3`) | Fokus pada identifikasi struktur, jenis ikatan, dan fungsi biologis biopolimer tanpa terjebak hafalan definisi; proyek diet & uji lab basah masuk non-battle | `BS 167–185` (PDF `181–199`); `BG 136, 142–143, 156–169` *(Pagar E-20, Safety Lab)* |

---

## 4. Rancangan Misi Kandidat (15 Misi)

> **Catatan Status Angka Butir:** Seluruh kolom *Estimasi Kebutuhan Butir* di bawah ini adalah **estimasi awal berbasis kebutuhan pengukuran kompetensi**, bukan target produksi tetap. Jumlah butir final baru dikunci setelah penulisan & pemeriksaan keunikan setiap butir pada Tahap Produksi.

### Bab I — Larutan dan Koloid (6 Misi: `KIM12-C01-M01` s.d. `M06`)

1. **`KIM12-C01-M01` — Konsep Teori Asam-Basa & Kekuatan Spesi (`Subbab A–B`)**
   - **TP Sasaran:** `TP 1.01`, `TP 1.02`
   - **Konsep Esensial:** Teori Arrhenius, Brønsted-Lowry (pasangan konjugasi, amfoter), Lewis; kekuatan asam halida/okso; autoionisasi air ($K_w$); pH asam/basa kuat (monoprotik & diprotik $\text{H}_2\text{SO}_4$).
   - **Kompetensi Diukur:** Memilah pasangan asam-basa konjugasi atau asam/basa Lewis dalam reaksi kimia; menalar faktor keelektronegatifan/polarisasi asam okso; menghitung pH asam/basa kuat.
   - **Estimasi Kebutuhan Butir:** 4–5 butir.
   - **Bentuk Instrumen:** Soal battle pilihan ganda (konseptual reaksi + kalkulasi pH dasar).
   - **Kebutuhan Gambar/Representasi:** Opsional ringan; bila menampilkan asam okso dapat memakai rumus struktur teks atau SVG sederhana membandingkan jumlah atom O terminal.
   - **Potensi Level Kognitif:** `C2` (membedakan teori/amfoter), `C3` (menghitung pH asam/basa kuat), `C4` (menganalisis kekuatan relatif seri asam okso dari struktur).
   - **Alasan Pengelompokan:** Teori asam-basa (`A`) menjelaskan mengapa asam kuat terionisasi sempurna (`B`); penggabungan mencegah misi `A` terlalu tipis.
   - **Risiko Tumpang Tindih:** Berbatasan dengan `M02` (asam/basa lemah). Batas tegas: `M01` hanya mencakup spesi kuat ($\alpha = 1$) dan identifikasi konseptual teori; seluruh kesetimbangan $K_a/K_b$ masuk `M02`.

2. **`KIM12-C01-M02` — Kesetimbangan Ion: Asam/Basa Lemah, Hidrolisis Garam, & Larutan Penyangga (`Subbab C.1–C.3`)**
   - **TP Sasaran:** `TP 1.03`, `TP 1.04`, `TP 1.05`
   - **Konsep Esensial:** Tetapan $K_a, K_b, \alpha$; hidrolisis parsial/total garam & penentuan sifat asam-basa-netral; sistem penyangga asam/basa lemah + konjugatnya, kapasitas/daya tahan buffer pada pengenceran & penambahan sedikit asam/basa, serta sistem penyangga darah (asidosis/alkalosis).
   - **Kompetensi Diukur:** Mendiagnosis spesi dominan setelah pencampuran (ionisasi tunggal vs buffer vs hidrolisis); menghitung pH ketiga sistem (wajib koreksi $\text{pOH} \to \text{pH}$ per **Erratum E-02**); menalar perubahan pH sistem penyangga.
   - **Estimasi Kebutuhan Butir:** 5–6 butir (cakupan 3 submateri padat & 3 TP).
   - **Bentuk Instrumen:** Soal battle pilihan ganda (kasus konseptual campuran, hitungan pH terstruktur, penalaran fisiologis buffer).
   - **Kebutuhan Gambar/Representasi:** Tidak wajib gambar SVG; cukup data tabel/persamaan terformat pada stem soal.
   - **Potensi Level Kognitif:** `C2` (mengklasifikasi jenis hidrolisis garam), `C3` (menghitung pH lemah/hidrolisis/buffer), `C4` (mendiagnosis campuran pembentuk buffer vs hidrolisis & menganalisis gangguan kesetimbangan asidosis/alkalosis).
   - **Alasan Pengelompokan:** Ketiga subbab sering tertukar saat peserta didik menentukan rumus yang tepat dari reaksi netralisasi parsial vs sempurna; penyatuan menguji kemampuan *memilah sistem*, bukan sekadar menghafal 3 rumus terpisah.
   - **Risiko Tumpang Tindih:** Berbatasan dengan `M03` (titik ekivalen titrasi asam lemah–basa kuat). Batas tegas: `M02` memfokuskan larutan tunggal/campuran statis dan buffer darah; `M03` memfokuskan pembacaan kurva volume–pH kontinu dan pemilihan indikator.

3. **`KIM12-C01-M03` — Stoikiometri Larutan, Kurva Titrasi, & Indikator Asam-Basa (`Subbab C.4–C.5`)**
   - **TP Sasaran:** `TP 1.06`, `TP 1.08` *(sedangkan `TP 1.07` dialokasikan ke Non-Battle)*
   - **Konsep Esensial:** Pereaksi pembatas reaksi larutan (netralisasi, pengendapan garam tidak larut yang valid, pembentukan gas); analisis kurva titrasi asam-basa (daerah penyangga, titik ekivalen $\text{pH}=7$ vs $\neq 7$, lonjakan pH); pemilihan indikator berdasarkan trayek perubahan warna.
   - **Kompetensi Diukur:** Menentukan pereaksi pembatas & besaran produk/pH campuran larutan valid (**tolak $\text{CaCl}_2(s)$ per Erratum E-01**); membaca titik ekivalen pada grafik titrasi (mencakup sebelum–tepat–sesudah ekivalen per **Erratum E-11**); memilih indikator paling tepat bagi titrasi asam lemah/basa lemah.
   - **Estimasi Kebutuhan Butir:** 4–5 butir.
   - **Bentuk Instrumen:** Soal battle pilihan ganda (1–2 butir berbasis grafik kurva titrasi + data trayek indikator, 2–3 butir stoikiometri larutan & pereaksi pembatas).
   - **Kebutuhan Gambar/Representasi:** **WAJIB SVG kurva titrasi pH vs volume titran** (menampilkan wilayah sebelum, tepat di, dan sesudah titik ekivalen).
   - **Potensi Level Kognitif:** `C3` (menghitung kadar/volume ekivalen & pereaksi pembatas larutan), `C4` (menganalisis kurva titrasi untuk menyimpulkan jenis analit/titran & menilai kecocokan trayek indikator), `C5` (mengevaluasi ketepatan pilihan indikator berdasarkan kesalahan titrasi minimal).
   - **Alasan Pengelompokan:** Stoikiometri larutan (`C.4`) merupakan mesin hitung langsung bagi analisis titrasi (`C.5`).
   - **Risiko Tumpang Tindih:** Jangan mengulang soal hidrolisis murni dari `M02`; di `M03`, fokus harus pada stoikiometri multijenis reaksi (pengendapan/gas/netralisasi) dan pembacaan kurva/indikator titrasi.

4. **`KIM12-C01-M04` — Kelarutan, Hasil Kali Kelarutan ($K_{sp}$), & Efek Ion Senama / pH (`Subbab C.6`)**
   - **TP Sasaran:** `TP 1.09`, `TP 1.10`, `TP 1.11`
   - **Konsep Esensial:** Persamaan kesetimbangan garam sukar larut, hubungan $s$ dan $K_{sp}$ (stoikiometri $1:1$, $1:2$, $1:3$, $2:3$), kuosien reaksi $Q_{sp}$ vs $K_{sp}$ untuk prediksi pengendapan, pengaruh ion senama, dan hubungan pH dengan kelarutan hidroksida/garam basa.
   - **Kompetensi Diukur:** Mengonversi $s \leftrightarrow K_{sp}$; membandingkan $Q_{sp}$ dan $K_{sp}$ dari pencampuran dua larutan untuk memprediksi terbentuk/tidaknya endapan (data $K_{sp}$ valid per **Erratum E-09**); menganalisis bagaimana penurunan/kenaikan pH mengubah kelarutan suatu endapan hidroksida.
   - **Estimasi Kebutuhan Butir:** 4 butir.
   - **Bentuk Instrumen:** Soal battle pilihan ganda (kombinasi konseptual efek ion senama/pH dan hitungan $K_{sp}$/$Q_{sp}$).
   - **Kebutuhan Gambar/Representasi:** Tidak wajib gambar SVG (tabel data $K_{sp}$ ringkas dapat dimuat bersih dalam stimulus teks).
   - **Potensi Level Kognitif:** `C2` (memaknai syarat jenuh/mengendap $Q_{sp}$ vs $K_{sp}$), `C3` (menghitung $s$, $K_{sp}$, atau kelarutan dalam ion senama/pH tertentu), `C4` (menganalisis urutan pengendapan bertingkat atau dampak pengasaman terhadap kelarutan endapan selektif).
   - **Alasan Pengelompokan:** Tiga TP spesifik (`1.09–1.11`) membentuk satu paket kesetimbangan heterogen yang kohesif dan terpisah jelas dari `C.4`.
   - **Risiko Tumpang Tindih:** Minimal terhadap `M03` sepanjang `M03` membahas reaksi pengendapan stoikiometrik satu arah dan `M04` membahas kelarutan reversibel $K_{sp}$/$Q_{sp}$/pH.

5. **`KIM12-C01-M05` — Sifat Koligatif Larutan & Diagram Fasa $P–T$ (`Subbab D`)**
   - **TP Sasaran:** `TP 1.12`
   - **Konsep Esensial:** Satuan molalitas ($m$) vs fraksi mol ($X$) vs molaritas ($M$); faktor van 't Hoff ($i = 1 + (n-1)\alpha$) untuk membedakan elektrolit vs nonelektrolit; $\Delta P$ (Raoult), $\Delta T_f$, $\Delta T_b$, dan tekanan osmosis ($\pi$); pembacaan diagram fasa $P–T$ air vs larutan; fenomena isotonik/hipotonik/hipertonik & pencairan salju.
   - **Kompetensi Diukur:** Membandingkan besar efek koligatif antarlarutan berbeda konsentrasi & derajat ionisasi; membaca pergeseran kurva tekanan uap/beku/didih pada diagram fasa; menghitung nilai koligatif atau $M_r$ zat terlarut (memastikan massa pelarut eksplisit, konstanta $K_b/K_f$ tepat, dan tanda minus pada $T_f$ per **Erratum E-10**).
   - **Estimasi Kebutuhan Butir:** 4–5 butir.
   - **Bentuk Instrumen:** Soal battle pilihan ganda (interpretasi diagram fasa/konsep partikel + komparasi elektrolit vs nonelektrolit + kalkulasi terarah).
   - **Kebutuhan Gambar/Representasi:** **WAJIB SVG diagram fasa $P–T$** pelarut murni vs larutan (atau grafik $X_{\text{pelarut}}$ vs $P$) untuk menguji `TP 1.12` secara visual.
   - **Potensi Level Kognitif:** `C2` (menjelaskan mengapa partikel terlarut menurunkan tekanan uap), `C3` (menghitung $\Delta T_f, \Delta T_b, \pi, \Delta P$ termasuk faktor $i$), `C4` (menganalisis diagram fasa $P–T$ atau membandingkan efektivitas beberapa larutan infus/antifreeze pada konsentrasi berbeda).
   - **Alasan Pengelompokan:** Keempat sifat koligatif berakar pada prinsip tunggal yang sama (jumlah partikel terlarut per satuan pelarut).
   - **Risiko Tumpang Tindih:** Tumpang tindih dengan `M07` (elektrolit). Di `M05`, ionisasi hanya dipakai sebagai jumlah partikel efektif ($i$) untuk sifat koligatif; di `M07`, fokusnya adalah hantaran listrik arus searah/bolak-balik.

6. **`KIM12-C01-M06` — Sistem Koloid: Jenis, Sifat, & Pembuatan (`Subbab E`)**
   - **TP Sasaran:** `TP 1.13` *(sedangkan `TP 1.14` dialokasikan ke Non-Battle)*
   - **Konsep Esensial:** Pembeda ukuran partikel/kestabilan larutan–koloid–suspensi; 8 jenis koloid (sol, aerosol, emulsi, buih, gel/padat); sifat koloid (efek Tyndall, gerak Brown, elektroforesis, adsorpsi, koagulasi, koloid pelindung, dialisis, liofil/liofob); cara pembuatan (kondensasi vs dispersi).
   - **Kompetensi Diukur:** Mengklasifikasikan sistem koloid sehari-hari ke dalam 8 jenis fase terdispersi–pendispersi; menghubungkan fenomena teknologi/biologis (tawas, norit, cuci darah, penyaring asap Cottrell, es krim/gelatin) dengan sifat koloid terkait; membedakan metode dispersi dan kondensasi.
   - **Estimasi Kebutuhan Butir:** 3–4 butir.
   - **Bentuk Instrumen:** Soal battle pilihan ganda (konseptual-kontekstual dan klasifikasi fenomena, nol hitungan karena tidak ada rumus kuantitatif di BS/BG).
   - **Kebutuhan Gambar/Representasi:** Tidak wajib (opsional diagram skematik efek Tyndall atau dialisis bila ingin memperkuat variasi stimulus).
   - **Potensi Level Kognitif:** `C2` (mengidentifikasi jenis koloid/sifat dasar), `C3` (menentukan metode pembuatan koloid dari bahan awal tertentu), `C4` (menganalisis penyebab kestabilan atau mekanisme koagulasi koloid bermuatan saat diberi elektrolit berbeda valensi).
   - **Alasan Pengelompokan:** Berdiri sendiri sebagai subbab penutup Bab I yang bersifat deskriptif-konseptual dan terpisah dari kesetimbangan ion.
   - **Risiko Tumpang Tindih:** Nol tumpang tindih dengan misi lain.

---

### Bab II — Elektrokimia (3 Misi: `KIM12-C02-M07` s.d. `M09`)

7. **`KIM12-C02-M07` — Daya Hantar Elektrolit & Penyetaraan Reaksi Redoks (`Subbab A–B`)**
   - **TP Sasaran:** `TP 2.01`, `TP 2.02`
   - **Konsep Esensial:** Klasifikasi elektrolit kuat, lemah, dan nonelektrolit beserta representasi submikroskopik partikel/ion dalam air; penentuan bilangan oksidasi (pagar **Erratum E-14**), identifikasi reaksi redoks vs nonredoks, oksidator vs reduktor, serta penyetaraan persamaan redoks metode setengah reaksi dalam suasana asam (koreksi label reaksi per **Erratum E-03**).
   - **Kompetensi Diukur:** Menafsirkan gambar/model submikroskopik spesi terlarut untuk menentukan sifat daya hantar larutan; menentukan perubahan biloks, spesi oksidator/reduktor, serta koefisien/spesi penyeimbang ($\text{H}^+, \text{H}_2\text{O}, e^-$) pada penyetaraan setengah reaksi.
   - **Estimasi Kebutuhan Butir:** 4–5 butir.
   - **Bentuk Instrumen:** Soal battle pilihan ganda.
   - **Kebutuhan Gambar/Representasi:** **WAJIB SVG diagram submikroskopik larutan** (membandingkan sebaran ion terdisosiasi penuh, sebagian, dan molekul netral utuh) agar `TP 2.01` tidak berhenti pada hafalan nama larutan.
   - **Potensi Level Kognitif:** `C2` (membedakan reaksi redoks vs nonredoks & peran oksidator/reduktor), `C3` (menyetarakan koefisien setengah reaksi/reaksi redoks suasana asam), `C4` (menganalisis representasi partikel mikroskopik dan fenomena anomali kovalen polar seperti $\text{HCl}$ dalam air vs benzena).
   - **Alasan Pengelompokan:** Ketersediaan ion dan aliran elektron redoks adalah dua fondasi yang harus dikuasai sebelum masuk ke konstruksi sel elektrokimia.
   - **Risiko Tumpang Tindih:** Berbatasan dengan faktor van 't Hoff di `M05`; pada `M07`, fokusnya adalah hantaran listrik dan transfer elektron, bukan sifat koligatif.

8. **`KIM12-C02-M08` — Sel Volta, Sel Elektrolisis Kualitatif, & Perbandingan Keduanya (`Subbab C`)**
   - **TP Sasaran:** `TP 2.03` *(aspek rancangan konseptual; aspek perakitan fisik di Non-Battle)*, `TP 2.04`
   - **Konsep Esensial:** Komponen & fungsi sel Volta (anode oksidasi negatif, katode reduksi positif, arah elektron eksternal, migrasi anion/kation di jembatan garam, notasi sel standar) vs sel elektrolisis (reaksi nonspontan dipicu catu daya DC, anode oksidasi positif, katode reduksi negatif, elektrolisis $\text{CuSO}_4$ dan air); tanpa Hukum Faraday kuantitatif (`NOT_IN_SCOPE`).
   - **Kompetensi Diukur:** Menafsirkan diagram sel Volta atau sel elektrolisis untuk mengidentifikasi anode/katode, polaritas, arah elektron/ion, perubahan warna/elektrode, dan notasi sel standar; membedakan sel Galvani dengan elektrolisis berdasarkan konversi energi dan kespontanan (**mematuhi Erratum E-13**: catu daya DC pada elektrolisis dan tidak menggeneralisasi elektrode harus sejenis).
   - **Estimasi Kebutuhan Butir:** 4–5 butir.
   - **Bentuk Instrumen:** Soal battle pilihan ganda (dominan interpretasi diagram sel & perbandingan konsep).
   - **Kebutuhan Gambar/Representasi:** **WAJIB SVG diagram sel Volta / sel Elektrolisis** (harus memakai simbol sumber DC `+`/`-` yang benar pada elektrolisis dan voltmeter + jembatan garam pada sel Volta).
   - **Potensi Level Kognitif:** `C2` (membandingkan karakteristik sel Galvani dan elektrolisis), `C3` (menyusun notasi sel standar atau menentukan setengah reaksi pada elektrode tertentu), `C4` (mendiagnosis komponen rancangan sel berdasarkan pengamatan arah jarum/perubahan massa elektrode atau gangguan bila jembatan garam dicabut).
   - **Alasan Pengelompokan:** `TP 2.03` dan `TP 2.04` sama-sama berpusat pada arsitektur & mekanisme kerja sel elektrokimia (`Subbab C`), mengaitkan sel Volta dan elektrolisis secara komparatif.
   - **Risiko Tumpang Tindih:** Berbatasan dengan `M09`. Batas tegas: `M08` fokus pada komponen, polaritas, aliran partikel, notasi sel, dan sel elektrolisis tanpa perhitungan nilai $E^\circ_{\text{sel}}$; `M09` menggunakan data numerik $E^\circ$ dan aplikasi industri.

9. **`KIM12-C02-M09` — Potensial Elektrode Standar ($E^\circ$), Spontanitas, & Aplikasi Elektrokimia (`Subbab D–E`)**
   - **TP Sasaran:** `TP 2.05`, `TP 2.06`
   - **Konsep Esensial:** Pengukuran relatif terhadap SHE ($E^\circ = 0{,}00\ \text{V}$), sifat intensif $E^\circ$ (tidak dikalikan koefisien reaksi), perhitungan $E^\circ_{\text{sel}} = E^\circ_{\text{katode}} - E^\circ_{\text{anode}}$, prediksi kespontanan reaksi & logam yang dapat diendapkan dari elektrolisis larutannya berdasarkan $E^\circ$ (`BG 108` no. 3), pemurnian & pelapisan logam (*electroplating*), serta mekanisme *charge* vs *discharge* baterai Li-ion.
   - **Kompetensi Diukur:** Mengurutkan kekuatan reduktor/oksidator logam dari tabel $E^\circ$; menghitung $E^\circ_{\text{sel}}$ valid (koreksi **Erratum E-16**); memprediksi apakah reaksi/pengendapan logam berlangsung spontan atau memerlukan elektrolisis; menganalisis peran elektrode dan arah migrasi $\text{Li}^+$ saat pengisian vs pemakaian baterai EV.
   - **Estimasi Kebutuhan Butir:** 4–5 butir.
   - **Bentuk Instrumen:** Soal battle pilihan ganda (penalaran tabel $E^\circ$, kalkulasi $E^\circ_{\text{sel}}$, analisis aplikasi industri/baterai).
   - **Kebutuhan Gambar/Representasi:** **DIREKOMENDASIKAN SVG skema baterai Li-ion (*discharge* vs *charge*) atau *electroplating* Cu**, dan tabel $E^\circ$ *self-contained* di dalam stem soal.
   - **Potensi Level Kognitif:** `C3` (menghitung $E^\circ_{\text{sel}}$ & menentukan arah reaksi spontan), `C4` (menganalisis urutan kereaktifan logam atau perubahan peran anode/katode antara fase *discharge* dan *charge* baterai Li-ion), `C5` (menilai kelayakan metode perolehan/pelapisan logam tertentu dari larutan garamnya memakai data $E^\circ$).
   - **Alasan Pengelompokan:** `D` menyediakan dasar kuantitatif ($E^\circ$) bagi penentuan proses spontan vs elektrolisis yang langsung diterapkan di `E` (pemurnian, pelapisan, baterai EV).
   - **Risiko Tumpang Tindih:** Jangan kembali menguji hitungan Hukum Faraday (`NOT_IN_SCOPE`); batas tegas dari `M08` adalah pemakaian tabel data $E^\circ$ dan fokus aplikasi industri/baterai.

---

### Bab III — Gugus Fungsi dalam Senyawa Karbon (3 Misi: `KIM12-C03-M10` s.d. `M12`)

10. **`KIM12-C03-M10` — Identifikasi Gugus Fungsi, Sifat Fisis-Kimia, & Tata Nama IUPAC (`Subbab A–C`)**
    - **TP Sasaran:** `TP 3.01`, `TP 3.02`, `TP 3.03`
    - **Konsep Esensial:** Kekhasan rantai C & senyawa organik pada organisme/obat (`A`); 12 golongan gugus fungsi (koreksi `BS Tabel 3.2` per **Erratum E-17**); hubungan kepolaran dan ikatan hidrogen terhadap titik didih (`Tabel 3.1`); aturan urutan prioritas gugus fungsi (`Tabel 3.3`) dan tata nama IUPAC senyawa monofungsional maupun polifungsional sederhana + isomer gugus fungsi yang tercakup.
    - **Kompetensi Diukur:** Mengidentifikasi kelas gugus fungsi pada struktur molekul organik/bioaktif; menalar tren titik didih senyawa berjumlah C sebanding (alkana vs eter vs aldehida/keton vs alkohol vs asam karboksilat); menetapkan nama IUPAC sistematis dari gambar struktur atau sebaliknya.
    - **Estimasi Kebutuhan Butir:** 5 butir.
    - **Bentuk Instrumen:** Soal battle pilihan ganda.
    - **Kebutuhan Gambar/Representasi:** **WAJIB SVG struktur rangka/skeletal & semi-struktur organik** untuk identifikasi gugus prioritas dan penomoran rantai terpanjang tanpa ambiguitas teks 1 baris.
    - **Potensi Level Kognitif:** `C2` (mengidentifikasi gugus fungsi & isomer gugus fungsi sederhana), `C3` (menerapkan aturan prioritas IUPAC pada struktur bergugus fungsi), `C4` (menganalisis hubungan jenis interaksi antarmolekul gugus fungsi dengan data perbedaan titik didih).
    - **Alasan Pengelompokan:** Mengenali gugus fungsi (`B`) merupakan syarat mutlak baik untuk menjelaskan sifat fisis (`TP 3.02`) maupun menerapkan tata nama IUPAC (`TP 3.03`).
    - **Risiko Tumpang Tindih:** Materi gugus fungsi tetap berlanjut ke `M11` dan `M12`, tetapi `M10` dibatasi pada **struktur statis, sifat fisika, dan tata nama**, bukan transformasi reaksi kimia.

11. **`KIM12-C03-M11` — Reaksi Transformasi Gugus Fungsi (`Subbab D`)**
    - **TP Sasaran:** `TP 3.04` *(aspek konseptual & prediksi; praktikum lab basah di Non-Battle)*
    - **Konsep Esensial:** Pola reaksi substitusi nukleofilik alkil halida/alkohol, eliminasi (dehidrohalogenasi/dehidrasi mengikuti **aturan Zaitsev**), adisi ikatan rangkap & reduksi gugus karbonil, oksidasi alkohol ($1^\circ/2^\circ/3^\circ$, membedakan **PCC** $\to$ aldehida vs oksidator kuat $\to$ asam karboksilat sesuai **Erratum E-04**), serta interpretasi data uji pembeda aman (Fehling/Tollens pada aldehida vs keton).
    - **Kompetensi Diukur:** Mengklasifikasikan tipe reaksi organik dari persamaan reaksi; memprediksi produk mayor reaksi eliminasi Zaitsev, adisi, substitusi, atau oksidasi/reduksi bertahap; menafsirkan tabel data hasil uji Fehling/lakmus untuk membedakan isomer gugus fungsi.
    - **Estimasi Kebutuhan Butir:** 4–5 butir.
    - **Bentuk Instrumen:** Soal battle pilihan ganda (termasuk interpretasi skema reaksi bertahap & data pengamatan aman; tanpa prosedur praktikum berbahaya).
    - **Kebutuhan Gambar/Representasi:** **WAJIB SVG skema reaksi/struktur skeletal** (mis. menampilkan kerangka produk utama eliminasi Zaitsev atau jalur 2 tahap `X -> A -> B` yang benar secara kimia).
    - **Potensi Level Kognitif:** `C2` (mengidentifikasi jenis reaksi substitusi/eliminasi/adisi/oksidasi), `C3` (memprediksi produk tunggal dari reagen & substrat tertentu), `C4` (menganalisis jalur transformasi dua tahap atau menyimpulkan identitas isomer dari kombinasi data hasil uji reagen).
    - **Alasan Pengelompokan:** Kepadatan 5+ jenis reaksi pada `Subbab D` (`BS 122–134`) memerlukan satu misi khusus agar setiap mekanisme inti terukur mendalam tanpa tersisih.
    - **Risiko Tumpang Tindih:** Berbatasan dengan `M12` pada reaksi esterifikasi/transesterifikasi/saponifikasi. Di `M11`, fokus berada pada **transformasi reaktivitas gugus** (alkil halida–alkena–alkohol–aldehida/keton–asam); di `M12`, esterifikasi/transesterifikasi/saponifikasi dibahas dalam **konteks sintesis produk penting & penerapannya**.

12. **`KIM12-C03-M12` — Senyawa Organik Penting, Jalur Pembuatan, & Manfaatnya (`Subbab E + aplikasi pembuatan dari D`)**
    - **TP Sasaran:** `TP 3.05` *(menjamin ketercakupan eksplisit **Subbab E BS `135–138`**)*
    - **Konsep Esensial:** Jalur pembuatan & kegunaan senyawa organik penting: metanol dari *syn gas* ($\text{CO}+2\text{H}_2\to\text{CH}_3\text{OH}$ — koreksi **Erratum E-18**), etanol dari fermentasi vs adisi katalitik etena, etanal, propanon (aseton), asam asetat, ester beraroma buah (`Tabel 3.4`), biodiesel via transesterifikasi, sabun via saponifikasi trigliserida, serta etil amina beserta aspek toksisitas/keselamatan penggunaannya.
    - **Kompetensi Diukur:** Menghubungkan bahan awal dan reaksi pembuatan industri (esterifikasi, saponifikasi, transesterifikasi, hidrasi alkena, *syn gas*) dengan produk organik serta fungsi/risikonya dalam kehidupan sehari-hari.
    - **Estimasi Kebutuhan Butir:** 3–4 butir.
    - **Bentuk Instrumen:** Soal battle pilihan ganda berbasis konteks industri/keseharian dan analisis reaksi pembuatan.
    - **Kebutuhan Gambar/Representasi:** Opsional SVG skema ringkas transesterifikasi/saponifikasi (atau persamaan terformat jelas bila struktur sederhana).
    - **Potensi Level Kognitif:** `C2` (mengidentifikasi senyawa organik penting dan fungsinya), `C3` (menentukan pasangan reaktan esterifikasi untuk aroma ester target atau produk saponifikasi), `C4` (menganalisis perbandingan efisiensi/kelayakan jalur sintesis industri, mis. hidrasi etena vs fermentasi atau biodiesel dari trigliserida).
    - **Alasan Pengelompokan:** Misi ini dibentuk secara sadar untuk mengamankan cakupan `Subbab E` BS dan `TP 3.05` BG agar tidak terabaikan akibat absennya alokasi JP Subbab E di tabel Skema BG.
    - **Risiko Tumpang Tindih:** Rendah terhadap `M11` dan `M13–M14` (pada `M12`, ester/alkena dibahas sebagai molekul kecil komersial seperti perisa/pelarut/biodiesel, belum sebagai rantai panjang makromolekul poliester PET di Bab IV).

---

### Bab IV — Makromolekul Organik (3 Misi: `KIM12-C04-M13` s.d. `M15`)

13. **`KIM12-C04-M13` — Monomer–Unit Ulang, Polimerisasi Adisi vs Kondensasi, & Klasifikasi Polimer (`Subbab A–C`)**
    - **TP Sasaran:** `TP 4.01`, `TP 4.02` *(bagian unit ulang)*, `TP 4.03`, `TP 4.04` *(bagian klasifikasi)*
    - **Konsep Esensial:** Pengertian makromolekul vs polimer; identifikasi monomer vs unit ulang & derajat polimerisasi $n$; tata nama polimer (IUPAC, trivial, dagang); perbandingan **polimerisasi adisi** (monomer berikatan rangkap $\text{C=C}$, tahapan inisiasi–propagasi–terminasi, tanpa hasil samping) vs **polimerisasi kondensasi** (dua gugus fungsi aktif, pelepasan molekul kecil seperti $\text{H}_2\text{O}$ pada pembentukan PET); serta penggolongan berdasarkan atom penyusun (organik/anorganik seperti polisiloksan), sumber, dan jenis monomer (homopolimer/kopolimer).
    - **Kompetensi Diukur:** Menentukan monomer pembentuk dari struktur unit ulang polimer (atau sebaliknya, mematuhi unit ulang PTFE $-(-\text{CF}_2-\text{CF}_2-)_n-$ per **Erratum E-05**); membedakan reaksi adisi vs kondensasi dari struktur monomer & keberadaan produk samping; mengklasifikasikan polimer (homopolimer vs kopolimer, organik vs anorganik).
    - **Estimasi Kebutuhan Butir:** 4–5 butir.
    - **Bentuk Instrumen:** Soal battle pilihan ganda (bukan hafalan definisi semata, melainkan penalaran transformasi ikatan rangkap/gugus fungsi).
    - **Kebutuhan Gambar/Representasi:** **WAJIB SVG struktur fragmen rantai polimer / unit ulang vs monomer** (untuk identifikasi visual pemutusan ikatan $\pi$ vs pelepasan $\text{H}_2\text{O}$ pada gugus ester/amida).
    - **Potensi Level Kognitif:** `C2` (membedakan monomer, unit ulang, dan klasifikasi polimer), `C3` (menentukan struktur unit ulang atau produk kondensasi dari pasangan monomer tertentu), `C4` (menganalisis jenis polimerisasi dari perbandingan massa/komposisi monomer vs rantai polimer yang terbentuk).
    - **Alasan Pengelompokan:** Pengertian struktur unit ulang (`A`), mekanisme sintesis (`B`), dan klasifikasi (`C`) membentuk dasar kimia pembentukan makromolekul sebelum membahas sifat materialnya di `D–E`.
    - **Risiko Tumpang Tindih:** Berbatasan dengan `M12` (gugus ester) dan `M14` (jenis plastik komersial). Di `M13`, fokus terletak pada **mekanisme reaksi polimerisasi & identifikasi monomer–unit ulang**; di `M14`, fokus beralih ke **arsitektur fisik rantai & dampak pemakaian plastik**.

14. **`KIM12-C04-M14` — Arsitektur Rantai, Sifat Termal Polimer, Plastik Komersial, & Dampak Lingkungan (`Subbab D–E`)**
    - **TP Sasaran:** `TP 4.02` *(arsitektur rantai)*, `TP 4.04` *(plastik)*, `TP 4.05`
    - **Konsep Esensial:** Hubungan struktur rantai (linier, bercabang, berikatan silang/*cross-linked*) dengan kerapatan, kristalinitas, gaya antarmolekul, dan respons pemanasan (**termoplastik, termoset, elastomer**); karakterisasi plastik komersial (`LDPE`, `HDPE`, `PVC`, `PS`, `PET`, `PTFE`, `SBR` — wajib gunakan nama **polietilena** untuk `LDPE/HDPE` per **Erratum E-06**); kode daur ulang plastik `1–7`; serta analisis risiko lingkungan dan plastik *biodegradable*.
    - **Kompetensi Diukur:** Menjelaskan perbedaan sifat mekanik/termal `LDPE` vs `HDPE` vs plastik termoset dari diagram arsitektur rantai; mengaitkan jenis plastik & kode resinya dengan kelayakan pemanasan/daur ulang; mengevaluasi manfaat dan risiko penggunaan plastik sintetik vs *biodegradable*.
    - **Estimasi Kebutuhan Butir:** 4 butir.
    - **Bentuk Instrumen:** Soal battle pilihan ganda berbasis representasi struktur rantai dan studi kasus material/lingkungan.
    - **Kebutuhan Gambar/Representasi:** **WAJIB SVG perbandingan arsitektur rantai polimer** (rantai lurus rapat vs bercabang renggang vs berikatan silang/jaringan 3D).
    - **Potensi Level Kognitif:** `C2` (membedakan termoplastik, termoset, dan elastomer), `C3` (memilih jenis/kode plastik sesuai kebutuhan wadah/suhu tertentu), `C4` (menganalisis mengapa percabangan menghalangi *packing* rapat pada LDPE dibanding HDPE), `C5` (mengevaluasi pemilihan alternatif plastik *biodegradable* vs daur ulang plastik konvensional berdasarkan pertimbangan sifat & dampak lingkungan).
    - **Alasan Pengelompokan:** `D` memberikan penjelasan struktur mikro bagi sifat makro dan masalah lingkungan plastik di `E`.
    - **Risiko Tumpang Tindih:** Hindari mengulang tanya-jawab definisi monomer polietilena dari `M13`; fokus `M14` adalah **topologi rantai $\to$ sifat termal/mekanik $\to$ dampak & pemilihan material**.

15. **`KIM12-C04-M15` — Polimer Alam & Biopolimer Organik (`Subbab F–G`, dengan batas aman Pengayaan)**
    - **TP Sasaran:** `TP 4.04` *(polimer alam)*, `TP 4.06`
    - **Konsep Esensial:** Polimer alam (selulosa, pati, karet alam, protein, asam nukleat) dan **penegasan bahwa lipida/lemak BUKAN polimer** (`BS 167`); biopolimer **karbohidrat** (monosakarida, disakarida, polisakarida, **ikatan glikosidik**, beda struktur pati vs selulosa), **asam amino & protein** (gugus $-\text{NH}_2$ & $-\text{COOH}$, **ikatan peptida**, 4 tingkat struktur protein, denaturasi), serta **asam nukleat** (monomer nukleotida gula pentosa + fosfat + basa nitrogen; pembedaan basa DNA `A, T, G, C` vs RNA `A, U, G, C` sesuai **Erratum E-20**). *(Data tabel aman uji karbohidrat/protein dapat dipakai sebatas pengayaan interpretasi data, bukan prosedur lab basah).*
    - **Kompetensi Diukur:** Memilah biomolekul sejati kategori polimer vs non-polimer (lipida); mengidentifikasi jenis ikatan kovalen penghubung monomer pada struktur fragmen biopolimer (glikosidik vs peptida vs fosfodiester); menganalisis akibat pemutusan interaksi nonkovalen (denaturasi protein) dan perbedaan struktur pati vs selulosa.
    - **Estimasi Kebutuhan Butir:** 4–5 butir.
    - **Bentuk Instrumen:** Soal battle pilihan ganda (fokus interpretasi fragmen struktur biopolimer & fungsi biologis, bukan hafalan definisi).
    - **Kebutuhan Gambar/Representasi:** **WAJIB SVG skema fragmen biopolimer** (mis. identifikasi ikatan peptida antar-residu asam amino atau ikatan glikosidik disakarida/polisakarida atau komponen nukleotida).
    - **Potensi Level Kognitif:** `C2` (membedakan polimer biologis vs lipida, DNA vs RNA), `C3` (mengidentifikasi jenis ikatan penghubung atau komponen nukleotida dari gambar fragmen), `C4` (menganalisis perbedaan sifat pencernaan/kelarutan pati vs selulosa dari jenis ikatan glikosidik, atau menganalisis hilangnya fungsi enzim akibat denaturasi struktur tersier tanpa memutus ikatan peptida).
    - **Alasan Pengelompokan:** `F` dan `G` pada BS bahkan dimulai pada halaman yang sama (`BS 167`) dan secara konseptual sama-sama membahas makromolekul penyusun makhluk hidup.
    - **Risiko Tumpang Tindih:** Minimal terhadap `M10`/`M13`; di `M15`, gugus amina/karboksilat & reaksi kondensasi diterapkan khusus pada ikatan peptida, glikosidik, dan nukleotida biologis.

---

## 5. Peta Asesmen Non-Battle (Kinerja, Praktikum Aman, Produk, & Proyek)

Kompetensi berikut **tidak boleh diklaim terukur oleh kuis MCQ battle** dan dialokasikan ke jalur asesmen non-battle:

| ID Non-Battle | Bab & TP | Aktivitas / Kompetensi Sumber | Bukti Kinerja yang Diharapkan | Bentuk Asesmen | Kriteria / Rubrik yang Perlu Disiapkan di Produksi | Pertimbangan Keselamatan |
|---|---|---|---|---|---|---|
| **`KIM12-NB-01`** | Bab I (`Aktivitas 1.2`, terkait `TP 1.01`) | Pembuatan & pengujian minimal 5 indikator asam-basa bahan alam terhadap cuka, antasida, dan larutan rumah tangga (`BS 7–8`, `BG 33`) | Tabel pengamatan perubahan warna indikator alam pada pH asam vs basa + foto/laporan singkat | Praktikum Aman / Portofolio Observasi | Ketepatan pemilihan bahan ekstraksi, kejelasan perbedaan warna asam–basa, akurasi tabel klasifikasi | **Aman** memakai bahan rumah tangga (cuka, antasida); hindari pemutih pekat tercampur asam (`Cl2`). |
| **`KIM12-NB-02`** | Bab I (`TP 1.07`, `Aktivitas 1.5–1.6`) | **Mempraktikkan titrasi asam basa** & menyusun kurva hasil eksperimen (`BS 31–34`, `BG 24, 48`) | Catatan volume titran hingga titik akhir konstan (replikasi), perhitungan konsentrasi analit, dan plot kurva eksperimen | Praktik Laboratorium / Laboratorium Virtual Terpandu | Ketepatan meniskus buret, pemilihan indikator sesuai kurva, ketelitian volume titik akhir, penyajian data | Wajib APD jas lab & kacamata pelindung untuk titrasi HCl/NaOH encer; sekolah tanpa lab menggunakan lab virtual. |
| **`KIM12-NB-03`** | Bab I (`TP 1.14`, `Aktivitas 1.13–1.16` & Proyek `BS 58–59`) | **Membuat produk koloid** (es krim, agar-agar/puding, yoghurt, selai, pasta gigi, atau sabun) dan mengomunikasikan prosesnya | Produk koloid nyata, video proses pembuatan, rincian biaya bahan, dan laporan identifikasi jenis/sifat koloid dalam produk | Proyek Produk & Komunikasi (`C6`) | Kesesuaian jenis koloid (fase terdispersi–pendispersi), kebersihan/kualitas produk pangan/nonpangan, analisis biaya & konsep koloid | Pembuatan sabun berbasis $\text{NaOH}$ wajib pengawasan guru ketat; opsi pangan (agar-agar/es krim/yoghurt) jauh lebih aman. |
| **`KIM12-NB-04`** | Bab II (`TP 2.01`, `TP 2.03`, `Aktivitas 2.1, 2.2, 2.4`) | Uji daya hantar larutan lewat lab virtual Kemdikbud (`2.1`); merakit sel Volta buah/Zn-Cu (`2.2`, `BG 84, 88–89`); observasi demonstrasi elektrolisis $\text{CuSO}_4$ (`2.4`, `BG 90`) | Rangkaian sel Volta berfungsi terukur pada voltmeter, tabel pengamatan elektrode/warna larutan, serta laporan setengah reaksi | Praktik Laboratorium / Virtual Lab & Laporan Observasi | Kejelasan identifikasi kutub anode/katode, pembacaan tegangan terukur, kesesuaian reaksi pengamatan dengan data | Demonstrasi elektrolisis ditangani guru dengan ventilasi baik; larutan garam $\text{CuSO}_4$/$\text{ZnSO}_4$ dikumpulkan sebagai limbah lab, bukan dibuang ke saluran air biasa. |
| **`KIM12-NB-05`** | Bab II (`TP 2.06`, `Aktivitas 2.5`, `BS 104`, `BG 103`) | Kajian STLM (Sains, Teknologi, Lingkungan, Masyarakat) mengenai baterai dan mobil listrik | Laporan kajian analitis membandingkan baterai mobil listrik vs kendaraan BBM dari sisi kimia elektrokimia, efisiensi, ekonomi, dan limbah baterai | Portofolio Kajian Ilmiah / Diskusi Terstruktur | Kedalaman analisis aspek kimia baterai Li-ion, keseimbangan argumen keunggulan–kelemahan lingkungan, keabsahan rujukan | Non-eksperimen (riset literatur aman); larangan membuka fisik sel baterai litium komersial (risiko korsleting/api). |
| **`KIM12-NB-06`** | Bab III (`Aktivitas 3.4`, `BS 117`, `BG 112`; `Aktivitas 3.6–3.7` & `BG 131–132`) | Audit gugus fungsi pada produk kosmetik/kebersihan rumah tangga (`3.4`); uji kereaktifan aman (`3.6` alkohol medis/glukotest/cuka/lakmus) atau simulasi esterifikasi | Daftar senyawa & gugus fungsi label kemasan produk (`3.4`); tabel pengamatan aman (`3.6`); studi kasus alternatif pengganti praktik berisiko | Tugas Observasi Produk & Praktik Terbatas Aman | Ketepatan mengidentifikasi struktur & nama gugus fungsi dari label produk; ketepatan menyimpulkan gugus fungsi dari data uji aman | **`Aktivitas 3.7` (metanol toksik + $\text{H}_2\text{SO}_4$ pekat + diklorometana + pemanasan) serta reagen `BG 131` ($\text{Br}_2/\text{CCl}_4$, $\text{HCrO}_4$, $\text{HNO}_3$, $\text{NaNO}_2$)** wajib diganti simulasi/studi data di luar ruang lab berlemari asam. |
| **`KIM12-NB-07`** | Bab IV (`Aktivitas 5.1` BS `162` & proyek `BG 142`; `Proyek Mandiri` BS `173`; batas `Pengayaan 2–3`) | Pendataan plastik rumah tangga & perancangan tempat pembuangan/pengelolaan limbah plastik biodegradable (`TP 4.05`); evaluasi diet makromolekul harian (`BS 173`, `TP 4.06`) | Tabel audit label plastik 1–7 di rumah + rancangan sistem pemilahan (`C6`); tabel evaluasi komposisi gizi karbohidrat–protein–lemak & argumen diet sehat | Proyek Mandiri / Investigasi Kontekstual (`C5–C6`) | Kelengkapan klasifikasi kode resin 1–7 & alasan dampaknya; akurasi perhitungan proporsi makromolekul kemasan & ketepatan ilmiah argumen kesehatan (bukan mengklaim lemak sebagai polimer) | Pengujian biokimia `Pengayaan 2–3` memakai $\text{H}_2\text{SO}_4$ pekat (Molisch), $\text{HCl}$ pekat/orsinol (Bial), $\text{HCl}\ 6\ \text{M}$ panas (Seliwanoff), piridin (Ninhidrin), serta pembakaran plastik PVC beracun dikeluarkan dari aktivitas siswa tanpa ruang asam. |

---

## 6. Peta Kebutuhan Visual & Hasil Pemeriksaan Mekanisme Matematika

### 6.1 Hasil Pemeriksaan Terarah Implementasi Media Matematika (Read-Only)
Pemeriksaan langsung dilakukan pada `prototype/academic-ascension-rpg-v1.html`, `phase-3/world-2-matematika-chapter-1-misi-3-canonical-v1.1.json`, `phase-4-pools/matematika/pool-matematika-MAT12-C01.json`, dan `prototype/assets/` (serta rujukan sejalan di `phase-4-pools/fisika/`):

1. **Skema properti `media` aktual:** Objek opsional pada butir soal JSON memiliki empat properti aktif:
   ```json
   "media": {
     "type": "image",
     "src": "matematika/ch1/bandul-redaman-deret.svg",
     "alt": "...",
     "caption": "..."
   }
   ```
2. **Penyimpanan `media.src` dalam JSON:** Disimpan sebagai path relatif terhadap `prototype/assets/`, dengan pola `<mapel>/ch<bab>/<slug-aset>.svg`.
3. **Struktur folder aset aktif:** Tidak terdapat folder `/assets` di root repository; seluruh file SVG aktif tersimpan di `prototype/assets/<mapel>/ch<bab>/` (mis. `prototype/assets/matematika/ch1/bandul-redaman-deret.svg` dan `prototype/assets/fisika/ch1..ch4/*.svg`). Untuk Kimia kelak mengikuti `prototype/assets/kimia/ch1/` s.d. `ch4/`.
4. **Pemisahan tampilan gambar vs teks soal pada renderer (`prototype/academic-ascension-rpg-v1.html`):**
   - `L2180–L2184`: Di dalam `.question-side`, elemen `#battle-question-text` (`.question-prompt`) ditempatkan di atas, lalu diikuti elemen terpisah `<div id="battle-question-media" class="battle-media-wrap" style="display: none;"></div>`, baru diikuti grid opsi `#battle-options-container`.
   - `L2782–L2812`: Renderer mengisi teks soal terlebih dahulu ke `#battle-question-text`, lalu jika `q.media && q.media.type === 'image' && q.media.src` terpenuhi, ia memunculkan `#battle-question-media`, menyisipkan `<img>` (`.quiz-media-img`) dengan `src = 'assets/' + q.media.src` dan `alt = q.media.alt || 'Ilustrasi soal'`, serta menampilkan `.quiz-media-caption` bila `q.media.caption` ada.
5. **Perilaku responsif layar kecil:**
   - Desktop default (`L1131–L1148`): `.quiz-media-img` memakai `max-width: 100%; max-height: 220px; height: auto; object-fit: contain; display: block;`.
   - Breakpoint mobile `<= 768px` (`L1674–L1683`): tinggi maksimum dibatasi menjadi `max-height: 160px`, ukuran `.quiz-media-caption` mengecil ke `11px`, dan `.options-grid` berubah ke `1fr` agar gambar tidak mendorong opsi ke luar layar; didukung pula breakpoint `<= 900px`, `<= 480px`, `max-height: 720px`, dan `<= 340px`.
6. **Fallback `alt` jika gambar gagal dimuat (`L2794–L2800`):** Handler `img.onerror` mengosongkan kontainer gambar dan menampilkan kotak `.quiz-media-fallback` berbingkai putus-putus dengan teks `[Gambar tidak dapat dimuat: ${q.media.alt || 'Deskripsi visual tersedia pada teks pertanyaan'}]`. Implikasinya: **setiap aset `KIM12` wajib memiliki `media.alt` yang deskriptif dan memuat nilai/fakta visual esensial** agar butir soal tetap terjawab saat fallback aktif.
7. **Sinkronisasi Phase 3 $\leftrightarrow$ Phase 4 $\leftrightarrow$ Runtime:**
   - Aset SVG fisik diletakkan di `prototype/assets/<mapel>/ch<bab>/*.svg`.
   - File kanonis Phase 3 (`canonical-v1.0.json`, `v1.1-revisions.json`, `canonical-v1.1.json`) mendefinisikan objek `media` pada butir soal.
   - Pool Phase 4 (`phase-4-pools/<mapel>/pool-<mapel>-<bab>.json`) mempertahankan objek `media` yang identik saat kompilasi.
   - Runtime membaca objek soal (beserta properti `media`) yang disinkronkan dari `phase-4-pools/` dan memuat gambar via `assets/${q.media.src}` (relatif terhadap folder `prototype/`). Mekanisme ini sudah siap pakai **tanpa perlu mengubah renderer ataupun runtime**.

### 6.2 Peta Kebutuhan Aset Visual Kimia (Untuk Tahap Produksi Mendatang)

| Misi Sasaran | Jenis Visual SVG yang Diperlukan | Path Aset Usulan (Saat Produksi) | Alasan Akademis (Mengapa Bukan Teks Saja) | Pagar Errata / Kesesuaian Gambar |
|---|---|---|---|---|
| **`KIM12-C01-M03`** | Kurva titrasi asam-basa ($\text{pH}$ vs volume titran, titik ekivalen & daerah penyangga/lonjakan) | `kimia/ch1/kurva-titrasi-asam-basa.svg` | Pembacaan titik ekivalen $\neq 7$, identifikasi kekuatan asam/basa dari bentuk kurva, dan pemilihan indikator (`TP 1.08`) menuntut grafik aktual, bukan narasi titik angka semata. | Wajib menampilkan daerah sebelum, tepat di, dan sesudah titik ekivalen (**Erratum E-11**). |
| **`KIM12-C01-M05`** | Diagram fasa $P–T$ pelarut murni vs larutan | `kimia/ch1/diagram-fasa-koligatif.svg` | Pergeseran garis didih ($\Delta T_b$), garis beku ($\Delta T_f$), dan penurunan kurva tekanan uap ($\Delta P$) harus dibaca secara spasial pada sumbu $P–T$ (`TP 1.12`). | Label titik tripel, $1\ \text{atm}$, $\Delta T_f$, $\Delta T_b$ harus presisi dan bebas salah eja *Tekanan Otomatis* (**Erratum E-07**). |
| **`KIM12-C02-M07`** | Representasi submikroskopik larutan elektrolit kuat, elektrolit lemah, dan nonelektrolit | `kimia/ch2/submikroskopik-elektrolit.svg` | `TP 2.01` dan BG `73` menekankan pembedaan derajat disosiasi pada level partikel (ion terpisah vs molekul utuh), bukan sekadar hafalan daftar nama zat. | Proporsi ion bebas vs molekul netral harus mencerminkan kuat vs lemah secara akurat. |
| **`KIM12-C02-M08`** | Skema sel Volta (dengan voltmeter & jembatan garam) **dan/atau** sel elektrolisis (dengan catu daya DC `+`/`-`) | `kimia/ch2/skema-sel-elektrokimia.svg` | `TP 2.03–2.04` menguji penentuan arah aliran elektron, migrasi ion jembatan garam, reaksi elektrode, dan pembedaan polaritas kedua jenis sel. | Sel elektrolisis wajib memakai simbol catu daya DC `+`/`-`, **dilarang** memakai ikon voltmeter `V` (**Erratum E-13**). |
| **`KIM12-C02-M09`** *(Opsional direkomendasikan)* | Skema kerja baterai Li-ion saat pemakaian (*discharge*) vs pengisian (*charge*) | `kimia/ch2/skema-baterai-li-ion.svg` | Membantu penalaran arah interkalasi ion $\text{Li}^+$ dan pertukaran fungsi anode–katode antara sel Volta dan elektrolisis (`TP 2.06`). | Arah aliran $\text{Li}^+$ internal vs $e^-$ eksternal harus konsisten dengan keterangan reaksi elektrode. |
| **`KIM12-C03-M10`** | Struktur rangka/skeletal senyawa organik (polifungsional sederhana & seri isomer gugus fungsi) | `kimia/ch3/struktur-gugus-fungsi-iupac.svg` | Penamaan IUPAC sesuai prioritas `Tabel 3.3` (`TP 3.03`) dan pengenalan gugus aktif dalam struktur kompleks (`TP 3.01–3.02`) berisiko ambigu bila ditulis linear dalam satu baris teks. | Verifikasi valensi C = 4 dan kecocokan struktur–nama secara kimia (**Erratum E-17**). |
| **`KIM12-C03-M11`** | Skema transformasi reaksi gugus fungsi (mis. produk eliminasi Zaitsev atau jalur reaksi 2 tahap) | `kimia/ch3/skema-reaksi-gugus-fungsi.svg` | Menguji prediksi isomer alkena tersubstitusi Zaitsev atau perubahan gugus antartahap reaksi (`TP 3.04`) secara visual bersih. | Koreksi **Erratum E-04** (PCC $\to$ aldehida) & hindari kesalahan salin struktur seperti `BG 134`. |
| **`KIM12-C04-M13`** | Diagram monomer $\leftrightarrow$ unit ulang polimer (adisi $\text{C=C}$ & kondensasi ester/amida) | `kimia/ch4/monomer-unit-ulang-polimer.svg` | Mencegah soal menjadi hafalan definisi; siswa membaca pemutusan ikatan rangkap vs pembentukan ikatan ester/amida dan pelepasan $\text{H}_2\text{O}$ (`TP 4.01, 4.03`). | PTFE wajib memakai atom **`F`** ($-\text{CF}_2-\text{CF}_2-$), dilarang menggambar atom `H` (**Erratum E-05**). |
| **`KIM12-C04-M14`** | Perbandingan arsitektur rantai polimer (linier rapat, bercabang renggang, berikatan silang 3D) | `kimia/ch4/arsitektur-rantai-polimer.svg` | Menghubungkan susunan rantai mikroskopis dengan kerapatan `HDPE` vs `LDPE` serta sifat termoset vs termoplastik (`TP 4.02, 4.04`). | Gunakan label *polietilena* untuk `LDPE/HDPE`, bukan polipropilena (**Erratum E-06**). |
| **`KIM12-C04-M15`** | Skema fragmen biopolimer (ikatan peptida, ikatan glikosidik $\alpha/\beta$, atau monomer nukleotida) | `kimia/ch4/fragmen-biopolimer.svg` | Menguji kemampuan mengidentifikasi jenis ikatan antarmonomer dan beda struktural pati vs selulosa / DNA vs RNA (`TP 4.06`). | Basa DNA hanya `A, T, G, C` dan gula deoksiribosa (**Erratum E-20**). |

*(Seluruh SVG wajib diuji keterbacaan teksnya pada `max-height: 160px` di layar mobile serta disertai `media.alt` lengkap dan `caption` ringkas.)*

---

## 7. Cakupan dan Pemeriksaan Kelengkapan (Audit Keterlacakan)

1. **Kelengkapan seluruh 31 TP BG:**
   - **Bab I (14 TP):** `1.01, 1.02` (`M01`), `1.03–1.05` (`M02`), `1.06 & 1.08` (`M03`), `1.07` (`NB-02`), `1.09–1.11` (`M04`), `1.12` (`M05`), `1.13` (`M06`), `1.14` (`NB-03`) + `NB-01` pendukung `1.01`. $\rightarrow$ **14/14 TP terpetakan**.
   - **Bab II (6 TP):** `2.01, 2.02` (`M07` + `NB-04`), `2.03` (`M08` + `NB-04`), `2.04` (`M08`), `2.05` (`M09`), `2.06` (`M09` + `NB-05`). $\rightarrow$ **6/6 TP terpetakan**.
   - **Bab III (5 TP):** `3.01–3.03` (`M10` + `NB-06` `Aktivitas 3.4`), `3.04` (`M11` + `NB-06`), `3.05` (`M12` + `NB-06`). $\rightarrow$ **5/5 TP terpetakan**.
   - **Bab IV (6 TP):** `4.01 & 4.03` (`M13`), `4.02` (`M13 & M14`), `4.04` (`M13, M14, M15`), `4.05` (`M14` + `NB-07`), `4.06` (`M15` + `NB-07`). $\rightarrow$ **6/6 TP terpetakan**.
   - **Total:** **31 / 31 TP (100%) terpetakan dan tertelusur**.
2. **Kelengkapan seluruh subbab BS (termasuk Subbab E Bab III):**
   - Bab I `A–E` (`C.1–C.6`), Bab II `A–E`, Bab III `A–E`, Bab IV `A–G` seluruhnya masuk alokasi tanpa ada yang terlewat.
   - **Subbab E Bab III (`BS 135–138`)** mendapat misi eksplisit **`KIM12-C03-M12`** sehingga kelalaian tabel Skema JP BG (`6 JP / 5 pert` tanpa Subbab E) tidak menghilangkan materi penting tersebut.
3. **Pembatasan Hukum Faraday Kuantitatif (`NOT_IN_SCOPE`):**
   - Perhitungan berbasis Hukum Faraday I/II, $Q = It$, $W = \frac{eIt}{F}$, dan tetapan $96.500\ \text{C mol}^{-1}$ **tidak** dialokasikan pada `M08`, `M09`, maupun misi lainnya karena terbukti tidak diajarkan di BS/BG Kelas XII.
   - Materi elektrokimia yang sah tetap dialokasikan penuh: daya hantar partikel (`M07`), redoks & setengah reaksi (`M07`), rancangan sel Volta vs elektrolisis kualitatif (`M08`), deret $E^\circ$ & prediksi spontanitas/keterendapan kation (`M09`), pelapisan/pemurnian logam & baterai Li-ion (`M09`).
4. **Pengendali Errata Tahap 1B (`E-01` s.d. `E-20`):**
   - Seluruh 9 aturan wajib pada Seksi E instruksi dan 20 catatan tabel verifikasi Tahap 1B telah terikat eksplisit pada misi dan aset visual terkait sehingga kesalahan sumber tidak diwariskan ke tahap produksi.

---

## 8. Risiko dan Keputusan yang Masih Terbuka

Hal-hal berikut masih memerlukan penegasan atau keputusan di tahap produksi berikutnya (bukan ditebak sekarang):
1. **Penyetaraan Redoks Suasana Basa (`Bab II` — `M07`):** BS hanya mencontohkan suasana asam, sedangkan diagram alur BG hlm. `99–100` mencantumkan langkah suasana basa. Perlu diputuskan pada *brief* produksi Bab II apakah suasana basa dijadikan pengayaan non-inti atau cukup diuji pada level suasana asam sesuai BS utama.
2. **Materi Pengayaan Bab IV (`Pengayaan 1–3`: Anemia Sel Sabit, Tabel 4.2 Uji Karbohidrat, Uji Biuret/Ninhidrin):** Belum diputuskan apakah cukup disinggung pada 1 butir penalaran data tabel aman di `M15` atau sepenuhnya dikecualikan dari misi reguler agar `M15` fokus murni pada polimer alam & biopolimer inti (`F–G`).
3. **Isomer Organik pada `Bab III` (`M10`):** BS hanya menyinggung isomer gugus fungsi secara implisit saat membandingkan propanal vs aseton (`BS 115`) dan metanol/eter/alkohol; isomer optik/stereokimia tidak diajarkan mendalam. Di produksi kelak, `M10` perlu membatasi soal isomer hanya pada isomer struktur/gugus fungsi sederhana sesuai cakupan BS.
4. **Kepadatan `KIM12-C01-M02` (3 TP: Asam-Basa Lemah, Hidrolisis, Buffer):** Jika pada tahap penyusunan butir `M02` dirasa terlalu gemuk apabila membutuhkan $>5$ soal unik, pada tahap produksi nanti `M02` dapat dipecah menjadi dua sub-misi (`Asam/Basa Lemah & Hidrolisis` vs `Larutan Penyangga`) dengan tetap tanpa kuota kaku.
5. **Jumlah Final Butir & Pengemasan Runtime:** Angka estimasi butir (`3–6` per misi, indikatif sekitar `60–70` butir lintas 15 misi) bukan kuota; jumlah final ditetapkan saat penulisan kanonis v1.0–v1.1 selesai diverifikasi bebas redundansi. Demikian pula pengisian objek `QUESTION_POOLS` Kimia pada runtime menunggu tahap integrasi Phase 4 setelah produksi batch tuntas.

---

## 9. Rekomendasi Tahap Berikutnya (Urutan Batch & Sub-Batch Produksi)

Dengan tetap memegang prinsip **tanpa kuota**, produksi bank soal Kimia Kelas XII direkomendasikan dibagi dalam **2 Batch utama (masing-masing 2 Sub-Batch koheren)** agar pembuatan aset SVG, validasi ilmiah/errata, dan review berjalan terkendali:

1. **Batch 1 — Kimia Larutan & Elektrokimia (`Bab I–II`, 9 misi kandidat, 20 TP):**
   - **Sub-Batch 1A (`KIM12-C01-M01` s.d. `M06` — Bab I Larutan & Koloid, 14 TP):** Memerlukan 2 aset SVG utama (`kurva-titrasi-asam-basa.svg`, `diagram-fasa-koligatif.svg`) + rubrik Non-Battle (`NB-01` s.d. `NB-03`); disarankan paling awal karena Bab I adalah fondasi konseptual & kalkulasi pH/kesetimbangan terpadat.
   - **Sub-Batch 1B (`KIM12-C02-M07` s.d. `M09` — Bab II Elektrokimia, 6 TP):** Memerlukan 2–3 aset SVG (`submikroskopik-elektrolit.svg`, `skema-sel-elektrokimia.svg`, opsional `skema-baterai-li-ion.svg`) + rubrik Non-Battle (`NB-04` s.d. `NB-05`); menjaga pagar keras bebas Hukum Faraday kuantitatif.
2. **Batch 2 — Kimia Organik & Makromolekul (`Bab III–IV`, 6 misi kandidat, 11 TP):**
   - **Sub-Batch 2A (`KIM12-C03-M10` s.d. `M12` — Bab III Gugus Fungsi, 5 TP):** Memerlukan 2 aset SVG struktur & reaksi (`struktur-gugus-fungsi-iupac.svg`, `skema-reaksi-gugus-fungsi.svg`) + penjaminan eksplisit `Subbab E` pada `M12` + protokol keselamatan `NB-06`.
   - **Sub-Batch 2B (`KIM12-C04-M13` s.d. `M15` — Bab IV Makromolekul Organik, 6 TP):** Memerlukan 3 aset SVG struktur polimer/rantai/biopolimer (`monomer-unit-ulang-polimer.svg`, `arsitektur-rantai-polimer.svg`, `fragmen-biopolimer.svg`) + rubrik proyek & batas aman `NB-07`.

**Penutup Tahap 2:** Pekerjaan alokasi berhenti di sini. Tahap produksi Batch 1 baru dimulai setelah Anda meninjau dan menyetujui rancangan alokasi ini (khususnya kelima poin terbuka pada Seksi 8).
