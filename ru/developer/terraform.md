# Terraform

**Terraform-провайдер UzCloud** описывает инфраструктуру кодом: серверы, диски, сети и VPC, правила файрвола, балансировщики, кластеры Kubernetes, объектные хранилища, бэкапы и проекты. Провайдер опубликован в **[Terraform Registry](https://registry.terraform.io/providers/telecom-cloud-uzcloud/uzcloud/latest/docs)** — там описан каждый ресурс и источник данных.

## Требования

- Terraform 1.0 или новее.
- **[API-токен](api.md#api-токен)**.

## Подключение провайдера

```hcl
terraform {
  required_providers {
    uzc = {
      source  = "telecom-cloud-uzcloud/uzcloud"
      version = ">= 1.2.0"
    }
  }
}

provider "uzc" {
  # project, region, cloud_provider и billing_cycle наследуются ресурсами, если не заданы в них
  region         = "tashkent"
  cloud_provider = "nimbo"
  billing_cycle  = "hourly"
}
```

Токен передайте через переменную окружения — так он не попадет в код:

```bash
export UZC_API_TOKEN=<token>
```

## Пример: проект, SSH-ключ и сервер

```hcl
resource "uzc_project" "web" {
  name = "web"
}

resource "uzc_ssh_key" "laptop" {
  name       = "laptop"
  public_key = file("~/.ssh/id_ed25519.pub")
  project    = uzc_project.web.slug
}

resource "uzc_virtual_machine" "web" {
  name    = "web-1"
  project = uzc_project.web.slug

  boot_source       = "image"
  template          = "ubuntu-2404"
  plan              = "optimal-line-2"
  storage_category  = "ssd-storage"
  blockstorage_plan = "standard-4"   # тариф системного диска, см. источник данных uzc_plans
  network_type      = "Isolated"

  is_public = true
  ssh_key   = uzc_ssh_key.laptop.slug
}
```

Допустимые значения (slug) для вашего аккаунта возвращают источники данных `uzc_regions`, `uzc_templates`, `uzc_plans`, `uzc_storage_categories` и `uzc_billing_cycles`.

Примените конфигурацию:

```bash
terraform init
terraform plan
terraform apply
```

## Особенности

- **Операции асинхронные.** Провайдер ждет, пока облако выполнит операцию, и завершается с ошибкой, если она не выполнилась за `operation_timeout_minutes` (по умолчанию 20 минут, или переменная `UZC_OPERATION_TIMEOUT`).
- **Многие атрибуты нельзя изменить на месте.** Смена такого атрибута пересоздает ресурс — проверяйте `terraform plan` перед `apply`. Какие атрибуты пересоздают ресурс, указано в описании каждого ресурса в Registry.
- **Удаление ресурса** часто оформляется как заявка на отмену услуги: провайдер ждет, пока ресурс исчезнет.
- **Кластер Kubernetes** отдает атрибут `kubeconfig`, поэтому провайдеры `kubernetes` и `helm` могут работать с кластером, созданным в том же запуске.
- **Отладка:** с `TF_LOG=DEBUG` провайдер пишет в лог все запросы к API; пароли, ключи и kubeconfig маскируются.

Готовые сценарии — от минимального сервера до полного стека с сетью, хранилищем и балансировщиком — лежат в каталоге **[examples](https://github.com/Telecom-Cloud-UzCloud/terraform-provider-uzcloud/tree/main/examples)** репозитория провайдера.

> [!TIP]
> **См. также:**
>
> - **[API](api.md)**
> - **[CLI](cli.md)**
