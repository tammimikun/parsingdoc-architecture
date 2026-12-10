# ParsingDoc: arsitektur produk ekstraksi dokumen berbasis OCR + AI

English: [README.md](README.md) · Cerita: [CASE_STUDY.id.md](CASE_STUDY.id.md) · Diagram: [diagrams/](diagrams/)

ParsingDoc mengubah foto dan PDF dokumen Indonesia menjadi data rapi berbentuk spreadsheet atau JSON. Repositori ini
menjelaskan cara produk itu dibangun. **Isinya dokumentasi saja: tidak ada kode sumber.**

Produk yang berjalan: https://www.parsingdoc.com

## Untuk siapa

- **Program pendaftaran tanah desa (PTSL)**: banyak dokumen identitas dan keluarga yang harus diketik ke formulir.
- **Surveyor** yang menyiapkan berkas tanah.
- **Notaris dan akuntan** yang menangani dokumen identitas, invoice, struk, dan faktur pajak.
- **Usaha yang mendigitalkan formulir** dan arsip kertas.

## Masalah dan solusinya

Mengetik ulang dokumen itu lambat dan rawan salah, padahal datanya sensitif. Dengan ParsingDoc, pengguna memindai atau
mengunggah sekumpulan dokumen, memilih jenisnya, lalu mengunduh satu file terstruktur. Hasil yang perlu dicek manusia
ditandai untuk review. Pembayaran memakai kredit prabayar; halaman yang gagal tidak dipungut, dengan satu pengecualian
yang disengaja untuk jenis dokumen yang jelas salah.

## Arsitektur tingkat tinggi

```mermaid
flowchart LR
  U["Web, aplikasi Android, konsol admin"] --> H["Hosting dan CDN"]
  H --> API["Layanan Cloud Run: API"]
  API --> Q[["Antrean Cloud Tasks"]]
  Q --> W["Layanan Cloud Run: pemroses tugas"]
  W --> OCR["Vision OCR"]
  W --> AI["Router AI: Gemini, dengan cadangan"]
  API --> DB[("Postgres terkelola dan login (Supabase)")]
  W --> DB
  API --> FS[("Penyimpanan objek")]
  W --> FS
  API --> PAY["Gerbang pembayaran (Midtrans)"]
  W -.-> MON["Log, alert, pelaporan error"]
  API -.-> MON
```

Lebih rinci: [konteks sistem](diagrams/system-context.md), [pemrosesan dokumen](diagrams/document-processing.md),
[routing AI](diagrams/ai-routing.md), [deploy dan observability](diagrams/deploy-observability.md).

## Teknologi yang dipakai

| Area | Teknologi |
|---|---|
| Komputasi | Google Cloud Run (lewat Firebase Functions, Node.js) |
| Antrean dan jadwal | Cloud Tasks, Cloud Scheduler |
| OCR | Google Cloud Vision |
| Ekstraksi AI | Gemini di Vertex AI, dengan router cadangan multi-penyedia |
| Data dan login | Supabase (Postgres terkelola) |
| File | Google Cloud Storage |
| Web | React, Vite, TypeScript di Firebase Hosting |
| Android | Expo / React Native, pemindai dokumen di perangkat |
| Pembayaran | Midtrans |
| Operasional | Cloud Logging, Cloud Monitoring, Error Reporting |

## Sorotan rekayasa

- **Pemrosesan lewat antrean dengan penjadwalan adil.** Pekerjaan diterima per pengguna, jadi satu batch besar tidak
  menahan pengguna lain. Laju dispatch yang dikonfigurasi memungkinkan sekitar 9.000 dokumen satu halaman per jam; ini
  batas hasil hitungan, bukan beban berkelanjutan yang diukur di produksi.
- **Penjaga hasil kosong.** Jawaban AI yang "sukses" tetapi kosong diperlakukan sebagai gagal: diulang secara terbatas,
  pengguna diberi pesan jelas, dan kredit dikembalikan. Bug asalnya ditemukan lewat audit internal dan diperbaiki
  sebelum pilot.
- **Satu pemilik ulangan.** Ulangan ke penyedia AI hanya terjadi di satu lapisan, sehingga kegagalan tidak
  melipatgandakan panggilan.
- **Observability dengan biaya hampir nol.** Uptime check yang membaca isi halaman dan API, 39 alert policy, pelaporan
  error, dan log terstruktur berisi hitungan saja, semuanya dengan alat bawaan platform.
- **Router AI multi-penyedia dengan model yang diatur admin.** Sudah dibangun dan diuji. Penyedia non-Google tetap
  dimatikan sampai pemberitahuan privasi menyebut mereka; pengelolaan model dari konsol admin sedang digulirkan.
- **Privasi sejak desain.** Hanya data palsu dalam tes dan contoh, saklar persetujuan yang jelas sebelum pemroses AI
  tambahan boleh menerima data, log seminimal mungkin, dan perancangan dengan memperhatikan UU Pelindungan Data Pribadi.
- **Keamanan uang.** Kredit direservasi lalu dipakai atau dikembalikan, dan notifikasi pembayaran diverifikasi serta
  aman bila terkirim dua kali.
- **Tes otomatis.** Lebih dari 2.600 tes backend offline dan lebih dari 1.200 tes Android, tidak satu pun memanggil
  layanan AI berbayar.

## Pelajaran

- **Halaman yang menjawab "OK" bisa tetap rusak.** Rilis web yang dibuild tanpa satu nilai konfigurasi menghentikan
  login lebih dari sehari, padahal semua halaman terbuka. Sekarang build menolak berjalan tanpa nilai itu, sebuah
  pemantau membaca penanda di halaman login yang tayang, dan setiap rilis diakhiri dengan login sungguhan.
- **Pemantau hijau bukan bukti.** Shell di Windows diam-diam mengubah alamat yang dipantau sebuah cek kesehatan. Baca
  ulang apa yang tersimpan, dan periksa isi, bukan hanya kode status.
- **Sukses tidak sama dengan ada hasil.** Saat beban tinggi, layanan AI bisa menjawab sopan tanpa isi. Validasi
  keluaran sebelum disimpan atau ditagih.
- **Naikkan throughput paling akhir.** Menjaga laju antrean tetap konservatif melindungi mutu selagi kapasitas penyedia
  dipakai bersama.
- **Build rilis berbeda dengan build pengembangan.** Penyusutan kode Android merusak pemindai dokumen hanya di build
  rilis.
- **Aturan pembersihan memengaruhi rollback.** Menghapus image build lama menghemat penyimpanan, dan bisa sekaligus
  menghapus jalan pulang.

## Peran pemilik

**Muhammad Rijal Tammimi**, pendiri dan product owner di **PT. KAUTSAR SOLUSI TRANSFORMASI DIGITAL**. Ia menentukan
produk, memutuskan arsitektur dan risiko, menjalankan rilis, dan membangun bersama agen pemrograman AI dengan aturan
tertulis: perubahan kecil yang di-review, tes lebih dulu, tanpa akses tanpa pendampingan ke uang atau data pribadi.

## Kontak

- LinkedIn: https://www.linkedin.com/in/muhammad-rijal-tammimi-a679115b

## Lisensi

Hak cipta dilindungi. Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE).
