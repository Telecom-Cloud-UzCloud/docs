# Marketpleys

**Маркетплейс** (Marketpleys) boʻlimida UzCloud serverlarida bir necha daqiqada joylashtiriladigan tayyor ilovalar va yechimlar jamlangan: maʼlumotlar bazalari, CMS, monitoring, CI/CD, konteynerlar va boshqalar.

![Marketpleys](../../images/marketplace-page.png)

Ilovani qidiruv («Что вы хотите развернуть?» — Nimani joylashtirmoqchisiz?), **Популярные** (Ommabop) va **Что вы хотите сделать?** (Nima qilmoqchisiz?) bloklari yoki tur, murakkablik, manba va narx boʻyicha filtrlari bor **Приложения** (Ilovalar) katalogi orqali topish mumkin.

## Ilovalar

**Ilova** — oldindan oʻrnatilgan dasturiy taʼminotli server obrazi. Ilova sahifasini ochish uchun uni bosing: tavsif, tur va murakkablik, mavjud versiyalar, standart foydalanuvchi va tavsiya etilgan server konfiguratsiyasi.

![Ilova sahifasi](../../images/marketplace-app.png)

Ilovani joylashtirish uchun:

1. Versiyani tanlang va **Развернуть** (Joylashtirish) ni bosing.
2. Ilova obrazi bilan server yaratish ustasi ochiladi. Mintaqa, tarif, disk va tarmoqni tanlang — **[Virtual mashina yaratish](../compute/compute-instance.md)** ga qarang.

> [!TIP]
> Ilova sahifasidagi **tavsiya etilgan konfiguratsiya** dan kichik boʻlmagan tarif va diskni tanlang: usta standart holatda minimal tarifni taklif qiladi.

Joylashtirilgan serverlar ilova sahifasidagi **Мои развертывания** (Mening joylashtirishlarim) blokida va **Виртуальные машины** (Virtual mashinalar) boʻlimida koʻrsatiladi.

## Tayyor yechimlar

**Tayyor yechim** — odatiy vazifa uchun bir-biriga bogʻlangan bir nechta komponent konfiguratsiyasi, masalan WordPress Stack, Monitoring Stack yoki GitLab Stack. Kartochkada serverlar soni va umumiy resurslar, **Архитектура** (Arxitektura) havolasida esa yechim sxemasi koʻrsatiladi.

![Tayyor yechimlar](../../images/marketplace-solutions.png)

Yechim sahifasida komponentlar, arxitektura va **Порядок развертывания** (Joylashtirish tartibi) koʻrsatiladi. Serverlar navbat bilan yaratiladi: har bir server uchun **Создать** (Yaratish) ni bosing — kerakli obraz bilan VM yaratish ustasi ochiladi.

![Yechim sahifasi](../../images/marketplace-solution.png)

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Obrazlar va shablonlar](../templates/create-templates.md)**
> - **[Kubernetes](../kubernetes/create-kubernetes-cluster.md)**
