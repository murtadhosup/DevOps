# Implementasi Paket C -- Bab 7 Nomor 14

## Counter dan `rate()` pada Prometheus

Dokumentasi ini berisi langkah implementasi Bab 7 Nomor 14 berdasarkan
proyek Docker Bab 7, hasil query Prometheus, dan grafik yang diperoleh
saat praktik.

------------------------------------------------------------------------

## 1. Tujuan Praktik

Membuktikan perbedaan metric Counter dan fungsi `rate()` pada
Prometheus, serta menjelaskan mengapa query `rate()` dapat menghasilkan
data kosong ketika sampel dalam rentang waktu yang diminta belum
mencukupi.

Soal meminta demonstrasi:

1.  Menjalankan metric mentah `node_cpu_seconds_total` pada Prometheus
    Graph.
2.  Menjalankan `rate(node_cpu_seconds_total[5m])`.
3.  Menjelaskan perbedaan kedua grafik.

Pertanyaan lanjutan:

> Sesaat setelah stack dinyalakan, query `rate(...[5m])` kosong.
> Mengapa?

------------------------------------------------------------------------

## 2. Masuk ke Direktori Proyek

Buka terminal Ubuntu, lalu masuk ke direktori proyek Bab 7:

``` bash
cd ~/docker-lab/bab-7
```

Pastikan direktori saat ini sudah benar:

``` bash
pwd
```

Hasil yang diharapkan:

``` text
/home/rafli-murtadho/docker-lab/bab-7
```

Catatan: sesuaikan bagian `/home/rafli-murtadho` jika nama direktori
home pada komputer berbeda.

------------------------------------------------------------------------

## 3. Memeriksa Struktur dan Konfigurasi Proyek

### 3.1 Melihat daftar file

Perintah `tree` tidak tersedia pada lingkungan praktik, sehingga
digunakan perintah bawaan Linux:

``` bash
find . -maxdepth 3 -type f
```

File yang terlihat pada pemeriksaan proyek:

``` text
./grafana/dashboards/cpu-host.json
./prometheus.yml
./docker-compose.override.yml
./docker-compose.yml
```

### 3.2 Memeriksa Docker Compose

``` bash
cat docker-compose.yml
```

Konfigurasi layanan yang digunakan:

-   `prometheus`: menjalankan Prometheus dan memetakan port host `9090`.
-   `grafana`: menjalankan Grafana dan memetakan port host `3000`.
-   `node-exporter`: menyediakan metric CPU dan sistem host pada port
    container `9100`.
-   `cadvisor`: menyediakan metric container dan memetakan port host
    `8081`.

Data Prometheus dan Grafana disimpan pada named volume `prom-data` dan
`grafana-data`.

### 3.3 Memeriksa konfigurasi override Grafana

``` bash
cat docker-compose.override.yml
```

File override memasang konfigurasi provisioning dan dashboard Grafana
dari direktori proyek ke container secara read-only.

### 3.4 Memeriksa konfigurasi Prometheus

``` bash
cat prometheus.yml
```

Konfigurasi yang digunakan:

``` yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]

  - job_name: cadvisor
    static_configs:
      - targets: ["cadvisor:8080"]
```

Penjelasan:

-   `scrape_interval: 15s` berarti Prometheus dijadwalkan mengambil
    sampel setiap 15 detik.
-   Job `prometheus` mengambil metric dari Prometheus sendiri.
-   Job `node` mengambil metric dari Node Exporter.
-   Job `cadvisor` mengambil metric dari cAdvisor.

Interval 15 detik penting dalam simulasi query dengan rentang `[1s]`,
karena rentang satu detik lebih pendek daripada interval scraping yang
dikonfigurasi.

**Tidak ada konfigurasi yang perlu diubah untuk menyelesaikan soal
ini.**

------------------------------------------------------------------------

## 4. Memastikan Container Berjalan

Jalankan:

``` bash
docker compose ps -a
```

