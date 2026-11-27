# Obrazlar va shablonlar

**Образы** (Obrazlar) boʻlimida serverlar yaratiladigan obrazlar jamlangan:

- **Мои шаблоны** (Mening shablonlarim) — tizim oʻrnatilgan disk obrazlaringiz.
- **ISO** — oʻrnatish va yuklash ISO obrazlaringiz — **[ISO obrazlar](../iso/import-iso.md)** ga qarang.
- **Каталог** (Katalog) — barcha mijozlar uchun mavjud boʻlgan bulutning tayyor obrazlari.

![Obrazlar](../../images/images-page.png)

**Shablon** — QCOW2, RAW, VHD yoki VMDK formatidagi tizim oʻrnatilgan tayyor disk obrazi. Shablondan server bir necha daqiqada yaratiladi va darhol yuklanadi.

## Katalog

**Каталог** (Katalog) yorligʻida bulut obrazlari mintaqa va kirish foydalanuvchisi bilan koʻrsatiladi. Obraz kartochkasidagi **Создать сервер** (Server yaratish) ni bosing — server yaratish ustasi shu obraz bilan ochiladi. Obrazni nomi yoki tizimi boʻyicha topish mumkin.

![Obrazlar katalogi](../../images/images-catalog.png)

## Oʻz shabloningizni roʻyxatdan oʻtkazish

Bulut obrazni havola orqali oʻzi yuklab oladi. Havola **ommaviy** va **toʻgʻridan-toʻgʻri** boʻlishi kerak: yoʻnaltirishlar va avtorizatsiyasiz, `.qcow2`, `.img`, `.raw`, `.vhd` yoki `.vmdk` faylining oʻziga.

1. **Мои шаблоны** (Mening shablonlarim) yorligʻida **Добавить шаблон** (Shablon qoʻshish) ni bosing.
2. **Проект** (Loyiha) va **Регион** (Mintaqa) ni tanlang — shablon faqat shu mintaqada mavjud boʻladi.
3. **Ссылка на файл** (Fayl havolasi), **Название** (Nom) va xohlasangiz **Описание** (Tavsif) ni kiriting.
4. **Формат** (Format) ni tanlang: **QCOW2** (KVM’ning standart, eng ixcham formati), **RAW**, **VHD** (Hyper-V / Xen) yoki **VMDK** (VMware).
5. **Контроллер диска** (Disk kontrolleri) ni tanlang: **VIRTIO** — Linux uchun eng tez, **IDE** — eski tizimlar va virtio drayverlarisiz Windows uchun, **SCSI** — SCSI kutadigan tizimlar uchun.
6. **Операционная система** (Operatsion tizim) va **Версия** (Versiya) ni tanlang. **Тип ОС (CloudStack)** (OT turi) virtual uskunani belgilaydi; ishonchingiz komil boʻlmasa, **Other Linux (64-bit)** ni qoldiring.

![Shablonni roʻyxatdan oʻtkazish](../../images/template-create-1.png)

7. Kerak boʻlsa, qoʻshimcha parametrlarni belgilang:
   - **Образ поддерживает установку пароля** (Obraz parol oʻrnatishni qoʻllab-quvvatlaydi) — obrazda bulut parolni tiklashi uchun cloud-init bor;
   - **Требует аппаратную виртуализацию (HVM)** (Apparat virtualizatsiyasini talab qiladi);
   - **Изменение CPU/RAM без перезагрузки** (CPU/RAM’ni qayta yuklamasdan oʻzgartirish).
8. Tarifni tekshiring va **Зарегистрировать** (Roʻyxatdan oʻtkazish) ni bosing.

![Shablon parametrlari](../../images/template-create-2.png)

Shablon roʻyxatda **Загрузка** (Yuklanmoqda) holati va tayyorlik foizi bilan paydo boʻladi. Shablonni saqlash soatbay toʻlanadi.

![Mening shablonlarim](../../images/templates-list.png)

> [!NOTE]
> Agar havola yoʻnaltirsa (masalan, 302 javobi) yoki avtorizatsiya talab qilsa, yuklash **Ошибка загрузки** (Yuklash xatosi) holati bilan tugaydi. Shablonni oʻchiring va toʻgʻridan-toʻgʻri havola bilan qayta roʻyxatdan oʻtkazing.

> [!IMPORTANT]
> Oʻz shabloningizdan konsolda server yaratish hozircha mumkin emas: server yaratish ustasida oʻz obrazlaringiz yorligʻi yoʻq. **[API](../developer/api.md)**, **[CLI](../developer/cli.md)** (`uzc vm create <nom> --template <shablon slug>`) yoki **[Terraform](../developer/terraform.md)** (`template` atributi; oʻz shablonlaringiz roʻyxatini `uzc_account_templates` maʼlumotlar manbai qaytaradi) dan foydalaning.

Shablonni oʻchirish uchun **…** → **Удалить** (Oʻchirish) ni bosing. Undan allaqachon yaratilgan serverlar taʼsirlanmaydi.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Virtual mashina yaratish](../compute/compute-instance.md)**
> - **[ISO obrazlar](../iso/import-iso.md)**
