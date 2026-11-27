# Public IP Addresses

The **Публичные IP** (Public IPs) tab in **Сети** (Networks) shows the account's public addresses: the network the address belongs to and its servers.

![Public IPs](../../images/net-ips.png)

- **Source NAT** is the network's main address: servers reach the internet through it. You can open ports on it in the firewall.
- Service source NAT addresses of VPCs and of networks without servers are hidden (the **Показать** — Show link): you can't open ports or set up forwarding on them.
- **Additional addresses** are used for port forwarding and static NAT to servers.

## Acquire an Address

1. Click **Получить IP** (Get IP).
2. Select the **Регион** (Region) and the **Сеть / VPC** (Network / VPC) the address will belong to.
3. Click **Получить IP** (Get IP).

![Acquire an IP](../../images/net-ip-acquire.png)

The address is billed hourly at the IP address rate.

## Port Forwarding

Forwarding passes connections on a public IP port to a port of a network server. Click **…** next to the address → **Настроить** (Configure) → the **Проброс портов** (Port forwarding) tab → **Добавить проброс** (Add forwarding):

1. Select the **Протокол** (Protocol): **TCP** or **UDP**.
2. Set the **Публичный порт** (Public port) and **Порт сервера** (Server port); ranges are allowed.
3. Select the **Сервер** (Server) and click **Добавить проброс** (Add forwarding).

![Add forwarding](../../images/net-ip-pf-add.png)

![Forwarding rules](../../images/net-ip-pf.png)

> [!IMPORTANT]
> For forwarding to work, open the public port in this IP's firewall: **…** → **Файрвол** (Firewall).

## Static NAT

On the **Static NAT** tab of the **Настроить** (Configure) window, you can bind the whole address to one server: all inbound traffic to this IP goes to the server, and the server reaches the internet from this IP. Open ports are defined by the IP firewall.

Static NAT and port forwarding can't be combined on one address: to enable static NAT, delete the forwarding rules first.

## Firewall and Releasing an Address

- **…** → **Файрвол** (Firewall) — inbound rules for the address — see **[Firewall](firewall.md)**.
- **…** → **Освободить** (Release) — return the address to the cloud. Billing stops, and the address may go to another customer.

> [!NOTE]
> The **Защищенный публичный IP** (Protected public IP) button is not available yet.

> [!TIP]
> **See also:**
>
> - **[Isolated Networks](isolated-network.md)**
> - **[Server Network](../compute/vm-settings/networks.md)**
