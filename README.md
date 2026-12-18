# MCC — Matoshri Coaching Classes Website

A lightweight, static multi-page website built for **Matoshri Coaching Classes (Shivalay Vihar, Khamgaon)** with live Supabase enquiry storage.

## Files Included
- `index.html` — Complete website (Home, About Us, Courses, Faculty, Results, Contact + Supabase integration)
- `assets/` — MCC logo and classroom images
- `vercel.json` — Vercel static hosting configuration

## How to Deploy on GitHub + Vercel
1. Unzip this folder on your computer.
2. Upload **`index.html`**, **`vercel.json`**, and the entire **`assets/`** folder to the **root** of your GitHub repository (do not wrap them inside an extra subfolder).
3. In Vercel, click **Add New → Project**, import your repository, leave Framework Preset as **Other**, and click **Deploy**.

## Supabase Table Setup
Run this SQL in **Supabase → SQL Editor** so form submissions save to your `enquiries` table:

```sql
create table if not exists public.enquiries (
  id uuid default gen_random_uuid() primary key,
  name text not null,
  phone text not null,
  course text not null,
  shift text default 'Evening',
  message text,
  created_at timestamptz default now()
);

alter table public.enquiries enable row level security;

create policy "Allow public inserts"
  on public.enquiries
  for insert
  to anon, authenticated
  with check (true);
```
