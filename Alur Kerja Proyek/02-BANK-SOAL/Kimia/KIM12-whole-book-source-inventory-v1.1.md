# KIM12 — Whole-Book Source Inventory & Mapping v1.1 (Kimia Kelas XII)

**Status Dokumen:** Tahap 1 — Source Inventory & Mapping (Pondasi Baru v1.1)  
**Mata Pelajaran:** Kimia Kelas XII (`tka-kimia` pada baseline pilihan TKA)  
**Repository / Branch Target:** `Rifkiaditya04/rpg-kelas-XII` / `visual-refresh`  
**Cakupan:** Seluruh isi **Buku Siswa (BS)** dan **Buku Panduan Guru (BG)** Kimia SMA/MA Kelas XII (Bab I–Bab IV + Front/Back Matter)  
**Batas Kerja (Locked):** Dokumen ini **hanya inventaris sumber, pemetaan materi, audit keakuratan/galat buku teks, dan batasan domain asesmen**. Tidak menetapkan jumlah misi, kuota soal, sebaran Bloom, ataupun isi soal/runtime.

---

## 1. Landasan Otoritatif & Kepatuhan Metodologi

Dokumen ini disusun semata-mata menggunakan pondasi lintas mata pelajaran yang berlaku pada proyek:
1. `Alur Kerja Proyek/00-PONDASI-BARU-LINTAS-MATA-PELAJARAN.md` (9 prinsip pondasi + adaptasi domain Kimia L136: stoikiometri, struktur molekul, kesetimbangan, termokimia/energi kimia, keselamatan kerja lab; pemisahan mekanika praktikum basah berbahaya dari battle).
2. `Alur Kerja Proyek/00-MASTER-CONTROL.md` & `Alur Kerja Proyek/00-MASTER-CONTROL-v1.1.md` (tata kelola proyek & konsistensi lintas mapel).
3. `Alur Kerja Proyek/SOP-PRODUKSI-BANK-SOAL-BATCH-v2.0.md` (Tahap 1 Inventory & Master Source Map sebagai prasyarat mutlak sebelum Allocation & Production).
4. `Alur Kerja Proyek/PROJECT LOG/decisions/009-content-source-and-copyright-safe-pipeline.md` (aturan *clean-room authoring*: buku teks dipakai untuk memetakan kompetensi, cakupan konsep, istilah resmi, dan miskonsepsi; **dilarang** menyalin kalimat soal, contoh, atau kunci jawaban buku teks secara verbatim ke bank soal produksi).
5. `phase-3/tka-subject-catalog-foundation-v1.json` (`tka-kimia` tervalidasi sebagai bagian mata pelajaran pilihan TKA).

---

## 2. Identitas Resmi Sumber Primer (BS & BG)

### 2.1 Buku Siswa (BS)
- **Judul:** *Kimia untuk SMA/MA Kelas XII*
- **Penerbit / Tahun:** Kementerian Pendidikan, Kebudayaan, Riset, dan Teknologi (Pusat Perbukuan), Cetakan Pertama, 2022
- **Penulis:** Galuh Yuliani, Hanhan Dianhar, Aang Suhendar
- **Penelaah:** Sjaeful Anwar, Tutik Dwi Wahyuningsih
- **ISBN:** `978-602-427-922-6` (no. jil. lengkap), `978-602-427-968-4` (jil. 2)
- **Fisik / Digital:** `xiv + 210` halaman cetak (`224` halaman PDF); file Markdown `4.352` baris (`Kimia_BS_KLS_XII.md`)
- **Lokasi File:**
  - PDF: `Bahan/Master Kurikulum Merdeka/Kimia_BS_KLS_XII.pdf`
  - Markdown: `rpg-kelas-XII/Buku Kurikulum/Kurikulum Merdeka/Kimia_BS_KLS_XII.md`
- **Rumus Konversi Halaman BS:**
  - Prelim Romawi (`i–xiv`): Halaman PDF `1–14`
  - Halaman Isi (`1–210`): $\text{Halaman PDF} = \text{Halaman Cetak} + 14$

### 2.2 Buku Panduan Guru (BG)
- **Judul:** *Buku Panduan Guru Kimia untuk SMA/MA Kelas XII*
- **Penerbit / Tahun:** Kementerian Pendidikan, Kebudayaan, Riset, dan Teknologi (Pusat Perbukuan), Cetakan Pertama, 2022
- **Penulis:** Galuh Yuliani, Hanhan Dianhar, Aang Suhendar
- **Penelaah:** Sjaeful Anwar, Tutik Dwi Wahyuningsih
- **ISBN:** `978-602-427-896-0` (no. jil. lengkap) / `978-602-427-969-1` (jil. 2)
- **Fisik / Digital:** `xiv + 202` halaman cetak (`216` halaman PDF); file Markdown `4.039` baris (`Kimia_BG_KLS_XII.md`)
- **Lokasi File:**
  - PDF: `Bahan/Master Kurikulum Merdeka/Kimia_BG_KLS_XII.pdf`
  - Markdown: `rpg-kelas-XII/Buku Kurikulum/Kurikulum Merdeka/Kimia_BG_KLS_XII.md`
