# KIM12-C02 — Master Source Map: Bab II Elektrokimia

**Status:** Tahap 1 — Source Inventory & Mapping (Pondasi Baru v1.1)  
**Bab Target:** Bab II — *Elektrokimia*  
**Batas Cakupan:** Hanya pemetaan materi, tujuan pembelajaran, konsep, representasi, miskonsepsi eksplisit BG, batas cakupan (`NOT_IN_SCOPE` Hukum Faraday), galat buku teks, dan kelayakan asesmen. **Belum ada alokasi misi maupun penulisan butir soal.**

---

## 1. Identitas & Rentang Lokasi Sumber Primer

- **Buku Siswa (BS):** `Kimia_BS_KLS_XII.pdf` / `Kimia_BS_KLS_XII.md`
  - **Cetak:** hlm. `65–108` | **PDF:** hlm. `79–122` ($\text{PDF} = \text{Cetak} + 14$) | **Markdown:** `L1729–L2537`
- **Buku Panduan Guru (BG):** `Kimia_BG_KLS_XII.pdf` / `Kimia_BG_KLS_XII.md`
  - **Cetak:** hlm. `63–108` | **PDF:** hlm. `77–122` ($\text{PDF} = \text{Cetak} + 14$) | **Markdown:** `L1603–L2414`

### Peta Subbab Terperinci

| Kode | Subbab BS | BS Cetak (PDF) | BS MD | Panduan BG Cetak (PDF) | BG MD | Alokasi JP BG |
|---|---|---:|---|---:|---|---:|
| `C02.A` | **Pengantar & A. Elektrolit** (elektrolit kuat, lemah, nonelektrolit, hidrasi ionik vs kovalen) | `65–71` (`79–85`) | `L1729–L1828` | `63–65, 72–78` (`77–79, 86–92`) | `L1603–L1648, L1756–L1860` | `2 JP` (1 pert — `2.1`) |
| `C02.B` | **B. Reaksi Redoks** (oksidasi–reduksi, biloks, penyetaraan setengah reaksi) | `72–75` (`86–89`) | `L1829–L1924` | `66, 79–84` (`80, 93–98`) | `L1649–L1662, L1861–L1955` | `2 JP` (1 pert — `2.2`) |
| `C02.C` | **C. Sel Elektrokimia** (sel Volta Zn-Cu, notasi sel standar, elektrolisis $\text{CuSO}_4$ & air, pengayaan mobil air, tabel perbandingan) | `76–87` (`90–101`) | `L1925–L2151` | `66–68, 85–93` (`80–82, 99–107`) | `L1663–L1697, L1956–L2135` | `5 JP` (2 pert — `2.3`) |
| `C02.D` | **D. Potensial Elektrode Standar** ($E^\circ$, elektrode hidrogen standar SHE, Tabel 2.2, hitung $E^\circ_{\text{sel}}$, prediksi reaksi spontan) | `88–99` (`102–113`) | `L2152–L2350` | `69–70, 94–100` (`83–84, 108–114`) | `L1698–L1734, L2136–L2275` | `2 JP` (1 pert — `2.4`) |
| `C02.E` | **E. Aplikasi Elektrokimia** (pemurnian & pelapisan logam, mobil listrik & baterai Li-ion) | `100–103` (`114–117`) | `L2351–L2420` | `70–71, 101–103` (`84–85, 115–117`) | `L1735–L1755, L2276–L2300` | `4 JP` (2 pert — `2.5`) |
| `C02.End` | Inti Sari, Ayo Cek Pemahaman (5 PG + 3 Essay), Ayo Refleksi | `104–108` (`118–122`) | `L2421–L2537` | `104–108` (`118–122`) | `L2301–L2414` | **Total: 15 JP / 7 pert** |

---

## 2. Tujuan Pembelajaran (TP) Resmi BG

