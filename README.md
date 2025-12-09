# Lingkungan Pengembangan Docker

Stack docker-compose ini menyediakan layanan umum untuk pengembangan aplikasi secara lokal: MySQL, PostgreSQL, Redis, RabbitMQ (dengan UI), MongoDB, Mongo Express, Mailpit (SMTP + UI), Meilisearch, dan MinIO (S3-compatible). Semua layanan dikonfigurasi melalui file `.env` dan berjalan pada port yang dapat Anda ubah sesuai kebutuhan.

## Fitur
- MySQL, PostgreSQL, Redis untuk penyimpanan dan cache
- RabbitMQ dengan Management UI untuk message queue
- MongoDB dan Mongo Express untuk administrasi database Mongo
- Mailpit untuk menangkap email selama pengembangan (SMTP + web UI)
- Meilisearch untuk full‑text search
- MinIO untuk storage S3‑compatible dengan console web
- Volume data persisten untuk tiap layanan

## Prasyarat
- `Docker` dan `Docker Compose` terpasang
- Sistem operasi Windows (PowerShell) atau WSL/macOS/Linux
- Pastikan port yang dipakai layanan tidak bentrok dengan proses lain

## Konfigurasi
1. Duplikasi file contoh env:
   - PowerShell: `Copy-Item -Path .env.example -Destination .env`
   - Bash/WSL: `cp .env.example .env`
2. Ubah nilai variabel di `.env` sesuai kebutuhan. Nilai contoh tersedia di `.env.example`.

Variabel penting (nilai contoh):
- MySQL: `MYSQL_ROOT_PASSWORD=root`, `MYSQL_DATABASE=app_db`, `MYSQL_USER=user`, `MYSQL_PASSWORD=user`, `MYSQL_PORT=3306`
- PostgreSQL: `POSTGRES_USER=user`, `POSTGRES_PASSWORD=user`, `POSTGRES_DB=app_db`, `POSTGRES_PORT=5432`
- Redis: `REDIS_PORT=6379`
- RabbitMQ: `RABBITMQ_DEFAULT_USER=admin`, `RABBITMQ_DEFAULT_PASS=admin`, `RABBITMQ_AMQP_PORT=5672`, `RABBITMQ_HTTP_PORT=15672`
- MongoDB: `MONGO_INITDB_ROOT_USERNAME=root`, `MONGO_INITDB_ROOT_PASSWORD=root`, `MONGO_PORT=27017`
- Mongo Express: `MONGO_EXPRESS_PORT=8081`, `ME_CONFIG_BASICAUTH_USERNAME=admin`, `ME_CONFIG_BASICAUTH_PASSWORD=admin`
- Mailpit: `MAILPIT_SMTP_PORT=1025`, `MAILPIT_HTTP_PORT=8025`
- Meilisearch: `MEILISEARCH_PORT=7700`, `MEILI_NO_ANALYTICS=true`
- MinIO: `MINIO_ROOT_USER=minio`, `MINIO_ROOT_PASSWORD=minio12345`, `MINIO_API_PORT=9000`, `MINIO_CONSOLE_PORT=9001`

## Menjalankan
- Jalankan semua layanan: `docker-compose up -d`
- Melihat status kontainer: `docker-compose ps`
- Menghentikan layanan: `docker-compose down`
- Menghentikan dan hapus volume data: `docker-compose down -v` (hati‑hati, akan menghapus data)

## Akses Layanan
- MySQL: `localhost:${MYSQL_PORT}`
- PostgreSQL: `localhost:${POSTGRES_PORT}`
- Redis: `localhost:${REDIS_PORT}`
- RabbitMQ AMQP: `localhost:${RABBITMQ_AMQP_PORT}`
- RabbitMQ UI: `http://localhost:${RABBITMQ_HTTP_PORT}/`
- MongoDB: `localhost:${MONGO_PORT}`
- Mongo Express: `http://localhost:${MONGO_EXPRESS_PORT}/`
- Mailpit SMTP: `localhost:${MAILPIT_SMTP_PORT}`
- Mailpit UI: `http://localhost:${MAILPIT_HTTP_PORT}/`
- Meilisearch: `http://localhost:${MEILISEARCH_PORT}`
- MinIO API: `http://localhost:${MINIO_API_PORT}`
- MinIO Console: `http://localhost:${MINIO_CONSOLE_PORT}`

Kredensial default mengikuti `.env.example`. Ubah di `.env` untuk kebutuhan lokal Anda.

## Nama Kontainer
- `dev-mysql`, `dev-postgres`, `dev-redis`, `dev-rabbitmq`, `dev-mongodb`, `dev-mongo-express`, `dev-mailpit`, `dev-meilisearch`, `dev-minio`

## Perintah Berguna
- Masuk MySQL: `docker exec -it dev-mysql mysql -u root -p`
- Masuk PostgreSQL: `docker exec -it dev-postgres psql -U $env:POSTGRES_USER -d $env:POSTGRES_DB`
- Melihat log kontainer: `docker logs -f dev-rabbitmq` (ganti nama kontainer sesuai kebutuhan)
- Menghapus volume tertentu: `docker volume rm adam_dev_mysql_data` (gunakan nama volume yang sesuai)

## Persistensi Data
Volume didefinisikan di `docker-compose.yml` dan menyimpan data di host. Untuk reset total, gunakan `docker-compose down -v` atau hapus volume terkait.

## Troubleshooting
- Konflik port: ubah port di `.env` lalu jalankan ulang `docker-compose up -d`
- Gagal start karena image: jalankan `docker-compose pull` lalu `docker-compose up -d`
- Masalah izin file di Windows/WSL: jalankan terminal sebagai Administrator atau sesuaikan lokasi proyek
- Resource berat: hentikan layanan yang tidak dipakai dengan `docker-compose stop <nama_layanan>`

## Catatan
Konfigurasi ini ditujukan untuk pengembangan lokal. Untuk produksi, lakukan hardening, backup, observabilitas, dan keamanan kredensial.
