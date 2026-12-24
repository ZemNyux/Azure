# Flask на Azure Virtual Machine Scale Sets (VMSS)

---

## 🔗 Ссылки для проверки

| Ресурс | Ссылка / значение |
| :--- | :--- |
| **Публичный адрес** | [http://20.196.219.106](http://20.196.219.106) |
| **Health-check** | [http://20.196.219.106/health](http://20.196.219.106/health) → `{"status":"ok"}` |

---

## 🧱 Инфраструктура

| Компонент | Имя / Значение | Параметры |
| :--- | :--- | :--- |
| **Resource Group** | `flask-rg` | Общая группа ресурсов подписки `Azure subscription 1` |
| **Container Registry** | `flaskregistrynikita2412` | SKU: `Basic`, регион: `polandcentral`, образ: `flask-app:v1` |
| **VM Scale Set** | `flask-vmss-nikita` | Регион: `koreacentral`, `Uniform`, `Standard`, Ubuntu 24.04 LTS, `Standard_B2ts_v2`, `2` инстанса |
| **Managed Identity** | System-assigned | Включена на `flask-vmss-nikita` |
| **Load Balancer** | `flask-lb-nikita` | SKU: `Standard`, Backend pool: `flask-lb-nikita-bepool` |
| **Public IP** | `flask-lb-nikita-publicip` | `20.196.219.106` |
| **Health Probe** | `flask-health` | HTTP, порт `8000`, путь `/health`, интервал `5` сек |
| **LB Rule** | `LBRule` | TCP `80 → 8000`, `disable-outbound-snat: true` |
| **Outbound Rule** | `flask-outbound` | Протокол: `All`, `1024` outbound-порта |
| **NSG** | `flask-vmss-nikita-nsg` | Правило `Allow-LB-8000` (Inbound TCP `8000`, source `*`) |
| **Extension** | `CustomScript` v2.1 | `Microsoft.Azure.Extensions`, передача скрипта через `--protected-settings` |

---

## ✅ Что было сделано

### 1. Локальная проверка Docker-образа
Проверены локальный образ `flask-app:v1` и работа контейнера. Эндпоинт `http://localhost:8000/health` возвращает `{"status":"ok"}`.

### 2. Создание Azure Container Registry и загрузка образа
Создать отдельную Resource Group не позволили права на уровне подписки (`AuthorizationFailed`), поэтому свой реестр создан внутри `flask-rg` в регионе `polandcentral`:

```bash
az acr create --resource-group flask-rg --name flaskregistrynikita2412 --sku Basic --location polandcentral
az acr login --name flaskregistrynikita2412
docker push flaskregistrynikita2412.azurecr.io/flask-app:v1
```

Проверка тега:
```bash
az acr repository show-tags --name flaskregistrynikita2412 --repository flask-app -o table
# Результат: v1
```

<img width="660" height="250" alt="image" src="https://github.com/user-attachments/assets/9e5ad123-cc70-467c-98fd-ba00dbd75a4f" />


### 3. Выбор региона и создание VMSS + Load Balancer + NSG
В `polandcentral` линейка `Standard_B1*` была ограничена подпиской, а в `eastasia` уже была занята квота `4 / 4` vCPU. В **`koreacentral`** нашлась свободная квота (`0 / 4` vCPU) и бюджетный размер **`Standard_B2ts_v2`**.

Сначала создана группа безопасности `flask-vmss-nikita-nsg`, затем развёрнуты VMSS и Load Balancer:

```bash
az network nsg create \
  --resource-group flask-rg \
  --name flask-vmss-nikita-nsg \
  --location koreacentral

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

### 4. Настройка Load Balancer и NSG
Для выхода VM в интернет (нужно для `apt-get` и `docker pull`), проверки состояния и проброса HTTP-трафика настроены:
* **Health probe** `flask-health` — HTTP `/health`, порт `8000`, интервал `5` сек.
* <img width="834" height="55" alt="image" src="https://github.com/user-attachments/assets/e98b530c-69ee-4031-9486-dbec1dfaa13b" />

* **Outbound rule** `flask-outbound` — протокол `All`, `1024` порта на `flask-lb-nikita-bepool`.
* **Load balancing rule** `LBRule` — обновлён проброс `80 → 8000` с `flask-health` и `--disable-outbound-snat true`.
* **NSG rule** `Allow-LB-8000` — входящий TCP-трафик на порт `8000`.

> При проверке выяснилось, что тег `AzureLoadBalancer` в NSG пропускает только Health Probes, а клиентский трафик через балансировщик отбрасывался по таймауту. После обновления `source-address-prefixes` на `*` доступ через балансировщик заработал (у самих VM публичных IP нет).

### 5. Автоматическая установка Docker и запуск Flask (`CustomScript`)
Вместо ручного назначения роли `AcrPull` (у аккаунта нет права `Microsoft.Authorization/roleAssignments/write` в общей подписке) включён **Admin User** на `flaskregistrynikita2412`. Скрипт установки передан в зашифрованном виде через `--protected-settings` (base64):

* обновляет пакеты и ставит `docker.io`, включает сервис `docker`;
* логинится в `flaskregistrynikita2412.azurecr.io` через `--password-stdin`;
* скачивает `flaskregistrynikita2412.azurecr.io/flask-app:v1`;
* запускает контейнер `flask-app` с `--restart always` и пробросом `-p 8000:8000`.

После установки расширения выполнено обновление обоих инстансов:
```bash
az vmss update-instances \
  --resource-group flask-rg \
  --name flask-vmss-nikita \
  --instance-ids "*"
```

---

## 🧪 Проверка работы

1. **На обеих VM (`VM 0` и `VM 1`)** через `az vmss run-command invoke`:
   * `flask-app` в статусе `Up`
   * `curl http://localhost:8000/health` → `{"status":"ok"}`
2. **Снаружи через Load Balancer:**
   * `curl -s http://20.196.219.106/health` → `{"status":"ok"}`
   * В браузере `http://20.196.219.106` отдаёт `{"status":"ok"}`.

<img width="888" height="330" alt="image" src="https://github.com/user-attachments/assets/6fc663b0-6e3e-46c1-9d01-f851c25eb51a" />


---

## ⚠️ Особенности и отличия от методички

* **Доступ к ACR:** Managed Identity на `flask-vmss-nikita` включена, однако выдать роль `AcrPull` не позволили права общей подписки (`roleAssignments/write`). Вместо этого использован Admin User с передачей пароля в зашифрованном `--protected-settings`.
* **Хранение скрипта:** вместо публичного GitHub-репозитория с `customConfig.json` и `raw`-ссылкой скрипт передан напрямую через `--protected-settings`, чтобы не публиковать учётные данные в открытом доступе.
* **Autoscale по CPU:** не входит в объём текущего задания (до 6-й страницы включительно). Кроме того, в общей подписке не зарегистрирован провайдер `Microsoft.Insights`, а прав на его регистрацию у текущего аккаунта нет.


* **(Дополнительно)Есть разница между мною и коллегой** У коллеги в скрипте ставка на уже выданную роль AcrPull (что дало возможность использовать публичный GitHub и customConfig.json строго по методичке) - https://github.com/AlexDrts/flask-deployment/tree/master. A у меня без прав на roleAssignments/write пришлось идти через Admin User и зашифрованный --protected-settings — но результат в итоге один и тот же, причём мой вариант ещё и не светится в открытом доступе.



---

## 🧹 Очистка ресурсов (после сдачи)

Чтобы не расходовать кредиты подписки после проверки работы:

```bash
az vmss delete -g flask-rg -n flask-vmss-nikita --yes
az network lb delete -g flask-rg -n flask-lb-nikita
az network public-ip delete -g flask-rg -n flask-lb-nikita-publicip
az network nsg delete -g flask-rg -n flask-vmss-nikita-nsg
az acr delete -g flask-rg -n flaskregistrynikita2412 --yes
```