Merujuk BG hlm. `64` (PDF `78`, `L1613–L1623`), Bab II memiliki **6 butir TP**:
1. Mengidentifikasi larutan elektrolit dan non elektrolit (`C02.A`).
2. Membedakan reaksi reduksi dan oksidasi (`C02.B`).
3. Merancang sel elektrokimia dilengkapi komponen-komponennya dan reaksi yang berlangsung (`C02.C`).
4. Membedakan karakteristik sel galvani dan sel elektrolisis (`C02.C`).
5. Membandingkan kereaktifan logam dari nilai potensial reduksi standar (`C02.D`).
6. Menganalisis aplikasi sel elektrokimia di industri (`C02.E`).

---

## 3. Konsep Inti & Klasifikasi Domain

| Subbab | Konsep Inti | Tag Domain Utama |
|---|---|---|
| `C02.A` | Hantaran listrik larutan; representasi submikroskopik ion terdisosiasi sempurna (elektrolit kuat: senyawa ionik terlarut & asam/basa kuat), sebagian (elektrolit lemah: $\text{CH}_3\text{COOH}, \text{NH}_3$), serta molekul netral tanpa ion (nonelektrolit: urea, glukosa) | `CORE_CONCEPT`, `VISUAL_INTERPRETATION`, `APPLICATION` |
| `C02.B` | Konsep oksidasi (pelepasan elektron / kenaikan biloks) & reduksi (penangkapan elektron / penurunan biloks); penentuan bilangan oksidasi; oksidator vs reduktor; penyetaraan reaksi redoks metode setengah reaksi (BS fokus suasana asam; BG hlm. 98–100 melengkapi alur suasana asam & basa) | `CORE_CONCEPT`, `CALCULATION` |
| `C02.C` | **Sel Volta/Galvani:** reaksi redoks spontan menghasilkan arus listrik; anode (oksidasi, kutub negatif), katode (reduksi, kutub positif), aliran elektron anode $\to$ katode, peran jembatan garam menjaga netralitas muatan, notasi sel standar; **Sel Elektrolisis:** energi listrik mendorong reaksi nonspontan; katode (reduksi, kutub negatif), anode (oksidasi, kutub positif), contoh elektrolisis larutan $\text{CuSO}_4$ dan air (plus catatan pengayaan mobil air) | `CORE_CONCEPT`, `VISUAL_INTERPRETATION`, `APPLICATION`, `ENRICHMENT` |
| `C02.D` | Potensial elektrode standar ($E^\circ$ pada $25^\circ\text{C}$, $1\ \text{M}$, $1\ \text{atm}$); Elektrode Hidrogen Standar (SHE, $E^\circ = 0{,}00\ \text{V}$); interpretasi Tabel 2.2 (kekuatan oksidator/reduktor); perhitungan $E^\circ_{\text{sel}} = E^\circ_{\text{katode}} - E^\circ_{\text{anode}}$; sifat intensif $E^\circ$ (tidak dikalikan koefisien stokiometri); kriteria kespontanan ($E^\circ_{\text{sel}} > 0$) | `CORE_CONCEPT`, `CALCULATION`, `VISUAL_INTERPRETATION` |
| `C02.E` | Pemurnian tembaga & *electroplating* (benda yang dilapisi sebagai katode, logam pelapis sebagai anode); cara kerja baterai Li-ion saat pemakaian (*discharge* — sel Volta) dan pengisian ulang (*charge* — sel elektrolisis) dengan interkalasi ion $\text{Li}^+$ | `APPLICATION`, `VISUAL_INTERPRETATION` |
| `NOT_IN_SCOPE` | **Hukum Faraday I & II / perhitungan massa endapan atau volume gas elektrolisis ($W = \frac{eIt}{96500}$, jumlah muatan Coulomb/Faraday)** | **`NOT_IN_SCOPE`** (tidak diajarkan di BS maupun BG Kelas XII!) |

---

## 4. Istilah, Simbol, Hukum, dan Satuan Wajib

