# README Proyek UAS Sistem Operasi – Kelompok 5

**Judul:** Analisis Kinerja dan Keamanan Aplikasi Layanan Publik pada SO Android  
**Program Studi:** Informatika, Universitas Sebelas April  
**Kelas:** B  
**Tahap:** Ujian Akhir Semester (UAS)

## Gambaran Proyek

Proyek ini menggabungkan backend layanan publik pada VM Ubuntu Server dengan Docker, Nginx, database SQLite, dan Android Emulator. Pengujian dilakukan untuk melihat integrasi layanan, kinerja API, penggunaan memori dan baterai, pemulihan database, serta keamanan sistem.

README ini berisi perintah praktik dan penjelasan hasil pada bagian 3.6, 4.2, 4.3, dan 4.4. Penjelasannya dibuat mengikuti laporan UAS Kelompok 5.

> Jalankan perintah sesuai VM dan direktori kerja yang digunakan. Untuk bagian 4.3, jalankan perintah dalam sesi terminal yang sama karena menggunakan variabel `$HASIL`.

---

## 3.6 Bukti Integrasi Awal

Bagian ini menunjukkan bahwa backend layanan publik berhasil dijalankan pada VM Ubuntu Server dengan hostname `srv-mobile-250660121065`. Bukti yang ditampilkan meliputi status container, batas sumber daya, jaringan Docker, konfigurasi Nginx, API, database, dan namespace.

### 3.6.1 Deploy awal dan pemeriksaan layanan (Gambar 3.1)

```bash
cd ~/proyek-uas-so

hostname && date && docker compose ps && curl -s http://localhost:8080 && echo "" && docker stats --no-stream
```

Perintah ini digunakan untuk memeriksa hostname, waktu, status container, respons layanan pada port `8080`, dan penggunaan sumber daya container. Hasilnya menunjukkan container layanan publik berjalan dan dapat diakses melalui host.

### 3.6.2 Pemeriksaan batas sumber daya dan jaringan (Gambar 3.2)

```bash
docker inspect srv-layanan-publik --format 'CPU Quota: {{.HostConfig.CpuQuota}} | Memory Limit: {{.HostConfig.Memory}} bytes | Network: {{range $k, $v := .NetworkSettings.Networks}}{{$k}}{{end}}'

docker volume ls

docker network ls | grep proyek-uas-so
```

Pemeriksaan ini digunakan untuk melihat batas CPU dan memori, volume Docker, serta jaringan yang digunakan. Sesuai rancangan pada laporan, container menggunakan batas 0,50 CPU dan memori 256 MB serta terhubung melalui jaringan bridge `proyek-uas-so_jaringan-layanan`.

### 3.6.3 Konfigurasi dan pengujian Nginx (Gambar 3.3)

```bash
mkdir -p ~/proyek-uas-so/config

cat << 'EOF' > ~/proyek-uas-so/config/default.conf
server {
    listen 80;
    server_name localhost;
    server_tokens off;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}
EOF

docker compose restart

curl -I http://localhost:8080

curl -I http://localhost:8080
```

Pada tahap ini dibuat konfigurasi Nginx yang menyembunyikan versi server dan menambahkan tiga header keamanan. Setelah konfigurasi diterapkan, container direstart dan diuji. Percobaan pertama terputus saat container sedang restart, sedangkan pengujian berikutnya berhasil memberikan respons `HTTP/1.1 200 OK`.

### 3.6.4 Pemeriksaan statistik container (Gambar 3.4)

```bash
hostname && date && docker compose ps && docker stats --no-stream
```

Statistik menunjukkan dua container yang digunakan, yaitu `srv-backend-api` dan `srv-layanan-publik`. Perintah `docker stats` digunakan untuk melihat penggunaan CPU, memori, jaringan, blok I/O, dan jumlah proses. Backend API menggunakan port `5000`, sedangkan layanan Nginx menggunakan port `8080`.

### 3.6.5 Pemeriksaan database SQLite dan pengujian API antrean (Gambar 3.5)

