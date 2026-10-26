# Yohanes Gerardus Haga Zai

# NIM : 4243250001

# PSIK 24C

## A. Identitas(pubspec.yaml)

```
name: hello_unimed
description: "A new Flutter project."

publish_to: 'none'

version: 1.0.0+1

environment:
  sdk: ^3.13.7

dependencies:
  flutter:
    sdk: flutter

  cupertino_icons: ^1.0.8

dev_dependencies:
  flutter_test:
    sdk: flutter

  flutter_lints: ^6.0.0

flutter:
  uses-material-design: true

  assets:
    - assets/images/

```

## B Keluaran `flutter --version`

```
Flutter 3.47.8 • channel stable • https://github.com/flutter/flutter.git
Framework • revision 737ba8f885 (3 days ago) • 2026-10-22 21:37:31 -0700
Engine • hash dfd2e6cb7d319db05e3bf1503f3e2ac60f6288a2 (revision cf636b1dfb) (3 days ago) • 2026-10-23 02:13:38.000Z
Tools • Dart 3.13.7 • DevTools 2.60.0
```

## C Tangkapan layar `flutter doctor`

![alt text](image.png)

## D Tangkapan layar aplikasi berjalan

![alt text](flutter_01.png)

## E. Kendala yang dialami dan solusi

1. **Kendala 1: Penyimpanan drive C terbatas**  
   Saya mengalami keterbatasan ruang penyimpanan pada partisi C, sehingga proses instalasi dan pengelolaan proyek Flutter menjadi kurang optimal. Untuk mengatasinya, saya memindahkan sebagian data dan project ke folder lokal di drive D agar ruang penyimpanan di C tidak cepat penuh.

2. **Kendala 2: RAM dan penyimpanan kurang memadai untuk Android Studio**  
   Android Studio membutuhkan sumber daya yang cukup besar, sehingga ketika dijalankan bersama aplikasi lain, performa laptop terasa berat. Saya mengakalinya dengan tidak menginstal seluruh kebutuhan Android Studio secara penuh, tetapi hanya menggunakan Android SDK yang dibutuhkan. Selain itu, saya melihat perubahan hasil coding langsung melalui hp agar proses pengujian lebih ringan dan efisien tanpa harus menjalankan emulator yang membebani perangkat.

## F. Pernyataan penggunaan AI

Membantu desain base aplikasi

# Esai singkat: Native, Hybrid, dan Cross-platform

Pendekatan Native, Hybrid, dan Cross-platform memiliki karakter yang berbeda tergantung kebutuhan pengembangan aplikasi. Native adalah pendekatan yang paling optimal karena aplikasi dibuat khusus untuk satu sistem operasi, seperti Java atau Kotlin untuk Android dan Swift untuk iOS. Kelebihannya adalah performa lebih cepat, tampilan lebih sesuai dengan platform, serta akses penuh ke fitur perangkat. Namun, proses pengembangannya memerlukan waktu dan biaya yang lebih besar karena harus membuat dua versi aplikasi berbeda. Contoh kasus yang tepat adalah aplikasi bank atau aplikasi yang membutuhkan fitur keamanan, kamera, GPS, dan performa tinggi.

Sementara itu, Hybrid menggabungkan teknologi web seperti HTML, CSS, dan JavaScript yang kemudian dibungkus dalam satu aplikasi. Metode ini lebih cepat dan lebih murah karena satu codebase dapat dipakai untuk beberapa platform. Namun, performa dan akses ke fitur perangkat sering kali tidak sebaik Native. Contoh kasus yang cocok adalah aplikasi katalog produk sederhana atau portal informasi yang tidak membutuhkan fitur hardware spesifik secara intens.

Cross-platform seperti Flutter adalah solusi yang menyeimbangkan biaya, waktu, dan performa. Dengan satu codebase, aplikasi dapat berjalan di Android dan iOS sekaligus. Contoh kasus yang tepat adalah aplikasi e-learning, aplikasi absensi, atau aplikasi perusahaan yang membutuhkan antarmuka modern dan pengembangan cepat tanpa mengorbankan kualitas terlalu banyak.
