# Paket C --- Implementasi Bab 6 Nomor 3

## Konfigurasi Output PostgreSQL pada Fluent Bit

Dokumen ini adalah panduan praktik dari awal sampai akhir. Ikuti
perintah sesuai urutan. Perintah Linux dijalankan pada terminal Ubuntu;
perintah SQL dijalankan setelah masuk ke `psql`.

------------------------------------------------------------------------

# A. Tujuan dan isi soal

**Demonstrasi yang diminta:** 1. Tampilkan file
`fluent-bit/fluent-bit.conf`. 2. Tampilkan hasil `SHOW search_path`
sebagai user database Fluent Bit. 3. Jelaskan bagaimana Fluent Bit
mengetahui record harus ditulis ke schema `logs`.

**Pertanyaan lanjutan:**

> Muncul galat `relation fluentbit does not exist`. Apa saja yang Anda
> periksa?

Target praktik kita: - membuktikan konfigurasi output Fluent Bit; -
membuktikan user, database, `search_path`, schema, tabel, dan
privilege; - membuat simulasi error secara aman; - mengembalikan
database ke kondisi normal; - menyiapkan jawaban untuk dosen.

## Catatan nama user

Soal menyebut `fluentbit_user`. Namun hasil pemeriksaan lab yang sudah
dijalankan menunjukkan: - `FLUENTBIT_DB_USER=fluentbit_writer` -
`LOG_DB_NAME=logdb`

Seluruh praktik di bawah menggunakan user aktual `fluentbit_writer`.
Jangan mengganti user atau mengubah konfigurasi hanya untuk menyamakan
nama tanpa instruksi dosen/petunjuk lab.

------------------------------------------------------------------------

# B. Mulai dari awal: terminal Ubuntu

## Langkah 1 --- Buka terminal dan masuk ke folder proyek

Jalankan:

``` bash
cd ~/docker-lab/bab-6/PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202707/pmb-devsecops-lab
```

Pastikan lokasi:

``` bash
pwd
```

Hasil yang diharapkan berakhir dengan:

``` text
.../pmb-devsecops-lab
```

Jika folder tidak ditemukan, jangan lanjut. Pastikan nama folder proyek
sesuai dengan yang ada di komputer.

## Langkah 2 --- Periksa status seluruh container

Jalankan:

``` bash
docker compose ps -a
```

Pastikan service `log-db` dan `fluent-bit` tersedia dan berstatus `Up`.
Pada praktik sebelumnya, service aplikasi juga berjalan.

Jika `log-db` tidak berjalan, lihat log terlebih dahulu:

``` bash
docker compose logs --tail=80 log-db
```

Jangan menghapus container atau volume database sebagai langkah
perbaikan awal.

## Langkah 3 --- Periksa nama database dan user tanpa membuka password

Jalankan:

``` bash
grep -E '^(FLUENTBIT_DB_USER|LOG_DB_NAME)=' .env
```

Hasil aktual praktik:

``` text
LOG_DB_NAME=logdb
FLUENTBIT_DB_USER=fluentbit_writer
```

Jangan jalankan `cat .env` untuk screenshot yang akan dibagikan karena
file tersebut dapat memuat password atau secret.

## Langkah 4 --- Tampilkan konfigurasi Fluent Bit

Jalankan:

``` bash
cat fluent-bit/fluent-bit.conf
```

Bagian output PostgreSQL yang ditemukan pada lab:

``` ini
[OUTPUT]
    Name                     pgsql
    Retry_Limit              False
    Match                    pmb.*
    Host                     log-db
    Port                     5432
    User                     ${FLUENTBIT_DB_USER}
    Password                 ${FLUENTBIT_DB_PASSWORD}
    Database                 ${LOG_DB_NAME}
    Table                    fluentbit
    storage.total_limit_size 256M

[OUTPUT]
    Name   stdout
    Match  pmb.*
    Format json_lines
```

Bagian input dan filter yang juga ada di file:

``` ini
[INPUT]
    Name          forward
    Listen        0.0.0.0
    Port          24224
    Mem_Buf_Limit 10M
    storage.type  filesystem

[FILTER]
    Name    lua
    Match   pmb.*
    script  /fluent-bit/etc/redact.lua
    call    redact
```

### Cara menjelaskan konfigurasi kepada dosen

-   `Name pgsql`: output menggunakan plugin PostgreSQL.
-   `Match pmb.*`: record dengan tag yang cocok dengan pola tersebut
    diproses oleh output ini.
