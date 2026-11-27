# CLI

**uzc** — консольная утилита UzCloud. Она управляет серверами, дисками, сетями, кластерами Kubernetes, балансировщиками и биллингом и работает через тот же API, что и **[Terraform-провайдер](terraform.md)**.

## Установка

Скачайте архив для своей платформы со страницы **[Releases](https://github.com/Telecom-Cloud-UzCloud/uzcloud-cli/releases)** и положите `uzc` в каталог из `PATH`.

macOS и Linux:

```bash
VERSION=1.0.3
OS=darwin      # или linux
ARCH=arm64     # или amd64
curl -LO https://github.com/Telecom-Cloud-UzCloud/uzcloud-cli/releases/download/v$VERSION/uzcloud_cli_${VERSION}_${OS}_${ARCH}.tar.gz
tar -xzf uzcloud_cli_${VERSION}_${OS}_${ARCH}.tar.gz uzc
sudo mv uzc /usr/local/bin/
uzc version
```

Windows: скачайте `uzcloud_cli_<версия>_windows_amd64.zip`, распакуйте и добавьте папку с `uzc.exe` в `PATH`. Для Debian/Ubuntu, RHEL/Fedora и Alpine в релизе есть пакеты `.deb`, `.rpm` и `.apk`.

Проверьте загрузку по файлу `uzcloud_cli_<версия>_SHA256SUMS` из того же релиза:

```bash
shasum -a 256 -c uzcloud_cli_${VERSION}_SHA256SUMS --ignore-missing
```

> [!NOTE]
> На macOS бинарник пока не нотаризован. Если Gatekeeper его блокирует, выполните `xattr -d com.apple.quarantine /usr/local/bin/uzc`.

## Быстрый старт

Выпустите **[API-токен](api.md#api-токен)** и выполните:

```bash
uzc init                       # сохранит токен, проект, регион и период оплаты по умолчанию
uzc region list
uzc plan list                  # тарифы серверов в регионе по умолчанию
uzc template list
uzc ssh-key create laptop      # загрузит ~/.ssh/id_ed25519.pub
uzc vm create web-1 --template ubuntu-2404 --plan optimal-line-2 --ssh-key laptop --wait
uzc vm list
```

Тарифы, образы и другие ресурсы указываются по slug из вывода команд `list`.

## Настройки

Параметры берутся по приоритету: **флаг → переменная окружения → профиль**.

| Параметр | Флаг | Переменная |
|---|---|---|
| API-токен | `--token` | `UZC_API_TOKEN` |
| Адрес API | `--endpoint` | `UZC_API_ENDPOINT` |
| Проект | `--project` | `UZC_PROJECT` |
| Регион | `--region` | `UZC_REGION` |
| Облачный провайдер | `--cloud-provider` | `UZC_CLOUD_PROVIDER` |
| Период оплаты | `--billing-cycle` | `UZC_BILLING_CYCLE` |
| Профиль | `--profile, -p` | `UZC_PROFILE` |

Имена переменных совпадают с Terraform-провайдером, поэтому оба инструмента могут работать от одного окружения. Профили хранятся в `<каталог настроек пользователя>/uzcloud/config.yaml` с правами `0600`:

```bash
uzc config set region tashkent
uzc config view
uzc init --profile staging
uzc -p staging vm list
```

## Формат вывода

```bash
uzc vm list -o json | jq -r '.[] | select(.state=="Running") | .slug'
uzc vm list -q | xargs uzc vm stop
```

## Команды

Полный список — `uzc --help`, подробности — `uzc <команда> --help`. Асинхронные операции принимают `--wait`, разрушающие спрашивают подтверждение, если не передан `--yes`.

Для методов без отдельной команды есть `uzc api` — с той же авторизацией и обработкой ошибок:

```bash
uzc api GET /account/balance
uzc api POST /autoscale -d @autoscale.json
```

Автодополнение: `uzc completion zsh|bash|fish|powershell`. Имена ресурсов тоже дополняются, например `uzc vm stop <TAB>`.

> [!TIP]
> **См. также:**
>
> - **[API](api.md)**
> - **[Terraform](terraform.md)**
