# Drefco — Next.js Landing (Eco‑Premium)

Готовый проект на Next.js (App Router) + Tailwind.

## Быстрый старт (локально)
1. Установите Node.js 18+
2. Установите зависимости:
   ```bash
   npm i
   ```
3. Запуск dev-сервера:
   ```bash
   npm run dev
   ```
   Откройте http://localhost:3000

## Сборка и экспорт (статический)
```bash
npm run build
```
Готовый статический билд в папке `out/` — можно загрузить на любой статический хостинг.

## Деплой
- **Vercel** (рекомендовано): импортируйте репозиторий, нажмите Deploy.
- **Replit**: импортируйте ZIP, установите зависимости, `npm run dev`.
- **Netlify**: используйте обычный проект (не Drop), build команду `npm run build`, publish directory `out`.
