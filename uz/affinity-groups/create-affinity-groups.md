# Qoʻshnichilik guruhlari

**Qoʻshnichilik guruhi** (affinity group) serverlarni jismoniy xostlarga joylashtirish qoidasini belgilaydi: ularni bitta xostda birga saqlash yoki turli xostlarga taqsimlash.

Guruhlar **Виртуальные машины** (Virtual mashinalar) boʻlimidagi **Группы соседства** (Qoʻshnichilik guruhlari) yorligʻida joylashgan.

![Qoʻshnichilik guruhlari](../../images/ag-page.png)

## Guruh turlari

| Tur | Qoida |
|---|---|
| **Affinity** | Guruhning barcha serverlari bitta xostda: ular orasida minimal kechikish. |
| **Anti-affinity** | Har bir server alohida xostda: bitta xostning nosozligi barcha serverlarni toʻxtatmaydi. Boʻsh xost boʻlmasa, server yaratilmaydi. |
| **Non-strict affinity** | Imkon qadar bitta xostda; joy boʻlmasa, server baribir yaratiladi. |
| **Non-strict anti-affinity** | Imkon qadar turli xostlarda; xostlar yetmasa, server baribir yaratiladi. |

## Guruh yaratish

1. **Добавить группу** (Guruh qoʻshish) ni bosing.
2. **Регион** (Mintaqa) va **Проект** (Loyiha) ni tanlang — guruh ularda yaratiladi.
3. **Название** (Nom) ni kiriting: lotin harflari, raqamlar va defislar.
4. **Тип** (Tur) ni tanlang va xohlasangiz **Описание** (Tavsif) qoʻshing.
5. **Создать** (Yaratish) ni bosing.

![Yangi qoʻshnichilik guruhi](../../images/ag-create-dialog.png)

Guruh roʻyxatda paydo boʻladi. Guruhni oʻchirish uchun savat belgisini bosing.

![Guruhlar roʻyxati](../../images/ag-list.png)

## Serverni guruhga qoʻshish

Server guruhga faqat yaratilayotganda qoʻshiladi: server yaratish ustasida **Дополнительно** (Qoʻshimcha) blokini oching va guruhni tanlang. Ishlayotgan serverni guruhga koʻchirib boʻlmaydi.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Virtual mashina yaratish](../compute/compute-instance.md)**
