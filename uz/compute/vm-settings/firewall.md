# Xavfsizlik devori

Xavfsizlik devori qoidalari serverning har bir ommaviy IP manzili uchun belgilanadi va qaysi kiruvchi trafik oʻtkazilishini aniqlaydi. Qoidalar ruxsat bermagan hamma narsa bloklanadi.

Server sahifasida **Управление** (Boshqaruv) yorligʻini oching va **Файрвол** (Xavfsizlik devori) blokigacha aylantiring. Har bir ommaviy IP uchun qoidalar jadvali koʻrsatiladi: **Источник (CIDR)** (Manba), **Протокол** (Protokol) va **Порты** (Portlar). Qoidani oʻchirish uchun savat belgisini bosing.

![Server xavfsizlik devori](../../../images/vm-tab-manage-2.png)

> [!IMPORTANT]
> Standart holatda yangi serverda SSH (TCP va UDP, 22-port) va ICMP barcha manzillar uchun (`0.0.0.0/0`) ochiq. SSH’ni oʻz IP manzillaringiz bilan cheklang — **[Tarmoqqa kirish](../../security/network-access.md)** ga qarang.

### Qoida qoʻshish

1. **Добавить правило** (Qoida qoʻshish) ni bosing.
2. **Протокол** (protokol) ni tanlang: **TCP**, **UDP** yoki **ICMP**.
3. **Источник (CIDR)** (Manba) maydonida trafikka qayerdan ruxsat berilishini koʻrsating: `0.0.0.0/0` — istalgan joydan; bir nechta tarmoq — vergul bilan.
4. Portlar oraligʻini belgilang (**Порт с** … **по** — dan … gacha) va **Добавить правило** (Qoida qoʻshish) ni bosing.

![Qoida qoʻshish](../../../images/vm-firewall-add.png)

Hisobning barcha ommaviy IP’lari uchun qoidalar **Сети** (Tarmoqlar) boʻlimidagi **Файрвол** (Xavfsizlik devori) yorligʻida jamlangan.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Serverni boshqarish](settings.md)**
> - **[RDP orqali ulanish](../connect-with-rdp.md)**