-   `Host log-db`: alamat service PostgreSQL di jaringan Docker.
-   `Port 5432`: port PostgreSQL.
-   `User` dan `Password`: diambil dari environment variable.
-   `Database`: nama database dari `LOG_DB_NAME`, yaitu `logdb`.
-   `Table fluentbit`: nama tabel tujuan yang dituliskan tanpa nama
    schema.
-   Output `stdout` merupakan output tambahan untuk menampilkan record
    sebagai JSON Lines.

**Penting:** konfigurasi `Table fluentbit` tidak menyebut `logs` secara
eksplisit. Schema ditentukan oleh PostgreSQL ketika menyelesaikan nama
tabel tanpa schema berdasarkan `search_path` role/session yang
digunakan.

------------------------------------------------------------------------

# C. Masuk ke PostgreSQL dan buktikan search_path

## Langkah 5 --- Masuk ke PostgreSQL sebagai user Fluent Bit

Kembali ke terminal Ubuntu (bukan prompt `psql`) dan jalankan:

``` bash
docker compose exec log-db psql -U fluentbit_writer -d logdb
```

Jika berhasil, akan muncul:

``` text
psql (16.x)
Type "help" for help.

logdb=>
```

Jika prompt masih seperti:

``` text
rafli@ubuntu:...$
```

berarti kamu masih berada di shell Linux. Jika prompt sudah `logdb=>`,
berarti kamu berada di PostgreSQL.

**Jangan jalankan SQL di shell Linux.** Contohnya `SHOW search_path;`
harus dijalankan di prompt `logdb=>`, bukan di Bash. Jika dijalankan di
Bash, hasilnya dapat berupa `SHOW: command not found`.

## Langkah 6 --- Buktikan user yang sedang digunakan

Pada prompt `logdb=>`, jalankan:

``` sql
SELECT current_user;
```

Hasil aktual:

``` text
 current_user
------------------
 fluentbit_writer
(1 row)
```

Penjelasan: koneksi pemeriksaan ini menggunakan role `fluentbit_writer`,
sesuai user yang dikonfigurasi melalui environment variable untuk Fluent
Bit.

## Langkah 7 --- Buktikan database yang sedang digunakan

Jalankan:

``` sql
SELECT current_database();
```

Hasil aktual:

``` text
 current_database
------------------
 logdb
(1 row)
```

Penjelasan: sesi PostgreSQL sedang terhubung ke database `logdb`.

## Langkah 8 --- Jalankan perintah inti soal: SHOW search_path

Jalankan:

``` sql
SHOW search_path;
```

Hasil aktual:

``` text
 search_path
--------------
 logs, public
(1 row)
```

Penjelasan: - PostgreSQL akan mencari nama objek yang tidak ditulis
dengan schema secara berurutan. - Urutan pertama adalah `logs`. - Urutan
berikutnya adalah `public`. - Karena konfigurasi output menyebut
`Table fluentbit` tanpa schema, PostgreSQL dapat menemukan
`logs.fluentbit` melalui `search_path` tersebut, selama tabel ada dan
hak akses memadai.

Inilah bukti utama untuk demonstrasi soal.

## Langkah 9 --- Buktikan schema logs benar-benar ada

Jalankan:

``` sql
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name = 'logs';
```

Hasil aktual:

``` text
 schema_name
-------------
 logs
(1 row)
```

Penjelasan: schema `logs` memang ada di database yang sedang diperiksa.

------------------------------------------------------------------------

# D. Buktikan tabel tujuan dan record log

## Langkah 10 --- Tampilkan tabel pada schema logs

Jalankan:

``` sql
\dt logs.*
```

Hasil aktual:

``` text
 Schema |   Name    | Type  |   Owner
--------+-----------+-------+-----------
 logs   | fluentbit | table | log_admin
(1 row)
```

Penjelasan: tabel yang menjadi tujuan bernama `fluentbit`, berada di
schema `logs`, dan pemiliknya `log_admin`.

## Langkah 11 --- Bandingkan resolusi nama tabel

Jalankan:

``` sql
SELECT
    to_regclass('fluentbit') AS tabel_tanpa_schema,
    to_regclass('logs.fluentbit') AS tabel_dengan_schema;
```

Hasil aktual menampilkan relasi `fluentbit` pada kedua kolom.

Penjelasan: - `to_regclass('fluentbit')` mencoba menyelesaikan nama
tanpa schema menggunakan `search_path`. -
`to_regclass('logs.fluentbit')` merujuk tabel secara eksplisit. -
Keduanya berhasil karena tabel ada dan `logs` termasuk dalam
`search_path`.