Hasil pemeriksaan saat praktik menunjukkan:

  Container                 Service         Status saat diperiksa
  ------------------------- --------------- -----------------------
  `bab-7-prometheus-1`      prometheus      Up
  `bab-7-node-exporter-1`   node-exporter   Up
  `bab-7-cadvisor-1`        cadvisor        Up (healthy)
  `bab-7-grafana-1`         grafana         Up

Dengan kondisi tersebut, layanan monitoring yang diperlukan sudah
berjalan.

Jika container belum berjalan, periksa konfigurasi dan log terlebih
dahulu. Jangan menghapus volume untuk praktik ini.

------------------------------------------------------------------------

## 5. Membuka Prometheus

Buka browser dan akses:

``` text
http://localhost:9090
```

Halaman Prometheus akan menampilkan kolom query. Query dapat dijalankan
melalui halaman **Query**, kemudian hasilnya diperiksa pada tab
**Table** atau **Graph**.

------------------------------------------------------------------------

## 6. Implementasi Pertama: Menampilkan Counter Mentah

Pada kolom query Prometheus, masukkan:

``` promql
node_cpu_seconds_total
```

Kemudian klik **Execute** dan buka tab **Graph** untuk melihat grafik.

### Hasil pengamatan

Metric menampilkan label seperti:

-   `cpu`: nomor core CPU.
-   `instance`: target yang menyediakan metric, yaitu
    `node-exporter:9100`.
-   `job`: nama job Prometheus, yaitu `node`.
-   `mode`: kategori waktu CPU, misalnya `idle`, `user`, `system`,
    `iowait`, dan `softirq`.

Contoh nilai yang terlihat pada hasil query:

  CPU   Mode        Nilai contoh
  ----- --------- --------------
  0     idle              981.69
  0     iowait              4.23
  0     nice                0.59
  0     softirq            38.90
  0     system            157.33
  0     user              349.90
  1     idle              992.15
  1     iowait              6.90

Nilai di atas merupakan hasil pengamatan pada saat praktik, bukan angka
tetap. Nilainya akan berubah seiring waktu.

### Penjelasan

`node_cpu_seconds_total` adalah metric bertipe **Counter**. Metric ini
menunjukkan akumulasi waktu CPU dalam detik, dipisahkan menurut core dan
mode CPU.

Contohnya, seri dengan `cpu="0"` dan `mode="idle"` bernilai `981.69`
berarti akumulasi waktu CPU core 0 dalam kondisi idle yang dilaporkan
oleh metric tersebut sekitar 981,69 detik.

Counter umumnya terus bertambah selama sistem berjalan. Jika terjadi
reset atau restart pada sumber metric, nilai Counter dapat kembali dari
awal.

### Pengamatan grafik

Pada grafik mentah, nilai seri terlihat meningkat seiring waktu. Hal ini
sesuai dengan sifat Counter yang menyimpan nilai akumulatif.

------------------------------------------------------------------------

## 7. Implementasi Kedua: Menggunakan `rate()`

Pada kolom query Prometheus, masukkan:

``` promql
rate(node_cpu_seconds_total[5m])
```

Klik **Execute**, lalu pilih tab **Graph**.

### Hasil pengamatan

Contoh hasil query saat praktik:

  CPU   Mode        Nilai rate contoh
  ----- --------- -------------------
  0     idle                 0.617789
  0     iowait               0.000632
  0     softirq              0.024105
  0     system               0.069789
  0     user                 0.238281
  1     idle                 0.653193
  1     iowait               0.000842

Angka tersebut merupakan hasil pengamatan pada saat praktik dan dapat
berubah pada waktu lain.

### Penjelasan

Fungsi `rate()` menghitung rata-rata laju perubahan Counter per detik
berdasarkan sampel dalam rentang waktu yang ditentukan.

Pada query:

``` promql
rate(node_cpu_seconds_total[5m])
```

`[5m]` berarti Prometheus menggunakan rentang lima menit terakhir untuk
menghitung laju perubahan.

Contoh interpretasi:

``` text
cpu="0", mode="idle" = 0.617789
```

