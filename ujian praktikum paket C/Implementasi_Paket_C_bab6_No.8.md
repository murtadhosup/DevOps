# Bab 6 No. 8 - Redaction dengan Nilai Canary

**Soal:** Tambahkan token sintetis (canary) ke salah satu generator, pasang filter redaction, lalu buktikan dengan query `ILIKE` bahwa nilai itu tidak sampai ke PostgreSQL.
**Pertanyaan lanjutan:** Selain PostgreSQL, ke mana lagi canary itu bisa bocor?

**Alur data:** `verification-worker` -> driver fluentd Docker -> Fluent Bit (input forward) -> filter Lua `redact` -> output PostgreSQL (`logs.fluentbit`)

Semua langkah dijalankan dari terminal, berurutan, tanpa edit manual. **Setiap blok perintah dijalankan hanya sekali**; jika terlanjur dua kali, kembalikan dari backup (lihat catatan di tiap langkah).

---

# BAGIAN A - Implementasi soal

## Langkah 1 - Masuk ke folder lab dan cek stack

```bash
cd ~/docker-lab/bab-6/PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202707/pmb-devsecops-lab
docker compose ps --all
```

**Hasil:** semua service `Up` (app-db, log-db, auth-service, registration-api, fluent-bit, verification-worker).
**Penjelasan:** memastikan stack sehat sebelum mengubah apa pun. Generator yang dipakai adalah `verification-worker`.

## Langkah 2 - Backup file yang akan diubah

Lakukan **sebelum** mengubah apa pun, supaya ada pembanding "sebelum".

```bash
cp app/worker.py app/worker.py.bak-soal8
cp fluent-bit/fluent-bit.conf fluent-bit/fluent-bit.conf.bak-soal8
cp compose.yaml compose.yaml.bak-soal8
ls app/*.bak-soal8 fluent-bit/*.bak-soal8 compose.yaml.bak-soal8
```

**Hasil:** tiga file `.bak-soal8` tampil.
**Penjelasan:** tiga file yang akan berubah: sumber canary (`worker.py`), aturan collector (`fluent-bit.conf`), dan mount ke container (`compose.yaml`).

## Langkah 3 - Tambahkan canary ke generator (`app/worker.py`)

Cari dulu baris tempat canary akan disisipkan:

```bash
grep -n "worker_started" app/worker.py
```

**Hasil:** tepat **satu** baris, yaitu `emit_event(SERVICE, "INFO", "worker_started", poll_seconds=poll_seconds)` di dalam `main()`.

Siapkan blok canary, lalu sisipkan tepat setelah baris itu:

```bash
cat > /tmp/canary.txt <<'EOF'

    emit_event(
        SERVICE,
        "INFO",
        "canary_redaction_test",
        canary_marker="CANARY-RAF-TEST-2026-001",
    )
EOF
sed -i '/"worker_started"/r /tmp/canary.txt' app/worker.py
grep -c "canary_redaction_test" app/worker.py
grep -n -B1 -A6 "canary_redaction_test" app/worker.py
```

**Hasil:** `grep -c` menampilkan **1**, dan blok `emit_event(... canary_marker="CANARY-RAF-TEST-2026-001" ...)` tampil di dalam `main()`, sebelum `while running:`.
**Penjelasan:** `emit_event` mencetak satu baris log JSON. Field `canary_marker` berisi token palsu yang menjadi target pengujian. Event ini dikirim sekali setiap worker start.
**Catatan:** jika `grep -c` menampilkan 2, blok terduplikat (canary terkirim dobel). Kembalikan dengan `cp app/worker.py.bak-soal8 app/worker.py`, pastikan `grep -c` bernilai 0, lalu ulangi langkah ini sekali saja.

## Langkah 4 - Buat filter redaksi (`fluent-bit/redact.lua`)

