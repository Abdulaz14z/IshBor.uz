# IshBor.uz — Mutaxassislar platformasi

O'zbekistondagi har qanday soha mutaxassisini topish platformasi. Elektrikdan dasturchilacha, oshpazdan huquqshunoslargacha — barchasi bir joyda.

## Tech Stack

- **Framework:** Next.js 14+ (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS + shadcn/ui
- **Database & Auth:** Supabase (PostgreSQL + Auth + Storage)
- **State:** Zustand
- **Forms:** React Hook Form + Zod
- **i18n:** next-intl (uz, ru, en)
- **Charts:** Recharts
- **Icons:** Lucide React
- **Analytics:** Google Analytics 4
- **Deploy:** Vercel

## O'rnatish

```bash
# Repository klonlash
git clone <repo-url>
cd ishbor

# Paketlarni o'rnatish
npm install

# Environment variables
cp .env.local.example .env.local
# .env.local ni to'ldiring (pastda ko'rsatilgan)

# Development server
npm run dev
```

## Environment Variables

`.env.local` faylida quyidagi o'zgaruvchilarni to'ldiring:

| O'zgaruvchi | Tavsif |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase loyiha URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon/public key |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key (server-side) |
| `NEXT_PUBLIC_GA_MEASUREMENT_ID` | Google Analytics 4 Measurement ID |
| `NEXT_PUBLIC_APP_URL` | Sayt URL (prod: https://ishbor.uz) |

## Supabase Setup

1. [Supabase](https://supabase.com) da yangi loyiha yarating
2. SQL Editor'da `supabase/schema.sql` faylini run qiling
3. Storage'da `avatars` bucket yarating (public)
4. Authentication → Providers'da Email/Password yoqing

## Vercel Deploy

```bash
# Vercel CLI o'rnatish
npm i -g vercel

# Deploy
vercel

# Production deploy
vercel --prod
```

Yoki GitHub repository'ni Vercel dashboard'da ulang (avtomatik deploy).

**Vercel Environment Variables:**
- Barcha `.env.local` o'zgaruvchilarini Vercel → Settings → Environment Variables ga qo'shing.

## Loyiha Strukturasi

```
src/
├── app/
│   ├── [locale]/
│   │   ├── (auth)/login, register
│   │   ├── (dashboard)/user
│   │   ├── (admin)/admin
│   │   ├── mutaxassislar/[id]
│   │   ├── layout.tsx
│   │   └── page.tsx (Landing)
│   ├── layout.tsx (Root)
│   └── globals.css
├── components/
│   ├── layout/ (Navbar, Footer)
│   ├── user/ (MutaxassisCard, UserAvatar)
│   └── shared/ (GoogleAnalytics, LoadingSpinner)
├── lib/
│   ├── supabase/ (client.ts, server.ts)
│   ├── i18n/ (routing.ts)
│   ├── validations/ (register.ts)
│   ├── analytics.ts
│   └── utils.ts
├── hooks/ (useAuth, useAnalytics)
├── store/ (authStore)
├── types/ (Profile, Payment, etc.)
├── messages/ (uz.json, ru.json, en.json)
├── i18n.ts
└── middleware.ts
```

## Scripts

```bash
npm run dev       # Development (localhost:3000)
npm run build     # Production build
npm run start     # Production server
npm run lint      # ESLint tekshiruv
```

## Asosiy xususiyatlar

- 🌐 Ko'p tilli (O'zbek, Rus, Ingliz)
- 👤 Ro'yxatdan o'tish + 20,000 so'm to'lov (Payme/Click)
- 🔍 Mutaxassislarni qidirish va filtrlash
- 📱 To'liq responsive dizayn
- 👨‍💼 Admin panel (statistika, grafiklar, foydalanuvchilarni boshqarish)
- 📊 Google Analytics 4 integratsiyasi
- 🔐 Supabase Auth + RLS xavfsizlik
