# SIDARMA v2 - Deploy Node C / Node D

Dokumen ini untuk menambah node baru secara manual dengan image registry tag `20260503`.

## Rekomendasi topologi
- Server A: `api + scheduler + worker`
- Server B: `api + worker`
- Server C: `api + worker`
- Server D: `api + worker`

Untuk tahap awal, **jangan jalankan scheduler di node C/D**. Biarkan scheduler utama tetap di node A.

## Kenapa node C/D sebaiknya tanpa scheduler dulu
Secara kode, scheduler tambahan **bisa jalan** karena scheduler memakai lease Mongo (`SCHEDULER_LEASE_ID`, `SCHEDULER_LEASE_SECONDS`) sehingga hanya satu leader yang aktif pada satu waktu. Jadi **tidak perlu perubahan kode** untuk menambah scheduler baru.

Tetapi secara operasional, scheduler di C/D membuat beberapa hal lebih rumit:
- lebih banyak proses standby yang harus dimonitor
- lebih banyak log leader/standby
- lebih sensitif kalau konfigurasi `SCHEDULER_IDENTITY` dan role node tidak konsisten
- saat troubleshooting, sumber eksekusi schedule jadi lebih banyak kandidat

Kesimpulan praktis:
- **Tidak perlu perubahan kode** jika C/D ikut scheduler
- Tapi **lebih ribet secara operasional**
- Untuk onboarding node baru, paling aman: **api + worker saja**

## Prasyarat
Pastikan di server C/D sudah ada:
- Docker Engine dan Docker Compose
- akses jaringan ke Mongo `10.20.220.24:27017`
- akses jaringan ke MinIO `10.20.220.24:9200`
- akses ke path Rainbow lokal server itu sendiri
- akun untuk login ke GHCR

## File yang dipakai
Gunakan file berikut:
- `docker-compose.image.yml`
- `.env` (buat dari `.env.node-c.example` atau `.env.node-d.example`)

## Deploy Node C
1. Siapkan folder deploy, misalnya `/opt/sidarma-v2`
2. Copy `docker-compose.image.yml`
3. Copy `.env.node-c.example` menjadi `.env`
4. Sesuaikan nilai berikut:
   - `MONGO_INITDB_ROOT_USERNAME`
   - `MONGO_INITDB_ROOT_PASSWORD`
   - `MINIO_ACCESS_KEY`
   - `MINIO_SECRET_KEY`
   - `NODE_HOSTNAME`
   - semua `RAINBOW_*_PATH`
5. Login ke GHCR
6. Jalankan service `api` dan `worker`

Contoh command:

```bash
cp .env.node-c.example .env

docker login ghcr.io -u wxradarexplore

docker compose -f docker-compose.image.yml pull api worker

docker compose -f docker-compose.image.yml up -d api worker
```

## Deploy Node D
Langkah sama seperti node C, tetapi pakai `.env.node-d.example`.

Contoh command:

```bash
cp .env.node-d.example .env

docker login ghcr.io -u wxradarexplore

docker compose -f docker-compose.image.yml pull api worker

docker compose -f docker-compose.image.yml up -d api worker
```

## Verifikasi setelah deploy
### 1. Cek container
```bash
docker compose -f docker-compose.image.yml ps
```

### 2. Cek API lokal node
```bash
curl http://127.0.0.1:8000/health
```

### 3. Cek log worker
```bash
docker compose -f docker-compose.image.yml logs -f worker
```

### 4. Register node di web
Masuk ke menu **Cluster > Nodes** lalu tambahkan:

Untuk Node C:
- `node_id`: `srv-c`
- `node_name`: `Server C`
- `node_label`: `C`
- `api_base_url`: `http://192.168.12.115:8000`
- `roles`: `api,worker`

Untuk Node D:
- `node_id`: `srv-d`
- `node_name`: `Server D`
- `node_label`: `D`
- `api_base_url`: `http://192.168.12.116:8000`
- `roles`: `api,worker`

## Kalau tetap ingin scheduler di Node C/D
Secara teknis bisa langsung dijalankan:

```bash
docker compose -f docker-compose.image.yml up -d api worker scheduler
```

Lalu di `.env` ubah:
- `NODE_ROLES=api,worker,scheduler`
- `SCHEDULER_IDENTITY=srv-c` atau `srv-d`

### Catatan penting
- tetap gunakan `SCHEDULER_LEASE_ID` yang sama agar leadership terkoordinasi di Mongo
- pastikan API lokal node sehat, karena scheduler hanya akan mencoba ambil/renew lease saat API lokal sehat
- monitor log scheduler karena sebagian node akan berada di mode standby

## Rekomendasi akhir
Untuk Node C dan D:
- mulai dengan **api + worker**
- jangan aktifkan scheduler dulu
- setelah stabil beberapa hari, baru evaluasi apakah scheduler cadangan di node lain memang diperlukan
