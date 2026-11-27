# Kubernetes klasteri sharhi

Klaster sahifasini ochish uchun **Kubernetes** boʻlimida uni bosing. Sarlavhada versiya, mintaqa, holat va **Скачать kubeconfig** (kubeconfig’ni yuklab olish) tugmasi joylashgan.

## Sharh

**Обзор** (Sharh) yorligʻida klasterning CPU va RAM yuklamasi, narxi va **Характеристики** (Xususiyatlar) koʻrsatiladi: versiya, mintaqa, control plane va ishchi nodalar konfiguratsiyasi, barcha nodalar resurslari, ommaviy IP, API manzili, loyiha, toʻlov davri va CSI holati.

![Klaster sharhi](../../images/k8s-overview.png)

## Nodalar

**Ноды** (Nodalar) yorligʻida control plane va ishchi nodalar roʻyxati: nom, ichki IP, vCPU, RAM va disk joriy yuklama bilan, narx va holat.

![Nodalar](../../images/k8s-nodes.png)

Nodaning **…** menyusida **Остановить** (Toʻxtatish), **Перезагрузить** (Qayta yuklash), **Консоль** (nodaning brauzer konsoli), **Характеристики** (Xususiyatlar), **Снапшоты** (Snapshotlar) va **Бэкапы** (Zaxira nusxalar) mavjud.

## Masshtab va versiya

- **Количество воркеров** (Ishchi nodalar soni) — ishchi nodalarni qoʻshish yoki olib tashlash uchun **Изменить** (Oʻzgartirish) ni bosing. Kamida 2 ta.
- **Обновить версию** (Versiyani yangilash) — Kubernetes’ni yangiroq versiyaga yangilash. Orqaga qaytarib boʻlmaydi.

![Masshtab va versiya](../../images/k8s-scale.png)

## Kirish

**Доступ** (Kirish) yorligʻida **Скачать kubeconfig** (kubeconfig’ni yuklab olish) tugmasi va `kubectl` orqali ulanish buyruqlari joylashgan.

![Kirish](../../images/k8s-access.png)

Batafsil — **[Kubernetes klasteri CLI orqali](kubernetes-cluster-via-cli.md)** maqolasida.

## Faollik

**Активность** (Faollik) yorligʻida klaster bilan amallar jurnali joylashgan.

## Servislarni eʼlon qilish

Klaster servisini internetdan ochish uchun uning portiga klaster ommaviy IP’sining xavfsizlik devorida ruxsat bering: **Сети** (Tarmoqlar) → **Публичные IP** (Ommaviy IP’lar) → **…** → **Файрвол** (Xavfsizlik devori). **[Ommaviy IP manzil](../networks/public-ip-address.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Kubernetes klasterini yaratish](create-kubernetes-cluster.md)**
> - **[Kubernetes Dashboard’ga kirish](kubernetes-dashboard-ui-access.md)**
