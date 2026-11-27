# Introduction

**UzCloud** is a cloud platform for running virtual machines, Kubernetes clusters, object storage, networks and load balancers. All resources are managed from the console at **[console.uzcloud.uz](https://console.uzcloud.uz)**.

> [!NOTE]
> Screenshots in this documentation show the Russian console interface, and interface names are given in Russian with an English translation in parentheses. You can switch the console to English in the user menu: **Язык / Til / Language** → **English**.

## Dashboard

After signing in, the **Дашборд** (Dashboard) opens: quick actions (**Создать виртуальную машину** — Create a virtual machine, **Создать S3-хранилище** — Create S3 storage, **Перейти в маркетплейс** — Go to marketplace), the number of active servers, this month's spending and the amount due, server network traffic for the last 24 hours and recent account events.

![Dashboard](../../images/dashboard.png)

## Console Layout

- **Left panel** — console sections: **Вычисления** (Compute: virtual machines, images, disks, backups, SSH keys), **Платформа** (Platform: Kubernetes, object storage, monitoring, marketplace), **Сети** (Networks: networks, load balancers) and **Поддержка** (Support).
- **Project selector** at the top of the panel filters resources by project — see **[Projects](../projects/create-project.md)**.
- **Header** — the billing icon, search across resources, services and pages, notifications and the **Предложить идею** (Suggest an idea) button.
- **User menu** at the bottom of the panel — **Биллинг и баланс** (Billing and balance), **Настройки** (Settings), dark theme, interface language (Russian, Uzbek, English) and sign-out.

![User menu](../../images/user-menu.png)

## Quotas

At the bottom of the dashboard are the **Квоты ресурсов** (Resource quotas) of the selected region: how many servers, vCPUs, memory, SSD storage, public IPs and Kubernetes clusters are used out of the available limit.

![Resource quotas](../../images/dashboard-quotas.png)

To increase a limit, click **Увеличить квоту** (Increase quota), select the **Ресурс** (Resource), set the **Новый лимит** (New limit) and click **Отправить заявку** (Submit request). Support reviews the request; the new limit takes effect after approval.

![Quota increase request](../../images/dashboard-quota-request.png)

## Getting Started

1. Top up your balance — see **[Billing and Balance](../billing/billing-summary.md)**.
2. Add an SSH key — see **[SSH Keys](../ssh-keys/ssh-keys.md)**.
3. Create a server — see **[Create a Virtual Machine](../compute/compute-instance.md)**.
4. Set up protection — see **[Security Checklist](../security/security-checklist.md)**.

> [!TIP]
> **See also:**
>
> - **[Account Settings](profile-setup.md)**
