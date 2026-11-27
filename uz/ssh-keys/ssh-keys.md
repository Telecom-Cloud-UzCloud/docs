# SSH kalitlar

**SSH ключи** (SSH kalitlar) boʻlimida hisobning ommaviy kalitlari saqlanadi. Kalit server yaratilayotganda tanlanadi va unga oʻrnatiladi: kalit orqali kirish paroldan ishonchliroq.

![SSH kalitlar](../../images/ssh-keys-list.png)

## Kalit yaratish

Agar kalitingiz hali boʻlmasa, uni kompyuteringizda yarating (Linux, macOS, Windows 10 va yangiroq):

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Buyruq `~/.ssh/id_ed25519` yopiq kalitini va `~/.ssh/id_ed25519.pub` ommaviy kalitini yaratadi. Yopiq kalitni hech kimga bermang.

## Kalit qoʻshish

1. **SSH ключи** (SSH kalitlar) boʻlimini oching va **Добавить новый ключ** (Yangi kalit qoʻshish) ni bosing.
2. **Название ключа** (Kalit nomi) ni kiriting, masalan `laptop`.
3. **Публичный ключ** (Ommaviy kalit) maydoniga `~/.ssh/id_ed25519.pub` yoki `id_rsa.pub` fayli mazmunini qoʻying.
4. **Добавить новый ключ** (Yangi kalit qoʻshish) ni bosing.

![Kalit qoʻshish](../../images/ssh-key-add.png)

Roʻyxatda kalitning nomi, turi va boshlanishi koʻrsatiladi. Nusxa belgisi kalitdan nusxa oladi, savat belgisi uni hisobdan oʻchiradi. Kalitni hisobdan oʻchirish uni allaqachon yaratilgan serverlardan oʻchirmaydi.

## Kalitdan foydalanish

- **Yangi server** — server yaratish ustasining **SSH-ключ** (SSH kalit) blokida kalitni tanlang — **[Virtual mashina yaratish](../compute/compute-instance.md)** ga qarang.
- **Ishlayotgan server** — kalitni **Управление** (Boshqaruv) yorligʻida qoʻshing — **[Server SSH kalitlari](../compute/vm-settings/ssh-keys.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[SSH orqali ulanish](../compute/connect-with-ssh.md)**
> - **[SSH himoyasi](../security/ssh-hardening.md)**