```bash
echo "=== 1. CEK FILE DATABASE SQLITE ==="
ls -lh ~/proyek-uas-so/backend/data/layanan.db

echo "=== 2. UJI POST (TAMBAH DATA) ==="
curl -s -X POST http://localhost:5000/api/antrean \
  -H 'Content-Type: application/json' \
  -d '{"id_warga":"W00350","kode_layanan":"KTP"}'

echo ""

echo "=== 3. UJI GET (BACA DATA ANTREAN) ==="
curl -s http://localhost:5000/api/antrean | head -n 20
```

Bagian ini memeriksa file database `layanan.db`, lalu menguji API antrean dengan metode `POST` untuk menambahkan data dan `GET` untuk membaca data. Respons yang ditampilkan menjadi bukti bahwa API dapat menerima dan menampilkan data antrean.

### 3.6.6 Pemeriksaan namespace container backend (Gambar 3.6)

```bash
PID=$(docker inspect srv-backend-api --format '{{.State.Pid}}')
echo "PID container srv-backend-api: $PID"

sudo ls -l /proc/$PID/ns | grep -E 'pid|mnt|net|uts'
```

Pemeriksaan dilakukan pada container `srv-backend-api` untuk melihat namespace proses, mount, jaringan, dan hostname. PID container yang terlihat pada screenshot adalah `3804`. Hasil ini menunjukkan bahwa container memiliki pemisahan lingkungan melalui namespace Linux.

### 3.6.7 Pemeriksaan akhir konfigurasi container dan jaringan (Gambar 3.7)

```bash
docker inspect srv-backend-api --format 'CPU Quota: {{.HostConfig.CpuQuota}} | Memory Limit: {{.HostConfig.Memory}} bytes | Network: {{range $k, $v := .NetworkSettings.Networks}}{{$k}}{{end}}'

docker network ls | grep proyek-uas-so
```

Pemeriksaan ini menampilkan kembali batas CPU, memori, dan jaringan pada container `srv-backend-api`. Jaringan yang digunakan adalah jaringan bridge milik proyek. Bukti ini melengkapi hasil pemeriksaan integrasi sebelumnya.

**Ringkasan 3.6:** backend dan layanan publik berhasil dijalankan. Nginx dapat merespons permintaan, API antrean dapat diuji, dan konfigurasi sumber daya serta jaringan Docker dapat diperiksa.

---

## 4.2 Uji Kinerja dan Memori (Kepingan #8 dan #9)

Pengujian dilakukan pada dua kondisi, yaitu baseline dengan delay 20 ms dan setelah optimasi dengan delay 0 ms. Latensi API diuji menggunakan ApacheBench dengan 100 permintaan dan 100 koneksi bersamaan. Penggunaan memori dan baterai Android diperiksa melalui ADB. Setiap pengujian dilakukan tiga kali.

### 4.2.1 Persiapan dan pemeriksaan lingkungan pengujian (Gambar 4.1.1)

```bash
mkdir -p ~/Praktik_UAS_SO_B_Kelompok5
cd ~/Praktik_UAS_SO_B_Kelompok5

hostname
date

adb -H 10.0.2.2 -P 5037 devices

sudo systemctl is-active nginx layanan-api

curl -i http://localhost/api/status
```

Pemeriksaan awal meliputi hostname, waktu VM, koneksi Android Emulator, status layanan `nginx` dan `layanan-api`, serta respons API. Pada screenshot, emulator terdeteksi, kedua layanan berstatus `active`, dan API memberikan respons `HTTP/1.1 200 OK`.

### 4.2.2 Pengujian latensi API baseline (Gambar 4.1.2–4.1.4)

```bash
ab -l -n 100 -c 100 http://localhost/api/status
ab -l -n 100 -c 100 http://localhost/api/status
ab -l -n 100 -c 100 http://localhost/api/status
```

Pengujian baseline dilakukan tiga kali. Hasilnya dicatat berdasarkan nilai mean dan P95 pada laporan.

| Percobaan | Mean latensi | P95 |
|---|---:|---:|
| Baseline 1 | 9.942 ms | 60.614 ms |
| Baseline 2 | 7.262 ms | 33.843 ms |
| Baseline 3 | 4.699 ms | 18.616 ms |
| **Rata-rata** | **7.301 ms** | **37.691 ms** |

### 4.2.3 Pengujian penggunaan memori PSS baseline (Gambar 4.1.5)

