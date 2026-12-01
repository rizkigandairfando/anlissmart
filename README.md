# FINSIGHT Business Analytics — versi Vercel tanpa API Route

Versi ini adalah **website statis**: tidak ada folder `api/`, tidak ada Express, tidak ada fungsi serverless, dan tidak ada endpoint `/api/*` milik aplikasi. Karena itu, error Vercel `The pattern "api/[...path].js"` tidak akan muncul dari proyek ini.

Autentikasi dan penyimpanan data menggunakan Supabase langsung dari browser melalui SDK resmi. Ini tetap memerlukan layanan database/auth online; yang dihilangkan adalah API backend buatan proyek. Gunakan hanya `anon/public key` Supabase di browser, jangan pernah memasukkan `service_role` key.

## 1. Siapkan Supabase

1. Buat project di https://supabase.com.
2. Buka **Project Settings → API** dan salin **Project URL** serta **anon/public key**.
3. Buka **SQL Editor → New query**, lalu jalankan SQL berikut:

```sql
create table if not exists public.financial_records (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  period text not null,
  revenue numeric not null default 0,
  cogs numeric not null default 0,
  expenses numeric not null default 0,
  assets numeric not null default 0,
  liabilities numeric not null default 0,
  equity numeric not null default 0,
  cash numeric not null default 0,
  current_assets numeric not null default 0,
  current_liabilities numeric not null default 0,
  cash_in numeric not null default 0,
  cash_out numeric not null default 0,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint financial_records_user_period_unique unique (user_id, period)
);

alter table public.financial_records enable row level security;

drop policy if exists "Users can read own records" on public.financial_records;
create policy "Users can read own records" on public.financial_records
for select to authenticated using (auth.uid() = user_id);

drop policy if exists "Users can add own records" on public.financial_records;
create policy "Users can add own records" on public.financial_records
for insert to authenticated with check (auth.uid() = user_id);

drop policy if exists "Users can update own records" on public.financial_records;
create policy "Users can update own records" on public.financial_records
for update to authenticated using (auth.uid() = user_id) with check (auth.uid() = user_id);

drop policy if exists "Users can delete own records" on public.financial_records;
create policy "Users can delete own records" on public.financial_records
for delete to authenticated using (auth.uid() = user_id);
```

## 2. Isi konfigurasi

Edit `public/config.js`:

```js
window.FINSIGHT_CONFIG = {
  supabaseUrl: 'https://PROJECT-ANDA.supabase.co',
  supabaseAnonKey: 'ANON_PUBLIC_KEY_ANDA'
};
```

Gunakan URL dan anon/public key dari project Supabase Anda. Jangan gunakan `service_role` key.

## 3. Deploy ke Vercel

1. Upload isi folder proyek ke GitHub.
2. Import repository di https://vercel.com/new.
3. Framework Preset: **Other**.
4. Build Command: kosongkan.
5. Output Directory: `public`.
6. Install Command: kosongkan.
7. Deploy.

Tidak perlu `DATABASE_URL`, `JWT_SECRET`, `npm install`, atau konfigurasi serverless function untuk deployment statis ini.

## 4. Aktifkan autentikasi email

Di Supabase buka **Authentication → URL Configuration**. Tambahkan domain Vercel Anda ke Site URL dan Redirect URLs. Jika konfirmasi email diaktifkan, pengguna perlu membuka email verifikasi sebelum login. Pengaturan SMTP produksi dapat diperlukan untuk pengiriman email yang andal.

## Catatan keamanan

- Data keuangan dipisahkan oleh `user_id` dan dilindungi Row Level Security (RLS).
- Kunci anon/public memang digunakan di frontend; keamanan data bergantung pada RLS yang benar.
- Jangan menonaktifkan RLS dan jangan pernah menaruh `service_role` key pada file frontend.
- SDK Supabase berkomunikasi dengan layanan Supabase dari browser. Jadi tidak ada API route/serverless function milik aplikasi, tetapi layanan Supabase tetap menyediakan endpoint jaringan untuk auth dan database.
