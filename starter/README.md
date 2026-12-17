# Pemformat tanggal

Aplikasi CLI untuk latihan branch, pull request, dan code review IF13AT13.

## Cara Menjalankan Aplikasi

### 1. Prasyarat

Sebelum menjalankan aplikasi, pastikan perangkat telah
memenuhi beberapa persyaratan berikut.

- Git sudah terinstal.
- Node.js sudah terinstal.
- npm sudah terinstal.
- Cache dependency proyek tersedia untuk instalasi offline.

Untuk memeriksa versi Node.js dan npm, jalankan perintah berikut.

```bash
node --version
npm --version
```

### 2. Clone Repository

Unduh repository menggunakan perintah berikut.

```bash
git clone https://github.com/aqilareindra/Praktikum-ATP-W09.git atp-09
```

### 3. Masuk ke Direktori Project

Masuk ke folder yang berisi file package.json dan package-lock.json.

```bash
cd atp-09/starter
```

### 4. Instalasi Dependency

Jalankan perintah berikut untuk menginstal dependency
yang dibutuhkan aplikasi.

```bash
npm ci --offline --no-audit --no-fund
```

### 5. Menjalankan Aplikasi

Setelah proses instalasi selesai, jalankan aplikasi
menggunakan perintah berikut.

```bash
npm start
```

Aplikasi akan menampilkan informasi tanggal pada terminal.
