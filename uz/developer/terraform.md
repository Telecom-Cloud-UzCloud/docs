# Terraform

**UzCloud Terraform provayderi** infratuzilmani kod sifatida tavsiflaydi: serverlar, disklar, tarmoqlar va VPC, xavfsizlik devori qoidalari, muvozanatlagichlar, Kubernetes klasterlari, obyektli xotiralar, zaxira nusxalar va loyihalar. Provayder **[Terraform Registry](https://registry.terraform.io/providers/telecom-cloud-uzcloud/uzcloud/latest/docs)** da eʼlon qilingan — u yerda har bir resurs va maʼlumotlar manbai tavsiflangan.

## Talablar

- Terraform 1.0 yoki yangiroq.
- **[API token](api.md#api-token)**.

## Provayderni ulash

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
  # project, region, cloud_provider va billing_cycle ularda berilmagan boʻlsa resurslarga meros boʻlib oʻtadi
  region         = "tashkent"
  cloud_provider = "nimbo"
  billing_cycle  = "hourly"
}
```

Tokenni muhit oʻzgaruvchisi orqali bering — shunda u kodga tushmaydi:

```bash
export UZC_API_TOKEN=<token>
```

## Misol: loyiha, SSH kalit va server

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
  blockstorage_plan = "standard-4"   # tizim diski tarifi, uzc_plans maʼlumotlar manbaiga qarang
  network_type      = "Isolated"

  is_public = true
  ssh_key   = uzc_ssh_key.laptop.slug
}
```

Hisobingiz uchun ruxsat etilgan qiymatlarni (slug) `uzc_regions`, `uzc_templates`, `uzc_plans`, `uzc_storage_categories` va `uzc_billing_cycles` maʼlumotlar manbalari qaytaradi.

Konfiguratsiyani qoʻllang:

```bash
terraform init
terraform plan
terraform apply
```

## Xususiyatlar

- **Amallar asinxron.** Provayder bulut amalni bajarishini kutadi va u `operation_timeout_minutes` (standart 20 daqiqa yoki `UZC_OPERATION_TIMEOUT` oʻzgaruvchisi) ichida bajarilmasa, xato bilan tugaydi.
- **Koʻp atributlarni joyida oʻzgartirib boʻlmaydi.** Bunday atributni oʻzgartirish resursni qayta yaratadi — `apply` dan oldin `terraform plan` ni tekshiring. Qaysi atributlar resursni qayta yaratishi Registry’dagi har bir resurs tavsifida koʻrsatilgan.
- **Resursni oʻchirish** koʻpincha xizmatni bekor qilish arizasi sifatida rasmiylashtiriladi: provayder resurs yoʻqolguncha kutadi.
- **Kubernetes klasteri** `kubeconfig` atributini beradi, shuning uchun `kubernetes` va `helm` provayderlari xuddi shu ishga tushirishda yaratilgan klaster bilan ishlay oladi.
- **Nosozliklarni tuzatish:** `TF_LOG=DEBUG` bilan provayder API’ga barcha soʻrovlarni logga yozadi; parollar, kalitlar va kubeconfig yashiriladi.

Tayyor stsenariylar — minimal serverdan tarmoq, xotira va muvozanatlagichli toʻliq stekkacha — provayder repozitoriysining **[examples](https://github.com/Telecom-Cloud-UzCloud/terraform-provider-uzcloud/tree/main/examples)** katalogida joylashgan.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[API](api.md)**
> - **[CLI](cli.md)**
