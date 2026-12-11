# Project Log 111 — Kimia Kelas XII: Targeted Source & Scientific Errata Verification (Tahap 1B)

**Tanggal:** 2026-12-07  
**Subjek:** Kimia SMA/MA Kelas XII (`tka-kimia`)  
**Repository / Branch:** `Rifkiaditya04/rpg-kelas-XII` / `visual-refresh`  
**Tahap:** Tahap 1B — Verifikasi Terarah Sumber PDF Asli & Audit *Errata* Ilmiah  
**Status Gate:** Selesai; menunggu persetujuan eksplisit pengguna sebelum memulai **Tahap Alokasi Misi (*Allocation*)**.

---

## 1. Ringkasan Pekerjaan

1. Meninjau keenam deliverable Tahap 1 dan membandingkan temuan terhadap halaman **PDF asli** (`Bahan/Master Kurikulum Merdeka/Kimia_BS_KLS_XII.pdf` dan `Kimia_BG_KLS_XII.pdf`) yang dirender langsung per halaman ke citra PNG di direktori *scratch*.
2. Memverifikasi enam prioritas errata utama (`BS 30 / BG 47`, `BG 58–59`, `BS 96–97`, `BG 134`, `BS Gbr 4.14(b) hlm. 162`, `BG 152`) beserta seluruh temuan tambahan Bab I–IV dalam satu dokumen verifikasi:
   - `Alur Kerja Proyek/02-BANK-SOAL/Kimia/KIM12-targeted-source-and-errata-verification-v1.1.md`
3. Mengonfirmasi status **`NOT_IN_SCOPE`** khusus untuk perhitungan **Hukum Faraday kuantitatif elektrolisis ($W = \frac{eIt}{96500}$)** tanpa mengeluarkan konsep sel elektrolisis maupun prediksi produk elektrolisis berbasis $E^\circ$.
4. Mendiagnosis diskrepansi Skema JP Bab III BG (`6 JP / 5 pert` untuk 4 subbab tanpa Subbab E) sebagai ketidaklengkapan tabel BG, sehingga Subbab E BS (`135–138`) tetap wajib dipertahankan untuk tahap Allocation.

---

## 2. Perbaikan Terbatas pada Deliverable Tahap 1

Berdasarkan perbandingan langsung dengan PDF asli, perbaikan terbatas berikut telah diterapkan **hanya pada bagian yang terbukti keliru** tanpa mengulang pemetaan dan **tanpa mengubah Project Log 110**:

- **`KIM12-whole-book-source-inventory-v1.1.md` & `KIM12-C02-master-source-map.md`:** Menghapus klaim keliru Tahap 1 mengenai `Cr(g)` di `BG 103` (`NOT_AN_ERROR`), menggantinya dengan temuan terverifikasi langsung pada PDF Bab II (`BS 86` Gbr 2.10 ikon voltmeter `V`, `BS 87 Tabel 2.1` overgeneralisasi elektrode sama, `BS 96` $\text{H}_2(s)$ & ketidaksinkronan $\text{H}_2\text{S}/\text{S}^{2-}$, `BG 107–108` $E^\circ_{\text{Cu}}=0{,}38\ \text{V}$ / `Tabel 1` / `"logam S"`), serta memperbaiki rentang aktivitas BS Bab II (`2.1–2.5`).
- **`KIM12-whole-book-source-inventory-v1.1.md` & `KIM12-C01-master-source-map.md`:** Memperbaiki awal halaman cetak `Inti Sari` Bab I (`59–64`), memperjelas nuansa BS `30` vs BG `47`, dan merapikan catatan `Aktivitas 1.10–1.12` BG `32` vs BS `1.1–1.16`.
- **`KIM12-whole-book-source-inventory-v1.1.md` & `KIM12-C03-master-source-map.md`:** Mengoreksi nomor aktivitas produk kosmetik/perlengkapan mandi (`Aktivitas 3.4` per `BG 112`, bukan `3.3`) serta melengkapi bukti salah cetak skema struktur & label `A/B` vs `C/D` pada `BG 134`.
- **`KIM12-whole-book-source-inventory-v1.1.md` & `KIM12-C04-master-source-map.md`:** Memperbaiki rentang halaman `G. Biopolimer Organik` (`167–175`), `Proyek Mandiri` (`173`), `Pengayaan 1–3` (`176–185`), dan `Inti Sari` (`185–189`), serta menambahkan catatan rujukan `BS 162` dan `BS 175` (pencampuran basa urasil RNA di bawah monomer DNA).

---

## 3. Verifikasi Batas Kerja & Kebersihan Repository

- Tidak ada pembuatan soal, alokasi misi/kuota Bloom, file canonical/overlay/pool, SVG, ataupun perubahan kode runtime.
- `00-MASTER-CONTROL-v1.1.md`, `110-Kimia-Whole-Book-Source-Inventory-and-Mapping.md`, dokumen Fisika/mapel lain, dan tiga berkas `missions/*.json` tidak dimodifikasi oleh tugas ini.
- Siap dilakukan QA terintegrasi (`git diff --check` & `git status --short --branch`) sebelum berhenti menunggu persetujuan tahap *Allocation*.
