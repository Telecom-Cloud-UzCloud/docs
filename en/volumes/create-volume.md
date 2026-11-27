# Disks

**Диски** (Disks) lists the servers' block disks: **system** disks (created with the server, with the OS installed) and **additional** disks (attached to a server to store data).

![Disks](../../images/volume-list.png)

The top of the page shows the number of disks, total size and cost. You can filter the list (**Все** — All, **Дополнительные** — Additional, **Системные** — System) and search for a disk by name.

## Create a Disk

1. Click **Добавить диск** (Add disk).
2. Enter the **Название диска** (Disk name) — at least 5 characters.
3. Select the data center region.
4. Select the **Тариф** (Plan): **HDD Storage**, **SSD Storage** or **NVMe**.
5. In **Подключить к серверу** (Attach to server), select a server or leave **Не подключать сейчас** (Don't attach now).
6. Click **Создать** (Create).

![Create a disk](../../images/volume-create.png)

> [!NOTE]
> A disk can't be attached to a server that has snapshots. Delete the server's snapshots or create the disk without attaching it.

## Disk Actions

Click the **…** icon in the disk row:

![Disk actions](../../images/volume-menu.png)

- **Подключить** (Attach) — attach the disk to a server in the same region.
- **Изменить размер** (Resize) — enlarge the disk.
- **Снапшот** (Snapshot) — take a disk snapshot — see **[Disk Snapshots](../volume-snapshots/create-volume-snapshot.md)**.
- **Удалить** (Delete) — delete the disk with all its data.

### Attach to a Server

Select a server and click **Подключить** (Attach). You can also attach a disk from the server page — with **Подключить диск** (Attach disk) on the **Диски** (Disks) tab.

![Attach a disk](../../images/volume-attach.png)

After attaching, partition, format and mount the disk inside the OS. For example, in Linux:

```bash
lsblk                         # find the new disk, for example /dev/vdb
sudo mkfs.ext4 /dev/vdb       # format it (data on the disk is erased)
sudo mkdir -p /mnt/data
sudo mount /dev/vdb /mnt/data
```

To mount the disk after a reboot, add it to `/etc/fstab`.

### Resize

Enter the new size in GB and click **Изменить размер** (Resize). The new cost is shown below the field.

![Resize](../../images/volume-resize.png)

> [!IMPORTANT]
> A disk can only be enlarged. After resizing, extend the partition and file system inside the OS, for example `sudo resize2fs /dev/vdb`.

> [!TIP]
> **See also:**
>
> - **[Server Disks](../compute/vm-settings/block-storage.md)**
> - **[Disk Snapshots](../volume-snapshots/create-volume-snapshot.md)**
