# Virtual mashina yaratish

**Virtual mashina** (server) — oʻz protsessori, xotirasi va diskiga ega bulutli kompyuter. Unda saytlar, ilovalar, maʼlumotlar bazalari va boshqa xizmatlarni ishga tushirish mumkin.

> [!NOTE]
> Ushbu hujjatlardagi skrinshotlar va tugmalar nomlari konsolning rus tilidagi interfeysi uchun berilgan. Qavs ichida tarjimasi keltirilgan.

---

### Yaratish shaklini oching

- Chap menyuning **Вычисления** (Hisoblash) boʻlimida **Виртуальные машины** (Virtual mashinalar) ni tanlang.
- **Создать новую** (Yangi yaratish) tugmasini bosing. Serverni **Дашборд** (Boshqaruv paneli) dan **Создать виртуальную машину** tugmasi bilan ham yaratish mumkin.

![Virtual mashinalar roʻyxati](../../images/vm-list.png)

Shakl bir nechta blokdan iborat. Oʻngdagi **Ваш заказ** (Buyurtmangiz) blokida tanlangan konfiguratsiya narxi darhol qayta hisoblanadi.

### Mintaqa va loyiha

- Server ishlaydigan mintaqani tanlang: **TASHKENT** yoki **FERGANA**.
- **Назначение проекта** (Loyiha) maydonida loyihani tanlang yoki **Новый проект** (Yangi loyiha) tugmasi bilan yangisini yarating.

![Mintaqa va loyiha](../../images/vm-create-region.png)

### Obraz

- Yorliqni tanlang: **Дистрибутивы** (Linux distributivlari), **Windows** yoki **Приложения** (oldindan oʻrnatilgan dasturli obrazlar).
- Operatsion tizim va uning versiyasini tanlang.

![Obraz](../../images/vm-create-image.png)

### Tarif

- Kerakli vCPU soni va xotira hajmiga ega tarifni tanlang. Har bir tarif uchun oylik va soatlik narx koʻrsatilgan.
- Tariflar **CPU** va **GPU** yorliqlari hamda turlar boʻyicha guruhlangan: **Общего назначения** (umumiy maqsadli), **CPU-оптимизированные** (CPU uchun optimallashtirilgan), **С большим объемом памяти** (katta xotirali). Barcha tariflarni koʻrish uchun **Показать все** (Hammasini koʻrsatish) ni bosing.
- Oʻz vCPU soni va xotira hajmini belgilash uchun **Свой** (Oʻzingizniki) yorligʻini tanlang.

![Tarif](../../images/vm-create-plan.png)

### Disk

- Tizim diski turini tanlang: **SSD Storage**, **HDD Storage** yoki **NVMe**.
- **Объем диска** (disk hajmi) ni 10 dan 500 GB gacha belgilang. Disk xotira tarifi boʻyicha toʻlanadi va umumiy narxga kiradi.

![Disk](../../images/vm-create-disk.png)

### Tarmoq

Server ulanadigan tarmoqni tanlang:

- **Изолированная сеть** (Izolyatsiya qilingan tarmoq) — virtual routerga ega yangi izolyatsiya qilingan tarmoq yaratiladi.
- **VPC** — server bilan birga bitta quyi tarmoqli (tier) yangi VPC yaratiladi.
- **Существующая сеть** (Mavjud tarmoq) — server **Сети** (Tarmoqlar) boʻlimida avval yaratilgan tarmoqqa ulanadi.
- **Публичная сеть** (Ommaviy tarmoq) — server izolyatsiya qilingan tarmoqsiz darhol Internet-TAS tarmogʻida ommaviy IP oladi.

Qoʻshimcha parametrlar:

- **Задать свой диапазон адресов (CIDR)** — oʻz manzillar oraligʻingizni belgilash; standart holatda manzillar avtomatik beriladi.
- **Публичный IP-адрес** (Ommaviy IP manzil) — server internetdan ochiq boʻlishi kerak boʻlsa, yoqing. Ommaviy IP boʻlmasa, server faqat oʻz tarmogʻidan ochiq boʻladi va internetga NAT orqali chiqadi. IP’ni keyinroq ham ulash mumkin.

![Tarmoq](../../images/vm-create-network.png)

### SSH kalit

- **Вход по паролю** (Parol orqali kirish) — root paroli avtomatik yaratiladi va server sahifasida koʻrsatiladi.
- **Добавить новый ключ** (Yangi kalit qoʻshish) — ommaviy SSH kalitni kiriting. U **SSH ключи** (SSH kalitlar) boʻlimida saqlanadi va serverga qoʻshiladi. Bu xavfsizroq variant — **[SSH himoyasi](../security/ssh-hardening.md)** ga qarang.

![SSH kalit](../../images/vm-create-ssh.png)

### Skript va qoʻshimcha parametrlar

- **Скрипт при первом запуске (bash)** — server birinchi marta yuklanganda root sifatida bajariladigan ixtiyoriy skript (cloud-init): paketlarni oʻrnatish, foydalanuvchilar va xizmatlarni sozlash. Skript hajmi 3072 baytdan oshmasligi kerak.
- **Дополнительно** (Qoʻshimcha) — ixtiyoriy parametrlar:
  - **Группы соседства (affinity)** — guruh serverlari jismoniy xostlarda qanday joylashtiriladi: birga yoki alohida. **[Affinity guruhlari](../affinity-groups/create-affinity-groups.md)** ga qarang.
  - **Расширенный режим** (Kengaytirilgan rejim) — yuklash turi (UEFI yoki BIOS), yuklash rejimi (Legacy yoki Secure) va **Динамическое масштабирование** (dinamik masshtablash: obraz qoʻllab-quvvatlasa, vCPU va RAM’ni qayta yuklamasdan oʻzgartirish). Yuklash parametrlarini faqat obraz talab qilsa oʻzgartiring.

![Qoʻshimcha parametrlar](../../images/vm-create-advanced.png)

### Nom va toʻlov

- **Имя сервера** (server nomi) va **Имя хоста (Hostname)** ni kiriting.
- **Период оплаты** (toʻlov davri) ni tanlang: **Почасовая** (soatlik), **Помесячная** (oylik) yoki **Поквартальная** (choraklik).

![Nom va toʻlov](../../images/vm-create-name.png)

### Serverni yarating

**Ваш заказ** (Buyurtmangiz) blokida konfiguratsiya va narxni tekshiring va **Создать сервер** (Server yaratish) tugmasini bosing.

![Buyurtmangiz](../../images/vm-create-summary.png)

Server roʻyxatda **Запуск…** (Ishga tushirilmoqda) holati bilan paydo boʻladi. Bir necha daqiqadan soʻng holat **Работает** (Ishlamoqda) ga oʻzgaradi va serverdan foydalanish mumkin boʻladi.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Virtual mashina sahifasi](instance-overview.md)**
> - **[SSH orqali ulanish](connect-with-ssh.md)**
> - **[Xavfsizlik boʻyicha nazorat roʻyxati](../security/security-checklist.md)**
