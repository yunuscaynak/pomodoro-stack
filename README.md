# Pomodoro Stack

Bu proje, Pomodoro odaklı bir uygulama için hazırlanmış full-stack bir başlangıç yapısıdır.

## Tech Stack

- Frontend: Nuxt 4, Vue 3, Nuxt UI, Tailwind CSS
- Backend: NestJS 11, TypeScript
- Paket yöneticisi: pnpm

## Proje Yapısı

```text
pomodoro-stack/
  apps/
    frontend/   # Nuxt uygulaması
    backend/    # NestJS API
```

## Ön Gereksinimler

- Node.js 20+
- pnpm 10+

## Kurulum

Frontend bağımlılıkları:

```bash
cd apps/frontend
pnpm install
```

Backend bağımlılıkları:

```bash
cd apps/backend
pnpm install
```

## Geliştirme Ortamında Çalıştırma

Not: Frontend ve backend varsayılan olarak `3000` portunu kullanır. İkisini aynı anda çalıştırmak için backend'i farklı portta aç.

Frontend:

```bash
cd apps/frontend
pnpm dev
```

Backend (örnek `3001` portu):

```bash
cd apps/backend
PORT=3001 pnpm start:dev
```

## Mevcut Sayfalar ve Endpoint

- Frontend ana sayfa: `http://localhost:3000/`
- Frontend dashboard: `http://localhost:3000/dashboard`
- Backend health endpoint: `GET http://localhost:3001/health`

## Yararlı Komutlar

Frontend:

```bash
cd apps/frontend
pnpm lint
pnpm typecheck
pnpm build
```

Backend:

```bash
cd apps/backend
pnpm lint
pnpm test
pnpm build
```