- **Istilah:** elektrolit kuat, elektrolit lemah, nonelektrolit, ionisasi/disosiasi, reaksi redoks, oksidasi, reduksi, bilangan oksidasi (biloks), oksidator, reduktor, metode setengah reaksi, sel elektrokimia, sel Volta / sel Galvani, sel elektrolisis, anode, katode, elektrode inert (Pt, C), jembatan garam, notasi sel standar, potensial reduksi standar ($E^\circ$), Elektrode Hidrogen Standar (SHE), reaksi spontan/nonspontan, pemurnian logam (*electrorefining*), pelapisan logam (*electroplating*), baterai primer/sekunder, baterai Li-ion, interkalasi.
- **Simbol & Satuan:** $e^-$, $\parallel$ (jembatan garam), $\mid$ (batas fase), $E^\circ, E^\circ_{\text{sel}}, E^\circ_{\text{katode}}, E^\circ_{\text{anode}}$ ($\text{V}$, volt), konsentrasi standar ($1\ \text{M}$), tekanan gas standar ($1\ \text{atm}$), suhu standar ($25^\circ\text{C} / 298\ \text{K}$).

---

## 5. Daftar Rumus & Aturan Operasional Kunci BS/BG

1. **Notasi Sel Standar Volta (`BS 80`):**
   $$\text{Anode}(s)\mid \text{Ion anode}(aq)\parallel \text{Ion katode}(aq)\mid \text{Katode}(s)$$
   (reaksi oksidasi di ruas kiri $\parallel$ reaksi reduksi di ruas kanan).
2. **Penyetaraan Setengah Reaksi Redoks (`BS 74–75`, `BG 98–100`):**
   - Pecah menjadi dua setengah reaksi (oksidasi & reduksi) $\to$ setarakan atom selain $\text{O}$ & $\text{H}$ $\to$ tambahkan $\text{H}_2\text{O}$ untuk $\text{O}$ $\to$ tambahkan $\text{H}^+$ untuk $\text{H}$ (untuk suasana basa di BG hlm. 100: netralkan $\text{H}^+$ dengan $\text{OH}^-$ di kedua ruas menjadi $\text{H}_2\text{O}$) $\to$ setarakan muatan dengan $e^-$ $\to$ samakan jumlah $e^-$ lalu jumlahkan.
3. **Potensial Sel Standar (`BS 92–97`):**
   $$E^\circ_{\text{sel}} = E^\circ_{\text{katode}} - E^\circ_{\text{anode}} \quad (\text{keduanya dalam nilai } E^\circ_{\text{reduksi}})$$
   - Aturan krusial: membalik arah reaksi membalik tanda $E^\circ$, tetapi **mengalikan koefisien reaksi TIDAK mengubah nilai $E^\circ$**.
   - Kriteria kespontanan: $E^\circ_{\text{sel}} > 0 \Rightarrow \text{reaksi spontan}$ (berlangsung pada sel Volta); $E^\circ_{\text{sel}} < 0 \Rightarrow \text{nonspontan}$ (butuh energi luar / elektrolisis).

---

## 6. Konteks Sehari-hari, Aplikasi, & Representasi Visual/Tabel

- **Konteks BS:** gejala kekurangan elektrolit tubuh & minuman isotonik (`66`), baterai primer/sekunder (`Gbr 2.6`, `78`), mobil listrik & baterai Li-ion (`65, 101–103`), pelapisan/pemurnian tembaga (`Gbr 2.13`, `100`), pengayaan mobil berbahan bakar air (`86`).
- **Tabel BS:**
  - `Tabel 2.1` (`87`, `L2110`): Perbandingan karakteristik sel Volta dan sel elektrolisis (kespontanan, konversi energi, polaritas kutub anode/katode, reaksi di tiap elektrode).
  - `Tabel 2.2` (`94`): Tabel Potensial Elektrode Standar ($E^\circ$) setengah reaksi reduksi pada $25^\circ\text{C}$.
- **Gambar BS (`Gambar 2.1–2.15`):** lab virtual daya hantar listrik (`Gbr 2.1`), klasifikasi zat (`Gbr 2.2`), $\text{NaCl}$ terhidrasi (`Gbr 2.3`), submikroskopik elektrolit kuat–lemah–nonelektrolit (`Gbr 2.4`, `72`), $\text{Zn} + \text{CuSO}_4$ (`Gbr 2.5`), sel Volta Zn-Cu (`Gbr 2.7`, `79`), sel Ag-Cr (`Gbr 2.8`, `83`), diagram elektrolisis (`Gbr 2.9–2.10`, `84–86`), analogi ketinggian relatif SHE (`Gbr 2.11–2.12`, `91–92`), pemurnian Cu (`Gbr 2.13`), desain & skema kerja baterai Li-ion (`Gbr 2.14–2.15`, `101–103`).

