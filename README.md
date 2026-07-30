# Dedy Suryawan — Portfolio (Next.js)

Replika struktur & konten dari [dedy-design.com](https://dedy-design.com) dibangun ulang
dengan Next.js 14 (App Router) + TypeScript + Tailwind CSS, dikonfigurasi sebagai
**static export** supaya bisa langsung di-deploy ke **Cloudflare Pages** tanpa perlu
Workers runtime atau adapter tambahan.

## Menjalankan secara lokal

```bash
npm install
npm run dev
```

Buka http://localhost:3000

## Build production (static export)

```bash
npm run build
```

Hasilnya ada di folder `out/` — ini adalah situs statis murni (HTML/CSS/JS) yang siap
di-upload ke hosting statis mana pun.

## Deploy ke Cloudflare Pages

### Opsi A — lewat dashboard Cloudflare (paling gampang)

1. Push project ini ke repo GitHub/GitLab.
2. Di Cloudflare dashboard → **Workers & Pages** → **Create application** → **Pages** →
   **Connect to Git**, pilih repo ini.
3. Isi build settings:
   - **Build command**: `npm run build`
   - **Build output directory**: `out`
   - **Framework preset**: pilih "Next.js (Static HTML Export)" jika tersedia, atau biarkan "None"
4. Klik **Save and Deploy**. Setiap push ke branch utama akan auto-deploy.

### Opsi B — lewat CLI Wrangler

```bash
npm install -g wrangler
npm run build
npx wrangler pages deploy out --project-name=dedy-suryawan-portfolio
```

> Catatan: karena project ini pakai `output: "export"` di `next.config.mjs`, tidak
> dibutuhkan `@cloudflare/next-on-pages` atau Edge Runtime — cukup deploy folder `out/`
> sebagai static site biasa. Ini pilihan paling stabil untuk portfolio one-page seperti
> ini (tidak butuh API routes / server components dinamis).

## Struktur project

```
app/
  layout.tsx        # root layout + metadata
  page.tsx           # menyusun semua section
  globals.css
components/
  Header.tsx         # nav sticky + menu mobile
  Hero.tsx           # section Home
  About.tsx          # section Profile (skill bar + stats)
  Services.tsx       # section Services
  Works.tsx          # section Recent Works (portfolio grid)
  Clients.tsx        # section Clients & Reviews
  Contact.tsx        # section Get In Touch (form -> mailto)
  Footer.tsx
  TopoDivider.tsx     # elemen signature: garis kontur antar section
lib/
  content.ts          # semua teks/data situs, edit di sini
```

## Yang perlu kamu sesuaikan

- **Gambar proyek**: thumbnail di section "Recent Works" masih placeholder gradient
  (karena gambar asli di `dedy-design.com/wp-content/uploads/...` tidak bisa diunduh
  dari environment ini). Taruh screenshot asli di `public/images/` lalu update
  `works` di `lib/content.ts` dengan path gambarnya, dan render pakai `next/image`
  atau `<img>`.
- **Font**: saat ini pakai font sistem (tanpa fetch ke Google Fonts) supaya build
  selalu stabil di CI mana pun. Kalau mau tampilan sesuai desain awal (font serif
  "Fraunces" untuk judul), tambahkan kembali `next/font/google` di `app/layout.tsx`
  — build environment Cloudflare Pages punya akses internet jadi ini aman dipakai di sana.
- **Form kontak**: karena static export tidak punya backend, form saat ini memakai
  `mailto:` sebagai fallback. Kalau ingin form terkirim langsung tanpa membuka email
  klien, sambungkan ke layanan seperti Formspree, Resend, atau Cloudflare Pages
  Functions (butuh keluar dari `output: "export"` jika pakai Pages Functions).
- **Data kontak**: email, WhatsApp, dan Skype ada di `lib/content.ts` (`contact`).
# dedy-design-cf
