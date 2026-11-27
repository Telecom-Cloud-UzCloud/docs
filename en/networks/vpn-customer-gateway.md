# Customer VPN Gateways

A **customer VPN gateway** describes the remote side of a site-to-site tunnel: the VPN gateway of your office or another cloud. It is used when creating a VPN connection in a VPC.

Gateways are in **Сети** (Networks), on the **Клиентские VPN-шлюзы** (Customer VPN gateways) tab.

![Customer VPN gateways](../../images/net-cgw-list.png)

## Add a Gateway

1. Click **Добавить шлюз** (Add gateway) and select the **Регион** (Region).
2. Enter the gateway name in the **Название сети** (Name) field.
3. Set the **IP-адрес шлюза** (Gateway IP address) — the public address of the VPN device on the remote side.
4. Set the **Сети за шлюзом** (Networks behind the gateway) — remote network CIDRs separated by commas.
5. Enter the **Общий ключ IPsec (PSK)** (IPsec pre-shared key) — the same as on the remote side.

![Add a gateway](../../images/net-cgw-create-1.png)

6. Expand **Параметры IKE / ESP** (IKE / ESP settings) and set the IKE version, encryption, hash, DH group, key lifetimes and Perfect Forward Secrecy the same as on the remote device. **Dead Peer Detection**, **Force encapsulation** and **Split connections** are also available.
7. Click **Добавить шлюз** (Add gateway).

![IKE / ESP settings](../../images/net-cgw-create-2.png)

> [!TIP]
> By default, compatible but outdated algorithms are selected (aes128, sha1, modp1024). If the remote device supports it, use stronger ones: **aes256**, **sha256** and group **modp2048** or higher.

Then create a connection on the **VPN** tab of the VPC page — see **[VPC VPN Gateway](vpc-network/vpn-gateway.md)**.

> [!TIP]
> **See also:**
>
> - **[VPC](vpc-network/create-vpc-network.md)**
