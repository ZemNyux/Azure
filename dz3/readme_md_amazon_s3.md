# Подключение Amazon S3 для хранения медиафайлов (Django/DRF)

Отчёт по выполнению домашнего задания: **«Використати s3 bucket»** — миграция хранения вложений задач с Azure Blob Storage на **Amazon S3** в развёрнутом Docker-проекте на Azure VM.

---

## 🔗 Ссылки для проверки

| Ресурс | Ссылка |
| :--- | :--- |
| **Рабочий сайт** | [http://20.240.249.149](http://20.240.249.149) |
| **GitHub-репозиторий (коммиты)** | [https://github.com/kasatjk/azure-drf-proj/commits/main/](https://github.com/kasatjk/azure-drf-proj/commits/main/) |
| **Скриншот: открытие файла по подписанной S3-ссылке** | [https://ibb.co/9kVfX7yy](https://ibb.co/9kVfX7yy) |
| **Скриншот: консоль AWS S3 (содержимое бакета)** | [https://ibb.co/TjSjnbk](https://ibb.co/TjSjnbk) |

---

## ✅ Что было сделано

1. **Настройка инфраструктуры AWS S3 и IAM:**
   - Создан приватный S3 bucket **`nikita-tasks-media-2026`** в регионе **`eu-north-1`** (Europe / Stockholm).
   - Создан отдельный IAM-пользователь **`django-s3-user`** с политикой `AmazonS3FullAccess`.
   - Сгенерированы `Access Key ID` и `Secret Access Key` для программного доступа со стороны бэкенда (ключи хранятся только в `.env` на сервере и локально, в Git-репозиторий не загружаются).

2. **Интеграция S3 в Django/DRF (`backend`):**
   - В `backend/requirements.txt` добавлены библиотеки `boto3` и `django-storages`.
   - В `backend/config/settings.py` реализовано переключение хранилища через переменную окружения `USE_S3_STORAGE` (при `USE_AZURE_STORAGE=0` и `USE_S3_STORAGE=1`).
   - Настроены региональный endpoint (`https://s3.eu-north-1.amazonaws.com`) и подпись запросов **`s3v4`** (`AWS_QUERYSTRING_AUTH = True`), чтобы Django корректно формировал временные подписанные ссылки для приватного бакета.

3. **Обновление Docker-окружения и деплой на VM:**
   - В `docker-compose.yml` для сервиса `backend` проброшены переменные окружения `USE_AZURE_STORAGE`, `USE_S3_STORAGE` и `AWS_*`.
   - На Azure VM пересобран и перезапущен контейнер `backend` (`docker compose build backend && docker compose up -d --force-recreate backend`).
   - Проверена работа через `default_storage` (`storages.backends.s3.S3Storage`) и загрузка реального файла через веб-интерфейс.

---

## ⚙️ Переменные окружения (пример без секретов)

```env
USE_AZURE_STORAGE=0
USE_S3_STORAGE=1
AWS_ACCESS_KEY_ID=<YOUR_ACCESS_KEY_ID>
AWS_SECRET_ACCESS_KEY=<YOUR_SECRET_ACCESS_KEY>
AWS_STORAGE_BUCKET_NAME=nikita-tasks-media-2026
AWS_S3_REGION_NAME=eu-north-1
```

---

## 📸 Подтверждение работы

- **Открытие вложения с сайта по подписанной ссылке AWS4-HMAC-SHA256:** [https://ibb.co/9kVfX7yy](https://ibb.co/9kVfX7yy)
- **Файл в бакете `nikita-tasks-media-2026` (`eu-north-1`) в консоли AWS S3:** [https://ibb.co/TjSjnbk](https://ibb.co/TjSjnbk)