- **Rumus Konversi Halaman BG:**
  - Prelim Romawi (`i–xiv`): Halaman PDF `1–14`
  - Halaman Isi (`1–202`): $\text{Halaman PDF} = \text{Halaman Cetak} + 14$

---

## 3. Peta Hirarki Menyeluruh Buku Siswa (`Kimia_BS_KLS_XII`)

| Segmen / Bab | Judul Resmi | Hal. Cetak | Hal. PDF | Rentang Baris MD (`Kimia_BS_KLS_XII.md`) | Catatan Struktur |
|---|---|---:|---:|---|---|
| Prelim | Sampul, Hak Cipta, Kata Pengantar, Prakata, Daftar Isi, Daftar Gambar, Daftar Tabel, Petunjuk Penggunaan Buku | `i–xiv` | `1–14` | `L1–L358` | `L280–L358` memuat ekstrak gambar *Petunjuk Penggunaan Buku* (termasuk cuplikan `Aktivitas 1.2` & `Ayo Cek Pemahaman` Bab I sebagai ilustrasi) |
| **Bab I** | **Larutan dan Koloid** | `1–64` | `15–78` | `L359–L1728` | 5 Subbab utama (`A–E`), Aktivitas `1.1–1.16` di BS, Proyek (`58–59`), Inti Sari (`59–60`), Ayo Refleksi, Ayo Cek Pemahaman (7 PG + 3 Uraian) |
| **Bab II** | **Elektrokimia** | `65–108` | `79–122` | `L1729–L2537` | 5 Subbab utama (`A–E`), Aktivitas `2.1–2.5`, Pengayaan Mobil Bahan Bakar Air, Inti Sari, Ayo Cek Pemahaman (5 PG + 3 Essay), Ayo Refleksi |
| **Bab III** | **Gugus Fungsi dalam Senyawa Karbon** | `109–144` | `123–158` | `L2538–L3232` | 5 Subbab utama (`A–E`), Aktivitas `3.1–3.8`, Proyek mandiri/kelompok, Inti Sari, Ayo Refleksi, Ayo Cek Pemahaman (5 PG + 2 Uraian) |
| **Bab IV** | **Makromolekul Organik** | `145–189` | `159–203` | `L3233–L3959` | 7 Subbab (`A–G`), Aktivitas `4.1–4.x` (termasuk salah label `Aktivitas 5.1`), Proyek Mandiri, Pengayaan 1–3 (Anemia Sel Sabit, Uji Karbohidrat, Uji Protein), Inti Sari, Ayo Refleksi, Ayo Cek Pemahaman (5 PG + 3 Essay) |
| Back Matter | Glosarium, Daftar Pustaka, Daftar Kredit Gambar, Indeks, Biodata | `190–210` | `204–224` | `L3960–L4352` | Glosarium (`190–192`, `L3960–L4085`), Daftar Pustaka (`193–194`, `L4086–L4140`), Kredit Gambar (`195`, `L4141–L4154`), Indeks (`196–201`, `L4155–L4270`), Biodata (`202–210`, `L4271–L4352`) |

### 3.1 Rincian Subbab BS per Bab

#### Bab I — Larutan dan Koloid (Cetak `1–64`, PDF `15–78`, MD `L359–L1728`)
- Pengantar Bab, Peta Konsep, Apersepsi (`1–5`, PDF `15–19`, `L359–L411`)
- **A. Sifat dan Konsep Asam Basa** (`6–11`, PDF `20–25`, `L412–L534`): Arrhenius (`9`), Brønsted-Lowry (`10`), Lewis (`11`)
- **B. Kekuatan dan pH Asam Basa** (`12–17`, PDF `26–31`, `L535–L661`): Kekuatan asam/basa & asam okso (`13–14`), Swaionisasi air & skala pH (`14–16`), pH asam kuat & basa kuat (`17`)
- **C. Kesetimbangan dalam Larutan** (`18–37`, PDF `32–51`, `L662–L1194`):
  - C.1 Asam lemah dan basa lemah (`19–21`, `L662–L750`)
  - C.2 Hidrolisis garam (`22–24`, `L751–L846`)
  - C.3 Larutan Penyangga (`25–26`, `L847–L889`)
  - C.4 Stoikiometri larutan (`27–30`, `L890–L1019`)
  - C.5 Titrasi Asam Basa (`31–34`, `L1020–L1075`)
  - C.6 Kelarutan dan Hasil Kali Kelarutan/$K_{sp}$ (`35–37`, `L1076–L1194`)
