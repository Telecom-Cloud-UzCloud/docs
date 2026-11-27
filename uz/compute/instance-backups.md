# Server zaxira nusxalari

Zaxira nusxa — server tizim diskining nusxasi boʻlib, undan serverni tiklash mumkin. Server zaxira nusxalari uning sahifasidagi **Бэкапы** (Zaxira nusxalar) yorligʻida sozlanadi.

![Server zaxira nusxalari](../../images/vm-tab-backups.png)

### Jadval boʻyicha zaxira nusxalar

1. **Включить бэкапы** (Zaxira nusxalashni yoqish) ni bosing.
2. **Периодичность** (davriylik) va **Время запуска** (ishga tushirish vaqti) ni tanlang, **Часовой пояс** (vaqt mintaqasi) ni tekshiring (masalan, `Asia/Tashkent`).
3. Birinchi ishga tushirishni kutmaslik uchun **Сделать первый бэкап сразу** (Birinchi zaxira nusxani darhol yaratish) belgisini qoldiring.
4. **Включить** (Yoqish) tugmasini bosing.

![Zaxira nusxalashni yoqish](../../images/backup-schedule-dialog.png)

Toʻlov soatlik, mintaqaning zaxira nusxalar tarifi boʻyicha (oynada tarif koʻrsatilgan, masalan, 1 GB disk uchun soatiga 3 soʻm). Jadvalning koʻpi bilan ikkita oxirgi zaxira nusxasi saqlanadi: yangisi paydo boʻlganda eng eskisi oʻchiriladi.

### Bir martalik zaxira nusxa

**Сделать бэкап** (Zaxira nusxa yaratish) ni bosing, masalan tizimni yangilashdan oldin. Zaxira nusxa bir necha daqiqadan soʻng **Точки восстановления** (Tiklash nuqtalari) blokida paydo boʻladi.

### Zaxira nusxalarni oʻchirish

**Отключить** (Oʻchirish) ni bosing, tasdiqlash uchun server nomini kiriting va **Отключить** (Oʻchirish) ni bosing.

![Zaxira nusxalarni oʻchirish](../../images/backup-disable-dialog.png)

> [!WARNING]
> Jadval bilan birga u boʻyicha olingan barcha zaxira nusxalar oʻchiriladi — ulardan tiklab boʻlmaydi. Bir martalik zaxira nusxalar taʼsirlanmaydi.

Hisobning barcha zaxira nusxalari va ulardan tiklash — **[Zaxira nusxalar](../backups/create-backups.md)** boʻlimida.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Snapshotlar](../vm-snapshots/create-instance-snapshot.md)**
> - **[Zaxira nusxalar](../backups/create-backups.md)**
