# Project Log 110 — Kimia Kelas XII: Whole-Book Source Inventory & Mapping (Pondasi Baru v1.1)

**Tanggal:** 2026-12-07  
**Subjek:** Kimia SMA/MA Kelas XII (`tka-kimia`)  
**Repository / Branch:** `Rifkiaditya04/rpg-kelas-XII` / `visual-refresh`  
**Tahap:** Tahap 1 — Whole-Book Source Inventory & Mapping (**Read-and-Map Only**)  
**Status Gate:** Menunggu peninjauan pengguna sebelum masuk ke Tahap Alokasi Misi (*Allocation*).

---

## 1. Mandat & Kepatuhan Pondasi

Pekerjaan ini melaksanakan mandat Tahap 1 untuk mata pelajaran **Kimia Kelas XII** semata-mata menggunakan pondasi lintas mata pelajaran terbaru proyek:
- `Alur Kerja Proyek/00-PONDASI-BARU-LINTAS-MATA-PELAJARAN.md`
- `Alur Kerja Proyek/00-MASTER-CONTROL.md` & `Alur Kerja Proyek/00-MASTER-CONTROL-v1.1.md`
- `Alur Kerja Proyek/SOP-PRODUKSI-BANK-SOAL-BATCH-v2.0.md`
- `Alur Kerja Proyek/PROJECT LOG/decisions/009-content-source-and-copyright-safe-pipeline.md`
- `phase-3/tka-subject-catalog-foundation-v1.json`

Seluruh batasan keras dipatuhi:
- Tidak ada produksi butir soal, pembuatan JSON canonical/overlay, perubahan pool Phase 4, ataupun penyusunan alokasi kuota misi/Bloom.
- `00-MASTER-CONTROL-v1.1.md`, laporan JSON pada `missions/` (`learning_curve_report.json`, `recipe_validation_report.json`, `smoke_test_report.json`), dan kode runtime tidak disentuh.
- Tidak dilakukan staging, commit, maupun push Git.

---

## 2. Sumber Primer yang Diverifikasi Penuh

1. **Buku Siswa (BS):** `Bahan/Master Kurikulum Merdeka/Kimia_BS_KLS_XII.pdf` (`224` hlm. PDF; `xiv + 210` hlm. cetak) & `rpg-kelas-XII/Buku Kurikulum/Kurikulum Merdeka/Kimia_BS_KLS_XII.md` (`4.352` baris).  
   Rumus offset halaman isi: $\text{Halaman PDF} = \text{Halaman Cetak} + 14$.
2. **Buku Panduan Guru (BG):** `Bahan/Master Kurikulum Merdeka/Kimia_BG_KLS_XII.pdf` (`216` hlm. PDF; `xiv + 202` hlm. cetak) & `rpg-kelas-XII/Buku Kurikulum/Kurikulum Merdeka/Kimia_BG_KLS_XII.md` (`4.039` baris).  
   Rumus offset halaman isi: $\text{Halaman PDF} = \text{Halaman Cetak} + 14$.

---

## 3. Ringkasan Cakupan & Temuan Akademis Kritis

