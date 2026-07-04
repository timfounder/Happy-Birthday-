# Kamolabonu · Небо твоего дня рождения 🌌

Сайт-поздравление с днём рождения: интерактивное звёздное небо над Самаркандом
в ночь 5 июля 2000 года, живые счётчики и звездопад по кнопке.

Один файл, без зависимостей и сборки — только `index.html`.

## Публикация на GitHub Pages

1. Создайте новый репозиторий (например, `kamolabonu`).
2. Загрузите в него содержимое этой папки (`index.html`, `.nojekyll`).
3. В репозитории откройте **Settings → Pages**.
4. В разделе **Build and deployment** выберите:
   - Source: **Deploy from a branch**
   - Branch: **main**, папка **/ (root)**
5. Нажмите **Save** — через 1–2 минуты сайт будет доступен по адресу:
   `https://<ваш-логин>.github.io/kamolabonu/`

## Через командную строку

```bash
git init
git add .
git commit -m "Kamolabonu birthday sky"
git branch -M main
git remote add origin https://github.com/<ваш-логин>/kamolabonu.git
git push -u origin main
```

Затем включите Pages в настройках репозитория (шаги 3–5 выше).
