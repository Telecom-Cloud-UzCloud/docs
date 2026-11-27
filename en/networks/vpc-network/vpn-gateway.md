# VPC VPN Gateway

A **site-to-site VPN** is a permanent IPsec tunnel between a VPC and a customer site: an office router or another cloud. It is configured on the **VPN** tab of the VPC page.

## Create a VPN Gateway

On the **VPN** tab, click **Создать VPN-шлюз** (Create VPN gateway). In a few seconds, the **Публичный адрес шлюза** (Gateway public address) appears — specify it on the remote side of the tunnel.

## Create a Connection

1. First add a customer VPN gateway with the remote side settings — see **[Customer VPN Gateways](../vpn-customer-gateway.md)**.
2. On the **VPN** tab, click **Создать подключение** (Create connection).
3. Select the **Клиентский VPN-шлюз** (Customer VPN gateway).
4. If needed, enable **Пассивный режим (ждать инициатора)** (Passive mode, wait for initiator) — this end then doesn't initiate the tunnel but waits for the customer side to connect.
5. Click **Создать подключение** (Create connection).

![Create a connection](../../../images/net-vpc-vpn-conn.png)

The connection appears in the **VPN-подключения** (VPN connections) table with the side addresses, PSK and state.

![VPN connections](../../../images/net-vpc-vpn.png)

- The eye and copy icons show and copy the **IPsec-ключ (PSK)** (IPsec key).
- **Скачать конфиг** (Download config) — a ready-made configuration for the remote side.
- **Переподключить** (Reconnect) — restart the tunnel.
- The trash icon deletes the connection.

> [!IMPORTANT]
> Encryption settings (IKE/ESP), PSK and the networks behind the gateways must match on both sides. Until the tunnel is up, the connection is in the «Подключается» (Connecting) state.

> [!TIP]
> **See also:**
>
> - **[Customer VPN Gateways](../vpn-customer-gateway.md)**
> - **[VPC](create-vpc-network.md)**
