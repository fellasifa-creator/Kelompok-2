# Sistem Reservasi Tiket Bioskop

## Identitas Kelompok

- **Mata Kuliah:** Pemrograman Dasar
- **Kelas / Kelompok:** T1-F / Kelompok 2
- **Program Studi:** Teknologi Informasi
- **Universitas:** Universitas Brawijaya
- **Repository GitHub:** https://github.com/fellasifa-creator/Kelompok-2

## Deskripsi Project

Sistem Reservasi Tiket Bioskop merupakan program berbasis terminal (console) menggunakan TypeScript yang dibuat untuk membantu proses pemesanan tiket bioskop. Program ini menerima input nama pembeli, jenis film, jumlah tiket, status keanggotaan, dan metode pembayaran. Program juga menghitung otomatis total harga tiket, diskon, biaya layanan, serta total pembayaran.

## Daftar Fitur

1. **Menu Utama (Loop):** Menampilkan pilihan menu berulang hingga pengguna memilih keluar (`0`) dan menangani input tidak valid.
2. **Create (Reservasi):** Menambah data baru dengan ID unik, validasi input lengkap, serta perhitungan otomatis harga, diskon, biaya layanan Rp2.000, dan total bayar.
3. **Read (Lihat Data):** Menampilkan seluruh data dalam format tabel beserta rata-rata total bayar, detail satu data berdasarkan ID, dan pesan khusus jika data kosong.
4. **Update (Ubah Data):** Mengubah data berdasarkan ID dengan menampilkan nilai lama, memperbolehkan melewati kolom (`Enter`), dan menghitung ulang biaya.
5. **Delete (Hapus Data):** Menghapus data berdasarkan ID dengan konfirmasi `Y/N` serta pesan jika ID tidak ditemukan.
6. **Search (Cari Data):** Mencari berdasarkan kata kunci nama pembeli (*case-insensitive*) dengan filter jenis film dan status member.

## Cara Instalasi dan Menjalankan Program

1. Clone repository dan masuk ke folder project:

~~~bash
git clone https://github.com/fellasifa-creator/Kelompok-2.git
cd Kelompok-2
~~~

2. Install dependensi dan jalankan aplikasi:

~~~bash
npm install
npx ts-node src/index.ts
~~~

## Daftar Anggota & Pembagian Tugas

1. **Washfa Zarqa Rehil** (NIM: `263140707111032` | GitHub: `@washfazarqa`)
   - Setup repository dan membuat struktur data.
   - Membuat menu utama.
   - Membuat fitur Create dan validasi input Create.

2. **Fellasifa Mehdia Fitri Ramadhani** (NIM: `263140707111043` | GitHub: `@fellasifa-creator`)
   - Membuat fitur Read dan Update.
   - Membuat flowchart program.
   - Menyusun laporan Bab I–III.
   - Membuat README.

3. **Raditya Putra Kaharuddin** (NIM: `263140707111046` | GitHub: `@radityaptra-creator`)
   - Membuat fitur Delete dan Search.
   - Integrasi dan pengujian program.
   - Validasi input Delete dan Search.
   - Finalisasi `ts-node`, `.gitignore`, dan dokumentasi Progress 7.

## Tabel Kontribusi Anggota

| Nama & NIM | Akun GitHub | Bagian Kode / Tugas | Pull Request Utama |
| :--- | :--- | :--- | :--- |
| Washfa Zarqa Rehil (`263140707111032`) | `@washfazarqa` | Setup repo, struktur data, menu utama, fitur Create & validasi | [PR #2](https://github.com/fellasifa-creator/Kelompok-2/pull/2) |
| Fellasifa Mehdia Fitri Ramadhani (`263140707111043`) | `@fellasifa-creator` | Fitur Read & Update, flowchart, laporan Bab I–III, README | [PR #9](https://github.com/fellasifa-creator/Kelompok-2/pull/9) |
| Raditya Putra Kaharuddin (`263140707111046`) | `@radityaptra-creator` | Fitur Delete & Search, operator, validasi, finalisasi Progress 7 | [PR #5](https://github.com/fellasifa-creator/Kelompok-2/pull/5) |

## Screenshot Hasil Program

1. **Menu Utama & Input Tidak Valid**
   ![Menu Utama](docs/screenshots/menu.png)

2. **Fitur Create**
   ![Fitur Create](docs/screenshots/create.png)

3. **Fitur Read**
   ![Fitur Read](docs/screenshots/read.png)

4. **Fitur Update**
   ![Fitur Update](docs/screenshots/update.png)

5. **Fitur Delete**
   ![Fitur Delete](docs/screenshots/delete.png)

6. **Fitur Search**
   ![Fitur Search](docs/screenshots/search.png)