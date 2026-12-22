<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Rakbuku: aplikasi toko buku beranimasi

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Rakbuku menampilkan katalog toko buku dengan gerak. Daftar sampul buku di beranda membuka halaman detail lewat transisi bersama, sehingga sampul yang dipilih berpindah dari daftar ke halaman detail.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi animasi dan UI dengan buku contoh, bukan toko sungguhan.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Katalog terasa datar bila setiap ketukan hanya mengganti layar. Proyek ini melatih transisi hero dan animasi bertahap di Flutter agar pengguna tetap melihat posisinya saat menjelajah buku.

## Fitur

**Katalog**
- Beranda dengan daftar buku, sampul, judul, dan uraian singkat.
- Halaman detail dengan deskripsi dan harga buku.

**Gerak**
- Transisi sampul bersama dari daftar ke halaman detail.
- Animasi masuk untuk isi halaman detail.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/rakbuku.git
cd rakbuku
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
