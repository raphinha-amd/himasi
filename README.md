# HIMASI UBSI Sukabumi


![HIMASI UBSI Sukabumi](public/asset/sibernatika2.png)



Website resmi **Himpunan Mahasiswa Sistem Informasi (HIMASI) UBSI Sukabumi** yang digunakan sebagai media informasi dan publikasi kegiatan organisasi.

Website ini dibangun menggunakan **Laravel** dan digunakan untuk menampilkan informasi seputar HIMASI UBSI Sukabumi, seperti profil organisasi, kegiatan, berita, dokumentasi, dan informasi lainnya.

## 🛠️ Teknologi

* Laravel
* PHP
* MySQL
* Blade
* HTML, CSS & JavaScript
* Composer
* Node.js & NPM

## 🚀 Instalasi

### 1. Clone Repository

```bash
git clone <URL_REPOSITORY>
```

Masuk ke folder project:

```bash
cd nama-folder-project
```

### 2. Install Dependency

Install dependency Laravel menggunakan Composer:

```bash
composer install
```

Jika project menggunakan dependency frontend:

```bash
npm install
```

### 3. Konfigurasi Environment

Copy file `.env.example` menjadi `.env`:

```bash
cp .env.example .env
```

Untuk Windows:

```bash
copy .env.example .env
```

Kemudian sesuaikan konfigurasi database pada file `.env`.

```env
DB_DATABASE=nama_database
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Migrasi Database

```bash
php artisan migrate
```

Jika project memiliki seeder:

```bash
php artisan migrate --seed
```

### 6. Storage Link

Jika project menggunakan upload gambar/file:

```bash
php artisan storage:link
```

### 7. Jalankan Project

```bash
php artisan serve
```

Kemudian buka:

```text
http://127.0.0.1:8000
```

Untuk menjalankan frontend Vite jika diperlukan:

```bash
npm run dev
```

## 📌 Catatan

Pastikan **PHP, Composer, Node.js, NPM, dan MySQL** sudah terinstall sebelum menjalankan project.

Untuk dependency PHP, project menggunakan Composer sebagai package manager.

---

## 👥 HIMASI UBSI Sukabumi

Project ini dikembangkan untuk mendukung kegiatan dan kebutuhan digital **Himpunan Mahasiswa Sistem Informasi UBSI Sukabumi**.