```bash
cat > fluent-bit/redact.lua <<'EOF'
-- Ganti nilai berpola CANARY-xxxx di semua field string record
function redact(tag, timestamp, record)
  local changed = false
  for k, v in pairs(record) do
    if type(v) == "string" then
      local nv, n = string.gsub(v, "CANARY%-[%w%-]+", "[REDACTED]")
      if n > 0 then
        record[k] = nv
        changed = true
      end
    end
  end
  if changed then return 1, timestamp, record end
  return 0, timestamp, record
end
EOF
cat fluent-bit/redact.lua
```

**Hasil:** isi script tampil.
**Penjelasan:** record dari driver fluentd berisi JSON aplikasi sebagai satu string di field `log`, jadi redaksi memakai `gsub` pada substring dengan pola `CANARY-...`. Return `1` berarti record diubah, `0` berarti dibiarkan.

## Langkah 5 - Pasang filter di Fluent Bit (`fluent-bit/fluent-bit.conf`)

Sisipkan blok `[FILTER]` tepat sebelum `[OUTPUT]` pertama:

```bash
cat > /tmp/filter.txt <<'EOF'
[FILTER]
    Name    lua
    Match   pmb.*
    script  /fluent-bit/etc/redact.lua
    call    redact

EOF
awk 'FNR==NR{f=f $0 "\n"; next} /^\[OUTPUT\]/ && !d {printf "%s", f; d=1} {print}' \
  /tmp/filter.txt fluent-bit/fluent-bit.conf > /tmp/fb.conf
cp /tmp/fb.conf fluent-bit/fluent-bit.conf
grep -c "^\[FILTER\]" fluent-bit/fluent-bit.conf
grep -n -B1 -A5 "FILTER" fluent-bit/fluent-bit.conf
```

**Hasil:** `grep -c` menampilkan **1**, dan blok `[FILTER] Name lua ... call redact` berada setelah `[INPUT]` dan sebelum `[OUTPUT]`.
**Penjelasan:** urutan penting: filter harus ada sebelum output agar data disensor lebih dulu sebelum ditulis ke PostgreSQL. `Match pmb.*` mencakup semua container dengan tag `pmb.`.
**Catatan:** jika hasilnya 2, kembalikan dengan `cp fluent-bit/fluent-bit.conf.bak-soal8 fluent-bit/fluent-bit.conf` lalu ulangi langkah ini sekali saja.

## Langkah 6 - Mount script ke container Fluent Bit (`compose.yaml`)

```bash
sed -i '\|./fluent-bit/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro|a\      - ./fluent-bit/redact.lua:/fluent-bit/etc/redact.lua:ro' compose.yaml
grep -n "redact.lua" compose.yaml
```

**Hasil:** tepat satu baris `- ./fluent-bit/redact.lua:/fluent-bit/etc/redact.lua:ro` di bawah mount `fluent-bit.conf`.
**Penjelasan:** tanpa mount, Fluent Bit tidak menemukan `redact.lua`. Mount `:ro` karena script hanya dibaca.
**Catatan:** jika baris muncul dua kali, kembalikan dengan `cp compose.yaml.bak-soal8 compose.yaml` lalu ulangi langkah ini sekali saja.

## Langkah 7 - Cek semua perubahan dibanding backup

```bash
diff app/worker.py.bak-soal8 app/worker.py
diff fluent-bit/fluent-bit.conf.bak-soal8 fluent-bit/fluent-bit.conf
diff compose.yaml.bak-soal8 compose.yaml
```

**Hasil (nomor baris bisa sedikit berbeda):**

```
> (blok emit_event canary: 6 baris + 1 baris kosong)
> [FILTER]
>     Name    lua
>     Match   pmb.*
>     script  /fluent-bit/etc/redact.lua
>     call    redact
>
>       - ./fluent-bit/redact.lua:/fluent-bit/etc/redact.lua:ro
```

**Penjelasan:** tepat tiga perubahan kecil: sumber canary, aturan redaksi, dan penyambung ke container.

## Langkah 8 - Terapkan perubahan

```bash
docker compose up -d --build verification-worker
docker compose up -d --force-recreate fluent-bit
docker compose up -d --force-recreate verification-worker
sleep 10
docker compose ps
```

