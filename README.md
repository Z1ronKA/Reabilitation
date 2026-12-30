# Електронний журнал реабілітаційного центру

Статичний інтерфейс журналу. Дані та авторизація працюють через Supabase project `bfcfdotwpflxesygicet`.

## Публікація на Cloudflare Pages

- Framework preset: **None**
- Build command: залишити порожнім
- Build output directory: `/` (корінь репозиторію)
- Root directory: `/`
- Після першого підключення репозиторію кожен commit до `main` запускає нове розгортання.

Файл `index.html` — головна сторінка. Файл `_headers` задає HTTP-заголовки. Supabase Edge Functions використовуються лише як API авторизації; вони не призначені для роздачі HTML.

## Підключення

Публічний ключ Supabase у браузерному коді — publishable key. Секретний/service-role ключ у файлах сайту відсутній. Спільний пароль зберігається у Supabase secret `JOURNAL_SHARED_PASSWORD`.