```bash
adb -H 10.0.2.2 -P 5037 shell dumpsys meminfo "$PID" | grep -A 15 "App Summary"
adb -H 10.0.2.2 -P 5037 shell dumpsys meminfo "$PID" | grep -A 15 "App Summary"
adb -H 10.0.2.2 -P 5037 shell dumpsys meminfo "$PID" | grep -A 15 "App Summary"
```

Penggunaan memori diperiksa melalui nilai `TOTAL PSS` dan `TOTAL SWAP`. Hasil tiga pengukuran baseline adalah:

| Percobaan | TOTAL PSS | TOTAL SWAP |
|---|---:|---:|
| Baseline 1 | 183.889 KB | 0 KB |
| Baseline 2 | 183.885 KB | 0 KB |
| Baseline 3 | 184.229 KB | 0 KB |
| **Rata-rata** | **184.001 KB** | **0 KB** |

### 4.2.4 Pengujian latensi API setelah optimasi (Gambar 4.1.6–4.1.8)

```bash
ab -l -n 100 -c 100 http://localhost/api/status
ab -l -n 100 -c 100 http://localhost/api/status
ab -l -n 100 -c 100 http://localhost/api/status
```

Pengujian setelah optimasi juga dilakukan tiga kali. Hasilnya adalah:

| Percobaan | Mean latensi | P95 | Keterangan |
|---|---:|---:|---|
| Optimasi 1 | 8.766 ms | 29.646 ms | – |
| Optimasi 2 | 20.836 ms | 61.168 ms | Terdapat 21 respons Non-2xx |
| Optimasi 3 | 6.320 ms | 22.767 ms | – |
| **Rata-rata** | **11.974 ms** | **37.860,33 ms** | – |

Pada percobaan kedua terdapat 21 respons `Non-2xx`, walaupun `Failed requests` bernilai 0. Hasil ini perlu diperhatikan saat mengevaluasi optimasi.

### 4.2.5 Pengujian penggunaan memori PSS setelah optimasi (Gambar 4.1.9)

```bash
adb -H 10.0.2.2 -P 5037 shell dumpsys meminfo -s "$PID" | grep -A 15 "App Summary"
adb -H 10.0.2.2 -P 5037 shell dumpsys meminfo -s "$PID" | grep -A 15 "App Summary"
adb -H 10.0.2.2 -P 5037 shell dumpsys meminfo -s "$PID" | grep -A 15 "App Summary"
```

Hasil pengukuran memori setelah optimasi adalah:

| Percobaan | TOTAL PSS | TOTAL SWAP |
|---|---:|---:|
| Optimasi 1 | 167.860 KB | 0 KB |
| Optimasi 2 | 168.034 KB | 0 KB |
| Optimasi 3 | 167.998 KB | 0 KB |
| **Rata-rata** | **167.964 KB** | **0 KB** |

### 4.2.6 Pengujian penggunaan baterai baseline (Gambar 4.2.1–4.2.3)

```bash
# Percobaan 1
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats --reset
sleep 60
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats | grep -A 12 "Estimated power use"

# Percobaan 2
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats --reset
sleep 60
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats | grep -A 12 "Estimated power use"

# Percobaan 3
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats --reset
sleep 60
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats | grep -A 12 "Estimated power use"
```

Pengujian baterai baseline dilakukan selama 60 detik untuk setiap percobaan. Hasil pada ketiga screenshot menunjukkan `computed drain` dan `actual drain` sebesar `0 mAh`.

### 4.2.7 Pengujian penggunaan baterai setelah optimasi (Gambar 4.2.4–4.2.6)

```bash
# Percobaan 1
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats --reset
sleep 60
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats | grep -A 12 "Estimated power use"

# Percobaan 2
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats --reset
sleep 60
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats | grep -A 12 "Estimated power use"

# Percobaan 3
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats --reset
sleep 60
adb -H 10.0.2.2 -P 5037 shell dumpsys batterystats | grep -A 12 "Estimated power use"
```

Pengujian setelah optimasi juga dilakukan selama 60 detik untuk setiap percobaan. Hasilnya sama, yaitu `computed drain` dan `actual drain` tercatat sebesar `0 mAh`.

### 4.2.8 Ringkasan hasil pengujian

