# Create a Virtual Machine

A **virtual machine** (server) is a cloud computer with its own processor, memory and disk. You can run websites, applications, databases and any other services on it.

> [!NOTE]
> Screenshots and button names in this documentation are given for the Russian console interface. English translations are given in parentheses.

---

### Open the Creation Form

- In the left-hand menu, under **Вычисления** (Compute), select **Виртуальные машины** (Virtual machines).
- Click **Создать новую** (Create new). You can also create a server from the **Дашборд** (Dashboard) with **Создать виртуальную машину** (Create a virtual machine).

![Virtual machines list](../../images/vm-list.png)

The form consists of several blocks. The **Ваш заказ** (Your order) block on the right recalculates the price of the selected configuration as you go.

### Region and Project

- Select the region where the server will run: **TASHKENT** or **FERGANA**.
- In **Назначение проекта** (Project), select a project or create one with **Новый проект** (New project).

![Region and project](../../images/vm-create-region.png)

### Image

- Select a tab: **Дистрибутивы** (Linux distributions), **Windows** or **Приложения** (images with preinstalled software).
- Select the operating system and its version.

![Image](../../images/vm-create-image.png)

### Plan

- Select a plan with the required number of vCPUs and amount of memory. Monthly and hourly prices are shown for each plan.
- Plans are grouped by the **CPU** and **GPU** tabs and by type: **Общего назначения** (general purpose), **CPU-оптимизированные** (CPU-optimized), **С большим объемом памяти** (memory-optimized). To see all plans, click **Показать все** (Show all).
- To set your own number of vCPUs and amount of memory, select the **Свой** (Custom) tab.

![Plan](../../images/vm-create-plan.png)

### Disk

- Select the system disk type: **SSD Storage**, **HDD Storage** or **NVMe**.
- Set the **Объем диска** (disk size), from 10 to 500 GB. The disk is billed at the storage rate and is included in the total price.

![Disk](../../images/vm-create-disk.png)

### Network

Select the network for the server:

- **Изолированная сеть** (Isolated network) — a new isolated network with a virtual router is created.
- **VPC** — a new VPC with one tier is created together with the server.
- **Существующая сеть** (Existing network) — the server joins a network created earlier in **Сети** (Networks).
- **Публичная сеть** (Public network) — the server gets a public IP in the Internet-TAS network right away, without an isolated network.

Additional settings:

- **Задать свой диапазон адресов (CIDR)** — set your own address range; by default, addresses are assigned automatically.
- **Публичный IP-адрес** (Public IP address) — turn it on if the server must be reachable from the internet. Without a public IP, the server is reachable only from its network and goes online through NAT. You can attach an IP later as well.

![Network](../../images/vm-create-network.png)

### SSH Key

- **Вход по паролю** (Password login) — the root password is generated automatically and shown on the server page.
- **Добавить новый ключ** (Add a new key) — paste a public SSH key. It is saved to **SSH ключи** (SSH keys) and added to the server. This is the more secure option — see **[SSH Hardening](../security/ssh-hardening.md)**.

![SSH key](../../images/vm-create-ssh.png)

### Script and Advanced Settings

- **Скрипт при первом запуске (bash)** — an optional script that runs as root on the first boot (cloud-init): installing packages, setting up users and services. The script can be at most 3072 bytes.
- **Дополнительно** (Advanced) — optional settings:
  - **Группы соседства (affinity)** — how servers of a group are placed on physical hosts: together or apart. See **[Affinity Groups](../affinity-groups/create-affinity-groups.md)**.
  - **Расширенный режим** (Advanced mode) — boot type (UEFI or BIOS), boot mode (Legacy or Secure) and **Динамическое масштабирование** (dynamic scaling: changing vCPU and RAM without a reboot, if the image supports it). Change boot settings only if the image requires it.

![Advanced settings](../../images/vm-create-advanced.png)

### Name and Billing

- Enter the **Имя сервера** (server name) and **Имя хоста (Hostname)**.
- Select the **Период оплаты** (billing period): **Почасовая** (hourly), **Помесячная** (monthly) or **Поквартальная** (quarterly).

![Name and billing](../../images/vm-create-name.png)

### Create the Server

Check the configuration and price in **Ваш заказ** (Your order) and click **Создать сервер** (Create server).

![Your order](../../images/vm-create-summary.png)

The server appears in the list with the **Запуск…** (Starting) status. In a few minutes, the status changes to **Работает** (Running), and the server is ready to use.

> [!TIP]
> **See also:**
>
> - **[Virtual Machine Page](instance-overview.md)**
> - **[Connect With SSH](connect-with-ssh.md)**
> - **[Security Checklist](../security/security-checklist.md)**
