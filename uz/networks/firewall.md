# Xavfsizlik devori

**Сети** (Tarmoqlar) boʻlimidagi **Файрвол** (Xavfsizlik devori) yorligʻida hisobning barcha trafik qoidalari jamlangan. Ular uch guruhga boʻlinadi.

![Xavfsizlik devori](../../images/net-firewall.png)

## Kiruvchi trafik (ommaviy IP’lar)

Izolyatsiyalangan tarmoq standart holatda internetdan keladigan barcha kiruvchi trafikni bloklaydi. Servis ochiq boʻlishi uchun tarmoqning ommaviy IP’sida kerakli portlarni oching: manzil yonidagi **Правила** (Qoidalar) ni bosing va qoida qoʻshing — protokol, manba (CIDR) va portlar.

![Qoida qoʻshish](../../images/vm-firewall-add.png)

Xuddi shu qoidalar **Публичные IP** (Ommaviy IP’lar) yorligʻidagi manzil menyusida va server sahifasida mavjud — **[Server xavfsizlik devori](../compute/vm-settings/firewall.md)** ga qarang.

## Chiquvchi trafik (tarmoqlar)

Har bir izolyatsiyalangan tarmoq uchun serverlar tashqariga murojaat qilishda qaysi manzil va portlardan foydalanishi mumkinligi belgilanadi. Tarmoq yonidagi **Исходящие правила** (Chiquvchi qoidalar) ni bosing — **[Izolyatsiyalangan tarmoqlar](isolated-network.md#chiquvchi-qoidalar)** ga qarang.

## VPC ACL’lari

VPC’da buning oʻrniga ACL roʻyxatlari ishlatiladi: kiruvchi va chiquvchi trafik uchun quyi tarmoqlarga biriktiriladigan tartiblangan ruxsat va taqiq qoidalari. VPC yonidagi **Открыть ACL** (ACL’ni ochish) ni bosing — **[ACL roʻyxatlari](vpc-network/network-acl-list.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Tarmoqqa kirish](../security/network-access.md)**