### 3.1 Struktur Kurikulum Resmi (Bab I–IV)
- **Bab I — Larutan dan Koloid** (`BS 1–64`, `BG 23–62`, `14 TP`, Skema BG `25 JP / 11 pert`): teori asam-basa, pH asam/basa kuat & lemah, hidrolisis garam, larutan penyangga, stoikiometri larutan, titrasi & kurva, kelarutan & $K_{sp}$, 4 sifat koligatif larutan (plus faktor van 't Hoff $i$), dan koloid.
- **Bab II — Elektrokimia** (`BS 65–108`, `BG 63–108`, `6 TP`, Skema BG `15 JP / 7 pert`): elektrolit–nonelektrolit, redoks & penyetaraan setengah reaksi, sel Volta vs elektrolisis, notasi sel, $E^\circ$ & SHE, perhitungan $E^\circ_{\text{sel}}$ + prediksi spontanitas, pemurnian/pelapisan logam, dan baterai Li-ion.
- **Bab III — Gugus Fungsi dalam Senyawa Karbon** (`BS 109–144`, `BG 109–134`, `5 TP`, Skema BG terdata `6 JP / 5 pert` untuk Sub 1–4): kekhasan rantai C, gugus fungsi & pengaruh sifat fisis, prioritas & tata nama IUPAC (`Tabel 3.3`), reaksi substitusi–eliminasi (Zaitsev)–adisi–esterifikasi/transesterifikasi–oksidasi alkohol–saponifikasi, serta senyawa organik penting (`Subbab E`).
- **Bab IV — Makromolekul Organik** (`BS 145–189`, `BG 135–176`, `6 TP`, Skema BG `18 JP / 8 pert`): konsep monomer–unit ulang–polimer, tata nama, polimerisasi adisi vs kondensasi, klasifikasi & hubungan struktur–sifat (termoplastik/termoset/elastomer), plastik & kode daur ulang 1–7 + degradasi, polimer alam, biopolimer (karbohidrat, protein, DNA/RNA), plus Pengayaan 1–3.

### 3.2 Batas Cakupan (`NOT_IN_SCOPE` & `ENRICHMENT`)
- **Hukum Faraday kuantitatif elektrolisis ($W = \frac{eIt}{96500}$)** **TIDAK** diajarkan di BS maupun BG Kimia Kelas XII; ditetapkan sebagai **`NOT_IN_SCOPE`**.
- **Lipida** secara eksplisit dinyatakan **bukan polimer** (`BS 167`).
- Materi pengayaan buku (Mobil Bahan Bakar Air di Bab II; reaksi berantai/nitril/tioeter/heterosiklik di `BG 133`; Anemia Sel Sabit, Uji Karbohidrat `Molisch–Iodin`, Uji Protein `Biuret/Ninhidrin` di Bab IV) diklasifikasikan **`ENRICHMENT`**.

### 3.3 Galat Ilmiah & Salah Cetak Buku Teks yang Dikunci sebagai Pagar Pengaman
- `BS 30` & `BG 47`: Reaksi $\text{Ca(NO}_3)_2 + 2\text{HCl} \to \text{CaCl}_2(s) + 2\text{HNO}_3$ tidak valid secara kimia ($\text{CaCl}_2$ mudah larut).
- `BG 58–59` (`Uraian 3b`): Kunci menuliskan nilai $\text{pOH} = 4{,}033$ sebagai $\text{pH}$; $\text{pH}$ sebenarnya pada titik ekivalen basa tersebut adalah **$9{,}967$**.
- `BS 96–97`: Label langkah *oksidasi* dan *reduksi* tertukar pada penyetaraan $\text{Cr}_2\text{O}_7^{2-} / \text{S}^{2-}$.
- `BG 134` (`Oksidasi Alkohol` dengan `PCC`): Kunci BG menulis produk asam `2-metilpropanoat`, padahal oksidasi alkohol primer dengan PCC berhenti di aldehida (`2-metilpropanal`).
- `BS Tabel 3.2 (116)`: Struktur dimetil eter berlabel *"Dietil eter"* dan metanol berlabel *"Etanol"*.
- `BS Gambar 4.14(b) (162)`: Gambar struktur PTFE (Teflon) tertulis atom `H` alih-alih `F`.
- `BG 152`: Menyebut LDPE/HDPE sebagai *"polypropylene"* alih-alih *polyethylene*.
- Ditambah sejumlah salah cetak angka/simbol/penomoran (`BS 2 Tekanan Otomatis`, `BS 29 2HCl(g)/28 ml?`, `BS Tabel 1.3 BaCO4(s)`, `BS 52/BG 51 K_f/K_b & T_f=+0,93`, `BS 64 Esai 2`, `BG 80–81 biloks tertukar & MgSO2`, `BG 103 Cr(g)`, `BS 136 sintesis metanol`, `BS 162 Aktivitas 5.1`, `BG Bab III/IV penomoran bab & ketidaktersediaan kunci Ayo Cek Pemahaman Bab III`).

### 3.4 Keamanan Laboratorium & Kepatuhan Decision 009
- Seluruh praktikum basah berisiko (`Aktivitas 3.7` metanol/$\text{H}_2\text{SO}_4$ pekat/diklorometana, reagen `BG 131` $\text{Br}_2/\text{CCl}_4$/$\text{HCrO}_4$, Pengayaan uji `Molisch/Bial/Seliwanoff/Ninhidrin`, elektrolisis gas, titrasi asam kuat) diklasifikasikan **`EXPERIMENTAL`** dan dipisahkan dari mekanika battle RPG.
- Seluruh dokumen mematok aturan *clean-room authoring* (Decision 009) sebelum tahap penyusunan soal dimulai.

---

## 4. Daftar Artefak yang Dihasilkan

1. `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-whole-book-source-inventory-v1.1.md`
2. `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C01-master-source-map.md`
3. `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C02-master-source-map.md`
4. `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C03-master-source-map.md`
5. `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-C04-master-source-map.md`
6. `Alur Kerja Proyek/PROJECT LOG/110-Kimia-Whole-Book-Source-Inventory-and-Mapping.md`
