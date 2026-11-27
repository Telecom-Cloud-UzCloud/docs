# Connect With SSH

It's convenient to manage a Linux server from a terminal over SSH.

### What You Need

All the details are on the server page, on the **Обзор** (Overview) tab:

- **Публичный IP** (Public IP) — in **Характеристики** (Specifications). If there is no public IP, attach one or use the **[web console](console-access.md)**.
- **Логин** (login) and **Пароль** (password) — in **Доступ к серверу** (Server access). If you added an SSH key when creating the server, you don't need the password.

![Connection details](../../images/vm-overview.png)

By default, port 22 (SSH) is open in the firewall of a new server — see **[Firewall](vm-settings/firewall.md)**.

### Connect

Open a terminal (PowerShell or Windows Terminal on Windows, the built-in terminal on macOS and Linux) and run the command with your server's IP:

```bash
ssh root@203.0.113.10
```

With an SSH key:

```bash
ssh -i ~/.ssh/id_ed25519 root@203.0.113.10
```

On the first connection, confirm the server key fingerprint (`yes`) and enter the password if prompted.

> [!IMPORTANT]
> Right after the first sign-in, update the system and set up key-only login — see **[SSH Hardening](../security/ssh-hardening.md)**.

> [!TIP]
> **See also:**
>
> - **[Connect With RDP](connect-with-rdp.md)**
> - **[Console Access](console-access.md)**
> - **[SSH Keys](vm-settings/ssh-keys.md)**
