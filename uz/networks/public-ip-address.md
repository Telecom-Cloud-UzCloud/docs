# Ommaviy IP manzillar

**Сети** (Tarmoqlar) boʻlimidagi **Публичные IP** (Ommaviy IP’lar) yorligʻida hisobning ommaviy manzillari koʻrsatiladi: manzil biriktirilgan tarmoq va serverlar.

![Ommaviy IP’lar](../../images/net-ips.png)

- **Source NAT** — tarmoqning asosiy manzili: serverlar u orqali internetga chiqadi. Unda xavfsizlik devorida portlarni ochish mumkin.
- VPC va serversiz tarmoqlarning xizmat source NAT manzillari yashirilgan (**Показать** — Koʻrsatish havolasi): ularda portlarni ochib yoki yoʻnaltirishni sozlab boʻlmaydi.
- **Qoʻshimcha manzillar** serverlarga portlarni yoʻnaltirish va statik NAT uchun kerak.

## Manzil olish

1. **Получить IP** (IP olish) ni bosing.
2. **Регион** (Mintaqa) va manzil biriktiriladigan **Сеть / VPC** (Tarmoq / VPC) ni tanlang.
3. **Получить IP** (IP olish) ni bosing.

![IP olish](../../images/net-ip-acquire.png)

Manzil IP manzillar tarifi boʻyicha soatbay toʻlanadi.

## Portlarni yoʻnaltirish

Yoʻnaltirish ommaviy IP portiga kelgan ulanishlarni tarmoq serverining portiga uzatadi. Manzil yonidagi **…** → **Настроить** (Sozlash) → **Проброс портов** (Portlarni yoʻnaltirish) yorligʻi → **Добавить проброс** (Yoʻnaltirish qoʻshish) ni bosing:

1. **Протокол** (Protokol) ni tanlang: **TCP** yoki **UDP**.
2. **Публичный порт** (Ommaviy port) va **Порт сервера** (Server porti) ni belgilang (oraliqlar mumkin).
3. **Сервер** (Server) ni tanlang va **Добавить проброс** (Yoʻnaltirish qoʻshish) ni bosing.

![Yoʻnaltirish qoʻshish](../../images/net-ip-pf-add.png)

![Yoʻnaltirish qoidalari](../../images/net-ip-pf.png)

> [!IMPORTANT]
> Yoʻnaltirish ishlashi uchun ushbu IP xavfsizlik devorida ommaviy portni oching: **…** → **Файрвол** (Xavfsizlik devori).

## Static NAT

**Настроить** (Sozlash) oynasining **Static NAT** yorligʻida manzilni toʻliq bitta serverga biriktirish mumkin: ushbu IP’ga keladigan barcha kiruvchi trafik serverga boradi, server esa internetga shu IP’dan chiqadi. Qaysi portlar ochiqligini IP xavfsizlik devori belgilaydi.

Bitta manzilda static NAT va portlarni yoʻnaltirishni birlashtirib boʻlmaydi: static NAT’ni yoqish uchun avval yoʻnaltirish qoidalarini oʻchiring.

## Xavfsizlik devori va manzilni boʻshatish

- **…** → **Файрвол** (Xavfsizlik devori) — manzil uchun kiruvchi trafik qoidalari — **[Xavfsizlik devori](firewall.md)** ga qarang.
- **…** → **Освободить** (Boʻshatish) — manzilni bulutga qaytarish. Toʻlov toʻxtaydi, manzil boshqa mijozga oʻtishi mumkin.

> [!NOTE]
> **Защищенный публичный IP** (Himoyalangan ommaviy IP) tugmasi hozircha mavjud emas.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Izolyatsiyalangan tarmoqlar](isolated-network.md)**
> - **[Server tarmogʻi](../compute/vm-settings/networks.md)**
