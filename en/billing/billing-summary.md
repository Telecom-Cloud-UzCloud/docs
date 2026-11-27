# Billing and Balance

**Биллинг** (Billing) opens from the user menu or with the wallet icon in the console header. It shows the account's balance, invoices, charges, subscriptions and payments.

![Billing](../../images/billing-overview.png)

## Unified Account and Products

- **Единый счет** (Unified account) — money for all UzCloud products. Top-ups go here.
- **Продукты** (Products) — each product has its own account. Cloud resources are paid from the **Cloud** product account, so money has to be transferred there from the unified account.

### Top Up

1. Click **Пополнить** (Top up).
2. Enter the **Сумма** (Amount) — at least 10,000 UZS.
3. Select the **Способ оплаты** (Payment method): **Payme** or **Click**, and click **Пополнить Единый счет** (Top up the unified account). The payment page opens in a new tab.

![Top up](../../images/billing-topup.png)

Legal entities can pay an invoice by bank transfer — see **[Payments](transactions.md)**.

### Transfer to a Product

1. Click **Перевести в продукт** (Transfer to product), or **Перевести в Облако** (Transfer to Cloud) next to the product.
2. Select the **Продукт** (Product) and the **Сумма перевода** (Transfer amount).
3. Click **Подтвердить перевод** (Confirm transfer).

![Transfer to a product](../../images/billing-transfer.png)

> [!IMPORTANT]
> Money transferred to a product can't be returned to the unified account.

## Overview

The **Обзор** (Overview) tab of the **Cloud** product shows the balance, the hourly spend for current resources, how long the money will last and how much was charged this period. When little money is left, the **Баланс скоро закончится** (Balance is running out) warning appears.

Payment is pay-as-you-go: money is deducted from the balance every hour for running resources. Top up in advance — when the balance reaches zero, resources are stopped.

> [!NOTE]
> Some resources are billed monthly, such as additional disks and public IPs. Invoices are issued for them — see **[Invoices](account-statement.md)** and **[Subscriptions](subscriptions.md)**.

> [!TIP]
> **See also:**
>
> - **[Charges](charges.md)**
> - **[Budget](budget.md)**
