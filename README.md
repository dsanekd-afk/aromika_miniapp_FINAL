
Aromika Perfume — Telegram Mini App (Next.js)
- Каталог с фото флаконов (м/ж/уни), выбором объёмов и ценами
- Корзина с просмотром состава, удалением и изменением количества
- Дисклеймер «по мотивам»
- Отзывы, О компании
- Админ-панель (переключение наличия, экспорт products.json)
- Заказы отправляются в Telegram: pages/api/order.js (использует env либо встроенные значения)

ENV (рекомендуется задать в Vercel):
TELEGRAM_BOT_TOKEN=...
TELEGRAM_ADMIN_CHAT_ID=...
NEXT_PUBLIC_ADMIN_PASSWORD=...

Локально:
npm install
npm run dev
