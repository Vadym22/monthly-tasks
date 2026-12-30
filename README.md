# Щомісяця

PWA для щомісячних оплат і завдань. Один `index.html`, без збірки. Дані лежать у `localStorage` пристрою (ключ `monthly-tasks:data:v1`).

## Розміщення
1. Створити на GitHub публічний репозиторій `monthly-tasks` і залити всі файли в корінь `main`.
2. Settings → Pages → Deploy from a branch → `main` / root.
3. На Android відкрити `https://ЛОГІН.github.io/monthly-tasks/` у Chrome → меню → «Встановити застосунок».

## Нова версія
Після кожної зміни збільшити `VERSION` у `sw.js`. Не змінювати `APP` і ключ `localStorage`.
