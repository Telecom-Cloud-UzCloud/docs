# Virtual Machine Page

### Server List

**Вычисления → Виртуальные машины** (Compute → Virtual machines) shows all your servers. A server card shows the region, IP address, vCPU, RAM and disk with current load, the price and the status.

- Use **Поиск** (Search), the region filter and sorting to find a server. The switch on the right changes the view: cards or a list.
- The gear button on a card opens quick actions: **Остановить** (Stop), **Перезагрузить** (Reboot), **Консоль** (Console), **Характеристики** (Specifications), **Снапшоты** (Snapshots), **Бэкапы** (Backups) and **Удалить** (Delete).

![Quick actions](../../images/vm-card-menu.png)

### Server Page

Click a server name to open its page. The header shows the status, image and region, and the **Остановить** (Stop), **Перезагрузить** (Reboot), **Удалить** (Delete) and **Открыть консоль** (Open console) buttons.

![Server page](../../images/vm-overview.png)

The tabs are on the left:

- **Обзор** (Overview) — CPU and memory load, price, specifications and login details (described below).
- **[Мониторинг](monitoring-resources.md)** (Monitoring) — load charts for the last 24 hours.
- **[Диски](vm-settings/block-storage.md)** (Disks) — the server's disks.
- **[Сеть](vm-settings/networks.md)** (Network) — network interfaces and public IPs.
- **[Снапшоты](../vm-snapshots/create-instance-snapshot.md)** (Snapshots) — server snapshots.
- **[Бэкапы](instance-backups.md)** (Backups) — scheduled and on-demand backups.
- **[Управление](vm-settings/settings.md)** (Manage) — plan, OS, hostname, password, SSH keys and firewall.
- **[Активность](vm-activity-logs.md)** (Activity) — the server event log.

### Overview Tab

- **Загрузка CPU** (CPU load) and **Память** (Memory) — current server load.
- **Период оплаты** (Billing) — the monthly and hourly price of the server.
- **Характеристики** (Specifications) — vCPU, RAM, disk, region, public and internal IP, hostname, image, project and boot type.
- **Доступ к серверу** (Server access) — the **Логин** (login) and **Пароль** (password). Click the eye icon to show the password, or the copy icon to copy it.

> [!TIP]
> **See also:**
>
> - **[Create a Virtual Machine](compute-instance.md)**
> - **[Monitoring Resources](monitoring-resources.md)**
> - **[Console Access](console-access.md)**