| Metrik | Baseline (rata-rata 3x) | Setelah optimasi (rata-rata 3x) | Perubahan |
|---|---:|---:|---:|
| Mean latensi | 7.301 ms | 11.974 ms | Naik 64,00% |
| P95 latensi | 37.691 ms | 37.860,33 ms | Naik 0,45% |
| PSS memori | 184.001 KB | 167.964 KB | Turun 8,72% |
| Computed battery drain | 0 mAh | 0 mAh | Tetap |
| Actual battery drain | 0 mAh | 0 mAh | Tetap |

**Kesimpulan 4.2:** optimasi belum meningkatkan kinerja API karena mean latensi dan P95 justru meningkat. Namun, rata-rata penggunaan memori PSS turun 8,72%. Penghematan baterai belum dapat dibuktikan karena hasil pengukuran pada kondisi baseline dan setelah optimasi sama-sama 0 mAh.

**Bukti laporan:** Gambar 4.1.1–4.1.9, Gambar 4.2.1–4.2.6, dan Tabel 4.2.1.

---

## 4.3 Uji Pemulihan (Kepingan #10)

Pengujian ini dilakukan untuk memastikan database SQLite dapat dipulihkan ketika file database tidak tersedia di lokasi asal. Tahapannya meliputi persiapan, backup, pemeriksaan integritas, simulasi kerusakan, pemulihan, verifikasi checksum, dan perhitungan RTO serta RPO.

### 4.3.1 Persiapan Direktori Kerja dan Identifikasi Lingkungan Pengujian (Gambar 4.3.1)

```bash
mkdir -p ~/Praktik_UAS_SO_B_Kelompok5
cd ~/Praktik_UAS_SO_B_Kelompok5

hostname
date

adb -H 10.0.2.2 -P 5037 devices

sudo systemctl is-active nginx layanan-api

curl -i http://localhost/api/status
```

Tahap awal dilakukan dengan membuat direktori kerja dan memeriksa hostname serta waktu VM. Pengujian menggunakan VM dengan hostname `srv-mobile-250660121033`.

### 4.3.2 Proses Backup Database dan Pemeriksaan Integritas Sebelum Kerusakan (Gambar 4.3.2)

```bash
HASIL=$(mktemp -d "$PWD/pemulihan-XXXXXX")

sudo ls -lh /opt/layanan-publik/data/layanan.db

sudo systemctl stop layanan-api

sudo cp -a /opt/layanan-publik/data/layanan.db "$HASIL/layanan.db"

date +%s%N > "$HASIL/waktu-backup.txt"

sudo sqlite3 -readonly "$HASIL/layanan.db" "PRAGMA integrity_check;"

sudo systemctl start layanan-api

curl -fsS http://localhost/api/status

curl -fsS "http://localhost/api/warga?id=W00001"

hostname
date
pwd
```

Database `layanan.db` disalin ke direktori backup sementara. Waktu backup dicatat, lalu integritas database diperiksa menggunakan `PRAGMA integrity_check`. Hasil pemeriksaan menunjukkan `ok`. Setelah itu, layanan dijalankan kembali dan endpoint status serta data warga diuji.

### 4.3.3 Simulasi Kerusakan dengan Menghapus Database dari Lokasi Asal (Gambar 4.3.3)

```bash
sudo ls /opt/layanan-publik/data/layanan.db*

date +%s%N > "$HASIL/waktu-rusak.txt"

sudo systemctl stop layanan-api

sudo mv /opt/layanan-publik/data/layanan.db "$HASIL/database-rusak.db"

sudo ls -lh /opt/layanan-publik/data/layanan.db

hostname && date
```

Simulasi dilakukan dengan mencatat waktu kerusakan, menghentikan layanan API, lalu memindahkan database dari lokasi asal. Setelah dipindahkan, file `layanan.db` tidak ditemukan lagi di direktori asal. Langkah ini digunakan untuk menggambarkan kondisi ketika database tidak tersedia.

### 4.3.4 Pemulihan Database, Verifikasi Checksum, dan Pengujian Layanan (Gambar 4.3.4)

