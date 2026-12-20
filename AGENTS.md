# AGENTS.md

Panduan untuk AI coding agent yang bekerja di repo ini.

## Ringkasan proyek

Chatbot konsultasi hukum (fokus hukum Indonesia). Backend Node.js + Express (ES modules) memanggil Gemini 2.5 Flash lewat `@google/genai`. Frontend statis di `public/` disajikan oleh Express yang sama.

## Perintah

- Install: `npm install`
- Jalankan: `npm start`
- Dev (auto-reload): `npm run dev`
- Docker: `cd infra/localhost && docker compose up -d` (port 13000, container `gemini-chatbot-api-localhost-app`)
- Belum ada test suite; verifikasi manual via UI di http://localhost:3000 atau `curl` ke `POST /api/chat`.

## Struktur

- `index.js` — seluruh backend: konfigurasi, `SYSTEM_INSTRUCTION`, konversi riwayat (`toContents`), endpoint `POST /api/chat`.
- `public/index.html`, `public/style.css`, `public/script.js` — UI chat bergaya gemini.google.com (vanilla JS, tanpa build step, mendukung light/dark mode). Balasan bot dirender sebagai Markdown via `marked` + `DOMPurify` dari CDN jsDelivr; jangan render HTML dari Gemini tanpa sanitasi.

## Konvensi

- ES modules (`"type": "module"`), `async/await`, tanpa TypeScript dan tanpa framework frontend.
- Teks yang dilihat pengguna (UI, pesan error API) dalam Bahasa Indonesia.
- Server bersifat stateless: klien mengirim seluruh riwayat percakapan di setiap request.
- Lampiran dikirim sebagai base64 di JSON (`inlineData`), bukan multipart — jangan menambah `multer` kecuali ada kebutuhan file besar.
- Perubahan perilaku chatbot (nada, cakupan, batasan) dilakukan di `SYSTEM_INSTRUCTION` pada `index.js`. Pertahankan disclaimer "bukan nasihat hukum resmi" dan larangan mengarang pasal.

## Keamanan

- Jangan pernah commit `.env` atau API key. Tambahkan variabel baru ke `.env.example` dan tabel di `README.md`.
- Jangan log isi percakapan atau lampiran pengguna — bisa berisi data pribadi/sensitif.

## Git

- Jangan menambahkan trailer `Co-Authored-By` (termasuk `Co-Authored-By: Claude ...`) atau atribusi AI lain di pesan commit maupun deskripsi PR.

## Database rule (owner, 2026-12-20) — a real database server, never a file DB

- **Always a real database server, never a file database**: no SQLite (nor PGlite, LiteDB, Access, JSON/CSV files used as a
  database) in the app, local dev, tests or CI/CD. Allowed, as a server in Docker with a pinned tag:
  - **PostgreSQL on Alpine** (e.g. `postgres:18.7-alpine3.23`) — the default for new projects.
  - **MariaDB** (preferred over MySQL because it is fully open source; official image e.g. `mariadb:12.3.4-noble` (LTS) — the
    official images are Ubuntu/UBI only, there is no Alpine variant) or MySQL when a project or host already needs it.
  - **SQL Server** when a project needs it (Microsoft only ships SQL Server images on Ubuntu — no Alpine variant; pin the tag,
    e.g. `mcr.microsoft.com/mssql/server:2022-CU..-ubuntu-22.04`).
- Copy the Docker pattern from `D:\SC\Microtech\Hanjin\HAMS\infra` (one compose per environment: localhost / sit / uat / production):
  DB data on a **bind mount** next to the compose file (`./postgres-data:/var/lib/postgresql/data`; PostgreSQL 18+ images: mount the
  parent `/var/lib/postgresql`) so the database survives `docker compose down` / container recreation; `pg_isready` healthcheck;
  internal network only (no public DB port in production); `restart: unless-stopped`; `stop_grace_period`; json-file log rotation. MariaDB/MySQL: `./mariadb-data:/var/lib/mysql`, healthcheck `healthcheck.sh --connect --innodb_initialized`.
- CI runs the tests against the same database image (PostgreSQL Alpine / MariaDB / SQL Server) (service container). Existing SQLite code in this repo is legacy:
  move it to PostgreSQL when you touch it, never add more.
