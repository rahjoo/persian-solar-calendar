# تقویم خورشیدی ایران · Persian Solar Calendar

A premium, fully offline Progressive Web App for the **official Iranian Persian Solar (Jalali / Solar Hijri)** calendar.

## Features

- Official Iranian Solar Hijri engine (leap years, month lengths, Nowruz)
- Monthly / weekly / yearly / agenda views
- Day details with Gregorian + Lunar Hijri equivalents
- Official holidays, ancient Persian celebrations, optional religious occasions
- Personal events, notes, favorites, reminders
- Date converter, age calculator, countdown, statistics
- Search, backup/restore (JSON), themes, RTL Farsi UI (Vazirmatn)
- Installable PWA with service worker offline support

## Stack

- Next.js 15 (App Router) · React 19 · TypeScript
- Tailwind CSS · shadcn-style UI · Framer Motion
- Zustand · TanStack Query · Dexie (IndexedDB)

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

```bash
npm test        # unit tests (Jalali engine)
npm run build   # production build
npm start       # serve production
```

## Architecture

```
src/
  app/                 # routes (App Router)
  components/          # UI + layout + calendar widgets
  features/            # feature modules (onboarding, …)
  lib/calendar/        # Jalali + lunar + formatting engine
  lib/db/              # Dexie IndexedDB
  lib/holidays/        # holiday resolution
  data/                # offline holiday database
  stores/              # Zustand stores
  hooks/               # data hooks
  types/               # shared TypeScript types
```

## Calendar correctness

The engine implements the astronomical Jalali algorithm used for Iran’s national calendar (jalaali-js / Borkowski-style breaks). It is **not** the Arabic lunar Hijri calendar.

## License

MIT
