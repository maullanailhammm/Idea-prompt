Buatkan ringkasan menyeluruh atau **handover prompt** berdasarkan seluruh riwayat percakapan, diskusi, keputusan, dan progres pekerjaan dalam sesi ini. Simpan hasilnya dalam satu file Markdown bernama `diskusi.md`.

Tujuan utama file ini adalah sebagai dokumentasi sekaligus transfer konteks kepada AI lain atau sesi percakapan baru, sehingga pekerjaan dapat dilanjutkan tanpa harus menjelaskan ulang seluruh pembahasan dari awal.

## Ketentuan Pembuatan

- Analisis seluruh riwayat percakapan yang tersedia, mulai dari awal hingga pesan terakhir.
- Jangan hanya merangkum percakapan terakhir.
- Pertahankan seluruh informasi penting, termasuk konteks, instruksi, keputusan, perubahan, preferensi, dan detail teknis.
- Prioritaskan keputusan terbaru apabila terdapat perubahan atau perbedaan dengan pembahasan sebelumnya.
- Bedakan informasi yang sudah disepakati, masih berupa rencana, dan belum dikonfirmasi.
- Jangan mengarang informasi yang tidak terdapat dalam percakapan.
- Jangan menghilangkan detail penting hanya demi mempersingkat ringkasan.
- Hilangkan percakapan berulang dan informasi yang tidak relevan.
- Jangan menyertakan API key, password, access token, atau kredensial sensitif.
- Gunakan bahasa Indonesia yang jelas, terstruktur, dan mudah dipahami.
- Gunakan format Markdown standar yang kompatibel dengan GitHub, VS Code, dan Obsidian.

## Struktur File `diskusi.md`

# 1. Identitas dan Konteks Proyek

Jelaskan nama proyek, topik utama, latar belakang, tujuan, ruang lingkup, dan konteks yang diperlukan untuk memahami pekerjaan.

# 2. Tujuan dan Target Akhir

Jelaskan hasil akhir yang ingin dicapai, kebutuhan utama pengguna, kriteria keberhasilan, dan deliverables yang diharapkan.

# 3. Ringkasan Riwayat Diskusi

Rangkum pembahasan secara kronologis, mulai dari perencanaan awal, perkembangan diskusi, perubahan pendekatan, hingga kondisi terakhir.

# 4. Kebutuhan dan Ketentuan

Dokumentasikan seluruh kebutuhan yang telah diberikan, meliputi:

- Functional requirements.
- Non-functional requirements.
- Ketentuan teknis.
- Batasan pengerjaan.
- Format output.
- Standar atau pedoman yang digunakan.
- Instruksi khusus pengguna.

Sesuaikan bagian ini dengan jenis proyek yang sedang dikerjakan.

# 5. Keputusan yang Telah Disepakati

Buat tabel dengan format:

| No. | Keputusan | Alasan | Status |
|---|---|---|---|

Sertakan alasan pemilihan metode, teknologi, pendekatan, atau keputusan lainnya jika tersedia dalam percakapan.

# 6. Perubahan dan Revisi

Dokumentasikan perubahan dari rencana awal hingga keputusan terbaru menggunakan tabel:

| Aspek | Rencana Sebelumnya | Keputusan Terbaru | Alasan Perubahan |
|---|---|---|---|

Pastikan AI pada sesi berikutnya tidak menggunakan keputusan lama yang sudah tidak berlaku.

# 7. Detail Teknis

Jika relevan, dokumentasikan seluruh detail teknis yang telah dibahas, seperti:

- Teknologi dan framework.
- Bahasa pemrograman.
- Library dan versi dependency.
- Dataset dan sumber data.
- Metode dan algoritma.
- Arsitektur sistem.
- Struktur database.
- API dan endpoint.
- Konfigurasi environment.
- Perintah terminal.
- Potongan kode penting.
- Alur kerja sistem.
- Link repository dan referensi.

Jangan mengisi bagian teknis berdasarkan asumsi yang tidak didukung oleh percakapan.

# 8. Struktur Folder dan File

Tampilkan struktur folder dan file terbaru dalam format tree.

Jelaskan fungsi setiap file atau folder penting serta statusnya, apakah sudah dibuat, perlu diperbaiki, atau belum dikerjakan.

# 9. Progres Pengerjaan

Gunakan format checklist Markdown:

- [x] Pekerjaan yang telah selesai dan terverifikasi.
- [ ] Pekerjaan yang sedang berlangsung.
- [ ] Pekerjaan yang belum dilakukan.

Kelompokkan berdasarkan tahapan, fase, modul, atau kategori pekerjaan.