**Hasil:** Fluent Bit `Started`, `verification-worker` `Up`.
**Penjelasan:** `worker.py` dibakar ke image, jadi perlu `--build`. Fluent Bit dibuat ulang agar config dan mount terbaca. Worker dibuat ulang terakhir (setelah Fluent Bit siap) karena event canary hanya dikirim saat worker start.
**Catatan:** `--build` dan `--force-recreate` sama-sama membuat container worker baru, sehingga Fluent Bit bisa menerima **dua** event canary (dari dua container berbeda). Log container pertama hilang saat dibuat ulang, jadi langkah 9 hanya menampilkan satu baris.

## Langkah 9 - Bukti 1: canary mentah ada di sumber

```bash
docker compose logs --no-log-prefix verification-worker | grep canary_marker | tail -2
```

**Hasil:**

```
{"timestamp":"2026-12-15T07:37:00.819Z","service":"verification-worker","severity":"INFO","event":"canary_redaction_test","request_id":"REQ-be01c8fd9c07420bb734a617aab9768f","canary_marker":"CANARY-RAF-TEST-2026-001"}
```

**Penjelasan:** generator memang menghasilkan token asli, tepat satu baris per start worker (bukan dobel). Ini bukti bahwa tes valid.

## Langkah 10 - Bukti 2: Fluent Bit sudah menyensor

```bash
docker compose logs --tail 100 fluent-bit | grep -i canary
```

**Hasil:**

```
fluent-bit-1  | {"date":1797320212.0,"log":"{\"timestamp\":\"2026-12-15T07:36:52.689Z\",...,\"request_id\":\"REQ-2c64a4134c24488db7290892b4e790db\",\"canary_marker\":\"[REDACTED]\"}", ... "container_id":"55cb8f04..."}
fluent-bit-1  | {"date":1797320220.0,"log":"{\"timestamp\":\"2026-12-15T07:37:00.819Z\",...,\"request_id\":\"REQ-be01c8fd9c07420bb734a617aab9768f\",\"canary_marker\":\"[REDACTED]\"}", ... "container_id":"9d06cc80..."}
```

**Penjelasan:** event `07:37:00` dengan `request_id` `REQ-be01c8fd...` sama dengan langkah 9, tetapi `canary_marker` sudah `[REDACTED]`. Redaksi terjadi di dalam Fluent Bit. Ada dua event karena dua container worker (lihat `container_id` yang berbeda), seperti dijelaskan di catatan langkah 8.

## Langkah 11 - Bukti 3: PostgreSQL tidak menyimpan token

```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"' <<'SQL'
SELECT count(*) AS canary_mentah FROM logs.fluentbit WHERE data::text ILIKE '%CANARY-RAF-TEST-2026-001%';
SELECT count(*) AS event_masuk   FROM logs.fluentbit WHERE data::text ILIKE '%canary_redaction_test%';
SELECT time, left(data->>'log', 220) AS log FROM logs.fluentbit
WHERE data::text ILIKE '%canary_redaction_test%' ORDER BY time DESC LIMIT 3;
SQL
```

**Hasil:**

```
 canary_mentah
---------------
             0

 event_masuk
-------------
           8

 2026-12-15 07:37:00 | {... "event":"canary_redaction_test", ... "request_id":"REQ-be01c8fd...", "canary_marker":"[REDACTED]"}
 2026-12-15 07:36:52 | {... "request_id":"REQ-2c64a413...", "canary_marker":"[REDACTED]"}
 2026-12-15 07:33:14 | {... "request_id":"REQ-04985252...", "canary_marker":"[REDACTED]"}
```

**Penjelasan:**
- `canary_mentah = 0`: token tidak ada di database.
- `event_masuk = 8` (kontrol positif): event tetap tersimpan, jadi angka 0 bukan karena log hilang. Angka ini mencakup semua run percobaan sebelumnya.
- Isi record menunjukkan nilai sudah diganti `[REDACTED]`, termasuk event `07:37:00` yang sama dengan langkah 9 dan 10.
- Query memakai token lengkap, bukan `%canary%`, karena kata `canary` juga ada di nama event dan nama field yang memang tidak disensor.