---

## 7. Panduan Guru (BG): Aktivitas & Miskonsepsi Eksplisit

BG Bab II menyajikan bagian **Miskonsepsi eksplisit di setiap subbab** (hal. `73, 79, 85–86, 90, 95` + Indeks `miskonsepsi`), menjadikannya sumber emas penyusunan distraktor:
1. **`2.1` Elektrolit (`BG 73`):** Siswa sering mengira *air murni adalah konduktor listrik baik* atau mengira senyawa kovalen murni tidak pernah menghasilkan ion di air (padahal $\text{HCl}, \text{CH}_3\text{COOH}, \text{NH}_3$ terionisasi sebagian/sempurna dalam air), serta bingung perbedaan larutan elektrolit kuat dan lemah pada level partikel.
2. **`2.2` Redoks (`BG 79`):** Siswa keliru membedakan zat yang *mengalami oksidasi/reduksi* vs *oksidator/reduktor*, dan keliru menentukan biloks pada ion poliatomik atau peroksida/hidrida.
3. **`2.3` Sel Elektrokimia (`BG 85–86, 90`):**
   - Siswa sering menyamakan **tanda muatan (+/-) kutub** padahal di Sel Volta Anode = $(-)$ & Katode = $(+)$, sedangkan di Sel Elektrolisis Anode = $(+)$ & Katode = $(-)$; **yang tetap sama di kedua sel hanyalah reaksi: Anode = oksidasi, Katode = reduksi**!
   - Siswa keliru mengira elektron mengalir lewat larutan/jembatan garam (sebenarnya elektron lewat kawat eksternal, sedangkan ion melewati jembatan garam/larutan).
4. **`2.4` Potensial Elektrode Standar (`BG 95`):** Siswa sering **mengalikan nilai $E^\circ$ dengan koefisien stoikiometri** saat menyamakan elektron untuk menghitung $E^\circ_{\text{sel}}$, atau lupa membalik/mengurangi sesuai definisi katode minus anode.

- **Aktivitas & Kunci BG:** Eksperimen daya hantar / simulasi lab virtual (`Aktivitas 2.1`, kunci `BG 78`), eksperimen sel Zn-Cu / sel Volta buah (`Aktivitas 2.2`, kunci `BG 84` & `88–89`), demonstrasi elektrolisis $\text{CuSO}_4$ (`Aktivitas 2.4` di BS / `Aktivitas 4` di BG `90`), kajian mobil listrik (`Aktivitas 2.5`), serta kunci lengkap `Ayo Cek Pemahaman` (`BG 104–108`: 5 PG + 3 Essay).

---

## 8. Prasyarat & Keterkaitan Lintas Bab

- **Prasyarat:** struktur atom & konfigurasi elektron/ion, ikatan ionik & kovalen polar, reaksi kimia & koefisien stoikiometri, kesetimbangan disosiasi asam/basa (`Bab I`).
- **Keterkaitan ke Bab III:** reaksi oksidasi dan reduksi pada gugus fungsi alkohol/aldehida/keton (`Bab III.D`) memandang oksidasi organik dari bertambahnya ikatan $\text{C–O}$ / berkurangnya $\text{C–H}$.

---

## 9. Celah Kurikulum, Galat Buku Teks, & Batas Keselamatan Lab

1. **Batas Cakupan Kritis (`NOT_IN_SCOPE`):**
   - **Hukum Faraday kuantitatif elektrolisis ($W = \frac{Ar \cdot I \cdot t}{n \cdot F}$) TIDAK tercakup di BS maupun BG.** Soal Bab II dilarang menuntut perhitungan massa logam mengendap dari kuat arus ($I$) dan waktu ($t$), kecuali sekadar pemahaman kualitatif elektrolisis dan aplikasi pelapisan/pemurnian.
   - Penyetaraan redoks suasana **basa** tidak dicontohkan di BS (hanya suasana asam), meskipun tercantum di diagram alur BG hlm. `99–100`. Jika diujikan kelak, pastikan kejelasan status inti vs pengayaan saat tahap alokasi.
