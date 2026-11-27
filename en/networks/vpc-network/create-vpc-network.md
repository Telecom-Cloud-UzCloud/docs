# VPC

A **VPC** (Virtual Private Cloud) is a private network with its own router. Subnets (tiers) with addresses from the VPC range are created inside; traffic between subnets and to the internet passes through the router and is filtered by ACL lists. Site-to-site VPN and private gateways are also connected through the VPC router.

VPCs are in **Сети** (Networks), on the **VPC** tab. You can create a new VPC here or in the server creation wizard — the **Сеть** (Network) block, **VPC** type.

## Create a VPC

1. On the **VPC** tab, click **Создать VPC** (Create VPC).
2. Enter the **Название** (Name) and select the **Регион** (Region).
3. Set the **Диапазон VPC (CIDR)** (VPC range) — a private range from `/8` to `/28`, for example `192.168.0.0/16`. Subnets are allocated from it.
4. Click **Создать VPC** (Create VPC). The first `/24` subnet is created right away.

![Create a VPC](../../../images/net-vpc-create.png)

> [!NOTE]
> The VPC router is billed separately — the rate is shown on the **Обзор** (Overview) tab.

## VPC Page

Click a VPC to open its page. The header has **Переименовать** (Rename), **Перезапустить роутер** (Restart router) and delete buttons (a VPC can be deleted only when it has no subnets).

Page tabs:

- **Обзор** (Overview) — the number of subnets and servers, the internet exit address (router source NAT) and specifications: CIDR, region, project, router plan, DNS domain.
- **Подсети** (Subnets) — see **[VPC Subnets](add-network.md)**.
- **ACL** — see **[ACL Lists](network-acl-list.md)**.
- **Маршруты** (Routes) and **Частные шлюзы** (Private gateways) — see **[Routes and Private Gateways](routes.md)**.
- **VPN** — see **[VPC VPN Gateway](vpn-gateway.md)**.

![VPC overview](../../../images/net-vpc-overview.png)

> [!IMPORTANT]
> Inbound ports are not opened on the router's source NAT address. To publish a service from a VPC, acquire an additional public IP and set up port forwarding or static NAT — see **[Public IP Addresses](../public-ip-address.md)**.

> [!TIP]
> **See also:**
>
> - **[VPC Subnets](add-network.md)**
> - **[ACL Lists](network-acl-list.md)**
