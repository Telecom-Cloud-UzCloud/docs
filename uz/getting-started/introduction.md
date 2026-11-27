# Kirish

**UzCloud** — virtual mashinalar, Kubernetes klasterlari, obyektli xotira, tarmoqlar va yuklama muvozanatlagichlarini ishga tushirish uchun bulut platformasi. Barcha resurslar **[console.uzcloud.uz](https://console.uzcloud.uz)** konsolidan boshqariladi.

> [!NOTE]
> Ushbu hujjatlardagi skrinshotlar konsolning rus tilidagi interfeysida olingan, interfeys elementlari nomlari esa rus tilida, qavs ichida oʻzbekcha tarjimasi bilan berilgan. Konsolni foydalanuvchi menyusida oʻzbek tiliga oʻtkazish mumkin: **Язык / Til / Language** → **Oʻzbekcha**.

## Dashbord

Kirgandan soʻng **Дашборд** (Dashbord) ochiladi: tezkor amallar (**Создать виртуальную машину** — Virtual mashina yaratish, **Создать S3-хранилище** — S3 xotira yaratish, **Перейти в маркетплейс** — Marketpleysga oʻtish), faol serverlar soni, shu oydagi xarajatlar va toʻlanadigan summa, serverlarning bir sutkalik tarmoq trafigi va hisobdagi soʻnggi hodisalar.

![Dashbord](../../images/dashboard.png)

## Konsol tuzilishi

- **Chap panel** — konsol boʻlimlari: **Вычисления** (Hisoblash: virtual mashinalar, obrazlar, disklar, zaxira nusxalar, SSH kalitlar), **Платформа** (Platforma: Kubernetes, obyektli xotira, monitoring, marketpleys), **Сети** (Tarmoqlar: tarmoqlar, muvozanatlagichlar) va **Поддержка** (Qoʻllab-quvvatlash).
- Panel yuqorisidagi **loyiha tanlash** resurslarni loyiha boʻyicha filtrlaydi — **[Loyihalar](../projects/create-project.md)** ga qarang.
- **Sarlavha** — billing belgisi, resurslar, xizmatlar va sahifalar boʻyicha qidiruv, bildirishnomalar va **Предложить идею** (Gʻoya taklif qilish) tugmasi.
- Panel pastidagi **foydalanuvchi menyusi** — **Биллинг и баланс** (Billing va balans), **Настройки** (Sozlamalar), qorongʻi mavzu, interfeys tili (rus, oʻzbek, ingliz) va chiqish.

![Foydalanuvchi menyusi](../../images/user-menu.png)

## Kvotalar

Dashbord pastida tanlangan mintaqaning **Квоты ресурсов** (Resurs kvotalari) koʻrsatiladi: mavjud limitdan qancha server, vCPU, xotira, SSD xotira, ommaviy IP va Kubernetes klasterlari ishlatilmoqda.

![Resurs kvotalari](../../images/dashboard-quotas.png)

Limitni oshirish uchun **Увеличить квоту** (Kvotani oshirish) ni bosing, **Ресурс** (Resurs) ni tanlang, **Новый лимит** (Yangi limit) ni kiriting va **Отправить заявку** (Ariza yuborish) ni bosing. Arizani qoʻllab-quvvatlash xizmati koʻrib chiqadi; yangi limit tasdiqlangandan keyin ishlaydi.

![Kvotani oshirish arizasi](../../images/dashboard-quota-request.png)

## Nimadan boshlash kerak

1. Balansni toʻldiring — **[Billing va balans](../billing/billing-summary.md)** ga qarang.
2. SSH kalit qoʻshing — **[SSH kalitlar](../ssh-keys/ssh-keys.md)** ga qarang.
3. Server yarating — **[Virtual mashina yaratish](../compute/compute-instance.md)** ga qarang.
4. Himoyani sozlang — **[Xavfsizlik chek-listi](../security/security-checklist.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Hisob sozlamalari](profile-setup.md)**
