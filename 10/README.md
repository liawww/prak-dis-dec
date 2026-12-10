# Modul 10 - Data Terdistribusi

Nama : Laesah Afenlia<br>
NIM : 255410019<br>
Kelas : IF 1<br>

## 0. Pengantar
Data terdistribusi merupakan salah satu strategi arsitektur yang digunakan untuk meningkatkan skalabilitas dan ketersediaan tinggi (high availability) pada sistem basis data. Pada praktikum ini digunakan YugabyteDB (Distributed SQL Database) untuk mensimulasikan pengelolaan data secara terdistribusi pada lingkungan Linux / WSL.

YugabyteDB menyediakan dua jenis rilis:

STS (Standard/Short-Term Support): Berisi pembaruan cepat dan fitur terbaru (bleeding-edge).

LTS (Long-Term Support): Berfokus pada stabilitas, keamanan, dan dukungan jangka panjang (digunakan pada praktikum ini).

![Proses unduh YugabyteDB di WSL](assets/00-download-yugabytedb.png)
<img src="img/00-download-yugabytedb.png" width="700"><br>

## 1. Instalasi
    ## 1. Instalasi

Tahap instalasi dilakukan dengan mengekstrak file arsip YugabyteDB, memindahkannya ke direktori penyimpanan aplikasi, membuat *symlink*, menjalankan skrip `post_install.sh`, memeriksa konfigurasi `ulimit`, serta mengatur variabel *environment* (`PATH`).

### Langkah-Langkah Instalasi
1. **Ekstraksi file arsip:**
   ```bash
   cd ~/praktikum/yugabytedb
   tar -xvf yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz

<img src="img/01-1-ekstraksi.png" width="700"><br>

    ## 2. Pindahkan ke subdirektori
Memindahkan folder hasil ekstraksi ke direktori penyimpanan DBMS (`~/software/dbms/`).

<img src="img/01-2-pindah-direktori.png" width="700"><br>

    ## 3. Buat symlink
Membuat *symbolic link* bernama `yugabytedb` yang mengarah ke folder versi `yugabyte-2025.2.3.0` agar lebih mudah dikelola saat pembaruan versi.

<img src="img/01-3-symlink.png" width="700"><br>

    ## 4. Jalankan post_install.sh
Menjalankan skrip `post_install.sh` untuk memverifikasi modul kriptografi/keamanan dan kesiapan biner.

<img src="img/01-4-post-install.png" width="700"><br>

    ## 5. Ubah ulimit
Memeriksa dan mengatur batas sumber daya sistem (seperti `nofile`) pada `/etc/security/limits.conf` agar proses basis data terdistribusi berjalan optimal (dan melakukan *restart* WSL/sistem jika diperlukan).

<img src="img/01-5-ulimit.png" width="700"><br>

    ## 6. Buat file env variables
Membuat file konfigurasi *environment variable* (`~/env/bash/dbms/yugabytedb`) untuk menambahkan direktori `bin`, `postgres/bin`, dan `tools` ke dalam `PATH`.

<img src="img/01-6-env-file.png" width="700"><br>

    ## 7. Source file env
Mengaktifkan variabel *environment* pada *shell* aktif dengan `source` dan menguji perintah `yugabyted --help`.

<img src="img/01-7-source-env.png" width="700"><br>

## 2. Buat Kluster
Klaster yang dibuat terdiri atas 3 nodes. Masing-masing akan menyimpan data di
$HOME/var/ dengan direktori di: node1, node2, dan node3







## 3. Sharding

## 4. Shutdown YugabyteDB

## 5. Tugas
    1. Kerjakan langkah 0-4 di atas, beri penjelasan.
    2. Akses halaman Web dari Yugabyte University (https://university.yugabyte.com/).
        Silakan ambil minimal satu sertifikasi dan sertakan / tampilkan sertifikat yang sudah
        anda peroleh di GItHub anda. Catatan: sertifikasi Yugabyte tidak berbayar, anda bisa
        mengambil sebanyak mungkin
