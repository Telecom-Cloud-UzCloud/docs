# Disklar

**Диски** (Disklar) boʻlimida serverlarning blok disklari jamlangan: **tizim** disklari (server bilan birga yaratilgan, ularga OT oʻrnatilgan) va **qoʻshimcha** disklar (maʼlumotlarni saqlash uchun serverga ulanadi).

![Disklar](../../images/volume-list.png)

Sahifa yuqorisida disklar soni, umumiy hajm va narx koʻrsatiladi. Roʻyxatni filtrlash (**Все** — Barchasi, **Дополнительные** — Qoʻshimcha, **Системные** — Tizim) va diskni nomi boʻyicha topish mumkin.

## Disk yaratish

1. **Добавить диск** (Disk qoʻshish) ni bosing.
2. **Название диска** (Disk nomi) ni kiriting — kamida 5 belgi.
3. Maʼlumotlar markazi mintaqasini tanlang.
4. **Тариф** (Tarif) ni tanlang: **HDD Storage**, **SSD Storage** yoki **NVMe**.
5. **Подключить к серверу** (Serverga ulash) maydonida serverni tanlang yoki **Не подключать сейчас** (Hozir ulamaslik) ni qoldiring.
6. **Создать** (Yaratish) ni bosing.

![Disk yaratish](../../images/volume-create.png)

> [!NOTE]
> Diskni snapshotlari bor serverga ulab boʻlmaydi. Server snapshotlarini oʻchiring yoki diskni ulamasdan yarating.

## Disk bilan amallar

Disk qatoridagi **…** belgisini bosing:

![Disk bilan amallar](../../images/volume-menu.png)

- **Подключить** (Ulash) — diskni xuddi shu mintaqadagi serverga ulash.
- **Изменить размер** (Hajmni oʻzgartirish) — diskni kattalashtirish.
- **Снапшот** (Snapshot) — disk snapshotini yaratish — **[Disk snapshotlari](../volume-snapshots/create-volume-snapshot.md)** ga qarang.
- **Удалить** (Oʻchirish) — diskni barcha maʼlumotlari bilan oʻchirish.

### Serverga ulash

Serverni tanlang va **Подключить** (Ulash) ni bosing. Diskni server sahifasidan ham ulash mumkin — **Диски** (Disklar) yorligʻidagi **Подключить диск** (Diskni ulash) tugmasi bilan.

![Diskni ulash](../../images/volume-attach.png)

Ulangandan soʻng diskni OT ichida boʻlish, formatlash va montaj qilish kerak. Masalan, Linux’da:

```bash
lsblk                         # yangi diskni toping, masalan /dev/vdb
sudo mkfs.ext4 /dev/vdb       # formatlang (diskdagi maʼlumotlar oʻchiriladi)
sudo mkdir -p /mnt/data
sudo mount /dev/vdb /mnt/data
```

Disk qayta yuklashdan keyin ham montaj qilinishi uchun uni `/etc/fstab` ga qoʻshing.

### Hajmni oʻzgartirish

Yangi hajmni GB’da kiriting va **Изменить размер** (Hajmni oʻzgartirish) ni bosing. Maydon ostida yangi narx koʻrsatiladi.

![Hajmni oʻzgartirish](../../images/volume-resize.png)

> [!IMPORTANT]
> Disk hajmini faqat oshirish mumkin. Oʻzgartirgandan keyin OT ichida boʻlim va fayl tizimini kengaytiring, masalan `sudo resize2fs /dev/vdb`.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Server disklari](../compute/vm-settings/block-storage.md)**
> - **[Disk snapshotlari](../volume-snapshots/create-volume-snapshot.md)**
