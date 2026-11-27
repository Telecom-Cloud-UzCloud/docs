# VPC

**VPC** (Virtual Private Cloud) — oʻz routeriga ega xususiy tarmoq. VPC ichida VPC oraligʻidagi manzillar bilan quyi tarmoqlar (tiers) yaratiladi; quyi tarmoqlar orasidagi va internetga trafik router orqali oʻtadi va ACL roʻyxatlari bilan filtrlanadi. Site-to-site VPN va xususiy shlyuzlar ham VPC routeri orqali ulanadi.

VPC’lar **Сети** (Tarmoqlar) boʻlimidagi **VPC** yorligʻida joylashgan. Yangi VPC’ni shu yerda yoki server yaratish ustasida yaratish mumkin — **Сеть** (Tarmoq) bloki, **VPC** turi.

## VPC yaratish

1. **VPC** yorligʻida **Создать VPC** (VPC yaratish) ni bosing.
2. **Название** (Nom) ni kiriting va **Регион** (Mintaqa) ni tanlang.
3. **Диапазон VPC (CIDR)** (VPC oraligʻi) ni belgilang — `/8` dan `/28` gacha xususiy oraliq, masalan `192.168.0.0/16`. Quyi tarmoqlar undan ajratiladi.
4. **Создать VPC** (VPC yaratish) ni bosing. Birinchi `/24` quyi tarmoq darhol yaratiladi.

![VPC yaratish](../../../images/net-vpc-create.png)

> [!NOTE]
> VPC routeri alohida toʻlanadi — tarif **Обзор** (Sharh) yorligʻida koʻrsatilgan.

## VPC sahifasi

VPC sahifasini ochish uchun uni bosing. Sarlavhada **Переименовать** (Nomini oʻzgartirish), **Перезапустить роутер** (Routerni qayta ishga tushirish) va oʻchirish tugmalari bor (VPC’ni faqat quyi tarmoqlarsiz oʻchirish mumkin).

Sahifa yorliqlari:

- **Обзор** (Sharh) — quyi tarmoqlar va serverlar soni, internetga chiqish manzili (router source NAT) va xususiyatlar: CIDR, mintaqa, loyiha, router tarifi, DNS domeni.
- **Подсети** (Quyi tarmoqlar) — **[VPC quyi tarmoqlari](add-network.md)** ga qarang.
- **ACL** — **[ACL roʻyxatlari](network-acl-list.md)** ga qarang.
- **Маршруты** (Marshrutlar) va **Частные шлюзы** (Xususiy shlyuzlar) — **[Marshrutlar va xususiy shlyuzlar](routes.md)** ga qarang.
- **VPN** — **[VPC VPN shlyuzi](vpn-gateway.md)** ga qarang.

![VPC sharhi](../../../images/net-vpc-overview.png)

> [!IMPORTANT]
> Router source NAT manzilida kiruvchi portlar ochilmaydi. VPC’dan servisni eʼlon qilish uchun qoʻshimcha ommaviy IP oling va portlarni yoʻnaltirish yoki static NAT’ni sozlang — **[Ommaviy IP manzillar](../public-ip-address.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[VPC quyi tarmoqlari](add-network.md)**
> - **[ACL roʻyxatlari](network-acl-list.md)**