---

# BAGIAN B - Implementasi pertanyaan lanjutan

**Pertanyaan:** Selain PostgreSQL, ke mana lagi canary itu bisa bocor?

**Pendekatan:** tiap kemungkinan jalur dibuktikan dengan perintah di lab. Jalur yang ditemukan berisi canary mentah = bocor, yang kosong = aman.

## Langkah 12a - Log lokal Docker di host

```bash
docker compose logs --no-log-prefix verification-worker | grep -c CANARY-RAF
```

**Hasil:** `1`
**Artinya: BOCOR.** Driver fluentd tetap menyimpan salinan lokal, sehingga canary mentah bisa dibaca siapa pun yang punya akses Docker di host.

## Langkah 12b - Source code dan image

```bash
grep -n "CANARY-RAF" app/worker.py
docker run --rm --entrypoint grep pmb-lab-verification-worker -n "CANARY-RAF" /app/worker.py
```

**Hasil:**

```
135:        canary_marker="CANARY-RAF-TEST-2026-001",
135:        canary_marker="CANARY-RAF-TEST-2026-001",
```

Baris pertama dari `app/worker.py` di host, baris kedua dari `/app/worker.py` di dalam image. Nomornya sama (135).
**Artinya: BOCOR di sumber.** Token hardcoded ikut tersimpan di source code, git history, dan setiap image yang dibangun dari kode itu.

## Langkah 12c - Buffer disk Fluent Bit

```bash
docker run --rm -v pmb-lab_fluent-bit-buffer:/b alpine grep -rl "CANARY-RAF" /b; echo "exit=$?"
```

**Hasil:** output kosong, `exit=1` *(grep tidak menemukan file yang cocok)*
**Artinya: AMAN.** Filter berjalan sebelum chunk disimpan ke buffer, jadi buffer hanya berisi nilai yang sudah disensor.

## Langkah 12d - Seluruh kolom tabel log (bukan hanya `data`)

```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"' <<'SQL'
SELECT count(*) AS canary_di_semua_kolom
FROM logs.fluentbit f WHERE f::text ILIKE '%CANARY-RAF-TEST-2026-001%';
SQL
```

**Hasil:**

```
 canary_di_semua_kolom
-----------------------
                     0
```

**Artinya: AMAN.** Tidak ada canary di kolom mana pun, bukan hanya di kolom `data`.

## Langkah 12e - Log server PostgreSQL

```bash
docker compose logs --no-log-prefix log-db | grep -c "CANARY-RAF"
```

**Hasil:** `0`
**Artinya: AMAN.** Canary tidak muncul di log server database.

## Jalur lain (dijelaskan, tidak diuji di lab ini)

- **Jalur sebelum filter:** dari container ke Fluent Bit (port 24224) data masih mentah dan tanpa enkripsi.
- **Tag di luar `pmb.*`:** filter hanya `Match pmb.*`, log dengan tag lain tidak disensor.
- **Output atau backup tambahan:** output baru yang dipasang sebelum filter, atau dump database yang dibuat sebelum redaksi.

**Keterbatasan metode:** pola `[%w%-]+` tidak mencakup `_` atau `.`, jadi token seperti `CANARY-AB_12` hanya sebagian disensor.

---

## Kesimpulan

| Pemeriksaan | Hasil |
|---|---|
| Canary di sumber (worker) | mentah, satu baris per start |
| Canary setelah Fluent Bit | `[REDACTED]` |
| Token mentah di PostgreSQL | 0 baris |
| Event tetap tersimpan | 8 baris (semua run) |
| Bocor: log lokal Docker host | ya |
| Bocor: source code dan image | ya |
| Aman: buffer Fluent Bit, semua kolom tabel, log server DB | ya |

Canary berhasil ditahan sebelum masuk ke PostgreSQL. Nilai mentah masih tersisa di log lokal Docker host dan di sumbernya, jadi redaksi di collector adalah lapisan kedua, sedangkan pencegahan utama adalah tidak menulis secret ke log dan tidak menanamnya di kode.
