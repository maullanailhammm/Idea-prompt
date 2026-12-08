# AI Handover Prompt

Panduan untuk menyimpan konteks, riwayat diskusi, keputusan, dan progres pekerjaan ke dalam file `diskusi.md` agar dapat dilanjutkan pada sesi AI baru tanpa kehilangan konteks.

## Cara Penggunaan

### 1. Membuat `diskusi.md`

- Salin prompt **Pembuatan Handover**.
- Kirimkan ke AI pada sesi percakapan yang sedang berlangsung.
- Simpan hasilnya sebagai `diskusi.md`.

### 2. Melanjutkan Sesi Baru

- Buka percakapan baru di AI yang digunakan.
- Unggah file `diskusi.md`.
- Salin dan kirimkan prompt **Melanjutkan Diskusi**.
- Setelah AI memahami konteks, lanjutkan pekerjaan.

### 3. Memperbarui Dokumentasi

- Salin prompt **Pembaruan Handover**.
- Kirimkan setiap selesai mengerjakan suatu tahapan atau sebelum berpindah sesi.
- Ganti `diskusi.md` lama dengan versi terbaru.

## Alur Penggunaan

`Diskusi → Buat Handover → Simpan diskusi.md → Sesi Baru → Lanjutkan Pekerjaan → Update Handover`

## Kompatibilitas

- ChatGPT
- Claude
- Gemini
- GitHub Copilot
- OpenCode
- AI Coding Agent lainnya

## Catatan

- Selalu gunakan versi `diskusi.md` terbaru.
- Simpan file pada root directory proyek agar mudah diakses.
- Jangan menyertakan password, API key, atau kredensial sensitif.
- Perbarui dokumentasi secara berkala agar konteks tetap konsisten.