```bash
sudo cp -a "$HASIL/layanan.db" /opt/layanan-publik/data/layanan.db

sudo ls -lh /opt/layanan-publik/data/layanan.db

sudo sha256sum "$HASIL/layanan.db" /opt/layanan-publik/data/layanan.db

sudo cmp "$HASIL/layanan.db" /opt/layanan-publik/data/layanan.db

sudo systemctl start layanan-api

curl -fsS --retry 10 --retry-connrefused http://localhost/api/status && date +%s%N > "$HASIL/waktu-pulih.txt"

curl -fsS "http://localhost/api/warga?id=W00001"

systemctl is-active layanan-api

hostname && date
```

Database dikembalikan dari file backup ke lokasi asal. Nilai SHA-256 diperiksa dan dibandingkan, kemudian `cmp` digunakan untuk memastikan kedua file sama. Layanan dijalankan kembali dan endpoint API diuji. Hasil pemeriksaan menunjukkan layanan kembali aktif dan data dapat diakses.

### 4.3.5 Hasil Perhitungan RTO dan RPO (Gambar 4.3.5)

```bash
date -d "@$(($(cat "$HASIL/waktu-backup.txt")/1000000000))"

date -d "@$(($(cat "$HASIL/waktu-rusak.txt")/1000000000))"

date -d "@$(($(cat "$HASIL/waktu-pulih.txt")/1000000000))"

awk -v p="$(cat "$HASIL/waktu-pulih.txt")" -v r="$(cat "$HASIL/waktu-rusak.txt")" 'BEGIN {printf "RTO = %.3f detik\n",(p-r)/1000000000}'

awk -v r="$(cat "$HASIL/waktu-rusak.txt")" -v b="$(cat "$HASIL/waktu-backup.txt")" 'BEGIN {printf "RPO = %.3f detik\n",(r-b)/1000000000}'

hostname && date
```

RTO dihitung dari selisih waktu kerusakan sampai layanan pulih. RPO dihitung dari selisih waktu backup terakhir dengan waktu terjadinya kerusakan.

| Skenario kerusakan | Metode pemulihan | RTO | RPO | Berhasil? |
|---|---|---:|---:|---|
| Database SQLite tidak tersedia pada lokasi asal | Restore database dari backup, verifikasi checksum, dan pengujian layanan | 969,023 detik | 250,104 detik | Ya |

**Kesimpulan 4.3:** database SQLite berhasil dipulihkan dari backup. Kesamaan checksum dan hasil pengujian layanan menunjukkan database dapat digunakan kembali. RTO tercatat 969,023 detik dan RPO 250,104 detik.

**Bukti laporan:** Gambar 4.3.1–4.3.5 dan tabel skenario uji pemulihan.

---

## 4.4 Hardening Terverifikasi (Kepingan #12)

Bagian ini membahas lima temuan audit keamanan Android dari I-7 serta pemeriksaan keamanan backend VM. Kondisi backend diperiksa sebelum dan sesudah hardening melalui firewall, konfigurasi SSH, pengguna container, mount, dan respons layanan.

### 4.4.1 Audit kondisi awal keamanan VM (Gambar 5.1)

```bash
cd ~/proyek-uas-so

echo "=== 1. HOSTNAME & DATE ===" && hostname && date

echo "=== 2. STATUS UFW (FIREWALL) ===" && sudo ufw status verbose

echo "=== 3. KONFIGURASI SSH ===" && sudo grep -E "^(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication)" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/* 2>/dev/null

echo "=== 4. USER CONTAINER ===" && docker exec srv-layanan-publik id

echo "=== 5. MOUNT READ-ONLY ===" && docker inspect srv-layanan-publik --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} (RW: {{.RW}}){{"
"}}{{end}}'
```

Pada kondisi awal, UFW masih `inactive`. Konfigurasi SSH masih menunjukkan `PasswordAuthentication yes`. Container `srv-layanan-publik` berjalan sebagai UID 0 (root). Sementara itu, dua mount yang diperiksa pada screenshot sudah menunjukkan `RW: false`.

### 4.4.2 Audit kondisi akhir setelah hardening (Gambar 5.2)

```bash
cd ~/proyek-uas-so

echo "=== 1. HOSTNAME & DATE ===" && hostname && date

echo "=== 2. STATUS UFW (SESUDAH) ===" && sudo ufw status verbose

echo "=== 3. KONFIGURASI SSH (SESUDAH) ===" && sudo grep -E "^(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication|MaxAuthTries)" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/* 2>/dev/null

echo "=== 4. MOUNT READ-ONLY ===" && docker inspect srv-layanan-publik --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} (RW: {{.RW}}){{"
"}}{{end}}'

echo "=== 5. TEST LAYANAN ===" && curl -I http://localhost:8080
```

