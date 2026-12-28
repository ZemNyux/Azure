# ☁️ Azure — хмарні технології у розробці додатків

![Cloud](https://img.shields.io/badge/cloud-Microsoft%20Azure-0078D4) ![Topic](https://img.shields.io/badge/topic-%D0%A5%D0%BC%D0%B0%D1%80%D0%BD%D1%96%20%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D1%96%D1%97-blue) ![Course](https://img.shields.io/badge/course-IT%20Step%20Academy-orange) ![Direction](https://img.shields.io/badge/direction-Backend%20%C2%B7%20C%23%20%2F%20.NET-purple) ![Status](https://img.shields.io/badge/status-%F0%9F%9A%80%20in%20progress-green)

Новая глава курса: **«Хмарні технології і використання Microsoft Azure під час розробки додатків»**. После 19 уроков ООП, LINQ, EF Core и локальных консольных/WinForms-проектов переходим на новый уровень — **облако**: деплой приложений в Azure, управляемые базы данных, хранилища и serverless.

> 💡 **Идея репозитория:** здесь живут конспекты, домашние задания и проекты облачной темы — всё, что связано с Azure и облачной разработкой. Репозиторий специально освобождён под неё (прежние C# ООП-проекты переехали в [CSharp](https://github.com/ZemNyux/CSharp)).

---

## 📂 Структура репозитория

### 📝 Конспекты (notes)

| Конспект | Темы |
|---|---|
| [`notes/`](notes/README.md) | Введение в облака: IaaS / PaaS / SaaS, модели ответственности, знакомство с Azure Portal |
| [`notes2/`](notes2/README.md) | Сравнение облачных провайдеров: AWS vs Azure vs GCP, критерии выбора платформы |
| [`notes3/`](notes3/README.md) | Архитектура Azure: иерархия ресурсов (Resource Group, Subscription, Management Group), регионы и Region Pairs, Availability Zones, ключевые сервисы, контейнеры (ACI, AKS, ACR), виртуальные машины |
| [`notes4/`](notes4/README.md) | Azure Storage (Blob, File, Queue, Table, Disk, репликация, access tiers), HTTP/HTTPS (SSL/TLS, TLS handshake), кодирование (Base64), шифрование (симметричное и асимметричное) и хеширование |
| [`notes5/`](notes5/README.md) | Azure Storage изнутри: глубокий разбор пяти сервисов — Blob (бинарные объекты), File (оплата pay-as-you-go vs Google Диск), Queue (асинхронные очереди, FIFO, RabbitMQ), Table (нереляционная база «ключ–значение»), Disk (диски для VM) |
| [`notes6/`](notes6/README.md) | Масштабирование и балансировка: VM Scale Sets (вертикальное vs горизонтальное, режимы Uniform / Flexible, autoscale по метрикам и расписанию) и Load Balancing (frontend IP, backend pool, health probes, правила) |

### 📚 Домашние задания (ДЗ)

| Папка | Что внутри |
|---|---|
| [`dz1/`](dz1/) | Лабораторная «On-Premises»: проект физического сервера для EduSpace — спецификация комплектующих, кошторис в USD по ценам Софии, RAID и резервное копирование |
| [`dz2/`](dz2/) | Azure Static Web Apps: установка Azure CLI (winget, `az login`), создание Static Web App `nikita-gaber1` с привязкой GitHub-репозитория HTML и автодеплоем через GitHub Actions |
| [`dz3/`](dz3/) | Amazon S3 bucket: подключение S3 для хранения медиафайлов Django/DRF-проекта, миграция с Azure Blob Storage, IAM-пользователь и подписанные ссылки |
| [`dz4/`](dz4/) | VM Scale Sets и Load Balancing: Flask-приложение из приватного ACR на двух VM в VMSS за Azure Load Balancer, деплой через `CustomScript` |

### ⚙️ Шпаргалки

| Файл | Что внутри |
|---|---|
| [`cli-cheatsheet/`](cli-cheatsheet/README.md) | Все команды из практических работ в одном месте: подготовка Azure CLI, Static Web Apps, ACR + Docker, VMSS + LB + NSG, пересборка контейнера на VM, очистка ресурсов после сдачи |

---

## 🗓️ Темы занятий на практике

- **Облако вместо сервера под столом** — IaaS / PaaS / SaaS простыми словами: кто за что отвечает, а что забирает на себя Azure
- **Azure Portal** — рабочее место облачного разработчика: подписка, resource groups, ресурсы, биллинг
- **App Service** — деплой веб-приложения (ASP.NET Core) в облако парой кликов или через `az webapp`
- **Azure SQL Database** — та же EF Core, но база живёт не в LocalDB, а в managed-облаке
- **Azure Blob Storage** — хранение файлов: контейнеры, блобы, строки подключения
- **Azure Functions** — serverless: код запускается по событию, платить надо только за секунды выполнения
- **CI/CD** — автодеплой из GitHub в Azure через GitHub Actions

---

## 🔗 Контекст курса

| Репозиторий | Что внутри |
|---|---|
| [CSharp](https://github.com/ZemNyux/CSharp) | Полный курс ООП C#: уроки 1–19, ДЗ, финальный проект «интернет-магазин», EF Core, LINQ |
| [DB](https://github.com/ZemNyux/DB) | Win32 API, потоки, сокеты, EF Core Database First |
| [VSC](https://github.com/ZemNyux/VSC) | Веб-курс: HTML/CSS/JS |
| [ReactProject](https://github.com/ZemNyux/ReactProject) | City Morgue shop: React 18 + Redux Toolkit |
| [JS35](https://github.com/ZemNyux/JS35) | Firebase Firestore: студенты в реальном времени |

Логика курса выстраивается красиво: сначала **локальные приложения** (CSharp), потом **локальные базы** (DB), Firebase как «облако для ленивых» (JS35) — и теперь полноценное **облако Microsoft Azure**, где будут жить и приложение, и база, и файлы.

---

## 📝 Заметка на полях

- **Название репозитория** — история загадочная: когда-то это была папка-одиночка `-`, случайно завалявшаяся с C#-проектом внутри. Проект переехал в [CSharp](https://github.com/ZemNyux/CSharp), а пустой репозиторий получил второй шанс как дом новой облачной темы. Мораль: не удаляй репозитории до субботы 🙂
- **Практика на занятии** потребует Azure-аккаунта: студенческая подписка (Azure for Students, $100 без карты) — самый удобный вариант, обычная free-подписка тоже подойдёт для уроков.
