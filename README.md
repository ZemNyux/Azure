# ☁️ Azure — хмарні технології у розробці додатків

![Cloud](https://img.shields.io/badge/cloud-Microsoft%20Azure-0078D4) ![Topic](https://img.shields.io/badge/topic-%D0%A5%D0%BC%D0%B0%D1%80%D0%BD%D1%96%20%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D1%96%D1%97-blue) ![Course](https://img.shields.io/badge/course-IT%20Step%20Academy-orange) ![Direction](https://img.shields.io/badge/direction-Backend%20%C2%B7%20C%23%20%2F%20.NET-purple) ![Status](https://img.shields.io/badge/status-%F0%9F%9A%B0%20%D0%BE%D1%84%D0%BE%D1%80%D0%BC%D0%BB%D1%8F%D0%B5%D1%82%D1%81%D1%8F-yellow)

Новая глава курса: **«Хмарні технології і використання Microsoft Azure під час розробки додатків»**. После 19 уроков ООП, LINQ, EF Core и локальных консольных/WinForms-проектов переходим на новый уровень — **облако**: деплой приложений в Azure, управляемые базы данных, хранилища и serverless.

> 💡 **Идея репозитория:** здесь будут жить проекты и конспекты новой темы — всё, что связано с Azure и облачной разработкой. Репозиторий специально освобождён под неё (прежние C# ООП-проекты переехали в [CSharp](https://github.com/ZemNyux/CSharp)).

---

## 🗓️ Тема занятия

**Хмарні технології і використання Microsoft Azure під час розробки додатків**

Что за ней стоит на практике:

- **Облако вместо сервера под столом** — IaaS / PaaS / SaaS простыми словами: кто за что отвечает, а что забирает на себя Azure
- **Azure Portal** — рабочее место облачного разработчика: подписка, resource groups, ресурсы, биллинг
- **App Service** — деплой веб-приложения (ASP.NET Core) в облако парой кликов или через `az webapp`
- **Azure SQL Database** — та же EF Core, но база живёт не в LocalDB, а в managed-облаке
- **Azure Blob Storage** — хранение файлов: контейнеры, блобы, строки подключения
- **Azure Functions** — serverless: код запускается по событию, платить надо только за секунды выполнения
- **CI/CD** — автодеплой из GitHub в Azure через GitHub Actions

---

## 📂 Структура (заполняется по мере занятий)

| Папка | Что планирую | Статус |
|---|---|---|
| `notes/` | Конспекты по хмарним технологіям: модели облаков, Azure Portal, тарифы | ⏳ после субботы |
| `WebApp/` | ASP.NET Core-приложение, задеплоенное в Azure App Service | ⏳ план |
| `AzureSql/` | EF Core + Azure SQL Database вместо LocalDB | ⏳ план |
| `BlobDemo/` | Работа с Azure Blob Storage из C# | ⏳ план |
| `Functions/` | Azure Functions — первый serverless | ⏳ план |

> 🚧 Репозиторий только что оформлен под новую тему — таблицы выше это план, а не задним числом придуманные уроки. Всё реальное появится здесь после занятия.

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
