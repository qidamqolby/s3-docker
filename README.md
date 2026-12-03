# Local S3 Storage (RustFS) — Quick Start

Setup lokal S3-compatible object storage menggunakan **RustFS** (`rustfs/rustfs:1.0.7`) dan Docker Compose.

## 1. Siapkan `.env`

```bash
cp .env.example .env
# sesuaikan RUSTFS_ACCESS_KEY dan RUSTFS_SECRET_KEY bila perlu
```

## 2. Pastikan Network Eksternal Tersedia

Jika `docker_network` belum pernah dibuat di Docker lokal:

```bash
docker network create docker_network
```

## 3. Jalankan RustFS

```bash
docker compose up -d
```

## 4. Akses Layanan

- **Web Console:** http://localhost:9001
- **S3 API Endpoint (Host):** http://localhost:9000
  - Mendukung *path-style* (`http://localhost:9000/<bucket>/<key>`) maupun *virtual-hosted-style* (`http://<bucket>.localhost:9000/<key>`).
- **S3 API Endpoint (Antar Container di `docker_network`):** `http://rustfs:9000` atau `http://s3:9000`
- **Healthcheck Readiness:** http://localhost:9000/health/ready

## 5. Verifikasi Cepat (Opsional)

### Menggunakan CLI `rc` bawaan di dalam container (tanpa install tool tambahan)

```bash
# ganti kredensial sesuai isi .env
docker exec -e RC_HOST_local="http://<RUSTFS_ACCESS_KEY>:<RUSTFS_SECRET_KEY>@127.0.0.1:9000" rustfs rc bucket list local
```

### Menggunakan AWS CLI

```bash
# ganti kredensial sesuai isi .env
aws configure set aws_access_key_id <RUSTFS_ACCESS_KEY> --profile rustfs
aws configure set aws_secret_access_key <RUSTFS_SECRET_KEY> --profile rustfs
aws configure set region us-east-1 --profile rustfs
aws --endpoint-url http://localhost:9000 --profile rustfs s3 ls
```
