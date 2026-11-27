# API

Konsolning barcha imkoniyatlari UzCloud REST API orqali mavjud: serverlar, disklar, tarmoqlar, Kubernetes, muvozanatlagichlar, zaxira nusxalar, billing va boshqalar. **[CLI](cli.md)** va **[Terraform provayderi](terraform.md)** ham shu API’da ishlaydi.

## API hujjatlari

| Spetsifikatsiya | Nimani tavsiflaydi |
|---|---|
| **[Bulut](https://api.uzcloud.uz/api/docs/nimbo)** | serverlar, disklar, snapshotlar, zaxira nusxalar, tarmoqlar, VPC, VPN, Kubernetes, muvozanatlagichlar, billing, loyihalar, profil |
| **[Obyektli xotira](https://api.uzcloud.uz/api/docs/ceph)** | xotiralar yaratish, bucketlar va kirish kalitlari |

Hujjatlar Swagger UI’da eʼlon qilingan: unda metodlar, parametrlar va javob misollari keltirilgan, soʻrovni esa toʻgʻridan-toʻgʻri sahifadan bajarish mumkin — **Authorize** ni bosing va tokenni qoʻying.

Bucketlardagi fayllar bilan ishlash uchun S3 API’dan foydalaning — **[S3 orqali ulanish](../object-storage/connection.md)** ga qarang.

## API token

Barcha vositalar hisobingiz nomidan shaxsiy API token orqali ishlaydi.

1. **Настройки** (Sozlamalar) → **Безопасность** (Xavfsizlik) yorligʻini oching.
2. **API-токен** (API token) blokida **Включить доступ по API** (API orqali kirishni yoqish) ni bosing va tokendan nusxa oling.

![API token](../../images/settings-security.png)

> [!IMPORTANT]
> - Token hisobingiz bilan bir xil huquqlarni beradi. Uni parol kabi saqlang: sirlar menejerida yoki muhit oʻzgaruvchisida, lekin kodda emas.
> - Tokenning amal qilish muddati bor. Avval ishlagan soʻrovlar `401 Unauthorized` qaytara boshlasa, tokenni qayta chiqaring.

## Soʻrovlar

- API manzili: `https://api.uzcloud.uz/api`.
- Avtorizatsiya: `Authorization: Bearer <token>` sarlavhasi.
- Format: JSON, `Accept: application/json` sarlavhasi.

Serverlar roʻyxati:

```bash
export UZC_API_TOKEN=<token>

curl -s https://api.uzcloud.uz/api/virtual-machines \
  -H "Authorization: Bearer $UZC_API_TOKEN" \
  -H "Accept: application/json"
```

Barcha javoblar bir xil tuzilishga ega: `status` (`Success` yoki `Error`), `message` va natija bilan `data`.

```json
{"status": "Error", "message": "Unauthenticated.", "data": null}
```

Resurslarga **slug** — API javobidagi qisqa nom orqali murojaat qilinadi, masalan `/virtual-machines/demo-web-01`.

## Asinxron amallar

Koʻp soʻrovlar — yaratish, oʻchirish, tarifni oʻzgartirish — bulutda faqat amalni boshlaydi. Javob darhol keladi, resurs esa biroz vaqtdan keyin oʻzgaradi. Natijani kutish uchun resurs holatini vaqti-vaqti bilan soʻrang. CLI va Terraform buni oʻzi bajaradi.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[CLI](cli.md)**
> - **[Terraform](terraform.md)**
