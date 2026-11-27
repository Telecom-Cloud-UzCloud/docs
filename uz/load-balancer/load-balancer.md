# Yuklama muvozanatlagich

**Yuklama muvozanatlagich** ommaviy IP’ning kiruvchi trafigini bitta izolyatsiyalangan tarmoqdagi bir nechta server oʻrtasida taqsimlaydi. U servis mavjudligini oshiradi: bitta server ishlamasa, trafik qolganlariga boradi.

Muvozanatlagichlar **Балансировщики** (Muvozanatlagichlar) boʻlimida joylashgan. Kubernetes `LoadBalancer` turidagi servislar uchun yaratadigan muvozanatlagichlar ham shu yerda **Kubernetes** belgisi bilan koʻrsatiladi.

![Muvozanatlagichlar](../../images/lb-list.png)

## Muvozanatlagich yaratish

**Создать балансировщик** (Muvozanatlagich yaratish) ni bosing. Bulut muvozanatlagichga yangi ommaviy IP ajratadi.

### Mintaqa va tarmoq

1. Mintaqani tanlang — muvozanatlagich va uning ortidagi serverlar bitta mintaqada boʻlishi kerak.
2. **Сеть** (Tarmoq) ni tanlang — serverlar joylashgan izolyatsiyalangan tarmoq.

![Tarmoq](../../images/lb-create-network.png)

### Kiruvchi qoidalar

Har bir qoida internetdan muvozanatlagich ommaviy IP portiga kelgan ulanishlarni serverlar portiga uzatadi. Kamida bitta qoida kerak. Odatiy holatlar uchun **HTTP 80 → 80** va **HTTPS 443 → 443** shablonlari bor.

Qoida uchun belgilang:

- **Имя правила** (Qoida nomi), **Публичный порт** (Ommaviy port) va **Порт на серверах** (Serverlardagi port);
- **Протокол** (Protokol);
- **Политика балансировки** (Muvozanatlash siyosati):
  - **Round robin** — yangi ulanishlar serverlarga navbat bilan boradi;
  - **Наименьшее число соединений** (Eng kam ulanishlar) — eng kam faol ulanishga ega serverga; uzoq ulanishlar uchun mos;
  - **По IP клиента** (Mijoz IP’si boʻyicha) — bitta IP’dan kelgan mijoz doim bitta serverga tushadi;
- **Привязка сессий** (Sessiyani bogʻlash): **Нет** (Yoʻq), **По cookie** (Cookie boʻyicha, HTTP uchun) yoki **По IP источника** (Manba IP’si boʻyicha);
- trafik boradigan **Серверы (ВМ)** (Serverlar). Serverlarni keyinroq ham qoʻshish mumkin.

![Kiruvchi qoidalar](../../images/lb-create-rules.png)

> [!NOTE]
> Muvozanatlagich faqat kiruvchi trafikni qayta ishlaydi. Serverlarning chiquvchi trafigi ularning tarmogʻidagi chiquvchi qoidalar bilan boshqariladi — **[Izolyatsiyalangan tarmoqlar](../networks/isolated-network.md#chiquvchi-qoidalar)** ga qarang.

### Nom va toʻlov

**Имя балансировщика** (Muvozanatlagich nomi) ni kiriting, **Период оплаты** (Toʻlov davri) ni tanlang, **Ваш заказ** (Buyurtmangiz) ni tekshiring va **Создать балансировщик** (Muvozanatlagich yaratish) ni bosing.

![Nom va toʻlov](../../images/lb-create-details.png)

![Buyurtmangiz](../../images/lb-create-summary.png)

## Muvozanatlagich sahifasi

- **Обзор** (Sharh) — ommaviy IP, qoidalar va serverlar soni, narx va xususiyatlar.
- **Входящие правила** (Kiruvchi qoidalar) — «Internet → IP:port → serverlar:port» sxemasi, holati va serverlar roʻyxati bilan qoidalar. Bu yerda **Добавить входящее правило** (Kiruvchi qoida qoʻshish), **Добавить серверы** (Serverlar qoʻshish), serverni qoidadan olib tashlash va **Удалить правило** (Qoidani oʻchirish) mumkin.
- **Файрвол** (Xavfsizlik devori) — muvozanatlagich IP’siga kiruvchi trafik qoidalari. Kiruvchi qoidalar portlari uchun ular avtomatik yaratiladi.
- **Активность** (Faollik) — amallar jurnali.

![Kiruvchi qoidalar](../../images/lb-rules.png)

![Muvozanatlagich xavfsizlik devori](../../images/lb-firewall.png)

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Ommaviy IP manzillar](../networks/public-ip-address.md)**
> - **[Tarmoqqa kirish](../security/network-access.md)**
