# VPC Subnets

Each subnet has its own address range inside the VPC range and its own ACL list. Subnets are shown on the **Подсети** (Subnets) tab of the VPC page: CIDR, gateway, netmask, assigned ACL list and servers.

![Subnets](../../../images/net-vpc-subnets.png)

## Add a Subnet

1. Click **Добавить подсеть** (Add subnet).
2. Enter the **Название** (Name) and the **CIDR подсети** (Subnet CIDR) inside the VPC range. The gateway is the first address of the range; servers get the rest.
3. Select the **Список ACL** (ACL list): **default_allow** allows all traffic, **default_deny** denies it, or choose your own list.
4. Click **Добавить подсеть** (Add subnet).

![Add a subnet](../../../images/net-vpc-subnet-add.png)

To change a subnet's ACL list, click its name on the subnet card. A subnet can be renamed or deleted with the icons on the card.

Servers are placed in a subnet at creation — in the server creation wizard, select the **VPC** network type, the VPC and the subnet.

> [!TIP]
> **See also:**
>
> - **[VPC](create-vpc-network.md)**
> - **[ACL Lists](network-acl-list.md)**