- **D. Sifat Koligatif Larutan** (`38–51`, PDF `52–65`, `L1195–L1465`): Konsentrasi molalitas/fraksi mol, $\Delta P$ (`41–44`), $\Delta T_f$ (`45–47`), $\Delta T_b$ (`48–49`), $\pi$ (`50–51`)
- **E. Koloid** (`52–59`, PDF `66–73`, `L1466–L1598`): Jenis (`54`), Sifat (`55–57`), Pembuatan (`58–59`)
- Inti Sari, Ayo Refleksi, Ayo Cek Pemahaman (`59–64`, PDF `73–78`, `L1599–L1728`)

#### Bab II — Elektrokimia (Cetak `65–108`, PDF `79–122`, MD `L1729–L2537`)
- Pengantar Bab, Peta Konsep, Mobil Listrik (`65`, PDF `79`, `L1729–L1742`)
- **A. Elektrolit** (`66–71`, PDF `80–85`, `L1743–L1828`): Elektrolit kuat, elektrolit lemah, non-elektrolit (`69–71`)
- **B. Reaksi Redoks** (`72–75`, PDF `86–89`, `L1829–L1924`): Konsep redoks, bilangan oksidasi, penyetaraan reaksi redoks metode setengah reaksi suasana asam
- **C. Sel Elektrokimia** (`76–87`, PDF `90–101`, `L1925–L2151`): Sel Volta Zn-Cu, notasi sel standar, contoh aplikasi (`78–83`); Sel elektrolisis $\text{CuSO}_4$ & air (`84–86`); Pengayaan Mobil Bahan Bakar Air (`86`); Perbandingan sel volta & elektrolisis (`87`)
- **D. Potensial Elektrode Standar** (`88–99`, PDF `102–113`, `L2152–L2350`): Mengukur $E^\circ$, SHE (`90–93`), Tabel 2.2 $E^\circ$, perhitungan $E^\circ_{\text{sel}}$, prediksi kespontanan reaksi (`94–99`)
- **E. Aplikasi Elektrokimia** (`100–103`, PDF `114–117`, `L2351–L2420`): Pemurnian & pelapisan logam (`100`), Mobil listrik & baterai Li-ion (`101–103`)
- Inti Sari, Ayo Cek Pemahaman (5 PG + 3 Essay), Ayo Refleksi (`104–108`, PDF `118–122`, `L2421–L2537`)

#### Bab III — Gugus Fungsi dalam Senyawa Karbon (Cetak `109–144`, PDF `123–158`, MD `L2538–L3232`)
- Pengantar Bab & Peta Konsep (`109`, PDF `123`, `L2538–L2547`)
- **A. Senyawa Organik Tersusun atas Rantai Karbon** (`110–111`, PDF `124–125`, `L2548–L2577`)
- **B. Gugus Fungsi sebagai Pusat Aktif pada Senyawa Organik** (`111–117`, PDF `125–131`, `L2578–L2665`): Pengaruh gugus fungsi pada titik didih/kepolaran (Tabel 3.1), 12 kelas gugus fungsi utama (Tabel 3.2), contoh molekul bioaktif/alami
- **C. Tata Nama Senyawa Organik** (`118–121`, PDF `132–135`, `L2666–L2738`): Urutan prioritas gugus fungsi (Tabel 3.3), aturan penamaan IUPAC senyawa bergugus fungsi tunggal & polifungsional sederhana
- **D. Reaksi-Reaksi Spesifik pada Gugus Fungsi** (`122–134`, PDF `136–148`, `L2739–L3072`): Uji keaktifan gugus fungsi (Aktivitas 3.6); Substitusi (alkil halida/alkohol), Eliminasi (dehidrohalogenasi/dehidrasi, Zaitsev), Adisi (hidrogenasi, hidrohalogenasi, hidrasi, reduksi karbonil), Esterifikasi/Transesterifikasi, Oksidasi alkohol (sekunder/primer dengan $\text{PCC}/\text{KMnO}_4/\text{K}_2\text{Cr}_2\text{O}_7$) & reduksi, Saponifikasi trigliserida, Sintesis ester beraroma (Aktivitas 3.7)
- **E. Beberapa Senyawa Organik Penting dan Manfaatnya** (`135–138`, PDF `149–152`, `L3073–L3125`): Metanol, etanol, asetaldehida, aseton, asam asetat, ester, etil amina, polimer/aplikasi
- Inti Sari, Ayo Refleksi, Ayo Cek Pemahaman (5 PG + 2 Uraian) (`139–144`, PDF `153–158`, `L3126–L3232`)

