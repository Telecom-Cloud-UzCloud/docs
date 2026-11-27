# Load Balancer

A **load balancer** distributes inbound traffic of a public IP across several servers of one isolated network. It improves service availability: if one server is down, traffic goes to the others.

Load balancers are in **Балансировщики** (Load balancers). Balancers that Kubernetes creates for `LoadBalancer` services are also shown here, marked **Kubernetes**.

![Load balancers](../../images/lb-list.png)

## Create a Load Balancer

Click **Создать балансировщик** (Create load balancer). The cloud allocates a new public IP to the balancer.

### Region and Network

1. Select the region — the balancer and its servers must be in the same region.
2. Select the **Сеть** (Network) — the isolated network the servers are in.

![Network](../../images/lb-create-network.png)

### Inbound Rules

Each rule passes connections from the internet on a balancer public IP port to a server port. At least one rule is required. There are templates for typical cases: **HTTP 80 → 80** and **HTTPS 443 → 443**.

For a rule, set:

- **Имя правила** (Rule name), **Публичный порт** (Public port) and **Порт на серверах** (Server port);
- **Протокол** (Protocol);
- **Политика балансировки** (Balancing policy):
  - **Round robin** — new connections go to servers in turn;
  - **Наименьшее число соединений** (Least connections) — to the server with the fewest active connections; suits long connections;
  - **По IP клиента** (Source IP) — a client from one IP always reaches the same server;
- **Привязка сессий** (Session stickiness): **Нет** (None), **По cookie** (By cookie, for HTTP) or **По IP источника** (By source IP);
- **Серверы (ВМ)** (Servers) that receive traffic. You can add servers later.

![Inbound rules](../../images/lb-create-rules.png)

> [!NOTE]
> The balancer handles only inbound traffic. Outbound traffic of the servers is controlled by their network's egress rules — see **[Isolated Networks](../networks/isolated-network.md#egress-rules)**.

### Name and Billing

Enter the **Имя балансировщика** (Balancer name), select the **Период оплаты** (Billing period), check **Ваш заказ** (Your order) and click **Создать балансировщик** (Create load balancer).

![Name and billing](../../images/lb-create-details.png)

![Your order](../../images/lb-create-summary.png)

## Load Balancer Page

- **Обзор** (Overview) — public IP, number of rules and servers, cost and specifications.
- **Входящие правила** (Inbound rules) — rules with the "Internet → IP:port → servers:port" diagram, state and server list. Here you can **Добавить входящее правило** (Add inbound rule), **Добавить серверы** (Add servers), remove a server from a rule and **Удалить правило** (Delete rule).
- **Файрвол** (Firewall) — inbound traffic rules for the balancer IP. They are created automatically for the inbound rule ports.
- **Активность** (Activity) — the operation log.

![Inbound rules](../../images/lb-rules.png)

![Balancer firewall](../../images/lb-firewall.png)

> [!TIP]
> **See also:**
>
> - **[Public IP Addresses](../networks/public-ip-address.md)**
> - **[Network Access](../security/network-access.md)**