Artinya, selama rentang pengamatan lima menit, rata-rata waktu CPU core
0 yang tercatat dalam mode idle bertambah sekitar 0,617789 detik CPU
untuk setiap satu detik waktu nyata.

Nilai `rate()` dapat berubah naik atau turun karena aktivitas CPU
berubah.

**Catatan:** Nilai `rate()` bukan persentase CPU secara langsung.
Nilainya adalah detik CPU per detik. Untuk mengubahnya menjadi
persentase, diperlukan pengolahan dan agregasi yang sesuai dengan jumlah
core serta tujuan pengukuran.

------------------------------------------------------------------------

## 8. Membandingkan Kedua Grafik

  ---------------------------------------------------------------------------------------
  Aspek                   Counter mentah             `rate()`
  ----------------------- -------------------------- ------------------------------------
  Query                   `node_cpu_seconds_total`   `rate(node_cpu_seconds_total[5m])`

  Makna                   Akumulasi waktu CPU        Rata-rata laju perubahan Counter

  Sifat nilai             Umumnya terus meningkat    Dapat naik dan turun

  Satuan                  Detik CPU                  Detik CPU per detik

  Kegunaan                Melihat total akumulasi    Melihat aktivitas CPU dalam suatu
                                                     rentang waktu
  ---------------------------------------------------------------------------------------

### Kesimpulan perbandingan

Counter mentah memperlihatkan jumlah waktu CPU yang telah terakumulasi.
Sementara itu, `rate()` memperlihatkan seberapa cepat nilai Counter
bertambah rata-rata dalam rentang lima menit terakhir.

Karena itu, `rate()` lebih sesuai untuk melihat perubahan aktivitas dari
waktu ke waktu, sedangkan Counter mentah menunjukkan nilai akumulatif.

------------------------------------------------------------------------

## 9. Implementasi Pertanyaan Lanjutan: Mengapa `rate()` Bisa Kosong?

Pertanyaan soal:

> Sesaat setelah stack dinyalakan, query `rate(...[5m])` kosong.
> Mengapa?

Untuk memahami penyebabnya, dilakukan simulasi aman dengan rentang waktu
yang lebih pendek daripada interval scraping.

### 9.1 Menjalankan query simulasi

Di Prometheus, masukkan:

``` promql
rate(node_cpu_seconds_total[1s])
```

Klik **Execute**.

### 9.2 Hasil simulasi

Prometheus menampilkan:

``` text
Empty query result
This query returned no data.
```

### 9.3 Analisis hasil

Konfigurasi Prometheus proyek menggunakan:

``` yaml
scrape_interval: 15s
```

Artinya, Prometheus dijadwalkan mengambil sampel setiap 15 detik.

Sementara itu, query `[1s]` hanya memilih sampel dalam rentang satu
detik. Dengan interval scraping 15 detik, biasanya tidak ada dua sampel
yang dapat digunakan dalam rentang satu detik tersebut.

Fungsi `rate()` membutuhkan setidaknya dua sampel yang valid dalam
rentang waktu yang dipilih agar dapat menghitung perubahan Counter. Jika
sampel tidak mencukupi, hasil query kosong.

### 9.4 Mengembalikan query normal

Setelah simulasi, jalankan kembali:

``` promql
rate(node_cpu_seconds_total[5m])
```

Klik **Execute**.

Hasilnya kembali menampilkan seri metric karena rentang lima menit
menyediakan sampel yang cukup pada kondisi proyek saat pengujian.

**Penting:** Simulasi `[1s]` membuktikan bahwa rentang sampel yang
terlalu pendek dapat menghasilkan query kosong. Simulasi ini bukan
pengulangan persis proses startup Prometheus.

### 9.5 Mengapa dapat kosong sesaat setelah stack dinyalakan?

Ketika stack baru dinyalakan, Prometheus mungkin belum memiliki sampel
yang berhasil dikumpulkan atau baru memiliki satu sampel. Karena
`rate()` membutuhkan minimal dua sampel dalam rentang yang dipilih,
hasilnya belum dapat dihitung.