#### Bab IV — Makromolekul Organik (Cetak `145–189`, PDF `159–203`, MD `L3233–L3959`)
- Pengantar Bab & Peta Konsep (`145–147`, PDF `159–161`, `L3233–L3266`)
- **A. Pengertian dan Struktur Polimer** (`148–150`, PDF `162–164`, `L3267–L3317`): Polimer vs monomer vs unit ulang, derajat polimerisasi, tata nama polimer (IUPAC, trivial, dagang; Tabel 4.1)
- **B. Reaksi Polimerisasi** (`151–153`, PDF `165–167`, `L3318–L3365`): Adisi (inisiasi–propagasi–terminasi; radikal bebas) vs Kondensasi (PET, nilon, produk samping kecil)
- **C. Jenis-Jenis Polimer** (`154–155`, PDF `168–169`, `L3366–L3390`): Berdasarkan atom penyusun (organik/anorganik mis. polisiloksan), sumber (alam/sintetik), struktur rantai (homopolimer/kopolimer)
- **D. Hubungan Struktur dan Sifat Polimer** (`155–156`, PDF `169–170`, `L3391–L3418`): Lurus vs bercabang vs berikatan silang; termoplastik vs termoset vs elastomer
- **E. Plastik** (`157–166`, PDF `171–180`, `L3419–L3583`): Contoh plastik (PE/LDPE/HDPE, PS, PVC, Poliester, SBR, PTFE/Teflon) & kode daur ulang 1–7 (`158–163`); Degradasi plastik (`163–166`)
- **F. Polimer Alam** (`167`, PDF `181`, `L3584–L3596`): Selulosa, pati, karet alam, protein, asam nukleat (penegasan lipida bukan polimer)
- **G. Biopolimer Organik** (`167–175`, PDF `181–189`, `L3597–L3715`): Karbohidrat (monosakarida, disakarida, polisakarida; ikatan glikosidik), Asam amino & protein (ikatan peptida, struktur primer–kuarterner), Proyek Mandiri (`173`, konteks diet sehari-hari, `L3693–L3715`), Asam nukleat (DNA/RNA, nukleotida `174–175`)
- **Pengayaan 1–3** (`176–185`, PDF `190–199`, `L3716–L3860`): Anemia Sel Sabit (`176`), Uji Karbohidrat (`176–183`, Tabel 4.2: Molisch, Benedict, Barfoed, Bial, Seliwanoff, Iodin), Uji Protein (`184–185`, Biuret, Ninhidrin)
- Inti Sari, Ayo Refleksi, Ayo Cek Pemahaman (5 PG + 3 Essay) (`185–189`, PDF `199–203`, `L3861–L3959`)

---

## 4. Peta Hirarki Buku Panduan Guru (`Kimia_BG_KLS_XII`) & Alokasi JP Resmi

| Segmen / Bab | Cakupan Resmi BG | Hal. Cetak | Hal. PDF | Rentang Baris MD | Alokasi JP & Pertemuan Resmi (Skema BG) |
|---|---|---:|---:|---|---|
| Prelim | Sampul, Prakata, Daftar Isi, Daftar Tabel, Petunjuk Penggunaan | `i–xiv` | `1–14` | `L1–L164` | — |
| Panduan Umum | Pendahuluan, PPP (Tabel 1), CP Fase F (Tabel 2), CP & TP Kelas XII (Tabel 3), ATP (Gambar 1), Strategi Pembelajaran (Gambar 2) | `1–14` | `15–28` | `L165–L423` | Konteks kompetensi Fase F & alur lintas bab |
| Panduan Khusus (Pengantar) | Fitur BS, ATP & TP, Strategi Guru | `15–22` | `29–36` | `L424–L614` | — |
| **Bab I (BG)** | Larutan dan Koloid (14 TP, Skema JP, Panduan Subbab A–E, Kunci Ayo Berlatih & Ayo Cek Pemahaman, Penilaian/Remedial) | `23–62` | `37–76` | `L615–L1602` | **25 JP / 11 pertemuan** (`A`: 3 JP/1 pert; `B`: 2 JP/1 pert; `C`: 11 JP/5 pert; `D`: 4 JP/2 pert; `E`: 5 JP/2 pert) |
| **Bab II (BG)** | Elektrokimia (6 TP, Skema JP, Miskonsepsi per subbab, Panduan 2.1–2.5, Kunci Aktivitas 1–3 & Ayo Cek Pemahaman) | `63–108` | `77–122` | `L1603–L2414` | **15 JP / 7 pertemuan** (`2.1`: 2 JP/1 pert; `2.2`: 2 JP/1 pert; `2.3`: 5 JP/2 pert; `2.4`: 2 JP/1 pert; `2.5`: 4 JP/2 pert) |
| **Bab III (BG)** | Gugus Fungsi dalam Senyawa Karbon (5 TP, Skema JP Sub 1–4, Tabel 4 Struktur Organik, Alternatif Praktikum, Kunci Ayo Berlatih A–D) | `109–134` | `123–148` | `L2415–L2870` | **6 JP / 5 pertemuan** terdata pada Skema BG (`Sub 1`: 1 JP; `Sub 2`: 1 JP; `Sub C`: 2 JP; `Sub D`: 2 JP; *Sub E tidak ditabulasi di Skema BG*) |
| **Bab IV (BG)** | Makromolekul Organik (6 TP, Skema JP, Miskonsepsi eksplisit, Pengayaan Uji Karbohidrat detail, Kunci Ayo Berpikir Kritis & Ayo Cek Pemahaman) | `135–176` | `149–190` | `L2871–L3564` | **18 JP / 8 pertemuan** (`A`: 3 JP; `B`: 2 JP; `C`: 2 JP; `D`: 5 JP; `E`: 2 JP; `F`: 4 JP) |
| Back Matter | Glosarium, Daftar Pustaka, Kredit Gambar, Indeks, Biodata | `177–202` | `191–216` | `L3565–L4039` | Glosarium (`L3565–L3704`), Daftar Pustaka (`L3705–L3776`), Indeks (`L3786–L3960`) |

