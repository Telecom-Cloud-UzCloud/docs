# Affinity Groups

An **affinity group** sets a rule for placing servers on physical hosts: keep them together on one host or spread them across different hosts.

Groups are in **Виртуальные машины** (Virtual machines), on the **Группы соседства** (Affinity groups) tab.

![Affinity groups](../../images/ag-page.png)

## Group Types

| Type | Rule |
|---|---|
| **Affinity** | All servers of the group are on one host: minimal latency between them. |
| **Anti-affinity** | Each server is on a separate host: one host failure won't stop all servers. If there is no free host, the server isn't created. |
| **Non-strict affinity** | On one host when possible; if there is no room, the server is still created. |
| **Non-strict anti-affinity** | On different hosts when possible; if there aren't enough hosts, the server is still created. |

## Create a Group

1. Click **Добавить группу** (Add group).
2. Select the **Регион** (Region) and **Проект** (Project) — the group is created in them.
3. Enter the **Название** (Name): Latin letters, digits and hyphens.
4. Select the **Тип** (Type) and, optionally, add an **Описание** (Description).
5. Click **Создать** (Create).

![New affinity group](../../images/ag-create-dialog.png)

The group appears in the list. To delete a group, click the trash icon.

![Group list](../../images/ag-list.png)

## Add a Server to a Group

A server can be added to a group only when it is created: in the server creation wizard, open **Дополнительно** (Advanced) and select the group. A running server can't be moved into a group.

> [!TIP]
> **See also:**
>
> - **[Create a Virtual Machine](../compute/compute-instance.md)**
