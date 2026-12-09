## 🐳 Запуск через Docker

Для запуска всего проекта (Django, PostgreSQL, Redis, Celery) одной командой:

1. Убедитесь, что у вас установлены Docker и Docker Compose.
2. Создайте файл `.env` на основе `.env.template`.
3. Запустите сборку и старт контейнеров:
   ```bash
   docker-compose up --build