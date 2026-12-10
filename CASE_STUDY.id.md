# Studi kasus: ParsingDoc

English: [CASE_STUDY.md](CASE_STUDY.md) · Ringkasan: [README.id.md](README.id.md)

## Tantangan

Program pendaftaran tanah, surveyor, notaris, dan akuntan di Indonesia menghabiskan berjam-jam mengetik ulang kartu
identitas, kartu keluarga, invoice, dan berkas lain. Hasilnya harus akurat, datanya bersifat pribadi, dan pelanggan
datang bergelombang: satu kantor bisa mengunggah ratusan halaman dalam satu sore. Perusahaan kecil harus menjalankan
semua ini tanpa tim operasional.

## Pendekatan

- Perlakukan pemrosesan sebagai antrean, bukan sebagai permintaan web. Mengunggah dan mengekstrak adalah langkah
  terpisah.
- Gabungkan OCR untuk membaca dengan model bahasa untuk menyusun, lalu periksa hasilnya dengan kode biasa.
- Jangan berpura-pura. Hasil yang tidak terbaca atau kosong ditampilkan apa adanya, dan pengguna tidak dipungut.
- Pakai layanan terkelola agar sistem bisa dioperasikan satu orang.
- Tuliskan aturannya, agar agen pemrograman AI bisa membantu tanpa membahayakan uang atau data pribadi.

## Keputusan arsitektur

| Keputusan | Alasan | Konsekuensi |
|---|---|---|
| Antrean dengan laju konservatif dan keadilan per pengguna | Lonjakan menunggu, bukan membanjiri layanan AI | Batch sangat besar butuh waktu lebih lama |
| Satu lapisan ulangan untuk panggilan AI | Mencegah kegagalan melipatgandakan biaya | Gangguan panjang tetap butuh diulang pengguna |
| Keluaran kosong dianggap gagal | Menjaga kepercayaan dan kredit pelanggan | Kegagalan lebih terlihat saat penyedia sedang penuh |
| Gemini lebih dulu; penyedia AI lain hanya cadangan di balik saklar persetujuan | Data pribadi tidak sampai ke pemroses baru tanpa pemberitahuan | Kapasitas terbatas sampai urusan dokumen selesai |
| Pilihan model diatur dari konsol admin, kunci disimpan di brankas terkelola | Ganti model tanpa rilis | Satu hal lagi yang harus divalidasi dan diaudit |
| Rilis manual, satu layanan per langkah, dengan versi bernama untuk kembali | Dampak kesalahan kecil | Lebih lambat daripada deploy sekali klik |
| Aplikasi Android tidak menjual apa pun | Mengikuti aturan pembayaran toko aplikasi | Pelanggan membeli kredit di web |
| Hanya pemantauan bawaan platform | Biaya hampir nol untuk produk kecil | Tidak selengkap alat berbayar |

## Hasil

- Web, konsol admin, dan aplikasi Android di atas satu backend.
- Pemrosesan dokumen identitas satu halaman biasanya sekitar sepuluh detik di server (median dari sampel kecil 21
  dokumen).
- Batas konfigurasi sekitar 9.000 dokumen satu halaman per jam, hasil hitungan dari setelan; trafik nyata masih tahap
  awal, jadi angka ini belum dibuktikan pada beban produksi yang berkelanjutan.
- Bug yang bisa menyimpan dan menagih hasil kosong ditemukan lewat audit internal, diperbaiki sebelum pilot, dan
  dijaga tes.
- Cek kesehatan yang membaca isi, 39 alert policy, dan cadangan database harian dengan alarm "cadangan tidak terjadi".
- Lebih dari 2.600 tes backend dan 1.200 tes Android otomatis tanpa panggilan AI berbayar.

## Yang pernah salah, dan yang berubah

Satu rilis web pernah merusak login lebih dari sehari, padahal semua halaman tetap terbuka. Responsnya bukan hanya
perbaikan: build kini menolak konfigurasi yang tidak lengkap, pemantau memeriksa halaman login yang tayang, dan daftar
rilis diakhiri dengan login sungguhan. Kebiasaan yang sama (ubah setiap insiden menjadi penjaga) membentuk skrip alert
dan aturan deploy.

## Yang akan datang

- Pengembangan fitur untuk mitra B2B dan pilot dengan pengguna awal.
- Tambahan kapasitas AI: kapasitas prioritas dulu, lalu penyedia cadangan setelah uji mutu dan pembaruan pemberitahuan
  privasi.
- Uji beban sebelum menaikkan laju pemrosesan.

---

Penulis: Muhammad Rijal Tammimi, PT. KAUTSAR SOLUSI TRANSFORMASI DIGITAL. Hak cipta dilindungi.
