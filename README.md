# NAMA: PRAWIDITYA SAHRUL AKBAR
# NIM: 312410146
# 🏷️ E-Inventory - Sistem Manajemen Inventaris Barang

E-Inventory adalah aplikasi web sederhana untuk manajemen inventaris barang yang dibuat menggunakan CodeIgniter 4 dan Vue 3. Aplikasi ini dikembangkan sebagai tugas Ujian Akhir Semester (UAS) mata kuliah Pemrograman Web 2.

## Fitur

* Login
* Dashboard Inventaris

## Teknologi

* Backend: CodeIgniter 4
* Frontend: Vue 3
* Database: MySQL
* UI: Tailwind CSS
* HTTP Client: Axios

## Struktur Database

Terdapat 3 tabel utama:

* users
* categories
* items

Relasi:

* items.category_id → categories.id

## Instalasi

### Backend

```bash
cd backend-api
composer install
cp env .env
php spark serve
```

### Frontend

```bash
cd frontend-spa
```

Sesuaikan URL API pada file konfigurasi, lalu jalankan menggunakan Live Server.

## Login Default

| Username | Password |
| -------- | -------- |
| admin    | password |

## Lisensi

Web ini saya buat untuk memenuhi tugas ujian akhir semester saya.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8981958d-b5c5-4f1b-b6d4-f96207e6d28e" />


<img width="1920" height="1080" alt="Screenshot 2026-06-21 195101" src="https://github.com/user-attachments/assets/c854f354-3c33-4094-88e8-77a44210ce82" />

