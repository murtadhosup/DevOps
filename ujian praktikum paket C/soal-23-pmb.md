# Paket C, Skenario PMB, Soal 23: Recovery dan Transaksi yang Gagal

## Soal

**Demonstrasi:** Kembalikan mode ke `none` dan kirim transaksi baru. Tunjukkan bahwa transaksi baru menjadi `VERIFIED`, sementara transaksi insiden tetap `FAILED`. Jelaskan mengapa, lalu usulkan strategi retry terkontrol atau dead-letter queue.

**Pertanyaan lanjutan:** Apa risikonya jika transaksi `FAILED` diproses ulang otomatis tanpa idempotensi?

---

## A. Demonstrasi

### Langkah 1: Masuk ke proyek dan periksa stack

```bash
cd ~/docker-lab/bab-6/PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202707/pmb-devsecops-lab
set -a; source .env; set +a
docker compose up -d
docker compose ps
```

Semua service harus `Up` (yang punya healthcheck berstatus `healthy`).

### Langkah 2: Buat transaksi insiden

```bash
./scripts/demo-incident.sh
sleep 15
```

Hasil: `FAILED`, `attempt` 3, `VERIFY-TIMEOUT`.

### Langkah 3: Pulihkan dan kirim transaksi baru

```bash
./scripts/set-incident.sh none
./scripts/demo-normal.sh
sleep 15
```

Hasil: mode `none`, transaksi baru `VERIFIED`, `attempt` 1.

### Langkah 4: Bandingkan di database transaksi

```bash
Q="FROM registrations WHERE submitted_at > now() - interval '15 minutes'"
app() { docker compose exec -T app-db psql -P pager=off -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" "$@"; }

RID_GAGAL=$(app -tAc "SELECT request_id $Q AND status='FAILED' ORDER BY submitted_at DESC LIMIT 1;")
RID_BARU=$(app -tAc "SELECT request_id $Q AND status='VERIFIED' ORDER BY submitted_at DESC LIMIT 1;")
app -c "SELECT submitted_at, status, attempt, failure_code, request_id $Q ORDER BY submitted_at;"
```

Hasil lab (16 Desember 2026, waktu UTC):

| submitted_at | status | attempt | failure_code | request_id |
|---|---|---|---|---|
| 08:00:30 | `FAILED` | 3 | `VERIFY-TIMEOUT` | `REQ-a26f966847eb48adbf0240b71c55804f` |
| 08:02:01 | `VERIFIED` | 1 | | `REQ-721a730e4c30487287649412ab4898cf` |

Transaksi insiden tetap `FAILED` walau sudah pulih.

### Langkah 5: Buktikan dari centralized log

```bash
for RID in "$RID_GAGAL" "$RID_BARU"; do
  echo "== $RID"
  docker compose exec -T log-db psql -P pager=off -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
    -c "SELECT time, data->>'log' AS log FROM logs.fluentbit WHERE data::text ILIKE '%${RID:-KOSONG}%' ORDER BY time;"
done
```

**Transaksi insiden** (7 record):

| Waktu (UTC) | Service | Severity | Event |
|---|---|---|---|
| 08:00:30 | registration-api | INFO | `registration_submitted`, `http_request` |
| 08:00:31 | verification-worker | INFO | `verification_started` (mode `timeout`) |
| 08:00:31 | verification-worker | WARN | `verification_retry` attempt 1 |
| 08:00:32 | verification-worker | WARN | `verification_retry` attempt 2 |
| 08:00:33 | verification-worker | WARN | `verification_retry` attempt 3 |
| 08:00:34 | verification-worker | ERROR | `dependency_timeout` (`document-verifier`) |

**Transaksi baru** (4 record):

| Waktu (UTC) | Service | Severity | Event |
|---|---|---|---|
| 08:02:01 | registration-api | INFO | `registration_submitted`, `http_request` |
| 08:02:03 | verification-worker | INFO | `verification_started` (mode `none`) |
| 08:02:04 | verification-worker | INFO | `verification_completed` |

WIB = UTC + 7 jam.

---

## B. Penjelasan

### Mengapa transaksi insiden tetap `FAILED`?

Transaksi itu sudah menghabiskan 3 kali retry dan ditandai `FAILED`. Mengembalikan mode ke `none` hanya memulihkan dependency untuk pemrosesan berikutnya. Lab ini sengaja tidak memproses ulang transaksi `FAILED` secara otomatis (README, Skenario 2). Recovery dibuktikan dengan transaksi baru.

