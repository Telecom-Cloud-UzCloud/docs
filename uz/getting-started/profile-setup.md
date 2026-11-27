# Hisob sozlamalari

**Настройки** (Sozlamalar) boʻlimi chap panel pastidagi foydalanuvchi menyusidan ochiladi. Unda beshta yorliq bor: **Профиль** (Profil), **Безопасность** (Xavfsizlik), **Команда** (Jamoa), **Реквизиты** (Rekvizitlar) va **Журнал действий** (Amallar jurnali).

## Profil

**Профиль** (Profil) yorligʻida shaxsiy maʼlumotlar, rol, hisob raqami (CRN) va oxirgi kirish vaqti koʻrsatiladi.

![Profil](../../images/settings-profile.png)

- **Имя** (Ism) jamoa aʼzolariga va amallar jurnalida koʻrinadi. Uni oʻzgartiring va **Сохранить** (Saqlash) ni bosing.
- **Почта** (Pochta) — hisob logini. U **[qoʻllab-quvvatlash xizmati](../support/support.md)** orqali oʻzgartiriladi.
- **Язык** (Til) — konsol interfeysi va platforma xatlari tili. Darhol oʻzgaradi.
- **SSH-ключи** (SSH kalitlar) — kalitlar boʻlimiga havola — **[SSH kalitlar](../ssh-keys/ssh-keys.md)** ga qarang.

## Xavfsizlik

![Xavfsizlik](../../images/settings-security.png)

### Parol

**Текущий пароль** (Joriy parol), **Новый пароль** (Yangi parol — kamida 8 belgi: raqam, kichik va katta harf, maxsus belgi) ni kiriting va uni takrorlang. **Сменить пароль** (Parolni almashtirish) ni bosing.

### Ikki bosqichli autentifikatsiya

Parol bilan kirishda platforma qoʻshimcha ravishda pochtaga yuborilgan kodni soʻraydi. **Включить 2FA** (2FA’ni yoqish) ni bosing va xatdagi kod bilan tasdiqlang.

### API token

Platforma API’siga shaxsiy kirish tokeni hisobingiz bilan bir xil huquqlarni beradi. Token chiqarish uchun **Включить доступ по API** (API orqali kirishni yoqish) ni bosing. Uni parol kabi saqlang; sizib chiqsa, tokenni qayta chiqaring yoki API orqali kirishni oʻchiring. API, CLI va Terraform bilan ishlash — **[Dasturchilar uchun vositalar](../developer/api.md)** ga qarang.

## Jamoa

Hamkasblar parolni boʻlishmasdan resurslar bilan ishlashi uchun ularni hisob foydalanuvchilari sifatida qoʻshing.

![Jamoa](../../images/settings-team.png)

### Foydalanuvchi qoʻshish

1. **Добавить пользователя** (Foydalanuvchi qoʻshish) ni bosing.
2. **Имя** (Ism) va **Почта** (Pochta) ni kiriting.
3. **Роль** (Rol) ni tanlang — huquqlar toʻplami.
4. **Проекты** (Loyihalar) ni belgilang: foydalanuvchi faqat belgilangan loyihalar resurslarini koʻradi.
5. **Пусть пользователь сам задаст пароль по ссылке из письма** (Foydalanuvchi parolni xatdagi havola orqali oʻzi belgilasin) ni belgilangan holda qoldiring va **Добавить пользователя** (Foydalanuvchi qoʻshish) ni bosing.

![Foydalanuvchi qoʻshish](../../images/settings-team-add.png)

### Rollar

Oʻrnatilgan rollar — **Owner**, **Service Administrator** (barcha xizmatlarni boshqarish) va **Service Viewer** (faqat koʻrish) — oʻzgartirib boʻlmaydi. Oʻz huquqlar toʻplamini belgilash uchun **Создать роль** (Rol yaratish) ni bosing, **Название** (Nom) va **Описание** (Tavsif) ni kiriting va xizmatlar boʻyicha **Разрешения** (Ruxsatlar) ni belgilang: oʻqish (**Read**) yoki boshqarish (**Manage**).

![Rol yaratish](../../images/settings-role-create.png)

## Rekvizitlar

**Реквизиты** (Rekvizitlar) yorligʻida kompaniya maʼlumotlari koʻrsatiladi: nomi, telefon, manzil, hisob-fakturalar oluvchisi va pochtasi, sayt va STIR (INN). Bu maʼlumotlar hisob-fakturalar va dalolatnomalarga tushadi — toʻlovdan oldin tekshiring va **Сохранить** (Saqlash) ni bosing.

![Rekvizitlar](../../images/settings-company.png)

## Amallar jurnali

**Журнал действий** (Amallar jurnali) yorligʻida hisob foydalanuvchilarining resurslar va sozlamalar bilan amallari jamlangan: yaratish, oʻzgartirish va oʻchirish. Yangi yozuvlarni yuklash uchun **Обновить** (Yangilash) ni bosing. Alohida server hodisalari uning **Активность** (Faollik) yorligʻida ham koʻrsatiladi — **[VM faollik jurnali](../compute/vm-activity-logs.md)** ga qarang.

![Amallar jurnali](../../images/settings-activity.png)

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Hisob xavfsizligi](../security/account-security.md)**
> - **[Billing va balans](../billing/billing-summary.md)**
