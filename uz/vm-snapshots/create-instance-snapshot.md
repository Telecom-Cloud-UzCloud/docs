# Server snapshotlari

**Snapshot** server holatini maʼlum bir lahzada qayd etadi. Muvaffaqiyatsiz yangilanish yoki tasodifiy oʻzgarishlardan keyin unga qaytish mumkin.

Server snapshotlari uning sahifasidagi **Снапшоты** (Snapshotlar) yorligʻida joylashgan. Hisobning barcha snapshotlari **Резервные копии** (Zaxira nusxalar) boʻlimidagi **Снимки** (Snapshotlar) yorligʻida jamlangan.

![Server snapshotlari](../../images/vm-tab-snapshots.png)

## Snapshot yaratish

1. Server sahifasida **Снапшоты** (Snapshotlar) yorligʻini oching.
2. Xohlasangiz snapshot nomini oʻzgartiring: standart holatda u server nomi, sana va vaqtdan iborat.
3. **Создать снапшот** (Snapshot yaratish) ni bosing.

Snapshot roʻyxatda paydo boʻladi. Saqlash narxi nom maydoni ustida koʻrsatilgan.

## Snapshotga qaytish

1. Serverni toʻxtating: qaytish faqat toʻxtatilgan server uchun mavjud.
2. Snapshot qatorida **Откатить** (Qaytarish) ni bosing va amalni tasdiqlang.

> [!WARNING]
> Qaytishda serverning joriy holati snapshotdagi holat bilan almashtiriladi. Snapshot yaratilgandan keyin kiritilgan oʻzgarishlar yoʻqoladi.

Snapshotni oʻchirish uchun savat belgisini bosing.

## Hisobning barcha snapshotlari

Barcha server va disklarning snapshotlari **Резервные копии** (Zaxira nusxalar) boʻlimidagi **Снимки** (Snapshotlar) yorligʻida — **Серверы** (Serverlar) va **Диски** (Disklar) ichki yorliqlarida jamlangan.

![Snapshotlar](../../images/snapshots-page.png)

Shu yerda istalgan server yoki diskning snapshotini yaratish mumkin:

1. **Сделать снимок** (Snapshot yaratish) ni bosing.
2. **Что сохранить** (Nimani saqlash) maydonida **Сервер** (Server) yoki **Диск** (Disk) ni, soʻng serverning yoki diskning oʻzini tanlang.
3. **Название снимка** (Snapshot nomi) ni kiriting — kamida 5 belgi: lotin harflari, raqamlar, defis.
4. **Создать снимок** (Snapshot yaratish) ni bosing.

![Snapshot yaratish](../../images/snapshots-create.png)

> [!NOTE]
> - Snapshot bir necha daqiqada yaratiladi va mintaqaning snapshot tarifi boʻyicha soatbay — saqlangan diskning har bir GB uchun toʻlanadi.
> - Server snapshotiga faqat uning tizim diski kiradi. Ulangan qoʻshimcha disklarni alohida snapshotlar bilan saqlang.
> - Serverda snapshotlar boʻlsa, unga qoʻshimcha disk ulab boʻlmaydi.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Server zaxira nusxalari](../compute/instance-backups.md)**
> - **[Tom snapshoti](../volume-snapshots/create-volume-snapshot.md)**
