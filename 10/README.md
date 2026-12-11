# Modul 10 - Data Terdistribusi

Nama : Laesah Afenlia<br>
NIM : 255410019<br>
Kelas : IF 1<br>

## 0. Pengantar
Data terdistribusi merupakan salah satu strategi arsitektur yang digunakan untuk meningkatkan skalabilitas dan ketersediaan tinggi (high availability) pada sistem basis data. Pada praktikum ini digunakan YugabyteDB (Distributed SQL Database) untuk mensimulasikan pengelolaan data secara terdistribusi pada lingkungan Linux / WSL.

YugabyteDB menyediakan dua jenis rilis:

STS (Standard/Short-Term Support): Berisi pembaruan cepat dan fitur terbaru (bleeding-edge).

LTS (Long-Term Support): Berfokus pada stabilitas, keamanan, dan dukungan jangka panjang (digunakan pada praktikum ini).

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

<img src="img/01-3-symlink-yugabytedb.png" width="700"><br>

    ## 4. Jalankan post_install.sh
Menjalankan skrip `post_install.sh` untuk memverifikasi modul kriptografi/keamanan dan kesiapan biner.

<img src="img/01-4-post-install.png" width="700"><br>

    ## 5. Ubah ulimit
Memeriksa dan mengatur batas sumber daya sistem (seperti `nofile`) pada `/etc/security/limits.conf` agar proses basis data terdistribusi berjalan optimal (dan melakukan *restart* WSL/sistem jika diperlukan).

<img src="img/01-5-ubah-ulimit.png" width="700"><br>

    ## 6. Buat file env variables
Membuat file konfigurasi *environment variable* (`~/env/bash/dbms/yugabytedb`) untuk menambahkan direktori `bin`, `postgres/bin`, dan `tools` ke dalam `PATH`.

<img src="img/01-6-cek-ulimit.png" width="700"><br>

    ## 7. Source file env
Mengaktifkan variabel *environment* pada *shell* aktif dengan `source` dan menguji perintah `yugabyted --help`.

<img src="img/01-7-source-env.png" width="700"><br>

## 2. Buat Kluster
Klaster yang dibuat terdiri atas 3 nodes. Masing-masing akan menyimpan data di
$HOME/var/ dengan direktori di: node1, node2, dan node3

### 2.1 Node 1

<img src="img/02-1-start-node1.png" width="700"><br>
status<br>
<img src="img/02-2-status-node1.png" width="700"><br>

### 2.2 Node 2
<img src="img/02-3-start-node2.png" width="700"><br>
status<br>
<img src="img/02-4-status-node2.png" width="700"><br>

### 2.3 Node 3
<img src="img/02-5-start-node3.png" width="700"><br>
status<br>
<img src="img/02-6-status-node3.png" width="700"><br>


Atur data_placement dengan penempatan utama di node 1:

<img src="img/02-7-data-placement.png" width="700"><br>

Setelah mengaktifkan 3 nodes tersebut, UI berupa web tersedia di http://localhost:15433
sebagai berikut:

<img src="img/02-8-web-ui.png" width="700"><br>

## 3. Sharding

YugabyteDB membagi tabel menjadi tablet. Sharding adalah proses mendistribusikan baris tabel ke berbagai tablet dalam kluster. Pemetaannya deterministik berdasarkan primary key, sehingga baris tertentu bisa diakses dengan cepat. Ada dua mekanisme: range sharding dan hash sharding.

Masuk ke SQL shell:

### 3.1 Range Sharding
Secara default, tabel dengan range sharding hanya memiliki 1 tablet.

<img src="img/03-1-range-sharding.png" width="700"><br>

### 3.2 Range Sharding dengan SPLIT

<img src="img/03-2-range-split.png" width="700"><br>

### 3.3 EXPLAIN pada Range Sharding

<img src="img/03-3-explain-user-range.png" width="700"><br>

EXPLAIN semua baris

<img src="img/03-4-explain-user-range-where.png" width="700"><br>

EXPLAIN satu baris

<img src="img/03-5-explain-user-range-between.png" width="700"><br>

**Simpulan `EXPLAIN` pada Range Sharding:**
1. **Query semua baris (`*`)**: membaca seluruh baris data pada tabel (`Storage Table Rows Scanned: 6`).
2. **Query satu baris (`WHERE id=1`)**: hanya membaca 1 baris sesuai kondisi (`Storage Table Rows Scanned: 1`).
3. **Query range (`WHERE id > 2 and id < 6`)**: membaca baris persis sesuai rentang yang cocok tanpa membaca semua data (`Storage Table Rows Scanned: 3`).

