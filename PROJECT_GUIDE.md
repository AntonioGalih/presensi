# Panduan Penggunaan Project Presensi (Presensi-New)

Dokumen ini adalah panduan singkat namun lengkap untuk menjalankan, mengonfigurasi, dan memahami struktur project **Presensi**.

---

## 1) Prasyarat

- **Node.js**: v18.17+ atau v20+ (disarankan)
- **Package manager**:
  - `pnpm` (disarankan), atau
  - `npm`
- **Akun Supabase** + 1 project Supabase aktif

---

## 2) Instalasi Dependencies

### Opsi A — pnpm (disarankan)

```bash
pnpm install
```

### Opsi B — npm

```bash
npm install
```

---

## 3) Konfigurasi Environment (.env / .env.local)

Project ini membutuhkan env vars (lihat validasi di `src/lib/env.ts`). Buat salah satu file berikut di root:

- `.env.local` (disarankan untuk lokal)
- `.env`

### Minimal wajib

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

### Opsional (untuk operasi server/admin tertentu)

```env
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

### Konfigurasi aplikasi (opsional)

```env
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000
NODE_ENV=development

# Optional feature flags
NEXT_PUBLIC_ENABLE_ANALYTICS=false
NEXT_PUBLIC_ENABLE_PWA=false

# Optional
NEXT_PUBLIC_LOG_LEVEL=info
NEXT_PUBLIC_API_TIMEOUT=30000
```

### Cara mendapatkan Supabase credentials

1. Login ke Supabase Dashboard
2. Pilih project
3. Buka **Settings** → **API**
4. Copy:
   - **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
   - **anon public** → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - **service_role** → `SUPABASE_SERVICE_ROLE_KEY` (jangan dipakai di client)

Catatan keamanan:
- Simpan `SUPABASE_SERVICE_ROLE_KEY` hanya di server/runtime environment. Jangan commit ke repo.

---

## 4) Setup Database (Supabase)

### Sumber schema/migration

- Migration biasanya ada di folder `supabase/` (mis. `supabase/migrations`).

Jika kamu memakai Supabase CLI dan repo ini sudah punya migration, kamu bisa jalankan:

```bash
supabase db push
```

Jika tidak menggunakan Supabase CLI:

- Jalankan SQL schema/migration lewat Supabase SQL Editor sesuai file yang tersedia di folder `supabase/`.

---

## 5) Menjalankan Project

### Development

Dengan `pnpm`:

```bash
pnpm dev
```

Dengan `npm`:

```bash
npm run dev
```

Default berjalan di:

- http://localhost:3000

### Development (akses dari jaringan)

```bash
pnpm dev:network
# atau
npm run dev:network
```

### Production build

```bash
pnpm build
pnpm start

# atau
npm run build
npm run start
```

---

## 6) Script Penting

Dari `package.json`:

- `dev` — start Next dev server (Turbopack) port 3000
- `dev:network` — dev server bind `0.0.0.0`
- `build` — build production
- `start` — start production server
- `lint` — jalankan ESLint
- `test` — jalankan Vitest
- `analyze` — build dengan analyzer
- `geo:generate` — generate geo data
- `members:template` — generate template import members

---

## 7) Struktur Folder Utama

Ringkasannya:

- `src/app/`
  - Halaman (App Router), route handler API (`src/app/api/...`)
- `src/action/`
  - Server actions (operasi data/DB)
- `src/components/`
  - Komponen UI (termasuk `DataTable`, `PaginationFooter`, dsb.)
- `src/hooks/`
  - Custom hooks
- `src/lib/`
  - Utilitas, cache, env validation (`src/lib/env.ts`)
- `src/utils/supabase/`
  - Supabase client/server/admin helpers
- `supabase/`
  - Konfigurasi/migrations Supabase (jika tersedia)

---

## 8) Cara Kerja Multi-Organization (ringkas)

Aplikasi mendukung multi-organisasi.

- Di client, org aktif biasanya dipersist di store (`useOrgStore`) dan dibantu `useHydration` untuk memastikan state siap.
- Di server action, `organizationId` idealnya selalu dikirim dari client; ada fallback lain (mis. cookie/membership).

Rekomendasi:
- Selalu kirim `organizationId` saat fetch data agar tidak bergantung cookie lama.

Untuk detail workflow, baca:
- `docs/WORKFLOW.md`

---

## 9) Troubleshooting

### 9.1 Error env / app tidak jalan

- Pastikan `NEXT_PUBLIC_SUPABASE_URL` dan `NEXT_PUBLIC_SUPABASE_ANON_KEY` terisi.
- Lihat validasi env di `src/lib/env.ts`.

### 9.2 Login/auth bermasalah

- Cek project Supabase:
  - Auth enabled
  - URL/key benar
- Jika ada masalah cookie auth Supabase, pastikan domain/URL konsisten (`NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_APP_URL`).

### 9.3 Data tidak muncul / organisasi tidak sesuai

- Pastikan org aktif sudah dipilih.
- Pastikan request mengirim `organizationId`.
- Coba refresh / clear cache browser bila perlu.

### 9.4 Build error

- Jalankan:

```bash
pnpm lint
pnpm build
```

atau versi npm.

---

## 10) Referensi Dokumentasi Lain

Dokumen tambahan tersedia di folder `docs/`:

- `docs/DOCUMENTATION.md` — dokumentasi lengkap
- `docs/WORKFLOW.md` — alur kerja & arsitektur
- `docs/API_REFERENCE.md` — referensi API

---

## 11) Checklist Cepat (biar langsung jalan)

1. Install dependencies (`pnpm install`)
2. Buat `.env.local` dan isi minimal Supabase URL + anon key
3. Pastikan database schema sudah ada di Supabase
4. Jalankan `pnpm dev`
5. Buka http://localhost:3000