Setelah hardening, UFW berstatus `active` dan port `22/tcp` serta `8080/tcp` diizinkan. Konfigurasi SSH menunjukkan `PermitRootLogin no` dan `MaxAuthTries 3`. Namun, `PasswordAuthentication yes` masih tercatat pada `50-cloud-init.conf`. Mount tetap `RW: false`, dan layanan Nginx memberikan respons `HTTP/1.1 200 OK`.

### 4.4.3 Ringkasan lima temuan audit keamanan

| Kode | Temuan | Risiko | Mitigasi dan hasil |
|---|---|---|---|
| T-01 | Security patch Android tertinggal sekitar 7 bulan. | **Tinggi:** terdapat risiko dari kerentanan kernel dan komponen sistem. | Pembaruan patch Android direkomendasikan. Pada backend, UFW diaktifkan dan akses masuk dibatasi ke port 22 dan 8080. |
| T-02 | Izin SMS dan kontak pada Messages aktif secara default. | **Sedang:** data SMS dan kontak dapat diakses tanpa kebutuhan yang jelas. | Terapkan prinsip *least privilege*. Pada backend, login root SSH dinonaktifkan dan percobaan autentikasi dibatasi maksimal 3 kali. |
| T-03 | Izin kamera dan mikrofon pada Messages aktif secara default. | **Sedang:** akses kamera dan mikrofon dapat digunakan di luar kebutuhan aplikasi. | Izin yang tidak diperlukan direkomendasikan untuk dicabut. Pada backend, mount konfigurasi dan data menggunakan mode read-only (`RW: false`). |
| T-04 | Izin lokasi dan jaringan lokal pada Chrome aktif. | **Sedang:** berisiko membuka informasi lokasi dan jaringan pengguna. | Izin lokasi direkomendasikan dibatasi. Nginx dikonfigurasi untuk menyembunyikan versi server dan menambahkan header keamanan. |
| T-05 | Izin `QUERY_ALL_PACKAGES` dan `MEDIA_PROJECTION` pada Chrome aktif. | **Sedang:** dapat memperluas akses informasi aplikasi dan proyeksi layar. | Kebutuhan izin perlu ditinjau kembali. Backend menggunakan jaringan bridge dan mount read-only. SELinux pada perangkat uji berstatus Enforcing. |

### 4.4.4 Evaluasi hasil hardening

Hasil pemeriksaan menunjukkan firewall sudah aktif, akses SSH root dibatasi, percobaan autentikasi dibatasi, dan mount telah menggunakan mode read-only. Nginx juga memberikan respons `HTTP/1.1 200 OK` dengan header keamanan yang diterapkan.

Namun, `PasswordAuthentication yes` masih aktif dan container masih berjalan sebagai root. Layanan juga masih menggunakan HTTP lokal, belum HTTPS/TLS. Beberapa izin aplikasi Android dan pembaruan security patch juga masih perlu diperhatikan. Jadi, hardening sudah diterapkan pada beberapa bagian, tetapi masih ada hal yang perlu diperbaiki.

**Bukti laporan:** Tabel temuan hardening bagian 4.4, Gambar 5.1 kondisi awal, dan Gambar 5.2 kondisi akhir setelah hardening.

---

## Kesimpulan Proyek

Berdasarkan hasil pengujian, integrasi backend dan Android Emulator berhasil dilakukan. Optimasi belum meningkatkan latensi API, tetapi penggunaan memori PSS turun 8,72%. Penghematan baterai belum dapat dibuktikan karena hasilnya 0 mAh pada kedua kondisi. Database SQLite berhasil dipulihkan dengan RTO 969,023 detik dan RPO 250,104 detik. Hardening backend juga sudah diterapkan, tetapi autentikasi password SSH, penggunaan container root, dan penerapan HTTPS/TLS masih perlu diperbaiki.

README ini merangkum bukti dan hasil praktik yang dibahas pada bagian 3.6, 4.2, 4.3, dan 4.4 dalam laporan UAS Kelompok 5.