---

## 5. Matriks CP, Tujuan Pembelajaran (TP), dan Klasifikasi Domain Materi

Berdasarkan **BG Tabel 3 (hal. 9–10)**, CP Kimia Kelas XII menekankan pemahaman fenomena sehari-hari sesuai kerja ilmiah, operasi matematika dalam perhitungan kimia, sifat/struktur/interaksi partikel, kesetimbangan reaksi, konsep asam-basa, transformasi energi kimia (termasuk elektrokimia), dan kimia organik beserta penerapannya.

Klasifikasi standar pada inventaris ini menggunakan 8 tag domain:
- `CORE_CONCEPT`: konsep kimia fundamental, definisi, model submikroskopik/struktur.
- `APPLICATION`: konteks terapan industri, lingkungan, biologi, kehidupan sehari-hari.
- `CALCULATION`: perhitungan kuantitatif kimia (stoikiometri, pH, $K_a/K_b$, penyangga, hidrolisis, $K_{sp}$, sifat koligatif, $E^\circ_{\text{sel}}$).
- `VISUAL_INTERPRETATION`: pembacaan diagram sel, kurva titrasi, diagram fasa $P–T$, grafik $\Delta P$, spektrum/uji warna, struktur organik 2D/ikatan.
- `EXPERIMENTAL`: desain percobaan, prosedur lab basah, penggunaan reagen berbahaya/mudah terbakar, observasi langsung laboratorium.
- `PROJECT_PERFORMANCE`: proyek desain/komunikasi/analisis produk mandiri atau kelompok.
- `ENRICHMENT`: pengayaan tingkat lanjut yang melampaui materi inti wajib BS.
- `NOT_IN_SCOPE`: topik yang **tidak diajarkan** di BS/BG Kelas XII meskipun sering diasosiasikan dengan kurikulum lain (misalnya K13).

### 5.1 Matriks Cakupan Ringkas per Bab

