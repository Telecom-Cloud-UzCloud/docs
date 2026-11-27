# RDP orqali ulanish

Windows serverga masofaviy ish stoli protokoli (RDP) orqali ulaniladi.

### Tayyorgarlik

1. Server sahifasidagi **Обзор** (Sharh) yorligʻida **Публичный IP** (ommaviy IP), **Логин** (login) va **Пароль** (parol) ni nusxalang. Parolni koʻrsatish uchun koʻz belgisini bosing.
2. RDP portini oching. Standart holatda yangi server xavfsizlik devorida faqat SSH (22) ochiq, shuning uchun **Управление** (Boshqaruv) yorligʻidagi **Файрвол** (Xavfsizlik devori) blokida **Добавить правило** (Qoida qoʻshish) ni bosing va **TCP**, **3389**-portga ruxsat bering. **Источник (CIDR)** (Manba) maydonida `0.0.0.0/0` emas, faqat oʻz IP manzillaringizni koʻrsating — **[Xavfsizlik devori](vm-settings/firewall.md)** ga qarang.

![Ulanish maʼlumotlari](../../images/vm-overview.png)

### Ulaning

- **Windows** — Win + R ni bosing, `mstsc` ni kiriting va Enter ni bosing.
- **macOS** — App Store’dan **Windows App** (avvalgi Microsoft Remote Desktop) ni oʻrnating.
- **Linux** — RDP mijozini oʻrnating, masalan **Remmina** (`sudo apt install remmina`), va RDP protokolini tanlang.

Serverning ommaviy IP’sini kiriting, soʻng login va parolni kiriting. Masofaviy kompyuter sertifikati haqida ogohlantirish chiqsa, ulanishni tasdiqlang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[SSH orqali ulanish](connect-with-ssh.md)**
> - **[Konsolga kirish](console-access.md)**
> - **[Tarmoqqa kirish](../security/network-access.md)**