2. **Galat & Salah Cetak Terverifikasi:**
   - **`BS 86` (`Gambar 2.10`):** Diagram sel elektrolisis air menampilkan simbol voltmeter **`V`** pada rangkaian atas alih-alih simbol sumber arus searah (DC).
   - **`BS 87` (`Tabel 2.1`):** Baris pertama tabel sel elektrolisis menulis *"Digunakan logam yang sama sebagai katode dan anode"* (overgeneralisasi dari contoh elektrolisis $\text{CuSO}_4$ berelektrode tembaga).
   - **`BS 96–97` (Langkah 1 & 4 contoh penyetaraan & Soal Latihan):** Soal contoh pada hlm. `96` menulis $\text{Cr}_2\text{O}_7^{2-} + \text{H}_2\text{S} \to \text{Cr}^{3+} + \text{S}$, Langkah 1 melabel $\text{Cr}_2\text{O}_7^{2-} \to \text{Cr}^{3+}$ sebagai *oksidasi* (seharusnya *reduksi*), lalu Langkah 4 pada hlm. `97` beralih ke $\text{S}^{2-} \to \text{S} + 2e$ dan melabelnya *reduksi* (seharusnya *oksidasi*). Selain itu, `Soal Latihan` hlm. `96` mencetak $\text{H}_2(s)$ (seharusnya $\text{H}_2(g)$).
   - **`BG 80–81`:** Menulis biloks ion $\text{Na}^+, \text{Mg}^{2+}, \text{Al}^{3+}$ berturut-turut `+2, +1, +3` (tertukar $+1$ dan $+2$), serta menulis rumus `MgSO2` alih-alih $\text{MgSO}_4$.
   - **`BG 107–108` (`Essay 1 & 2`):** Kunci hlm. `107` menuliskan potensial $\text{Cu} \to \text{Cu}^{2+} + 2e$ sebesar $E^\circ = 0{,}38\ \text{V}$ lalu hlm. `108` menghitung `0,8 - (0,38) = 0,46 V` (seharusnya $E^\circ_{\text{Cu}^{2+}/\text{Cu}} = +0{,}34\ \text{V}$ sehingga $0{,}80 - 0{,}34 = 0{,}46\ \text{V}$); nomor 2 merujuk `"Tabel 1 pada Buku Siswa"` (seharusnya `Tabel 2.2`) dan menyebut $\text{Zn, Li, dan S}$ sebagai *"ketiga logam tersebut"*. *(Catatan verifikasi Tahap 1B: klaim terdahulu mengenai `Cr(g)` di BG hlm. `103` terbukti bukan bagian teks BG.)*
3. **Batas Keselamatan Lab & Kelayakan Battle:**
   - Rangkaian elektrolisis berpotensi menghasilkan gas $\text{H}_2/\text{O}_2/\text{Cl}_2$ mudah meledak/beracun dan menggunakan larutan garam berat ($\text{CuSO}_4, \text{Cr}$); eksekusi fisiknya masuk `EXPERIMENTAL`, bukan mekanika battle.
   - Bab II **sangat kuat untuk soal battle**: identifikasi partikel elektrolit, penentuan biloks/oksidator/reduktor/setengah reaksi, membaca diagram sel Volta & elektrolisis, menentukan arah elektron & ion, menulis notasi sel, menghitung $E^\circ_{\text{sel}}$ & memprediksi spontanitas, serta memahami arah aliran pada baterai Li-ion saat *charge* vs *discharge*.

---

## 10. Pedoman Clean-Room (Decision 009)

- Jangan mengambil angka pasangan sel atau contoh soal `BS 74–98` / `BG 104–108` secara mentah.
- Buat pasangan setengah-sel baru yang konsisten dengan nilai $E^\circ$ baku pada umumnya, sertakan data $E^\circ$ yang dibutuhkan langsung di dalam stem/tabel stimulus soal agar item bersifat *self-contained*.
