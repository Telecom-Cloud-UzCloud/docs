# Kubernetes Cluster Overview

Click a cluster in **Kubernetes** to open its page. The header shows the version, region, status and the **Скачать kubeconfig** (Download kubeconfig) button.

## Overview

The **Обзор** (Overview) tab shows the cluster CPU and RAM load, its cost and **Характеристики** (Specifications): version, region, control plane and worker configuration, resources of all nodes, public IP, API address, project, billing period and CSI state.

![Cluster overview](../../images/k8s-overview.png)

## Nodes

The **Ноды** (Nodes) tab lists the control plane and workers: name, internal IP, vCPU, RAM and disk with current load, cost and state.

![Nodes](../../images/k8s-nodes.png)

The node **…** menu has **Остановить** (Stop), **Перезагрузить** (Reboot), **Консоль** (the node's browser console), **Характеристики** (Specifications), **Снапшоты** (Snapshots) and **Бэкапы** (Backups).

## Scale and Version

- **Количество воркеров** (Number of workers) — click **Изменить** (Change) to add or remove workers. Minimum 2.
- **Обновить версию** (Upgrade version) — upgrade Kubernetes to a newer version. You can't roll back.

![Scale and version](../../images/k8s-scale.png)

## Access

The **Доступ** (Access) tab has the **Скачать kubeconfig** (Download kubeconfig) button and commands to connect with `kubectl`.

![Access](../../images/k8s-access.png)

For details, see **[Kubernetes Cluster via CLI](kubernetes-cluster-via-cli.md)**.

## Activity

The **Активность** (Activity) tab is the log of cluster operations.

## Expose Services

To expose a cluster service to the internet, allow its port in the firewall of the cluster's public IP: **Сети** (Networks) → **Публичные IP** (Public IPs) → **…** → **Файрвол** (Firewall). See **[Public IP Address](../networks/public-ip-address.md)**.

> [!TIP]
> **See also:**
>
> - **[Create a Kubernetes Cluster](create-kubernetes-cluster.md)**
> - **[Kubernetes Dashboard Access](kubernetes-dashboard-ui-access.md)**
