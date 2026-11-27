# Marketplace

**Маркетплейс** (Marketplace) contains ready-made applications and solutions that are deployed on UzCloud servers in a few minutes: databases, CMSs, monitoring, CI/CD, containers and more.

![Marketplace](../../images/marketplace-page.png)

You can find an application with the search («Что вы хотите развернуть?» — What do you want to deploy?), in **Популярные** (Popular) and **Что вы хотите сделать?** (What do you want to do?), or in the **Приложения** (Applications) catalog with filters by type, complexity, source and cost.

## Applications

An **application** is a server image with preinstalled software. Click an application to open its page: description, type and complexity, available versions, default user and recommended server configuration.

![Application page](../../images/marketplace-app.png)

To deploy an application:

1. Select a version and click **Развернуть** (Deploy).
2. The server creation wizard opens with the application image. Select the region, plan, disk and network — see **[Create a Virtual Machine](../compute/compute-instance.md)**.

> [!TIP]
> Choose a plan and disk no smaller than the **recommended configuration** on the application page: by default the wizard offers the minimum plan.

Deployed servers are shown on the application page in **Мои развертывания** (My deployments) and in **Виртуальные машины** (Virtual machines).

## Ready-Made Solutions

A **ready-made solution** is a configuration of several connected components for a typical task, such as WordPress Stack, Monitoring Stack or GitLab Stack. The card shows the number of servers and total resources, and the **Архитектура** (Architecture) link shows the solution diagram.

![Ready-made solutions](../../images/marketplace-solutions.png)

The solution page shows the components, architecture and **Порядок развертывания** (Deployment order). Servers are created one by one: click **Создать** (Create) for each server, and the VM creation wizard opens with the right image.

![Solution page](../../images/marketplace-solution.png)

> [!TIP]
> **See also:**
>
> - **[Images and Templates](../templates/create-templates.md)**
> - **[Kubernetes](../kubernetes/create-kubernetes-cluster.md)**
