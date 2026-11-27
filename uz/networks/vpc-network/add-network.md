# VPC quyi tarmoqlari

Har bir quyi tarmoqning VPC oraligʻi ichida oʻz manzillar oraligʻi va oʻz ACL roʻyxati bor. Quyi tarmoqlar VPC sahifasining **Подсети** (Quyi tarmoqlar) yorligʻida koʻrsatiladi: CIDR, shlyuz, niqob, biriktirilgan ACL roʻyxati va serverlar.

![Quyi tarmoqlar](../../../images/net-vpc-subnets.png)

## Quyi tarmoq qoʻshish

1. **Добавить подсеть** (Quyi tarmoq qoʻshish) ni bosing.
2. **Название** (Nom) va VPC oraligʻi ichidagi **CIDR подсети** (Quyi tarmoq CIDR) ni kiriting. Shlyuz — oraliqning birinchi manzili, serverlar qolganlarini oladi.
3. **Список ACL** (ACL roʻyxati) ni tanlang: **default_allow** — barcha trafikka ruxsat, **default_deny** — taqiq yoki oʻz roʻyxatingiz.
4. **Добавить подсеть** (Quyi tarmoq qoʻshish) ni bosing.

![Quyi tarmoq qoʻshish](../../../images/net-vpc-subnet-add.png)

Quyi tarmoqning ACL roʻyxatini almashtirish uchun quyi tarmoq kartochkasidagi uning nomini bosing. Quyi tarmoqni kartochkadagi belgilar bilan qayta nomlash yoki oʻchirish mumkin.

Serverlar quyi tarmoqqa yaratilayotganda joylashtiriladi — server yaratish ustasida **VPC** tarmoq turini, VPC’ni va quyi tarmoqni tanlang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[VPC](create-vpc-network.md)**
> - **[ACL roʻyxatlari](network-acl-list.md)**
