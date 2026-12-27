# Лабораторна робота №8 — варіант 4
Тема сайту: ресторан «Смак міста».

## Структура
- `restaurant-site/index.html` — головна сторінка сайту
- `Dockerfile` — контейнеризація сайту за допомогою офіційного образу nginx:alpine

## Локальна перевірка
У кореневому каталозі проєкту виконайте:
```bash
docker build -t restaurant-site .
docker run --name restaurant-site-container -d -p 8080:80 restaurant-site
```
Відкрийте `http://localhost:8080`.

Для зупинки та видалення контейнера:
```bash
docker stop restaurant-site-container
docker rm restaurant-site-container
```

## Розгортання на Render
Створіть GitHub-репозиторій, завантажте в нього файли проєкту, у Render створіть `New` → `Web Service`, підключіть репозиторій, виберіть гілку `main`, середовище `Docker` та тариф `Free`. Перевірте, що Render використовує Dockerfile у корені репозиторію, і натисніть `Deploy`.

Після успішного розгортання збережіть фактичну URL-адресу `onrender.com` у звіті. Після зміни `index.html` зробіть commit і push, а потім перевірте автоматичне повторне розгортання.

Примітка: контактні дані на сторінці демонстраційні.