| Bab | Fokus Kompetensi Inti (TP BG) | Rumus / Hukum Utama | Tabel & Gambar Kunci BS | Klasifikasi Dominan & Pengecualian Kritis |
|---|---|---|---|---|
| **Bab I: Larutan & Koloid** | 14 TP: teori asam-basa, kekuatan asam-basa, kesetimbangan (lemah, hidrolisis, penyangga), stoikiometri larutan, titrasi & kurva, $K_{sp}$ & $Q_c$/pengendapan + pH, 4 sifat koligatif (+ van 't Hoff), koloid | $\text{pH}=-\log[\text{H}^+]$, $K_w=10^{-14}$, $K_a, K_b, K_h$, penyangga (Henderson-Hasselbalch), $n=MV$, $V_1M_1=V_2M_2$, $K_{sp}$ vs $Q_{sp}$, $m$, $X_p/X_t$, $\Delta P = X_t P^\circ$, $\Delta T_f = m K_f i$, $\Delta T_b = m K_b i$, $\pi = MRT i$ | **Tabel 1.1–1.5**; **Gambar 1.1–1.17** (kurva titrasi Gbr 1.9, plot Raoult Gbr 1.12, diagram fasa Gbr 1.16, osmosis Gbr 1.17) | Inti: `CORE_CONCEPT`, `CALCULATION`, `VISUAL_INTERPRETATION`, `APPLICATION`. Aktivitas lab titrasi/koloid (`1.2–1.16`): `EXPERIMENTAL`/`PROJECT_PERFORMANCE`. **Catatan:** terdapat galat kimia di BS hal. 30 ($\text{CaCl}_2(s)$) & galat hitung kunci BG hal. 58–59 (Uraian 3b pH=pOH). |
| **Bab II: Elektrokimia** | 6 TP: elektrolit vs nonelektrolit, redoks & penyetaraan setengah reaksi, rancangan sel Volta vs elektrolisis, notasi sel standar, deret $E^\circ$ & prediksi spontanitas ($E^\circ_{\text{sel}}$), aplikasi pelapisan & baterai Li-ion | Biloks, $E^\circ_{\text{sel}} = E^\circ_{\text{katode}} - E^\circ_{\text{anode}}$, notasi sel $\text{Anode}\mid\text{ion}\parallel\text{ion}\mid\text{Katode}$, spontan jika $E^\circ_{\text{sel}} > 0$ | **Tabel 2.1–2.2**; **Gambar 2.1–2.15** (laboratorium virtual Gbr 2.1, representasi ion Gbr 2.4, sel Zn-Cu Gbr 2.7, sel elektrolisis Gbr 2.9–2.10, SHE Gbr 2.12, baterai Li-ion Gbr 2.15) | Inti: `CORE_CONCEPT`, `VISUAL_INTERPRETATION`, `CALCULATION` ($E^\circ_{\text{sel}}$ & biloks), `APPLICATION`. Pengayaan mobil bahan bakar air: `ENRICHMENT`. **`NOT_IN_SCOPE` KRITIS:** **Hukum Faraday kuantitatif elektrolisis ($W = \frac{eIt}{96500}$) TIDAK ADA** dalam BS maupun BG Kelas XII! |
| **Bab III: Gugus Fungsi dalam Senyawa Karbon** | 5 TP: rantai karbon, peran gugus fungsi terhadap sifat fisis & kimia, aturan prioritas & tata nama IUPAC, 5+ tipe reaksi organik (substitusi, eliminasi, adisi, oksidasi/reduksi, esterifikasi/saponifikasi), manfaat senyawa organik penting | Aturan IUPAC & prioritas gugus fungsi (Tabel 3.3), aturan Zaitsev, pola reaksi substitusi, eliminasi, adisi, oksidasi alkohol ($1^\circ/2^\circ/3^\circ$), transesterifikasi, saponifikasi | **Tabel 3.1–3.4** (plus BG Tabel 4 12 struktur); **Gambar 3.1–3.7** (Fehling propanal vs aseton, bioaktif, Zaytsev, esterifikasi, transesterifikasi, saponifikasi) | Inti: `CORE_CONCEPT`, `VISUAL_INTERPRETATION`, `APPLICATION`. Praktikum uji identifikasi & sintesis ester (Aktivitas 3.6–3.7; reagen $\text{H}_2\text{SO}_4$ pekat, metanol, diklorometana, $\text{Br}_2/\text{CCl}_4$): `EXPERIMENTAL`. Pengayaan BG hal. 133 (reaksi berantai/nitril/tioeter/heterosiklik): `ENRICHMENT`. |
| **Bab IV: Makromolekul Organik** | 6 TP: monomer–unit ulang–polimer, tata nama polimer, adisi vs kondensasi, klasifikasi & struktur (lurus/bercabang/silang, termoplastik/termoset), plastik & kode daur ulang/degradasi, polimer alam & biopolimer (karbohidrat, asam amino/protein, DNA/RNA) | Derajat polimerisasi $n$, mekanisme adisi (inisiasi–propagasi–terminasi), kondensasi (pelepasan molekul kecil), ikatan glikosidik, ikatan peptida, ikatan fosfodiester | **Tabel 4.1–4.2** (BS) & Tabel 1 (BG), Tabel Adisi vs Kondensasi (BG hal. 149), Tabel Pati vs Selulosa (BG hal. 168); **Gambar 4.1–4.27** | Inti: `CORE_CONCEPT`, `VISUAL_INTERPRETATION`, `APPLICATION`. Uji karbohidrat detail (Molisch, Benedict, Barfoed, Bial, Seliwanoff, Iodin; Tabel 4.2 & Gambar 4.23–4.27) serta Uji Biuret/Ninhidrin/Anemia Sel Sabit: `ENRICHMENT` / `EXPERIMENTAL`. Lipida ditegaskan **bukan polimer** (BS hal. 167). |

---

## 6. Rekapitulasi Diskrepansi BS–BG, Galat Ilmiah (*Errata*), dan Risiko Keterbacaan

Audit pembacaan penuh PDF & MD menemukan daftar deviasi penting yang **wajib** menjadi pagar pengaman saat menyusun soal:

1. **Galat Kimia Konseptual (Wajib Ditolak/Dikoreksi dalam Asesmen):**
   - **BS hal. 30 & BG hal. 47:** Reaksi ditulis $\text{Ca(NO}_3)_2(aq) + 2\text{HCl}(aq) \to \text{CaCl}_2(s) + 2\text{HNO}_3(aq)$. Secara kimia, $\text{CaCl}_2$ mudah larut dalam air dan $\text{HNO}_3$ adalah asam kuat sehingga pencampuran tersebut tidak menghasilkan endapan $\text{CaCl}_2(s)$. Tidak boleh dijadikan dasar soal pengendapan.
   - **BG hal. 58–59 (Kunci Ayo Cek Pemahaman Bab I Uraian 3b):** Dari $[\text{OH}^-] = 9{,}26 \times 10^{-5}\ \text{M}$ diperoleh $4{,}033$, lalu BG langsung menulisnya sebagai $\text{pH} = 4{,}033$. Nilai $4{,}033$ tersebut sebenarnya adalah **$\text{pOH}$**; $\text{pH}$ sebenarnya di titik ekivalen asam lemah + basa kuat adalah $14 - 4{,}033 = 9{,}967$ (basa).
   - **BS hal. 96–97 (Langkah 1 & 4 Penyetaraan Redoks):** Soal contoh pada hlm. `96` menulis $\text{Cr}_2\text{O}_7^{2-} + \text{H}_2\text{S} \to \text{Cr}^{3+} + \text{S}$, lalu Langkah 1 melabel $\text{Cr}_2\text{O}_7^{2-} \to \text{Cr}^{3+}$ sebagai *oksidasi* (seharusnya *reduksi*), sedangkan Langkah 4 pada hlm. `97` beralih ke $\text{S}^{2-} \to \text{S} + 2e$ dan melabelnya *reduksi* (seharusnya *oksidasi*).
   - **BG hal. 134 (Kunci Ayo Berlatih Bab III — Oksidasi Alkohol):** Menulis oksidasi alkohol dengan reagen **PCC** menghasilkan asam karboksilat (`2-metilpropanoat`). Secara kimia organik standar, oksidator ringan anhidrat seperti PCC menghentikan oksidasi alkohol primer pada tingkat **aldehida** (`2-metilpropanal`), bukan asam karboksilat.
   - **BS Gambar 4.14(b) hal. 162:** Struktur polimer PTFE (Teflon) pada gambar tercetak mengandung atom `H` alih-alih seluruhnya atom `F` ($-\text{CF}_2-\text{CF}_2-$).
   - **BG hal. 152:** Penyebutan LDPE dan HDPE tertulis *"polypropylene"* alih-alih *polyethylene* (*polietilena*).

2. **Salah Cetak (*Typo*) Simbol, Satuan, Angka, dan Label Gambar:**
   - **Bab I:** Peta konsep BS hal. 2 tertulis *"Tekanan Otomatis"* (seharusnya *Tekanan Osmosis*); BS hal. 29 tertulis `2HCl(g)` & `28 ml?` (seharusnya `(aq)` & `25 mL`); BS Tabel 1.3 hal. 36 tertulis `BaCO4(s)` (seharusnya $\text{BaSO}_4(s)$), `Br(aq)` tanpa muatan $-$, dan *"ioida"* (*iodida*); BS hal. 52 `Ayo Berlatih` membalik posisi $K_f$ di samping *"Titik didih"* dan $K_b$ di samping *"Titik beku"*, serta kunci BG hal. 51 menuliskan $T_f = 0{,}93^\circ\text{C}$ tanpa tanda negatif (seharusnya $-0{,}93^\circ\text{C}$) dan `v = 12,2 atm` ($\pi$); BS hal. 64 Esai No. 2 meminta titik volume NaOH hingga `15,0 mL` untuk titrasi HCl $20\ \text{mL}\ 0{,}1\ \text{M}$ oleh NaOH $0{,}1\ \text{M}$ (titik ekivalen $20{,}0\ \text{mL}$ belum tercapai).
   - **Bab II:** BS hal. 86 (`Gambar 2.10`) memasang ikon voltmeter `V` pada sel elektrolisis air (seharusnya sumber daya DC); BS hal. 87 (`Tabel 2.1`) menggeneralisasi *"Digunakan logam yang sama sebagai katode dan anode"* untuk sel elektrolisis; BS hal. 96 (`Soal Latihan`) tercetak $\text{H}_2(s)$ (seharusnya $\text{H}_2(g)$); BG hal. 80–81 menuliskan biloks $\text{Na}^+, \text{Mg}^{2+}, \text{Al}^{3+}$ berturut-turut `+2, +1, +3` (tertukar $+1/+2$) dan menulis `MgSO2` alih-alih $\text{MgSO}_4$; BG hal. 107–108 menulis potensial anode $\text{Cu}$ sebesar $E^\circ = 0{,}38\ \text{V}$ dan menulis `0,8 - (0,38) = 0,46 V` (seharusnya $E^\circ_{\text{Cu}^{2+}/\text{Cu}} = +0{,}34\ \text{V}$ sehingga $0{,}80 - 0{,}34 = 0{,}46\ \text{V}$), merujuk `"Tabel 1"` alih-alih `Tabel 2.2`, serta menyebut $\text{Zn, Li, dan S}$ sebagai *"ketiga logam tersebut"*. *(Catatan verifikasi Tahap 1B: tidak ada `Cr(g)` di BG hal. 103.)*
   - **Bab III:** BS Tabel 3.2 hal. 116 melabel struktur dimetil eter sebagai *"Dietil eter"* dan struktur metanol sebagai *"Etanol"*; BS hal. 136 reaksi gas sintesis tercetak `CO2(g) + 2H2(g) -> CH3OH(g)` (tidak setara; Glosarium/reaksi standar umumnya melibatkan $\text{CO}$ atau $3\text{H}_2$ untuk $\text{CO}_2$).
   - **Bab IV:** BS hal. 162 menuliskan *"Gambar 14 (b)"* (tanpa nomor bab `4.`), *"politetrafloroetilena"*, dan memberi nomor *"Aktivitas 5.1"*; BS hal. 175 mencampur contoh kodon urasil RNA tepat di bawah `Gambar 4.22` monomer DNA; BG hal. 162 (Uji Benedict) menyebut *"reagen Molisch"*; BG hal. 163 tertulis *"Asam G-Glukonat"* (*asam D-glukonat*).

3. **Ketidaksinkronan Penomoran/Struktur BS–BG:**
   - **Bab I:** Skema JP BG mencantumkan penomoran aktivitas berbeda (`Aktivitas 1.5–1.12`) dibandingkan BS (`Aktivitas 1.1–1.16`), serta BG hal. 59 sempat merujuk `Aktivitas 4.3`; BG hal. 44 (`C.1` soal no. 4) tidak memiliki pembahasan lengkap.
   - **Bab III:** BG hal. 110 menyebut Bab III sebagai *"bab ke-4"* serta merujuk `Tabel 4.2` dan `Gambar 4.1`; Subbab `E. Beberapa Senyawa Organik Penting dan Manfaatnya` tidak masuk tabel Skema BG; BG **tidak** menyediakan kunci jawaban `Ayo Cek Pemahaman` Bab III.
   - **Bab IV:** BG hal. 136 menyebut Bab IV sebagai *"bab kelima"*, lalu meringkas Subbab `E. Plastik`, `F. Polimer Alam`, `G. Biopolimer Organik` milik BS menjadi `D. Plastik`, `E. Polimer Alam dan F. Biopolimer Organik` di BG; BS Daftar Isi & isi Bab IV menempatkan judul `F` dan `G` pada halaman cetak yang sama (`167`).

---

## 7. Protokol Keselamatan Lab & Pemisahan Domain Battle vs Non-Battle

Berdasarkan `00-PONDASI-BARU-LINTAS-MATA-PELAJARAN.md` L136 dan audit teks BS/BG:
1. **Aktivitas Berbahaya (`EXPERIMENTAL` — Dikeluarkan dari Mekanika Battle):**
   - **Bab I:** Pengenceran asam/basa kuat & titrasi lab basah (Aktivitas 1.5–1.6).
   - **Bab II:** Elektrolisis air/larutan yang menghasilkan gas $\text{H}_2/\text{O}_2/\text{Cl}_2$ dan penanganan garam tembaga/baterai lithium reaktif.
   - **Bab III:** **Aktivitas 3.7** (pembuatan ester menggunakan metanol toksik + $\text{H}_2\text{SO}_4$ pekat + pelarut diklorometana + pemanasan) serta alternatif BG hal. 131 ($\text{Br}_2/\text{CCl}_4$, $\text{HCrO}_4$, $\text{HNO}_3$, $\text{NaNO}_2$).
   - **Bab IV:** **Pengayaan Uji Karbohidrat & Protein** memakai $\text{H}_2\text{SO}_4$ pekat (Molisch), HCl pekat + orsinol (Bial), HCl $6\ \text{M}$ + pemanasan (Seliwanoff), piridin (Ninhidrin), maupun uji pembakaran polimer di luar ruang asam.
2. **Domain yang Sah & Efektif untuk Battle RPG:**
   - Penalaran konsep & model submikroskopik (ionisasi, pasangan konjugasi, sel Volta/elektrolisis, arah aliran elektron & ion, prioritas gugus fungsi, struktur polimer).
   - Perhitungan kimia terukur & cepat dengan angka wajar (pH asam/basa, penyangga, hidrolisis, $K_{sp}$/pengendapan, sifat koligatif, $E^\circ_{\text{sel}}$).
   - Interpretasi representasi visual/data (kurva titrasi, diagram fasa, sel elektrokimia dengan jembatan garam, struktur rantai karbon/gugus fungsi, monomer–unit ulang polimer, tabel sifat & hasil uji kualitatif aman sebagai *data interpretasi* tanpa meminta prosedur pencampuran bahan berbahaya).
3. **Domain Non-Battle (Proyek / Kinerja / Eksplorasi Kontekstual):**
   - Pembuatan indikator alami (Aktivitas 1.2), pembuatan produk koloid (Aktivitas 1.13–1.16 & Proyek), perancangan sel buah/sel Volta fisik (Aktivitas 2.2), observasi komposisi kosmetik/perlengkapan mandi rumah tangga (`Aktivitas 3.4`), dan Proyek Mandiri diet makromolekul/audit label plastik 1–7.

---

## 8. Kesiapan Menuju Tahap Selanjutnya & Aturan Clean-Room

Dengan selesainya inventaris seluruh buku BS & BG serta peta sumber bab per bab (`KIM12-C01` s.d. `KIM12-C04`), langkah selanjutnya yang membutuhkan persetujuan pengguna adalah **Tahap Alokasi Misi (*Allocation*)**.  
Saat produksi kelak dimulai, seluruh butir soal harus dibangun ulang dengan skenario, angka, senyawa, dan konteks orisinal sesuai **Decision 009** (nol penyalinan verbatim teks atau soal BS/BG, dan tidak memakai bagian yang teridentifikasi memiliki galat ilmiah pada BS/BG).