## Langkah 12 --- Hitung record yang tersimpan

Jalankan:

``` sql
SELECT COUNT(*) FROM logs.fluentbit;
```

Hasil praktik: - pemeriksaan awal: `34636`; - pemeriksaan berikutnya:
`34885`.

Angka dapat berubah karena log baru terus masuk. Tidak perlu memaksakan
hasil harus sama dengan angka contoh tersebut.

## Langkah 13 --- Tampilkan contoh record

Jalankan:

``` sql
SELECT * FROM logs.fluentbit LIMIT 3;
```

Pada praktik, kolom yang terlihat adalah `tag`, `time`, dan `data`.
Contoh tag yang terlihat: `pmb.pmb-lab-auth-service-1`. Kolom `data`
memuat isi log dan metadata container dalam format JSON.

## Langkah 14 --- Periksa privilege tabel

Jalankan:

``` sql
\dp logs.fluentbit
```

Hasil aktual menunjukkan:

``` text
fluentbit_writer=ar/log_admin
```

Keterangan privilege: - `a` = INSERT; - `r` = SELECT.

Jadi user ingest memiliki hak INSERT dan SELECT pada tabel tersebut.

Periksa juga hak `USAGE` pada schema:

``` sql
SELECT has_schema_privilege(current_user, 'logs', 'USAGE') AS schema_usage;
```

Nilai `t` berarti true/diizinkan; `f` berarti false/tidak diizinkan.

------------------------------------------------------------------------

# E. Implementasi pertanyaan lanjutan secara runtut

Pertanyaan dosen:

> Muncul galat `relation fluentbit does not exist`. Apa saja yang Anda
> periksa?

Kita akan memeriksa penyebabnya secara berurutan dan kemudian membuat
simulasi yang aman.

## Langkah 15 --- Pahami arti pesan error

Pesan:

``` text
ERROR: relation "fluentbit" does not exist
```

Artinya PostgreSQL tidak menemukan tabel/relasi bernama `fluentbit`
melalui schema yang sedang dicari pada sesi tersebut.

Kemungkinan penyebab yang perlu diperiksa: 1. `search_path` tidak
memasukkan schema tempat tabel berada. 2. Tabel belum dibuat, terhapus,
atau nama tabel berbeda. 3. Koneksi menuju database yang salah. 4.
Role/session yang digunakan berbeda dari yang diharapkan. 5. Nama tabel
atau schema pada konfigurasi tidak cocok. 6. Hak akses schema/tabel
perlu diperiksa juga. Namun, kekurangan privilege biasanya menghasilkan
error `permission denied`, bukan `relation does not exist`.

## Langkah 16 --- Periksa identitas koneksi

Di `psql`, jalankan:

``` sql
SELECT current_user;
SELECT current_database();
SHOW search_path;
```

Bandingkan hasil dengan konfigurasi: - user yang diharapkan dari `.env`:
`fluentbit_writer`; - database yang diharapkan: `logdb`; - `search_path`
hasil praktik: `logs, public`.

Jika user/database berbeda, periksa environment dan konfigurasi koneksi
Fluent Bit.

## Langkah 17 --- Periksa apakah schema logs tersedia

Jalankan:

``` sql
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name = 'logs';
```

Jika tidak ada baris hasil, schema `logs` tidak ditemukan pada database
yang sedang dipakai. Pastikan database yang dipilih benar dan periksa
proses pembuatan schema pada lab.

## Langkah 18 --- Periksa apakah tabel benar-benar ada

Jalankan:

``` sql
\dt logs.*
```

Lalu:

``` sql
SELECT to_regclass('logs.fluentbit');
```

Jika hasil `to_regclass` adalah kosong/NULL atau tabel tidak muncul,
periksa apakah tabel belum dibuat, nama tabel berbeda, atau tabel berada
di schema lain.

Periksa resolusi nama tanpa schema:

``` sql
SELECT to_regclass('fluentbit');
```

Jika `logs.fluentbit` ditemukan tetapi `fluentbit` tidak ditemukan,
fokus pemeriksaan pada `search_path` sesi.

## Langkah 19 --- Cocokkan konfigurasi Fluent Bit

Keluar dari `psql`:

``` sql
\q
```

Kembali ke shell Ubuntu, tampilkan konfigurasi:

``` bash
grep -A12 '^\[OUTPUT\]' fluent-bit/fluent-bit.conf
```

