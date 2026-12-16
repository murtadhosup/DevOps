# Paket C, Bab 7, Soal 18: Provisioning dan Akses Grafana

## Soal

**Demonstrasi:** Tunjukkan `grafana/provisioning/datasources/datasources.yml` dan `provider.yml`, lalu coba edit sebuah panel lewat UI. Jelaskan hasilnya dan pengaturan akses Grafana.

**Pertanyaan lanjutan:** Panel menampilkan `No data` padahal query yang sama jalan di Prometheus. Apa urutan diagnosis Anda?

---

## A. Demonstrasi (Langkah 1-5)

### Langkah 1: Masuk ke direktori dan nyalakan stack

```bash
cd ~/docker-lab/bab-7
docker compose up -d
docker compose ps
curl --retry 12 --retry-delay 5 --retry-all-errors -fsS http://127.0.0.1:3000/api/health
```

Hasil: 4 container `Up` (grafana, prometheus, node-exporter, cadvisor) dan health `"database": "ok"` (Grafana 13.3.0).

`Connection reset by peer` sesaat setelah start berarti Grafana belum siap. Tunggu lalu ulangi.

### Langkah 2: Tunjukkan file provisioning

```bash
find grafana -type f | sort
cat grafana/provisioning/datasources/datasources.yml
cat grafana/provisioning/dashboards/provider.yml
grep -nE '"(title|uid)"' grafana/dashboards/cpu-host.json
```

| Pengaturan | Arti |
|---|---|
| `url: http://prometheus:9090` | Alamat Prometheus lewat nama service di network Docker |
| `access: proxy` | Server Grafana yang menghubungi Prometheus, bukan browser |
| `uid: prometheus` | Cocok dengan datasource yang dirujuk `cpu-host.json` |
| `editable: false` | Datasource tidak bisa diubah dari UI |
| `allowUiUpdates: false` | Dashboard provisioning tidak bisa disimpan dari UI |
| `disableDeletion: true` | Dashboard tidak ikut terhapus walau file JSON dihapus |
| `updateIntervalSeconds: 30` | File diperiksa ulang tiap 30 detik |

### Langkah 3: Coba edit panel

1. Buka dashboard **CPU Host (provisioned)** di `http://127.0.0.1:3000/d/cpu-host` dan login.
2. Pada panel `CPU host %`, klik **⋮ → Edit**, ubah judulnya.
3. Klik **Save**.

Hasil: muncul keterangan bahwa dashboard tidak bisa disimpan dari UI karena berasal dari provisioning.

4. Tutup dialog, **Discard**, lalu refresh. Judul kembali `CPU host %`.

Perubahan permanen dilakukan di `grafana/dashboards/cpu-host.json`.

**Pembanding:** "Dashboard Bab 7" bisa disimpan dari UI, karena bukan dashboard dari `cpu-host.json`.

### Langkah 4: Datasource

Buka **Connections → Data sources**.

| Datasource | Tombol | Arti |
|---|---|---|
| `Prometheus` (default) | **Test** | Hasil provisioning, terkunci |
| `prometheus` | **Save & test** | Bukan hasil provisioning, bisa diubah |

Klik **Test** pada yang default untuk membuktikan Grafana bisa menjangkau Prometheus.

### Langkah 5: Pengaturan akses

```bash
docker compose config grafana | grep -nE 'GF_|ports|host_ip|published|target' | sed -E 's/(PASSWORD:).*/\1 ****/'
docker compose ps
```

- Tidak ada variabel `GF_`, jadi berlaku default: login wajib, akses anonim mati, pendaftaran mandiri mati, akun awal `admin`/`admin` (password bisa saja sudah diganti).
- Port `3000` terbuka di semua interface (`0.0.0.0` dan `[::]`). Prometheus `9090` dan cAdvisor `8081` juga.
- node-exporter `9100` tidak dipublikasikan ke host.

**Saran perbaikan:** ganti password default dan batasi port menjadi `"127.0.0.1:3000:3000"`. Pembatasan ini memutus akses dari browser di luar VM.

---

## B. Pertanyaan lanjutan: panel `No data` (Langkah 6-11)

Semua langkah UI di bagian ini memakai dashboard **CPU Host (provisioned)**, panel **`CPU host %`**, bukan "Dashboard Bab 7".

### Langkah 6: Munculkan `No data`

1. Buka `http://127.0.0.1:3000/d/cpu-host`.
2. Klik pemilih waktu (kanan atas).
3. Isi **From** `2026-10-01 00:00:00` dan **To** `2026-10-02 00:00:00`, lalu **Apply time range**.

Hasil yang diharapkan: panel menampilkan `No data`.

### Langkah 7: Buktikan query jalan di Prometheus

```bash
cd ~/docker-lab/bab-7
grep -n '"expr"' grafana/dashboards/cpu-host.json
curl -fsS --get http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100'
```

Samakan query `curl` dengan isi `expr`. Hasil yang diharapkan: `"status":"success"` dan `result` tidak kosong.

### Langkah 8: Periksa rentang waktu dan Query Inspector

1. Rentang panel adalah Oktober, sedangkan `curl` melihat waktu sekarang.
2. Edit panel, klik **Query inspector**, lalu **Refresh**. Lihat `from` dan `to` yang dikirim, serta responsnya.

### Langkah 9: Periksa datasource, variabel, dan interval

1. Pastikan datasource panel benar. Uji jangkauannya dari container Grafana:

```bash
docker compose exec grafana wget -qO- http://prometheus:9090/-/healthy
```

2. Periksa variabel (tidak ada output berarti tidak memakai variabel):

```bash
grep -n -A5 '"templating"' grafana/dashboards/cpu-host.json
```

3. Rentang `[5m]` harus memuat minimal dua sampel:

```bash
grep -rn 'scrape_interval' --include='*.yml' .
```

### Langkah 10: Periksa opsi panel dan log

Periksa transformations, format, dan tipe query (instant/range), lalu log:

```bash
docker compose logs --tail 100 grafana | grep -iE 'level=(error|warn)'
```

### Langkah 11: Perbaiki dan verifikasi

Keluar dari mode edit dengan **Discard** atau **Back**, lalu kembalikan rentang ke **Last 15 minutes**. Grafik seharusnya muncul lagi.

**Kesimpulan simulasi:** penyebabnya rentang waktu, bukan query atau datasource.

### Jawaban singkat untuk penguji

> Saya pastikan dulu query-nya jalan di Prometheus, lalu cek rentang waktu panel. Setelah itu saya buka Query Inspector, lalu cek datasource, variabel, interval, opsi panel, dan terakhir log Grafana.

---

## Catatan

- Ambil evidence langsung dari lab saat sesi ujian.
- Jelaskan dengan kata-kata sendiri.
