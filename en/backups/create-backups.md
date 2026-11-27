# Backups

A **backup** is a copy of the server's system disk. You can restore the server from it after a failure, accidental data deletion or a failed update.

Backups are in **Резервные копии** (Backups), on the **Бэкапы** (Backups) tab. The **Снимки** (Snapshots) tab is described in **[Server Snapshots](../vm-snapshots/create-instance-snapshot.md)**.

![Backups](../../images/backups-page.png)

> [!NOTE]
> - A server backup includes only the system disk. Attached additional disks are not included.
> - Backups are billed hourly at the region's backup rate, per GB of disk. The rate is shown in the creation window.

## Scheduled Backups

1. Click **Добавить расписание** (Add schedule).
2. Select the **Сервер** (Server).
3. Set the **Периодичность** (Frequency: every day, every other day, once a week or once a month), **Время запуска** (Start time) and **Часовой пояс** (Time zone), for example `Asia/Tashkent`.
4. To skip waiting for the first run, select **Сделать первый бэкап сразу** (Take the first backup now).
5. Click **Включить** (Enable).

![Backup schedule](../../images/backups-schedule-create.png)

The schedule appears on the **Расписания** (Schedules) tab with the next backup time, number of backups and cost. At most the two latest scheduled backups are kept: when a new one appears, the oldest is deleted.

To change or disable a schedule, click **…** in its row and select **Изменить** (Edit) or **Отключить** (Disable).

> [!WARNING]
> Disabling a schedule deletes all backups taken by it. One-time backups are not affected.

You can also enable backups on the server page — see **[Server Backups](../compute/instance-backups.md)**.

## One-Time Backup

Take a one-time backup, for example before a system update:

1. Click **Сделать бэкап** (Take backup).
2. Select the **Сервер** (Server) and click **Сделать бэкап** (Take backup).

![One-time backup](../../images/backups-manual.png)

The backup is created in a few minutes and billed until it is deleted.

## Restore From a Backup

All backups — scheduled and one-time — are shown on the **Точки восстановления** (Restore points) tab.

![Restore points](../../images/backups-points.png)

1. Stop the server: the cloud may refuse to restore a running server.
2. In the backup row, click **…** → **Восстановить** (Restore).
3. Enter the server name to confirm and click **Восстановить** (Restore).

![Restore from a backup](../../images/backups-restore.png)

> [!WARNING]
> The server disk is replaced with the state from the backup. All data written after that backup is lost.

To delete a backup, click **…** → **Удалить** (Delete).

> [!NOTE]
> The **Диски** (Disks) tab is for backups of individual disks. Disk backups are not available yet — protect additional disks with **[snapshots](../volume-snapshots/create-volume-snapshot.md)**.

> [!TIP]
> **See also:**
>
> - **[Server Backups](../compute/instance-backups.md)**
> - **[Server Snapshots](../vm-snapshots/create-instance-snapshot.md)**
