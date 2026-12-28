# ⚙️ Шпаргалка по командам: Azure CLI + Docker из наших ДЗ

Вся консоль из практических работ в одном месте — чтобы перед экзаменом не листать три отчёта подряд. Каждая команда взята **из наших же отчётов** [dz2](../dz2/README.md), [dz3](../dz3/readme_md_amazon_s3.md) и [dz4](../dz4/readme_md_flask_azure_vmss.md) — имена ресурсов реальные, ничего не выдумано.

## 🔗 Откуда команды

| Раздел | Отчёт | Что там происходило |
|---|---|---|
| Подготовка CLI | [dz2](../dz2/README.md) | установка CLI, `az login`, проверка подписки |
| Static Web Apps | [dz2](../dz2/README.md) | сайт `nikita-gaber1` из репозитория HTML с автодеплоем |
| ACR + Docker | [dz4](../dz4/readme_md_flask_azure_vmss.md) | свой реестр и образ `flask-app:v1` |
| VMSS + LB + NSG | [dz4](../dz4/readme_md_flask_azure_vmss.md) | Flask за балансировщиком на двух VM |
| Пересборка на VM | [dz3](../dz3/readme_md_amazon_s3.md) | Docker-проект с S3-хранилищем |
| Очистка ресурсов | [dz4](../dz4/readme_md_flask_azure_vmss.md) | удаляем всё после сдачи, чтобы не жечь кредиты |

---

## 1. 🧰 Подготовка Azure CLI

| Команда | Зачем |
|---|---|
| `az --version` | проверить, что CLI установлен (у нас **2.94.1**) |
| `winget install -e --id Microsoft.AzureCLI` | установить / обновить CLI в Windows |
| `az login` | войти в подписку через браузер |
| `az account show --output table` | проверить активную подписку |

```bash
az --version
winget install -e --id Microsoft.AzureCLI   # если CLI ещё нет
az login                                     # откроется выбор подписки
az account show --output table               # Environment: AzureCloud, Enabled
```

> 💡 В dz2 подписка — **Azure Base Free subscription** (tenant `Default Directory`). Если подписок несколько, нужную выбирают командой `az account set --subscription <имя-или-id>`.

## 2. 🌐 Static Web Apps

```bash
# список SWA в группе (группа общая на всю подгруппу — рядом ресурсы одногруппников)
az staticwebapp list --resource-group web-application-p45-rg --output table

# адрес сайта одной строкой, без лишних полей
az staticwebapp show --name nikita-gaber1 \
  --resource-group web-application-p45-rg \
  --query "defaultHostname" --output tsv
```

Результат последней команды — `calm-glacier-0e1b90d00.8.azurestaticapps.net`. Привязка к GitHub настроена при создании ресурса: push в `main` [репозитория HTML](https://github.com/ZemNyux/HTML) → GitHub Actions деплоит сам.

## 3. 📦 Container Registry (ACR) + образ

```bash
# создать реестр (SKU Basic; у нас — polandcentral, внутри общей группы flask-rg)
az acr create --resource-group flask-rg --name flaskregistrynikita2412 --sku Basic --location polandcentral

# залогиниться в реестр с локальной машины
az acr login --name flaskregistrynikita2412

# запушить образ (тег должен совпадать с тем, что ожидает VM)
docker push flaskregistrynikita2412.azurecr.io/flask-app:v1

# проверить, что тег доехал до реестра
az acr repository show-tags --name flaskregistrynikita2412 --repository flask-app -o table
# Результат: v1
```

> ⚠️ На самой VM `az acr login` не запускают: в dz4 включён **Admin User** реестра, и контейнер ставится скриптом, который логинится через `docker login --password-stdin`. Пароль при этом не светится в открытых репозиториях — он передан внутри `--protected-settings`.

## 4. 🖥️ VMSS + Load Balancer + NSG

```bash
# группа безопасности (входящий TCP 8000 добавляется отдельным правилом Allow-LB-8000)
az network nsg create \
  --resource-group flask-rg \
  --name flask-vmss-nikita-nsg \
  --location koreacentral

# сам VMSS: Ubuntu 24.04, 2 инстанса Standard_B2ts_v2, сразу с Load Balancer и Public IP
az vmss create \
  --resource-group flask-rg \
  --name flask-vmss-nikita \
  --location koreacentral \
  --orchestration-mode Uniform \
  --security-type Standard \
  --image Ubuntu2404 \
  --vm-sku Standard_B2ts_v2 \
  --instance-count 2 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --assign-identity \
  --load-balancer flask-lb-nikita \
  --lb-sku Standard \
  --public-ip-address flask-lb-nikita-publicip \
  --backend-pool-name flask-lb-nikita-bepool \
  --nsg flask-vmss-nikita-nsg
```

После изменения модели VMSS применяем её к инстансам:

```bash
az vmss update-instances \
  --resource-group flask-rg \
  --name flask-vmss-nikita \
  --instance-ids "*"
```

> 💡 Ключевые параметры LB из dz4: probe `flask-health` — HTTP `/health` на порту `8000` с интервалом 5 сек; правило `LBRule` — проброс `80 → 8000`; outbound `flask-outbound` — 1024 порта. Теория по VMSS и балансировке — [notes6](../notes6/README.md), практика — [dz4](../dz4/readme_md_flask_azure_vmss.md).

## 5. 🔄 Проверка контейнера на инстансе и пересборка на VM

Проверка контейнера через run-command (в dz4 так смотрели `VM 0` и `VM 1`):

```bash
az vmss run-command invoke \
  --resource-group flask-rg \
  --vmss-name flask-vmss-nikita \
  --command-id RunShellScript \
  --instance-id 0 \
  --scripts "docker ps && curl -s http://localhost:8000/health"
```

Пересборка Docker-проекта прямо на VM (dz3, проект с S3-хранилищем):

```bash
docker compose build backend && docker compose up -d --force-recreate backend
```

## 6. 🧪 Быстрая проверка снаружи

```bash
curl -s http://20.196.219.106/health     # → {"status":"ok"} — Flask за Load Balancer (dz4)
```

## 7. 🧹 Очистка ресурсов после сдачи

Кредиты подписки не бесконечные — после проверки ДЗ всё удаляем (dz4):

```bash
az vmss delete -g flask-rg -n flask-vmss-nikita --yes
az network lb delete -g flask-rg -n flask-lb-nikita
az network public-ip delete -g flask-rg -n flask-lb-nikita-publicip
az network nsg delete -g flask-rg -n flask-vmss-nikita-nsg
az acr delete -g flask-rg -n flaskregistrynikita2412 --yes
```