Cocokkan parameter: - `Host` harus menunjuk service PostgreSQL yang
benar (`log-db`); - `Port` harus sesuai (pada lab: `5432`); - `Database`
harus mengarah ke database yang benar (`logdb`); - `User` harus
menggunakan akun ingest yang benar; - `Table` harus cocok dengan nama
tabel (`fluentbit`).

Pastikan nilai environment yang tidak sensitif:

``` bash
grep -E '^(FLUENTBIT_DB_USER|LOG_DB_NAME)=' .env
```

Jangan tampilkan password.

## Langkah 20 --- Periksa hak akses schema dan tabel

Masuk lagi ke PostgreSQL:

``` bash
docker compose exec log-db psql -U fluentbit_writer -d logdb
```

Jalankan:

``` sql
SELECT has_schema_privilege(current_user, 'logs', 'USAGE') AS schema_usage;
```

Kemudian:

``` sql
SELECT
    has_table_privilege(current_user, 'logs.fluentbit', 'INSERT') AS can_insert,
    has_table_privilege(current_user, 'logs.fluentbit', 'SELECT') AS can_select;
```

Hasil `t` berarti privilege tersedia. Pemeriksaan privilege membantu
membedakan masalah pencarian tabel dengan masalah izin akses.

## Langkah 21 --- Simulasikan error relation does not exist

**Lakukan hanya setelah pemeriksaan normal di atas berhasil.** Simulasi
ini mengubah `search_path` hanya di dalam transaksi saat ini, bukan
mengubah konfigurasi permanen role.

Di prompt `logdb=>`, jalankan satu per satu:

``` sql
BEGIN;
```

Hasil:

``` text
BEGIN
```

Lalu:

``` sql
SET LOCAL search_path TO public;
```

Hasil:

``` text
SET
```

Periksa:

``` sql
SHOW search_path;
```

Hasil:

``` text
 search_path
-------------
 public
(1 row)
```

Sekarang jalankan query tabel tanpa schema:

``` sql
SELECT * FROM fluentbit LIMIT 1;
```

Hasil simulasi aktual:

``` text
ERROR: relation "fluentbit" does not exist
```

**Mengapa terjadi?** Tabel sebenarnya berada di `logs.fluentbit`,
sedangkan `search_path` sementara hanya `public`. PostgreSQL tidak
menemukan `fluentbit` di schema `public`.

Catatan: jangan mengetik kata `public` sendiri setelah hasil
`SHOW search_path`. Kata itu adalah output, bukan perintah SQL. Jalankan
hanya perintah yang ditulis dalam blok kode.

## Langkah 22 --- Pulihkan kondisi database

Setelah error, prompt biasanya berubah menjadi `logdb=!>`. Itu berarti
transaksi berada dalam status gagal. Jalankan:

``` sql
ROLLBACK;
```

Hasil:

``` text
ROLLBACK
```

Kemudian pastikan `search_path` kembali normal:

``` sql
SHOW search_path;
```

Hasil aktual:

``` text
 search_path
--------------
 logs, public
(1 row)
```

Pastikan tabel tetap dapat diakses:

``` sql
SELECT COUNT(*) FROM logs.fluentbit;
```

Hasil terakhir praktik:

``` text
 count
-------
 34885
(1 row)
```

Jumlah dapat berubah jika log baru masuk. Yang penting query berhasil
dan tabel masih ada.

------------------------------------------------------------------------

# F. Jawaban siap disampaikan kepada dosen

## Pertanyaan 1: Bagaimana Fluent Bit mengetahui record harus ditulis ke schema logs?

**Jawaban lisan:**

"Di konfigurasi output PostgreSQL, Fluent Bit menggunakan plugin `pgsql`
dan parameter `Table fluentbit`. Parameter tabel tersebut tidak menyebut
schema secara eksplisit. PostgreSQL menyelesaikan nama tabel tanpa
schema berdasarkan `search_path` dari koneksi/role yang digunakan. Pada
lab saya, user aktualnya `fluentbit_writer`, dan hasil
`SHOW search_path` adalah `logs, public`. Karena schema `logs` berada di
urutan pertama, PostgreSQL dapat menemukan tabel `fluentbit` di `logs`,
yaitu `logs.fluentbit`, selama tabel tersedia dan hak aksesnya
mencukupi."

## Pertanyaan 2: Muncul galat `relation fluentbit does not exist`. Apa saja yang Anda periksa?

**Jawaban lisan:**

