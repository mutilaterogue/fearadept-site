# fearadept.com

Сайт-визитка: одна статичная страница, без скриптов и сборки.

| Файл | Что это |
|---|---|
| `index.html` | вся страница: проекты, резюме, контакты |
| `style.css` | стили, светлая и тёмная тема |
| `404.html` | страница «не найдено» |
| `_headers` | заголовки безопасности для Cloudflare Pages (CSP и т. д.) |
| `.github/workflows/check.yml` | проверка HTML и ссылок на каждый пуш и PR |

## Как поменять текст

Правишь `index.html`, открываешь его в браузере локально, пушишь. Cloudflare Pages сам выкатит новую версию за минуту.

Безопасный путь: правки в отдельной ветке → PR → дождаться зелёной проверки `check` и превью от Cloudflare → merge в `main`.

## Деплой (один раз)

Cloudflare → Workers & Pages → Create → Pages → Connect to Git → этот репозиторий.
Framework preset: None, build command: пусто, output directory: `/`.
Потом Custom domains → `fearadept.com`.
