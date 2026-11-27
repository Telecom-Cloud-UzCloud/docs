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

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Server zaxira nusxalari](../compute/instance-backups.md)**
> - **[Tom snapshoti](../volume-snapshots/create-volume-snapshot.md)**
