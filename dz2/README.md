# Деплой сайта в Azure Static Web Apps (Azure CLI + GitHub)

Отчёт о выполнении задания **«Static Web App»**.  
Сайт развёрнут в **Azure Static Web Apps**: Azure CLI установлен и проверен локально, выполнен вход в подписку, Static Web App создан со своим репозиторием [ZemNyux/HTML](https://github.com/ZemNyux/HTML), привязка к GitHub настроена при создании ресурса — деплой идёт автоматически через GitHub Actions при каждом push.

---

## 🔗 Ссылки для проверки

| Ресурс | Ссылка / значение |
| :--- | :--- |
| **Развёрнутый сайт** | [https://calm-glacier-0e1b90d00.8.azurestaticapps.net/](https://calm-glacier-0e1b90d00.8.azurestaticapps.net/) |
| **GitHub-репозиторий (источник)** | [https://github.com/ZemNyux/HTML](https://github.com/ZemNyux/HTML) |
| **Static Web App** | `nikita-gaber1` |
| **Resource Group** | `web-application-p45-rg` |

---

## ⚙️ Подготовка Azure CLI (шаги 1–4)

### 1. Проверка установленной версии CLI

<img width="963" height="446" alt="image" src="https://github.com/user-attachments/assets/01fac229-f571-4954-92d8-b3dcd876c075" />

`az --version`: azure-cli **2.94.1**, core **2.94.1**, Python 3.14.10 — вывод заканчивается сообщением «Your CLI is up-to-date».

### 2. Установка / обновление CLI через winget

<img width="1446" height="1025" alt="image" src="https://github.com/user-attachments/assets/49ef370f-064e-4d5d-b75b-be72dbe32f5a" />

```bash
winget install -e --id Microsoft.AzureCLI
```

В ответ: «Найден существующий установленный пакет. Попытка обновления установленного пакета… Доступные обновления не найдены» — CLI уже установлен и актуален, повторная установка не потребовалась.

### 3. Вход в Azure

<img width="1800" height="473" alt="image" src="https://github.com/user-attachments/assets/63ae6ebf-0a06-42cb-b249-5f70e864b0ea" />

```bash
az login
```

Открылся выбор подписки: подтверждена подписка **Azure Base Free subscription** (tenant `Default Directory`), она помечена как default.

### 4. Проверка активной подписки

<img width="1860" height="173" alt="image" src="https://github.com/user-attachments/assets/eae8a14b-f2fa-4f08-899a-c491ea61bf91" />

```bash
az account show --output table
```

Environment: `AzureCloud`, состояние подписки — `Enabled`, tenant — `Default Directory`. CLI готов к работе с ресурсами.

---

## ✅ Создание Static Web App и привязка GitHub (шаги 5–8)

Создание Static Web App и привязка GitHub уже выполнены со своим репозиторием [ZemNyux/HTML](https://github.com/ZemNyux/HTML) и именем **`nikita-gaber1`** внутри группы `web-application-p45-rg`, а workflow в GitHub Actions уже запустился автоматически.

Как устроена связка Static Web Apps + GitHub:

* при создании ресурса Azure запрашивает доступ к GitHub-аккаунту и предлагает выбрать репозиторий и ветку-источник (у нас — `main`);
* Azure сам генерирует в репозитории workflow-файл для GitHub Actions, который собирает и публикует сайт;
* дальше каждый push в ветку-источник запускает деплой без ручных действий — обновил код, сайт в Azure обновился сам.

---

## 🧪 Проверка результата (шаги 9–10)

### 9. Список Static Web Apps в группе

<img width="1741" height="451" alt="image" src="https://github.com/user-attachments/assets/89621354-a160-45d8-a64f-c37826d3c349" />

```bash
az staticwebapp list --resource-group web-application-p45-rg --output table
```

В таблице виден наш ресурс **`nikita-gaber1`**: Default Hostname `calm-glacier-0e1b90d00.8.azurestaticapps.net`, источник `main` → `https://github.com/ZemNyux/HTML`, регион East Asia, провайдер GitHub. Рядом — ресурсы одногруппников: список общий на всю группу `web-application-p45-rg`.

### 10. Получение адреса сайта одной командой

<img width="1044" height="90" alt="image" src="https://github.com/user-attachments/assets/22ddfc28-886f-44ec-9f4c-b42692330121" />

```bash
az staticwebapp show --name nikita-gaber1 \
  --resource-group web-application-p45-rg \
  --query "defaultHostname" --output tsv
```

Результат: `calm-glacier-0e1b90d00.8.azurestaticapps.net` — тот же адрес, что и в таблице выше. Сайт доступен: [https://calm-glacier-0e1b90d00.8.azurestaticapps.net/](https://calm-glacier-0e1b90d00.8.azurestaticapps.net/)
