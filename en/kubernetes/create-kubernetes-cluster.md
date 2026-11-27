# Create a Kubernetes Cluster

UzCloud provides managed **Kubernetes** clusters: the cloud deploys the control plane and worker nodes in your project, and you work with the cluster through `kubectl`.

Open **Kubernetes** and click **Создать кластер** (Create cluster).

## Region and Version

1. Select the **Регион** (Region) where the nodes will run. You can't move the cluster to another region later.
2. Select the Kubernetes **Версия** (Version). Take the latest one unless your applications need an older one: you can upgrade later but not roll back.

![Region](../../images/k8s-create-region.png)

![Version](../../images/k8s-create-version.png)

## Control Plane

The **control plane** is the "brain" of the cluster: the API server, scheduler and etcd. Applications don't run on it. Its configuration is fixed and is enough for a cluster of up to 200 nodes.

Enable **Высокая доступность (HA)** (High availability) to have several control plane nodes: if one fails, the cluster keeps working. Recommended for production; each node is billed separately.

![Control plane](../../images/k8s-create-control-plane.png)

## Workers

**Workers** are the nodes your applications (pods) run on.

1. Set the **Количество воркеров** (Number of workers) — at least 2 for fault tolerance. You can change it later.
2. Select the **Тариф воркеров** (Worker plan) or set your own vCPU and RAM on the **Свой** (Custom) card.

![Workers](../../images/k8s-create-workers.png)

## Disk

1. Select the **Тип диска** (Disk type): **SSD Storage**, **HDD Storage** or **NVMe**.
2. Set the disk size of each worker node. It stores container images, logs and temporary files; keep application data in volumes.
3. Keep **Драйвер дисков CSI** (CSI disk driver) enabled so the cluster creates and attaches cloud disks for PersistentVolumeClaims itself.

![Disk](../../images/k8s-create-disk.png)

## SSH Key, Name and Billing

1. Select the **SSH-ключ** (SSH key) — it is added to all nodes and is needed to log in to them for troubleshooting.
2. Enter the **Имя кластера** (Cluster name): lowercase Latin letters, digits and hyphens. The cluster is shown by this name in the console and in kubeconfig.
3. Select the **Период оплаты** (Billing period): **Почасовая** (Hourly), **Помесячная** (Monthly) or **Поквартальная** (Quarterly).

![SSH key, name and billing](../../images/k8s-create-name.png)

## Create

Check **Ваш заказ** (Your order) and click **Создать кластер** (Create cluster).

![Your order](../../images/k8s-create-summary.png)

The cluster starts in a few minutes. When the «Запуск…» (Starting) status disappears, download the kubeconfig — see **[Kubernetes Cluster via CLI](kubernetes-cluster-via-cli.md)**.

> [!TIP]
> **See also:**
>
> - **[Kubernetes Cluster Overview](kubernetes-cluster-overview.md)**
