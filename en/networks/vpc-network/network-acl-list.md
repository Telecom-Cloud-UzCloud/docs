# ACL Lists

An **ACL list** is an ordered set of allow and deny rules for inbound and outbound traffic of a VPC subnet. Rules are checked by number, from lowest to highest; the first match applies.

Lists are on the **ACL** tab of the VPC page. The built-in **default_allow** (allow all) and **default_deny** (deny all) lists can't be changed — to set your own rules, create your own list.

![ACL lists](../../../images/net-vpc-acl.png)

## Create a List

1. Click **Создать список** (Create list), enter the **Название** (Name) and, optionally, an **Описание** (Description).
2. Select the list and click **Добавить правило** (Add rule).
3. Set:
   - **Номер** (Number) — the check order; numbers in a list don't repeat;
   - **Действие** (Action) — **Разрешить** (Allow) or **Запретить** (Deny);
   - **Направление** (Direction) — **Входящий** (Inbound) or **Исходящий** (Outbound);
   - the source (for inbound) or destination (for outbound) address in CIDR format;
   - **Протокол** (Protocol) and ports; optionally an **Описание** (Description).
4. Click **Добавить** (Add).

![Add a rule](../../../images/net-vpc-acl-rule.png)

Assign the list to a subnet on the **Подсети** (Subnets) tab — see **[VPC Subnets](add-network.md)**.

> [!IMPORTANT]
> If no rule in the list allows traffic, it is blocked. Add rules for both inbound and outbound traffic — for example, allow outbound traffic to `0.0.0.0/0` so servers can get updates.

> [!TIP]
> **See also:**
>
> - **[VPC Subnets](add-network.md)**
> - **[VPC](create-vpc-network.md)**
