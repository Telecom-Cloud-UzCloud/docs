# Zaxira nusxalar

**Zaxira nusxa** — server tizim diskining nusxasi. Undan nosozlik, maʼlumotlarning tasodifan oʻchirilishi yoki muvaffaqiyatsiz yangilanishdan keyin serverni tiklash mumkin.

Zaxira nusxalar **Резервные копии** (Zaxira nusxalar) boʻlimidagi **Бэкапы** (Zaxira nusxalar) yorligʻida joylashgan. **Снимки** (Snapshotlar) yorligʻi **[Server snapshotlari](../vm-snapshots/create-instance-snapshot.md)** maqolasida tasvirlangan.

![Zaxira nusxalar](../../images/backups-page.png)

> [!NOTE]
> - Server zaxira nusxasiga faqat tizim diski kiradi. Ulangan qoʻshimcha disklar unga kirmaydi.
> - Zaxira nusxalar mintaqaning zaxira tarifi boʻyicha soatbay — diskning har bir GB uchun toʻlanadi. Tarif yaratish oynasida koʻrsatilgan.

## Jadval boʻyicha zaxira nusxalar

1. **Добавить расписание** (Jadval qoʻshish) ni bosing.
2. **Сервер** (Server) ni tanlang.
3. **Периодичность** (Davriylik: har kuni, kun ora, haftada bir yoki oyda bir), **Время запуска** (Ishga tushirish vaqti) va **Часовой пояс** (Vaqt mintaqasi) ni belgilang, masalan `Asia/Tashkent`.
4. Birinchi ishga tushishni kutmaslik uchun **Сделать первый бэкап сразу** (Birinchi zaxira nusxani darhol yaratish) ni belgilang.
5. **Включить** (Yoqish) ni bosing.

![Zaxira nusxalar jadvali](../../images/backups-schedule-create.png)

Jadval **Расписания** (Jadvallar) yorligʻida paydo boʻladi: unda keyingi zaxira nusxa vaqti, zaxira nusxalar soni va narxi koʻrsatiladi. Jadvalning oxirgi ikkitadan koʻp boʻlmagan zaxira nusxasi saqlanadi: yangisi paydo boʻlganda eng eskisi oʻchiriladi.

Jadvalni oʻzgartirish yoki oʻchirish uchun uning qatoridagi **…** ni bosing va **Изменить** (Oʻzgartirish) yoki **Отключить** (Oʻchirish) ni tanlang.

> [!WARNING]
> Jadval oʻchirilganda u boʻyicha olingan barcha zaxira nusxalar oʻchiriladi. Bir martalik zaxira nusxalar taʼsirlanmaydi.

Zaxira nusxalarni server sahifasida ham yoqish mumkin — **[Server zaxira nusxalari](../compute/instance-backups.md)** ga qarang.

## Bir martalik zaxira nusxa

Bir martalik zaxira nusxa yarating, masalan tizimni yangilashdan oldin:

1. **Сделать бэкап** (Zaxira nusxa yaratish) ni bosing.
2. **Сервер** (Server) ni tanlang va **Сделать бэкап** (Zaxira nusxa yaratish) ni bosing.

![Bir martalik zaxira nusxa](../../images/backups-manual.png)

Zaxira nusxa bir necha daqiqada yaratiladi va oʻchirilmaguncha toʻlanadi.

## Zaxira nusxadan tiklash

Barcha zaxira nusxalar — jadval boʻyicha va bir martalik — **Точки восстановления** (Tiklash nuqtalari) yorligʻida koʻrsatiladi.

![Tiklash nuqtalari](../../images/backups-points.png)

1. Serverni toʻxtating: bulut ishlayotgan serverni tiklashni rad etishi mumkin.
2. Zaxira nusxa qatorida **…** → **Восстановить** (Tiklash) ni bosing.
3. Tasdiqlash uchun server nomini kiriting va **Восстановить** (Tiklash) ni bosing.

![Zaxira nusxadan tiklash](../../images/backups-restore.png)

> [!WARNING]
> Server diski zaxira nusxadagi holat bilan almashtiriladi. Ushbu zaxira nusxadan keyin yozilgan barcha maʼlumotlar yoʻqoladi.

Zaxira nusxani oʻchirish uchun **…** → **Удалить** (Oʻchirish) ni bosing.

> [!NOTE]
> **Диски** (Disklar) yorligʻi alohida disklarning zaxira nusxalari uchun moʻljallangan. Hozircha disklarning zaxira nusxalari mavjud emas — qoʻshimcha disklarni **[snapshotlar](../volume-snapshots/create-volume-snapshot.md)** bilan saqlang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Server zaxira nusxalari](../compute/instance-backups.md)**
> - **[Server snapshotlari](../vm-snapshots/create-instance-snapshot.md)**
