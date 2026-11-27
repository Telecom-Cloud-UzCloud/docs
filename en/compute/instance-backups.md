# Server Backups

A backup is a copy of the server's system disk that the server can be restored from. Server backups are set up on the server page, on the **Бэкапы** (Backups) tab.

![Server backups](../../images/vm-tab-backups.png)

### Scheduled Backups

1. Click **Включить бэкапы** (Enable backups).
2. Select the **Периодичность** (frequency) and **Время запуска** (start time), and check the **Часовой пояс** (time zone), for example `Asia/Tashkent`.
3. To avoid waiting for the first scheduled run, keep **Сделать первый бэкап сразу** (Make the first backup now) selected.
4. Click **Включить** (Enable).

![Enable backups](../../images/backup-schedule-dialog.png)

Billing is hourly, at the region's backup rate (the dialog shows the rate, for example 3 sum per hour per 1 GB of disk). At most the two latest scheduled backups are kept: when a new one appears, the oldest is deleted.

### On-Demand Backup

Click **Сделать бэкап** (Make a backup), for example before a system update. The backup appears under **Точки восстановления** (Restore points) in a few minutes.

### Disable Backups

Click **Отключить** (Disable), enter the server name to confirm and click **Отключить** (Disable).

![Disable backups](../../images/backup-disable-dialog.png)

> [!WARNING]
> All backups taken by the schedule are deleted together with it — you won't be able to restore from them. One-time backups are not affected.

All account backups and restoring from them are in **[Backups](../backups/create-backups.md)**.

> [!TIP]
> **See also:**
>
> - **[Snapshots](../vm-snapshots/create-instance-snapshot.md)**
> - **[Backups](../backups/create-backups.md)**
