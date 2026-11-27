# Obyektli xotira yaratish

UzCloud **obyektli xotirasi** — **Ceph** asosidagi S3 bilan mos xotira. U zaxira nusxalar, media fayllar, sayt statikasi va loglar uchun mos va istalgan S3 mijozlari hamda SDK’lar bilan ishlaydi.

Xotira — maʼlumotlar hajmi uchun kvota. Uning ichida bucketlar yaratiladi: ular bepul, faqat xotira hajmi uchun toʻlanadi.

![Obyektli xotira](../../images/os-list.png)

## Xotira yaratish

1. **Объектное хранилище** (Obyektli xotira) boʻlimini oching va **Создать хранилище** (Xotira yaratish) ni bosing.
2. **Регион** (Mintaqa) ni tanlang — u mijozlar ulanadigan S3-endpoint’ni belgilaydi.
3. **Тип хранилища** (Xotira turi) ni tanlang.
4. **Объем** (Hajm) ni GB’da belgilang — 20 GB’dan. Hajmni keyinroq oshirish mumkin.

![Mintaqa, tur va hajm](../../images/os-create-1.png)

5. **Название** (Nom) ni kiriting — uni faqat siz koʻrasiz.
6. **Период оплаты** (Toʻlov davri) ni tanlang: **Почасовая** (Soatbay), **Помесячная** (Oylik) yoki **Поквартальная** (Choraklik).
7. **Ваш заказ** (Buyurtmangiz) ni tekshiring va **Создать хранилище** (Xotira yaratish) ni bosing.

![Nom va toʻlov](../../images/os-create-2.png)

> [!NOTE]
> Oʻz hajmingiz narxi yaratilgandan keyin tarif jadvali boʻyicha hisoblanadi va xotira sahifasida koʻrsatiladi.

Yaratilgandan soʻng xotira sahifasi ochiladi. Keyin bucket yarating va kirish kalitini oling — **[Obyektli xotirani boshqarish](manage-object-storage.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[S3 orqali ulanish](connection.md)**
