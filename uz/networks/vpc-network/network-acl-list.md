# ACL roʻyxatlari

**ACL roʻyxati** — VPC quyi tarmogʻining kiruvchi va chiquvchi trafigi uchun tartiblangan ruxsat va taqiq qoidalari toʻplami. Qoidalar raqam boʻyicha, kichigidan kattasiga qarab tekshiriladi; birinchi mos kelgani ishlaydi.

Roʻyxatlar VPC sahifasining **ACL** yorligʻida joylashgan. Oʻrnatilgan **default_allow** (hammasiga ruxsat) va **default_deny** (hammasi taqiqlangan) roʻyxatlarini oʻzgartirib boʻlmaydi — oʻz qoidalaringizni belgilash uchun oʻz roʻyxatingizni yarating.

![ACL roʻyxatlari](../../../images/net-vpc-acl.png)

## Roʻyxat yaratish

1. **Создать список** (Roʻyxat yaratish) ni bosing, **Название** (Nom) va xohlasangiz **Описание** (Tavsif) ni kiriting.
2. Roʻyxatni tanlang va **Добавить правило** (Qoida qoʻshish) ni bosing.
3. Belgilang:
   - **Номер** (Raqam) — tekshirish tartibi, roʻyxatdagi raqamlar takrorlanmaydi;
   - **Действие** (Amal) — **Разрешить** (Ruxsat berish) yoki **Запретить** (Taqiqlash);
   - **Направление** (Yoʻnalish) — **Входящий** (Kiruvchi) yoki **Исходящий** (Chiquvchi);
   - CIDR formatidagi manba (kiruvchi uchun) yoki manzil (chiquvchi uchun);
   - **Протокол** (Protokol) va portlar; xohlasangiz — **Описание** (Tavsif).
4. **Добавить** (Qoʻshish) ni bosing.

![Qoida qoʻshish](../../../images/net-vpc-acl-rule.png)

Roʻyxatni **Подсети** (Quyi tarmoqlar) yorligʻida quyi tarmoqqa biriktiring — **[VPC quyi tarmoqlari](add-network.md)** ga qarang.

> [!IMPORTANT]
> Agar roʻyxatda trafikka ruxsat beruvchi qoida boʻlmasa, u bloklanadi. Kiruvchi va chiquvchi trafik uchun ham qoidalar qoʻshing — masalan, serverlar yangilana olishi uchun `0.0.0.0/0` ga chiquvchi trafikka ruxsat bering.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[VPC quyi tarmoqlari](add-network.md)**
> - **[VPC](create-vpc-network.md)**
