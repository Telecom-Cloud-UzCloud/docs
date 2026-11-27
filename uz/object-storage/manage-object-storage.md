# Obyektli xotirani boshqarish

Xotira sahifasini ochish uchun **Объектное хранилище** (Obyektli xotira) boʻlimida uni bosing. Sahifada uchta yorliq bor: **Обзор** (Sharh), **Бакеты** (Bucketlar) va **Ключи доступа** (Kirish kalitlari). Xotirani sahifa sarlavhasidagi savat belgisi bilan oʻchirish mumkin.

## Sharh

**Обзор** (Sharh) yorligʻida band qilingan hajm, fayllar va bucketlar soni, narx, shuningdek S3 orqali ulanish parametrlari koʻrsatiladi: **Endpoint** va **Регион S3** (S3 mintaqasi), tayyor AWS CLI buyruqlari bilan.

![Xotira sharhi](../../images/os-overview.png)

Yorliq pastida **Увеличить объем** (Hajmni oshirish) bloki joylashgan: yangi hajmni kiriting va **Увеличить** (Oshirish) ni bosing. Kvotani faqat oshirish mumkin, kamaytirib boʻlmaydi.

## Kirish kalitlari

Kalit (access key va secret key) dasturlarga S3 orqali xotiraga kirish huquqini beradi. Birinchi kalit xotira bilan birga yaratiladi.

![Kirish kalitlari](../../images/os-keys.png)

- Access key yonidagi nusxa belgisi undan nusxa oladi.
- **Показать секрет** (Sirni koʻrsatish, koʻz belgisi) secret key’ni koʻrsatadi, yuklab olish belgisi esa kalitni fayl sifatida yuklab oladi.
- **Создать ключ** (Kalit yaratish) ikkinchi kalitni yaratadi. Faol kalitlar ikkitadan koʻp boʻlishi mumkin emas: ikkinchisi kalitni toʻxtalishsiz almashtirish uchun kerak.
- Savat belgisi kalitni bekor qiladi — undan foydalanayotgan dasturlar kirish huquqini yoʻqotadi.

> [!IMPORTANT]
> Secret key’ni parollar menejerida saqlang va uni kodda eʼlon qilmang. Agar kalit sizib chiqqan boʻlishi mumkin boʻlsa, yangisini yarating, dasturlarni unga oʻtkazing va eskisini bekor qiling.

## Bucketlar

**Bucket** — oʻz manzili va kirish huquqlariga ega obyektlar konteyneri.

### Bucket yaratish

1. **Бакеты** (Bucketlar) yorligʻida **Создать бакет** (Bucket yaratish) ni bosing.
2. **Имя бакета** (Bucket nomi) ni kiriting: kichik lotin harflari, raqamlar, nuqtalar va defislar, 3 dan 55 gacha belgi.
3. Kerak boʻlsa, yoqing:
   - **Версионирование** (Versiyalash) — obyektning barcha versiyalarini saqlaydi, qayta yozilgan yoki oʻchirilgan faylni tiklash mumkin — **[Obyektlarni versiyalash](buckets/versioning.md)** ga qarang;
   - **Блокировка объектов (Object Lock)** — obyektlarni oʻzgartirish va oʻchirishni taqiqlaydi; faqat yaratishda va butunlay yoqiladi — **[Object Lock](buckets/object-lock.md)** ga qarang.
4. **Создать бакет** (Bucket yaratish) ni bosing.

![Bucket yaratish](../../images/os-bucket-create.png)

> [!IMPORTANT]
> Bulut bucket nomiga hisob raqamini qoʻshadi: `demo-files`, masalan, `demo-files-000123` ga aylanadi. S3 mijozlari va SDK’larda toʻliq nomni — bucketlar roʻyxatida koʻrsatilganidek — kiriting.

Yangi bucket shaxsiy. Bucketning **…** menyusida **Сделать публичным** (Ommaviy qilish), **Копировать URL** (URL nusxasini olish) va **Удалить** (Oʻchirish) mavjud.

![Bucketlar](../../images/os-buckets.png)

### Ommaviy kirish

**Сделать публичным** (Ommaviy qilish) bucketni oʻqish uchun ochadi: internetdagi istalgan odam bucketning barcha obyektlarini havola orqali, kirish kalitlarisiz oʻqishi va yuklab olishi mumkin boʻladi.

![Ommaviy kirish](../../images/os-bucket-public.png)

Kirishni faqat ommaviy fayllari bor bucketlar uchun oching, masalan sayt statikasi bilan. Nozikroq huquqlar **[Bucket Policy](buckets/bucket-policy.md)** orqali sozlanadi.

### Bucketdagi fayllar

Fayl menejerini ochish uchun bucketni bosing. Bu yerda papkalar yaratish (**Новая папка** — Yangi papka), fayllarni yuklash (**Загрузить** — Yuklash yoki sudrab tashlash, har bir fayl uchun 100 MB gacha) va obyektlarni nomi boʻyicha qidirish mumkin.

![Bucketdagi fayllar](../../images/os-bucket-files.png)

Faylning **…** menyusida **Скачать** (Yuklab olish), **Копировать временную ссылку** (Vaqtinchalik havoladan nusxa olish, presigned URL), **Сделать публичным** (Ommaviy qilish) va **Удалить** (Oʻchirish) mavjud.

> [!WARNING]
> Konsol orqali yuklashda fayl nomiga vaqt belgisi qoʻshiladi: `index.html` `index.html-20261127055025.html` sifatida saqlanadi. Agar fayl nomlari muhim boʻlsa — masalan, **[statik sayt](buckets/static-website.md)** yoki ilovadagi havolalar uchun — fayllarni S3 mijozi orqali yuklang: **[AWS CLI](tools/aws-cli.md)**, **[rclone](tools/rclone.md)** yoki **[Cyberduck](tools/cyberduck.md)**.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[S3 orqali ulanish](connection.md)**
> - **[Obyektli xotira yaratish](create-object-storage.md)**
