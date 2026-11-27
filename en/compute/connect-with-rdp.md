# Connect With RDP

You connect to a Windows server with the Remote Desktop Protocol (RDP).

### Preparation

1. On the server page, on the **Обзор** (Overview) tab, copy the **Публичный IP** (public IP), **Логин** (login) and **Пароль** (password). Click the eye icon to show the password.
2. Open the RDP port. By default, only SSH (22) is open in the firewall of a new server, so on the **Управление** (Manage) tab, in **Файрвол** (Firewall), click **Добавить правило** (Add rule) and allow **TCP**, port **3389**. In **Источник (CIDR)** (Source), specify only your IP addresses, not `0.0.0.0/0` — see **[Firewall](vm-settings/firewall.md)**.

![Connection details](../../images/vm-overview.png)

### Connect

- **Windows** — press Win + R, type `mstsc` and press Enter.
- **macOS** — install **Windows App** (formerly Microsoft Remote Desktop) from the App Store.
- **Linux** — install an RDP client such as **Remmina** (`sudo apt install remmina`) and select the RDP protocol.

Enter the server's public IP, then the login and password. If a warning about the remote computer's certificate appears, confirm the connection.

> [!TIP]
> **See also:**
>
> - **[Connect With SSH](connect-with-ssh.md)**
> - **[Console Access](console-access.md)**
> - **[Network Access](../security/network-access.md)**
