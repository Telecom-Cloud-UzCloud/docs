# SSH orqali ulanish

Linux serverni terminaldan SSH orqali boshqarish qulay.

### Nima kerak boʻladi

Barcha maʼlumotlar server sahifasidagi **Обзор** (Sharh) yorligʻida mavjud:

- **Публичный IP** (Ommaviy IP) — **Характеристики** (Xususiyatlar) blokida. Ommaviy IP boʻlmasa, uni ulang yoki **[veb-konsoldan](console-access.md)** foydalaning.
- **Логин** (login) va **Пароль** (parol) — **Доступ к серверу** (Serverga kirish) blokida. Server yaratilganda SSH kalit qoʻshilgan boʻlsa, parol kerak emas.

![Ulanish maʼlumotlari](../../images/vm-overview.png)

Standart holatda yangi server xavfsizlik devorida 22-port (SSH) ochiq — **[Xavfsizlik devori](vm-settings/firewall.md)** ga qarang.

### Ulaning

Terminalni oching (Windows’da — PowerShell yoki Windows Terminal, macOS va Linux’da — oʻrnatilgan terminal) va serveringiz IP’sini qoʻyib buyruqni bajaring:

```bash
ssh root@203.0.113.10
```

SSH kalit bilan:

```bash
ssh -i ~/.ssh/id_ed25519 root@203.0.113.10
```

Birinchi ulanishda server kaliti barmoq izini tasdiqlang (`yes`) va soʻralsa, parolni kiriting.

> [!IMPORTANT]
> Birinchi kirishdan soʻng darhol tizimni yangilang va faqat kalitlar orqali kirishni sozlang — **[SSH himoyasi](../security/ssh-hardening.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[RDP orqali ulanish](connect-with-rdp.md)**
> - **[Konsolga kirish](console-access.md)**
> - **[SSH kalitlar](vm-settings/ssh-keys.md)**