### Usulan retry terkontrol dengan dead-letter queue

Ini usulan, belum diterapkan di lab.

1. Transaksi yang gagal setelah 3 retry dimasukkan ke dead-letter queue beserta `request_id`, `error_code`, dan jumlah percobaan.
2. Operator memastikan `document-verifier` sudah pulih.
3. Operator menyetujui pemrosesan ulang, bertahap dan dalam jumlah kecil.
4. Retry diberi batas maksimum dan jeda yang makin panjang (backoff).
5. Status diubah hanya jika transaksi masih `FAILED`, sehingga dua proses tidak mengambil transaksi yang sama.
6. Kunci idempotensi (misalnya `public_id`) dikirim ke dependency.
7. Setiap retry dicatat di audit log. Jika tetap gagal, kembali ke dead-letter queue.

---

## C. Pertanyaan lanjutan: risiko retry otomatis tanpa idempotensi

### Implementasi: simulasi aman

Simulasi ini hanya memakai tabel sementara. Data transaksi asli dibaca, tidak diubah, dan aplikasi tidak disentuh.

```bash
cd ~/docker-lab/bab-6/PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202707/pmb-devsecops-lab
set -a; source .env; set +a
docker compose exec -T app-db psql -P pager=off -v ON_ERROR_STOP=1 -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" <<'SQL'
-- Semua tabel TEMP: hilang otomatis saat sesi selesai
CREATE TEMP TABLE sim AS
  SELECT public_id::text AS id, status::text AS status
  FROM registrations WHERE status='FAILED'
  ORDER BY submitted_at DESC LIMIT 1;

\echo '=== 1. TANPA idempotensi: retry jalan 2 kali ==='
CREATE TEMP TABLE notif_bebas (id text);
INSERT INTO notif_bebas SELECT id FROM sim;
INSERT INTO notif_bebas SELECT id FROM sim;
SELECT id, count(*) AS jumlah_diproses FROM notif_bebas GROUP BY id;

\echo '=== 2. DENGAN idempotensi: retry jalan 2 kali ==='
CREATE TEMP TABLE notif_aman (id text PRIMARY KEY);
INSERT INTO notif_aman SELECT id FROM sim ON CONFLICT (id) DO NOTHING;
INSERT INTO notif_aman SELECT id FROM sim ON CONFLICT (id) DO NOTHING;
SELECT id, count(*) AS jumlah_diproses FROM notif_aman GROUP BY id;

\echo '=== 3. Klaim bersyarat: hanya yang masih FAILED ==='
UPDATE sim SET status='RETRYING' WHERE status='FAILED';
UPDATE sim SET status='RETRYING' WHERE status='FAILED';

\echo '=== 4. Data asli tidak berubah ==='
SELECT r.status, r.attempt, r.failure_code FROM registrations r JOIN sim s ON r.public_id::text=s.id;
SQL
```

| Bagian | Hasil yang diharapkan | Arti |
|---|---|---|
| 1. Tanpa idempotensi | `jumlah_diproses` = 2 | Satu pendaftaran dikerjakan dua kali |
| 2. Dengan kunci unik | `INSERT 0 0` pada percobaan kedua, jumlah = 1 | Pengulangan ditolak |
| 3. Klaim bersyarat | `UPDATE 1` lalu `UPDATE 0` | Hanya satu proses yang berhasil mengambil transaksi |
| 4. Data asli | `FAILED`, 3, `VERIFY-TIMEOUT` | Evidence insiden tetap utuh |

Ini model dari risikonya, bukan perilaku worker yang sebenarnya.

### Risikonya

- Satu pendaftaran diproses lebih dari sekali, sehingga verifikasi atau notifikasi bisa ganda.
- Request yang timeout bisa saja sudah berhasil di sisi dependency, lalu dikerjakan lagi.
- Beberapa worker bisa memproses transaksi yang sama dan saling menimpa status.
- Retry massal dapat membebani dependency yang baru pulih (retry storm).
- Jejak audit menjadi sulit dibaca.

### Jawaban singkat untuk penguji

> Transaksi lama tetap gagal karena memang tidak diproses ulang otomatis. Kalau mau diproses lagi, saya pakai antrean transaksi gagal dengan persetujuan operator, batas retry, dan kunci idempotensi supaya satu pendaftaran tidak dikerjakan dua kali.

---

## Catatan

- Saat ujian, jalankan ulang Langkah 1-5 supaya evidence berasal dari sesi itu. `request_id` dan waktunya akan berbeda.
- Jelaskan dengan kata-kata sendiri.
