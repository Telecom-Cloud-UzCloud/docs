# CLI

**uzc** — UzCloud’ning buyruqlar satri vositasi. U serverlar, disklar, tarmoqlar, Kubernetes klasterlari, muvozanatlagichlar va billingni boshqaradi hamda **[Terraform provayderi](terraform.md)** bilan bir xil API’da ishlaydi.

## Oʻrnatish

**[Releases](https://github.com/Telecom-Cloud-UzCloud/uzcloud-cli/releases)** sahifasidan platformangiz uchun arxivni yuklab oling va `uzc` ni `PATH` dagi katalogga joylashtiring.

macOS va Linux:

```bash
VERSION=1.0.3
OS=darwin      # yoki linux
ARCH=arm64     # yoki amd64
curl -LO https://github.com/Telecom-Cloud-UzCloud/uzcloud-cli/releases/download/v$VERSION/uzcloud_cli_${VERSION}_${OS}_${ARCH}.tar.gz
tar -xzf uzcloud_cli_${VERSION}_${OS}_${ARCH}.tar.gz uzc
sudo mv uzc /usr/local/bin/
uzc version
```

Windows: `uzcloud_cli_<versiya>_windows_amd64.zip` ni yuklab oling, oching va `uzc.exe` joylashgan papkani `PATH` ga qoʻshing. Relizda Debian/Ubuntu, RHEL/Fedora va Alpine uchun `.deb`, `.rpm` va `.apk` paketlari ham bor.

Yuklab olinganni xuddi shu relizdagi `uzcloud_cli_<versiya>_SHA256SUMS` fayli bilan tekshiring:

```bash
shasum -a 256 -c uzcloud_cli_${VERSION}_SHA256SUMS --ignore-missing
```

> [!NOTE]
> macOS’da binar fayl hali notarizatsiyadan oʻtmagan. Gatekeeper uni bloklasa, `xattr -d com.apple.quarantine /usr/local/bin/uzc` ni bajaring.

## Tezkor boshlash

**[API token](api.md#api-token)** chiqaring va bajaring:

```bash
uzc init                       # tokenni hamda standart loyiha, mintaqa va toʻlov davrini saqlaydi
uzc region list
uzc plan list                  # standart mintaqadagi server tariflari
uzc template list
uzc ssh-key create laptop      # ~/.ssh/id_ed25519.pub ni yuklaydi
uzc vm create web-1 --template ubuntu-2404 --plan optimal-line-2 --ssh-key laptop --wait
uzc vm list
```

Tariflar, obrazlar va boshqa resurslar `list` buyruqlari chiqishidagi slug orqali koʻrsatiladi.

## Sozlamalar

Parametrlar ustuvorlik boʻyicha olinadi: **bayroq → muhit oʻzgaruvchisi → profil**.

| Parametr | Bayroq | Oʻzgaruvchi |
|---|---|---|
| API token | `--token` | `UZC_API_TOKEN` |
| API manzili | `--endpoint` | `UZC_API_ENDPOINT` |
| Loyiha | `--project` | `UZC_PROJECT` |
| Mintaqa | `--region` | `UZC_REGION` |
| Bulut provayderi | `--cloud-provider` | `UZC_CLOUD_PROVIDER` |
| Toʻlov davri | `--billing-cycle` | `UZC_BILLING_CYCLE` |
| Profil | `--profile, -p` | `UZC_PROFILE` |

Oʻzgaruvchilar nomlari Terraform provayderi bilan mos keladi, shuning uchun ikkala vosita bitta muhitda ishlashi mumkin. Profillar `<foydalanuvchi sozlamalari katalogi>/uzcloud/config.yaml` da `0600` huquqlari bilan saqlanadi:

```bash
uzc config set region tashkent
uzc config view
uzc init --profile staging
uzc -p staging vm list
```

## Chiqish formati

```bash
uzc vm list -o json | jq -r '.[] | select(.state=="Running") | .slug'
uzc vm list -q | xargs uzc vm stop
```

## Buyruqlar

Toʻliq roʻyxat — `uzc --help`, tafsilotlar — `uzc <buyruq> --help`. Asinxron amallar `--wait` ni qabul qiladi, buzuvchi amallar `--yes` berilmasa tasdiq soʻraydi.

Alohida buyruqqa ega boʻlmagan metodlar uchun `uzc api` bor — xuddi shu avtorizatsiya va xatolarni qayta ishlash bilan:

```bash
uzc api GET /account/balance
uzc api POST /autoscale -d @autoscale.json
```

Avtomatik toʻldirish: `uzc completion zsh|bash|fish|powershell`. Resurs nomlari ham toʻldiriladi, masalan `uzc vm stop <TAB>`.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[API](api.md)**
> - **[Terraform](terraform.md)**