Jangan menandai pekerjaan sebagai selesai apabila belum ada bukti bahwa pekerjaan tersebut telah diselesaikan.

# 10. Permasalahan dan Solusi

Dokumentasikan kendala, error, kegagalan, dan solusi yang telah dicoba.

| Permasalahan | Penyebab | Solusi yang Dicoba | Hasil | Status |
|---|---|---|---|---|

Sertakan pesan error asli apabila tersedia agar AI berikutnya tidak mengulangi proses troubleshooting yang sama.

# 11. Referensi dan Sumber

Cantumkan seluruh referensi yang relevan, seperti:

- Dokumentasi resmi.
- Repository GitHub.
- Jurnal atau artikel ilmiah.
- Dataset.
- Website.
- File yang digunakan.
- Tutorial dan sumber pendukung.

Pertahankan URL asli dan jangan membuat referensi palsu. Tandai referensi yang belum diverifikasi.

# 12. Preferensi dan Instruksi Pengguna

Dokumentasikan preferensi pengguna yang relevan terhadap pekerjaan, termasuk:

- Gaya komunikasi.
- Tingkat kedalaman penjelasan.
- Format dokumentasi.
- Cara pengerjaan.
- Lingkungan pengembangan.
- Batasan biaya.
- Hal yang harus dilakukan.
- Hal yang harus dihindari.

# 13. Kondisi Terakhir Pekerjaan

Jelaskan secara spesifik:

- Posisi pengerjaan saat ini.
- Pekerjaan terakhir yang dilakukan.
- File terakhir yang dibuat atau diubah.
- Hasil terakhir yang diperoleh.
- Pekerjaan yang belum selesai.
- Informasi yang masih diperlukan.
- Hambatan yang belum terselesaikan.
- Bagian yang tidak perlu dikerjakan ulang.

Bagian ini harus menjadi titik awal bagi AI pada sesi berikutnya.

# 14. Rencana Pengerjaan Selanjutnya

Buat urutan pekerjaan berikutnya berdasarkan prioritas dan dependensi.

| Prioritas | Pekerjaan | Prasyarat | Target Hasil | Status |
|---|---|---|---|---|

Jelaskan langkah pertama yang paling tepat untuk melanjutkan pekerjaan.

# 15. Pertanyaan dan Keputusan yang Belum Diselesaikan

Catat seluruh pertanyaan yang belum terjawab, keputusan yang masih membutuhkan persetujuan, dan informasi yang belum terverifikasi.

Jangan mengambil keputusan sendiri terhadap hal yang secara eksplisit masih menunggu persetujuan pengguna.

# 16. Handover Prompt untuk AI Berikutnya

Buat instruksi siap pakai yang dapat diberikan kepada AI pada sesi baru. Instruksi tersebut harus meminta AI untuk:

1. Membaca dan memahami seluruh isi `diskusi.md`.
2. Menggunakan dokumen ini sebagai sumber konteks utama dari sesi sebelumnya.
3. Mempertahankan keputusan terbaru yang sudah disepakati.
4. Tidak mengulangi pertanyaan yang sudah dijawab.
5. Tidak mengerjakan ulang pekerjaan yang telah selesai tanpa alasan yang jelas.
6. Melanjutkan pekerjaan dari kondisi terakhir.
7. Mematuhi kebutuhan, batasan, dan preferensi pengguna.
8. Memeriksa kesesuaian dokumentasi dengan kondisi aktual proyek apabila memiliki akses terhadap file proyek.
9. Tidak mengubah keputusan penting tanpa persetujuan pengguna.
10. Memperbarui dokumentasi apabila terdapat keputusan atau progres baru.

# 17. Metadata Dokumentasi

Cantumkan:

- Nama file: `diskusi.md`
- Nama proyek:
- Tanggal terakhir diperbarui:
- Versi dokumentasi:
- Tahap pengerjaan saat ini:
- Status keseluruhan:
- Target pekerjaan berikutnya:

## Instruksi Output Akhir

Hasil akhir harus berupa satu file `diskusi.md` yang lengkap, terstruktur, mandiri, dan siap digunakan sebagai konteks pada sesi AI berikutnya.

Apabila memiliki akses ke filesystem atau workspace, buat file tersebut secara langsung pada root directory proyek. Jika tidak memiliki akses, tampilkan seluruh isi Markdown atau berikan file yang dapat diunduh.

Jangan melakukan perubahan pada file proyek lainnya.

Sebelum menyelesaikan dokumentasi, lakukan pemeriksaan konsistensi untuk memastikan tidak ada keputusan penting, instruksi pengguna, detail teknis, atau progres pekerjaan yang terlewat.

Utamakan kelengkapan dan akurasi informasi daripada ringkasan yang terlalu singkat.