# AI-обработка заявок (n8n)

Воркфлоу n8n: заявка с сайта → ИИ оценивает её и пишет ответ → лид в Zoho CRM и строка в Google Sheets → менеджер в Telegram жмёт «Принять» или «Отклонить» → клиенту уходит письмо → если 2 дня молчит, уходит напоминание.

> Демо-проект для вымышленного агентства «Pixel & Flow». Собран и проверен на своём n8n в Docker.

## Как работает
1. **Webhook** принимает заявку с формы сайта (`name, email, phone, message`).
2. **Edit Fields** чистит данные.
3. **Basic LLM Chain + Gemini + Structured Output Parser**: суть заявки, hot/warm/cold, оценка 0–10, письмо на языке клиента и текст напоминания — одним запросом, строго в JSON.
4. **Zoho CRM**: создаётся лид.
5. **Google Sheets**: строка со статусом `new`.
6. **Telegram (Send and Wait)**: карточка менеджеру с кнопками ✅/❌, человек решает.
7. **IF**: отклонил → статус `rejected`; принял → дальше.
8. **Gmail**: письмо клиенту, статус `replied`.
9. **Wait**: ждём 2 дня.
10–11. **Gmail + IF**: клиент ответил? → `client answered`, иначе
12. **Gmail**: напоминание, статус `follow-up sent`.

## Запуск
См. раздел «How to run» в [README.md](README.md): импорт `workflow.json`, credentials (Gemini, Zoho, Google, Telegram), таблица с колонками `id, date, name, email, phone, message, summary, temperature, score, status, zoho_id`, свой chat_id вместо `YOUR_TELEGRAM_CHAT_ID`, публичный HTTPS-адрес n8n.

## Что бы улучшил
Защита вебхука, проверка дублей, уведомления об ошибках, постоянный домен вместо туннеля, согласие на обработку данных (GDPR).