Setelah scraping berhasil dan tersedia sampel yang cukup, query `rate()`
akan menghasilkan data.

Dengan `scrape_interval: 15s`, dua sampel dapat tersedia setelah
pengambilan sampel pertama dan pengambilan berikutnya berhasil. Tidak
harus menunggu lima menit penuh.

------------------------------------------------------------------------

## 10. Jawaban untuk Demonstrasi Lisan

### Pertanyaan 1: Apa perbedaan Counter dan `rate()`?

**Jawaban:**

Counter menunjukkan akumulasi nilai yang terus bertambah, sedangkan
`rate()` menghitung rata-rata laju pertambahan nilai Counter per detik
dalam rentang waktu tertentu. Pada praktik ini, Counter menunjukkan
akumulasi waktu CPU, sedangkan `rate()` menunjukkan laju pertambahan
waktu CPU selama lima menit terakhir.

### Pertanyaan 2: Apa arti `node_cpu_seconds_total`?

**Jawaban:**

Metric tersebut menunjukkan total akumulasi waktu CPU dalam detik
berdasarkan core dan mode CPU, seperti idle, user, system, dan iowait.

### Pertanyaan 3: Apa arti `[5m]` pada query `rate()`?

**Jawaban:**

`[5m]` menentukan rentang lima menit terakhir yang digunakan Prometheus
untuk mengambil sampel dan menghitung rata-rata laju perubahan Counter.

### Pertanyaan 4: Mengapa `rate()` kosong sesaat setelah stack dinyalakan?

**Jawaban:**

Karena Prometheus mungkin belum mengumpulkan minimal dua sampel yang
valid dalam rentang query. `rate()` membutuhkan minimal dua sampel untuk
menghitung perubahan Counter. Setelah sampel mencukupi, hasilnya akan
muncul.

### Pertanyaan 5: Mengapa simulasi `[1s]` menghasilkan data kosong?

**Jawaban:**

Karena interval scraping Prometheus adalah 15 detik, sedangkan query
hanya menggunakan rentang satu detik. Rentang tersebut tidak menyediakan
dua sampel yang diperlukan untuk menghitung `rate()`.

------------------------------------------------------------------------

## 11. Ringkasan Perintah dan Query

Perintah terminal:

``` bash
cd ~/docker-lab/bab-7
pwd
find . -maxdepth 3 -type f
cat docker-compose.yml
cat docker-compose.override.yml
cat prometheus.yml
docker compose ps -a
```

Alamat Prometheus:

``` text
http://localhost:9090
```

Query Counter:

``` promql
node_cpu_seconds_total
```

Query rate normal:

``` promql
rate(node_cpu_seconds_total[5m])
```

Query simulasi hasil kosong:

``` promql
rate(node_cpu_seconds_total[1s])
```

------------------------------------------------------------------------

## 12. Kesimpulan Akhir

Implementasi Paket C Bab 7 Nomor 14 berhasil dilakukan pada proyek
Docker Bab 7.

Bukti praktik yang diperoleh:

1.  Container Prometheus, Node Exporter, cAdvisor, dan Grafana berjalan.
2.  Query `node_cpu_seconds_total` berhasil menampilkan metric Counter
    CPU.
3.  Query `rate(node_cpu_seconds_total[5m])` berhasil menampilkan laju
    perubahan Counter.
4.  Grafik kedua query berhasil ditampilkan dan dibandingkan.
5.  Query `rate(node_cpu_seconds_total[1s])` menghasilkan
    `Empty query result`, sesuai simulasi rentang sampel yang tidak
    mencukupi.

Kesimpulannya, Counter digunakan untuk mencatat akumulasi waktu CPU,
sedangkan `rate()` digunakan untuk menghitung rata-rata laju pertambahan
Counter. Hasil `rate()` dapat kosong jika sampel yang tersedia dalam
rentang query belum mencukupi.

**Catatan evidence:** Simpan screenshot terminal `docker compose ps -a`,
grafik Counter, grafik `rate()` lima menit, dan hasil kosong query
`[1s]` sebagai bukti demonstrasi praktik.
