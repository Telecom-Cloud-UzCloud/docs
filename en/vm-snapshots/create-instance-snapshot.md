# Server Snapshots

A **snapshot** captures the server state at a point in time. You can roll back to it after a failed update or accidental changes.

Server snapshots are on the server page, on the **Снапшоты** (Snapshots) tab. All snapshots of the account are in **Резервные копии** (Backups), on the **Снимки** (Snapshots) tab.

![Server snapshots](../../images/vm-tab-snapshots.png)

## Create a Snapshot

1. On the server page, open the **Снапшоты** (Snapshots) tab.
2. Optionally change the snapshot name: by default it consists of the server name, date and time.
3. Click **Создать снапшот** (Create snapshot).

The snapshot appears in the list. The storage price is shown above the name field.

## Roll Back to a Snapshot

1. Stop the server: rollback is available only for a stopped server.
2. In the snapshot row, click **Откатить** (Roll back) and confirm.

> [!WARNING]
> Rollback replaces the current server state with the state from the snapshot. Changes made after the snapshot was created are lost.

To delete a snapshot, click the trash icon.

## All Account Snapshots

Snapshots of all servers and disks are in **Резервные копии** (Backups), on the **Снимки** (Snapshots) tab — on the **Серверы** (Servers) and **Диски** (Disks) sub-tabs.

![Snapshots](../../images/snapshots-page.png)

You can also take a snapshot of any server or disk here:

1. Click **Сделать снимок** (Take snapshot).
2. In **Что сохранить** (What to save), select **Сервер** (Server) or **Диск** (Disk), then the server or disk itself.
3. Enter the **Название снимка** (Snapshot name) — at least 5 characters: Latin letters, digits, hyphens.
4. Click **Создать снимок** (Create snapshot).

![Create a snapshot](../../images/snapshots-create.png)

> [!NOTE]
> - A snapshot is created in a few minutes and billed hourly at the region's snapshot rate, per GB of saved disk.
> - A server snapshot includes only its system disk. Save attached additional disks as separate snapshots.
> - While a server has snapshots, an additional disk can't be attached to it.

> [!TIP]
> **See also:**
>
> - **[Server Backups](../compute/instance-backups.md)**
> - **[Volume Snapshot](../volume-snapshots/create-volume-snapshot.md)**
