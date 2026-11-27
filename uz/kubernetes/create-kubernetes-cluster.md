# Kubernetes klasterini yaratish

UzCloud boshqariladigan **Kubernetes** klasterlarini taqdim etadi: bulut control plane va ishchi nodalarni loyihangizda joylashtiradi, siz esa klaster bilan `kubectl` orqali ishlaysiz.

**Kubernetes** boʻlimini oching va **Создать кластер** (Klaster yaratish) ni bosing.

## Mintaqa va versiya

1. Nodalar ishlaydigan **Регион** (Mintaqa) ni tanlang. Keyinchalik klasterni boshqa mintaqaga koʻchirib boʻlmaydi.
2. Kubernetes **Версия** (Versiya) sini tanlang. Ilovalar eskisini talab qilmasa, eng oxirgisini oling: versiyani keyin yangilash mumkin, orqaga qaytarib boʻlmaydi.

![Mintaqa](../../images/k8s-create-region.png)

![Versiya](../../images/k8s-create-version.png)

## Control plane

**Control plane** — klasterning «miyasi»: API server, rejalashtiruvchi va etcd. Ilovalar unda ishlamaydi. Konfiguratsiya qatʼiy va 200 tagacha nodali klaster uchun yetarli.

Bir nechta control plane nodasi boʻlishi uchun **Высокая доступность (HA)** (Yuqori mavjudlik) ni yoqing: biri ishdan chiqsa, klaster ishlashda davom etadi. Prodakshen uchun tavsiya etiladi; har bir noda alohida toʻlanadi.

![Control plane](../../images/k8s-create-control-plane.png)

## Ishchi nodalar

**Ishchi nodalar** (воркеры) — ilovalaringiz (podlar) ishlaydigan nodalar.

1. **Количество воркеров** (Ishchi nodalar soni) ni belgilang — nosozlikka chidamlilik uchun kamida 2 ta. Sonini keyin oʻzgartirish mumkin.
2. **Тариф воркеров** (Ishchi nodalar tarifi) ni tanlang yoki **Свой** (Oʻzingizniki) kartochkasida oʻz vCPU va RAM’ingizni belgilang.

![Ishchi nodalar](../../images/k8s-create-workers.png)

## Disk

1. **Тип диска** (Disk turi) ni tanlang: **SSD Storage**, **HDD Storage** yoki **NVMe**.
2. Har bir ishchi noda diskining hajmini belgilang. Unda konteyner obrazlari, loglar va vaqtinchalik fayllar saqlanadi; ilova maʼlumotlarini tomlarda saqlagan maʼqul.
3. Klaster PersistentVolumeClaim uchun bulut disklarini oʻzi yaratishi va ulashi uchun **Драйвер дисков CSI** (CSI disk drayveri) ni yoqilgan holda qoldiring.

![Disk](../../images/k8s-create-disk.png)

## SSH kalit, nom va toʻlov

1. **SSH-ключ** (SSH kalit) ni tanlang — u barcha nodalarga qoʻshiladi va nosozliklarni tekshirishda ularga kirish uchun kerak.
2. **Имя кластера** (Klaster nomi) ni kiriting: kichik lotin harflari, raqamlar va defis. Klaster konsolda va kubeconfig’da shu nom bilan koʻrinadi.
3. **Период оплаты** (Toʻlov davri) ni tanlang: **Почасовая** (Soatbay), **Помесячная** (Oylik) yoki **Поквартальная** (Choraklik).

![SSH kalit, nom va toʻlov](../../images/k8s-create-name.png)

## Yaratish

**Ваш заказ** (Buyurtmangiz) ni tekshiring va **Создать кластер** (Klaster yaratish) ni bosing.

![Buyurtmangiz](../../images/k8s-create-summary.png)

Klaster bir necha daqiqada ishga tushadi. «Запуск…» (Ishga tushirilmoqda) holati yoʻqolgach, kubeconfig’ni yuklab oling — **[Kubernetes klasteri CLI orqali](kubernetes-cluster-via-cli.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Kubernetes klasteri sharhi](kubernetes-cluster-overview.md)**
