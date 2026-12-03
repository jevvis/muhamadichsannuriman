# Order 59: Portofolio Muhamad Ichsan Nur Iman (Template 1, tema hijau, Indonesia saja)

## Tujuan
Situs portofolio Template 1 untuk lulusan S1 Psikologi Islam UIN Raden Fatah Palembang, posisi "Human Resource | Social Media Specialist".
Isi hanya dari CV dan berkas klien. Permintaan klien (WhatsApp): **tanpa tombol unduh PDF, tanpa unduh CV, tanpa dua bahasa, bahasa Indonesia saja**.

## Pendekatan (dipilih sendiri; usul dari pembuat situs)
- Basis: Template 1 versi Order 58 (hijau, perbaikan responsif hero sudah terpasang), dikurangi: tombol PDF, halaman cetak `/cetak`, `scripts/buat-pdf.mjs`, `lib/print.json`, tombol ID/EN, kamus EN, halaman `/projects` (ProjectList), dan tombol "Lihat Semua Portofolio".
- Antarmuka `t('kunci')` dipertahankan dengan satu kamus Indonesia agar komponen tidak banyak berubah.
- Alternatif yang ditolak: membangun ulang tanpa kamus (risiko regresi tata letak, tanpa manfaat bagi klien).

## Keputusan desain
- Nama tampil: **Muhamad Ichsan Nur Iman, S.Psi.** (gelar dari selempang wisuda; CV tidak mencantumkan gelar).
- Urutan bagian: Hero, Tentang, Pendidikan, Pengalaman (4 entri), Kegiatan Kampus (3 entri, kolase foto KKN), Sertifikat (7), Keahlian, Karakter & Perangkat, Kontak.
- Angka kunci (dari CV): views naik 200% dalam 1 bulan; Juara 2 sebanyak 3 (KIMPSI, Psychotition, videografi Gojek); modal kembali 3 minggu; target 50 box dalam 3 hari.
- Kartu Pendidikan: kotak kanan atas diubah dari IPK menjadi tahun lulus (CV tidak memuat IPK).
- Kontak: email, WhatsApp, Instagram @mhsannm, Palembang. LinkedIn tidak ada di CV. Tautan "Portfolio" di CV (`www.reallygreatsite.com`) adalah tautan contoh bawaan templat, tidak dipasang.
- Foto hero: DSC03537 (wisuda, duduk) dipotong dari pinggang ke atas (hanya sampai pinggul), diperbaiki Gemini (pencahayaan dan upscale saja; wajah diperiksa tidak berubah), latar dipotong (`birefnet-portrait`).
- Sertifikat: nomor sertifikat, NIM, nomor badan hukum, dan kode QR diburamkan.

## Teks buatan pembuat situs (diturunkan dari CV)
Judul "Kreatif. Memimpin. Terukur.", kutipan, 4 karakter kerja, bidang fokus, deskripsi kartu keahlian, deskripsi alat (CapCut, Canva, Instagram, TikTok), kalimat tagline hero/kontak, dan butir tugas entri Gojek, KKN, serta sertifikat (hanya dari keterangan yang tertulis pada foto/sertifikat).

## Ketidaksesuaian CV vs berkas (untuk laporan)
1. Folder "Project 6 bulan di Go-jek" tidak ada di CV. Peran dan periode tidak diketahui; hanya fakta terlihat yang dipakai (komunitas Generasi Gojek Palembang, Juara 2 Lomba Videografi #PastiAdaJalan 20 Juni 2025).
2. CV menulis PPL di panti sosial, folder berisi foto KKN (banner posko: KKN Reguler UIN Raden Fatah, Kelompok 27, 1 Juli – 4 Agustus 2025). Keduanya dipasang sebagai kegiatan terpisah; foto hanya untuk KKN.
3. Ejaan nama: "Muhamad" (CV, sertifikat BTA) vs "Muhammad" (piagam KIMPSI); "M. Ichsan Nur Iman, S.Psi" (selempang). Situs memakai ejaan CV.
4. Lima sertifikat (Soft Skills x3, Psychotition, Gojek) tidak memuat nama penerima (kolom kosong).
5. CV tidak memuat periode kerja Joglo Mahakarya, Tianlala, maupun Seafood BI by Moms; periode ditulis umum.
6. Dua video (`.mov` 29 MB dan `.mp4`) tidak dipasang (tidak ada slot video di Template 1).
7. Foto wisuda memuat wajah keluarga/pejabat kampus; dipakai apa adanya (konteks wisuda).

## Revisi 2026-12-03 (jawaban klien via WhatsApp)
- Gojek: anggota digital marketing dan periklanan, 17 Mei — 30 Oktober 2025.
- Joglo Mahakarya 1 Nov 2025 — 30 Jan 2026; Tianlala (PIC) 30 Sep — 1 Des 2026; Seafood BI by Moms 2 Feb — Agu 2026. Pengalaman diurutkan dari yang terbaru.
- Ejaan nama: "Muhamad".
- Sertifikat tanpa nama penerima dicabut (Soft Skills x3, Psychotition); sertifikat Gojek tetap atas permintaan klien. Angka "Juara 2" menjadi 2 (KIMPSI, Gojek).
- Menunggu: foto PPL (klien akan unggah ke Drive) dan tautan Google Scholar.

## Revisi 2026-12-03 (kedua): cover, foto PPL, foto tiap pekerjaan
- Cover diganti dengan potongan foto berdiri kiriman klien (hanya dipotong). Cover lama (wisuda duduk, foto asli studio, bukan hasil Gemini) menjadi foto pertama Pendidikan.
- Foto PPL dipasang (6) di kartu PPL dan dua petak kolase; thumbnail di luar kolase kini tampil di kolase saat diklik.
- Foto kerja: Tianlala 5, Seafood BI 5, Joglo 6 (bingkai tegak 4:5); Gojek tetap 4. Label pengiriman kardus diburamkan.
- Untuk dikonfirmasi: foto Seafood bertanggal 14 dan 18 November 2025, sedangkan periode dari klien Februari sampai Agustus 2026. Foto PPL bertanggal Agustus 2024 (periode di situs tetap "Masa Perkuliahan").
- Foto PPL memuat wajah warga panti sosial; foto lembar stok Tianlala memuat daftar barang perusahaan.