"Pertama, saya periksa `current_user`, `current_database()`, dan
`SHOW search_path` untuk memastikan koneksi menggunakan user, database,
dan schema pencarian yang benar. Kedua, saya periksa apakah schema
`logs` dan tabel `logs.fluentbit` benar-benar ada menggunakan
`\dt logs.*` dan `to_regclass`. Ketiga, saya cocokkan `Host`, `Port`,
`Database`, `User`, dan `Table` pada konfigurasi Fluent Bit serta
environment variable. Terakhir, saya periksa privilege `USAGE` pada
schema dan privilege tabel seperti INSERT. Pada simulasi, error berhasil
muncul ketika `search_path` sementara diubah menjadi `public`, sedangkan
tabel sebenarnya berada di `logs`. Setelah itu saya menjalankan
`ROLLBACK` dan memastikan konfigurasi kembali normal."

------------------------------------------------------------------------

# G. Urutan demo ringkas di depan dosen

Urutan berikut dapat digunakan untuk demonstrasi sekitar 3--5 menit.

1.  Tunjukkan lokasi proyek:

    ``` bash
    pwd
    ```

2.  Tunjukkan container:

    ``` bash
    docker compose ps -a
    ```

3.  Tunjukkan konfigurasi:

    ``` bash
    cat fluent-bit/fluent-bit.conf
    ```

4.  Masuk PostgreSQL:

    ``` bash
    docker compose exec log-db psql -U fluentbit_writer -d logdb
    ```

5.  Buktikan user, database, dan schema pencarian:

    ``` sql
    SELECT current_user;
    SELECT current_database();
    SHOW search_path;
    ```

6.  Buktikan schema dan tabel:

    ``` sql
    SELECT schema_name FROM information_schema.schemata WHERE schema_name = 'logs';
    \dt logs.*
    ```

7.  Buktikan record dan privilege:

    ``` sql
    SELECT COUNT(*) FROM logs.fluentbit;
    \dp logs.fluentbit
    ```

8.  Jelaskan mekanisme `search_path`.

9.  Jika dosen meminta demonstrasi error, lakukan Langkah 21.

10. Pulihkan dengan `ROLLBACK`, lalu tunjukkan kembali
    `SHOW search_path` dan query jumlah record.

------------------------------------------------------------------------

# H. Checklist screenshot bukti

-   [ ] `pwd` menunjukkan direktori proyek.
-   [ ] `docker compose ps -a` menunjukkan container yang relevan
    berjalan.
-   [ ] `fluent-bit/fluent-bit.conf` menunjukkan output `pgsql`.
-   [ ] `SELECT current_user` menunjukkan `fluentbit_writer`.
-   [ ] `SELECT current_database` menunjukkan `logdb`.
-   [ ] `SHOW search_path` menunjukkan `logs, public`.
-   [ ] Query schema menunjukkan `logs`.
-   [ ] `\dt logs.*` menunjukkan `logs.fluentbit`.
-   [ ] `SELECT COUNT(*)` berhasil.
-   [ ] `\dp logs.fluentbit` menunjukkan privilege user ingest.
-   [ ] Simulasi menghasilkan `relation "fluentbit" does not exist`.
-   [ ] `ROLLBACK` berhasil.
-   [ ] `SHOW search_path` kembali menjadi `logs, public`.
-   [ ] Query `SELECT COUNT(*) FROM logs.fluentbit` berhasil setelah
    pemulihan.

Jangan menyertakan password atau secret pada screenshot.

------------------------------------------------------------------------

# I. Kesimpulan

Implementasi Bab 6 Nomor 3 berhasil dilakukan pada lab. File konfigurasi
Fluent Bit menggunakan output `pgsql`, mengirim record bertag `pmb.*` ke
PostgreSQL pada database `logdb`, dan menyebut tabel tujuan `fluentbit`.
User aktual yang digunakan adalah `fluentbit_writer`.

Hasil pemeriksaan PostgreSQL menunjukkan `search_path` bernilai
`logs, public`, schema `logs` tersedia, dan tabel `logs.fluentbit`
ditemukan serta berisi record log. Hal ini menunjukkan bahwa PostgreSQL
dapat menyelesaikan nama tabel tanpa schema melalui `search_path`.

Pertanyaan lanjutan diuji dengan mengubah `search_path` secara lokal
dalam transaksi menjadi `public`. Query
`SELECT * FROM fluentbit LIMIT 1` menghasilkan
`relation "fluentbit" does not exist`, karena tabel berada di schema
`logs`. Transaksi kemudian dibatalkan dengan `ROLLBACK`; hasil
pemeriksaan memastikan `search_path` kembali menjadi `logs, public` dan
tabel dapat diakses kembali.

**Status: demonstrasi konfigurasi dan simulasi pertanyaan lanjutan
berhasil.**
