# Izolyatsiyalangan tarmoqlar

**Izolyatsiyalangan tarmoq** — serverlar uchun xususiy tarmoq: ular bir-birini ichki manzillar orqali koʻradi, internetga esa tarmoqning umumiy ommaviy IP’si (source NAT) orqali chiqadi. Internetdan kiruvchi trafik standart holatda bloklangan.

Tarmoqlar **Сети** (Tarmoqlar) boʻlimidagi **Изолированные** (Izolyatsiyalangan) yorligʻida joylashgan. Har bir tarmoq uchun mintaqa, holat, CIDR, serverlar va ommaviy IP’lar koʻrsatiladi.

![Izolyatsiyalangan tarmoqlar](../../images/net-isolated-list.png)

> [!NOTE]
> Tarmoqni oldindan yoki toʻgʻridan-toʻgʻri server yaratish ustasida yaratish mumkin — **Сеть** (Tarmoq) bloki, **Изолированная** (Izolyatsiyalangan) turi.

## Tarmoq yaratish

1. **Создать сеть** (Tarmoq yaratish) ni bosing.
2. **Название сети** (Tarmoq nomi) ni kiriting va maʼlumotlar markazi mintaqasini tanlang.
3. **Сеть (CIDR)** (Tarmoq CIDR) ni belgilang, masalan `10.10.0.0/24`. Maydon ostida shlyuz va serverlar uchun manzillar oraligʻi koʻrsatiladi.
4. **Создать сеть** (Tarmoq yaratish) ni bosing.

![Tarmoq yaratish](../../images/net-isolated-create.png)

> [!IMPORTANT]
> Ushbu yorliqda yaratilgan tarmoqda internetga chiquvchi kirish standart holatda yopiq. Uni chiquvchi qoida bilan oching.

## Chiquvchi qoidalar

Chiquvchi qoidalar tarmoq serverlari tashqariga qanday trafik yuborishi mumkinligini belgilaydi. Qoidalar ruxsat bermagan hamma narsa bloklanadi. Tarmoq yonidagi **…** → **Исходящие правила** (Chiquvchi qoidalar) ni bosing.

![Chiquvchi qoidalar](../../images/net-egress.png)

Qoida qoʻshish uchun **Добавить правило** (Qoida qoʻshish) ni bosing va belgilang:

- **Откуда: ВМ этой сети** (Qayerdan: shu tarmoq VM’lari) — tarmoq ichidagi CIDR; standart holatda butun tarmoq, bitta server uchun — uning `/32` bilan manzili;
- **Куда: адрес назначения** (Qayerga: manzil) — manzil CIDR’i; boʻsh — istalgan manzil;
- **Протокол** (Protokol) va manzil portlari oraligʻi (**Порт с** … **по** — dan … gacha), masalan HTTPS uchun `443`.

![Chiquvchi qoida qoʻshish](../../images/net-egress-add.png)

> [!WARNING]
> Agar oxirgi chiquvchi qoidani oʻchirsangiz, tarmoq serverlari internetga kirish huquqini yoʻqotadi.

Kiruvchi trafik ommaviy IP’lar xavfsizlik devorida sozlanadi — **[Xavfsizlik devori](firewall.md)** ga qarang.

## Tarmoqni oʻchirish

Tarmoq yonidagi **…** → **Удалить** (Oʻchirish) ni bosing. Serverlari bor tarmoqni oʻchirib boʻlmaydi: avval serverlarni oʻchiring yoki ularni boshqa tarmoqqa oʻtkazing.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Ommaviy IP manzillar](public-ip-address.md)**
> - **[VPC](vpc-network/create-vpc-network.md)**