### 3.4 Hash Sharding
Pada hash sharding, tablet ditentukan dari nilai hash primary key. Karena itu, urutan hasil SELECT bisa acak dan metode ini kurang sesuai untuk query range.

<img src="img/03-6-explain-users-where.png" width="700"><br>

Tabel user_hash

<img src="img/03-7-hash-sharding.png" width="700"><br>

EXPLAIN hash semua

<img src="img/03-8-explain-user-hash.png" width="700"><br>

EXPLAIN hash satu

<img src="img/03-9-explain-user-hash-where.png" width="700"><br>

**Simpulan `EXPLAIN` pada Hash Sharding:**
1. **Query `*` (semua baris)**: membaca seluruh baris data serta melibatkan permintaan baca ke *tablets*.
2. **Query satu baris (`WHERE id=1`)**: langsung menuju *hash* target dan hanya membaca 1 baris (`Storage Table Rows Scanned: 1`).
3. **Query `range` (lebih dari 1 baris)**: kurang sesuai pada *hash sharding* karena urutan data tersebar acak menurut *hash*, sehingga pembacaan bisa meliputi lebih banyak baris padahal yang dibutuhkan hanya sesuai rentang.

## 4. Shutdown YugabyteDB

<img src="img/04-1-shutdown-yugabyted.png" width="700"><br>

## 5. Tugas
    1. Kerjakan langkah 0-4 di atas, beri penjelasan.
    2. Akses halaman Web dari Yugabyte University (https://university.yugabyte.com/).
        Silakan ambil minimal satu sertifikasi dan sertakan / tampilkan sertifikat yang sudah
        anda peroleh di GItHub anda. Catatan: sertifikasi Yugabyte tidak berbayar, anda bisa
        mengambil sebanyak mungkin

## 0. Persiapan Cluster YugabyteDB
Menyiapkan cluster 3-node YugabyteDB di lingkungan WSL 2 (Ubuntu) dengan *Replication Factor* (`RF=3`) dan *fault tolerance* berbasis `zone` (`node1`, `node2`, `node3`).

## 1. Range Sharding
*Range sharding* menyimpan data secara berurutan berdasarkan nilai *primary key* ke dalam beberapa *tablet* (*split*).
* **Query `SELECT *` (semua baris):** melakukan *scan* seluruh baris data yang ada pada tabel.
* **Query satu baris (`WHERE user_id=1`):** langsung mengarah ke *tablet* terkait menggunakan index (`Index Scan`) sehingga hanya membaca 1 baris (`Storage Table Rows Scanned: 1`).
* **Query *range*:** membaca data sesuai rentang nilai *primary key* pada *tablet* yang relevan.

<img src="img/03-6-explain-users-where.png" width="700"><br>

## 2. Hash Sharding
*Hash sharding* menyebarkan baris data secara merata/acak ke *tablet* berdasarkan nilai *hash* dari *primary key* (`PRIMARY KEY(id HASH)`).
* **Query `SELECT *` (semua baris):** membaca seluruh baris data pada tabel (`Seq Scan` / pembacaan seluruh baris).
* **Query satu baris (`WHERE id=1`):** langsung menuju *hash* kunci target menggunakan index (`Index Scan using user_hash_pkey`) dengan `Storage Table Read Requests: 1` dan `Storage Table Rows Scanned: 1`.
* **Query *range*:** kurang optimal pada *hash sharding* karena urutan data tidak berurutan menurut nilai asli kolom, sehingga pembacaan rentang dapat melibatkan lebih banyak baris.

<img src="img/03-7-hash-sharding.png" width="700"><br>
<img src="img/03-8-explain-user-hash.png" width="700"><br>
<img src="img/03-9-explain-user-hash-where.png" width="700"><br>

## 3. Shutdown YugabyteDB
Menghentikan seluruh *node* cluster YugabyteDB secara teratur dari *shell* Ubuntu menggunakan perintah `yugabyted stop --base_dir=...` mulai dari `node3`, `node2`, hingga `node1`.

<img src="img/04-1-shutdown-yugabyted.png" width="700"><br>

### 2. Sertifikasi Yugabyte University
Mengakses [Yugabyte University](https://university.yugabyte.com/) dan menyelesaikan sertifikasi **UCF100 — Introduction to Distributed SQL** (*Practitioner Skills*). Bukti sertifikasi dan ringkasan materi telah ditampilkan pada repositori GitHub.

<img src="img/05-2-sertifikat-yugabyte.png" width="350"><br>