# Firewall

Firewall rules are set for each public IP address of the server and define which inbound traffic is allowed. Everything not allowed by the rules is blocked.

On the server page, open the **Управление** (Manage) tab and scroll to **Файрвол** (Firewall). Each public IP has a rule table: **Источник (CIDR)** (Source), **Протокол** (Protocol) and **Порты** (Ports). To delete a rule, click the trash icon.

![Server firewall](../../../images/vm-tab-manage-2.png)

> [!IMPORTANT]
> By default, a new server has SSH (TCP and UDP, port 22) and ICMP open to all addresses (`0.0.0.0/0`). Restrict SSH to your IP addresses — see **[Network Access](../../security/network-access.md)**.

### Add a Rule

1. Click **Добавить правило** (Add rule).
2. Select the **Протокол** (protocol): **TCP**, **UDP** or **ICMP**.
3. In **Источник (CIDR)** (Source), specify where traffic is allowed from: `0.0.0.0/0` means anywhere; separate several networks with commas.
4. Set the port range (**Порт с** … **по** — from … to) and click **Добавить правило** (Add rule).

![Add a rule](../../../images/vm-firewall-add.png)

Rules for all public IPs of the account are in **Сети** (Networks), on the **Файрвол** (Firewall) tab.

> [!TIP]
> **See also:**
>
> - **[Server Management](settings.md)**
> - **[Connect With RDP](../connect-with-rdp.md)**
