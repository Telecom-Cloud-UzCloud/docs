# Startup Script

The **startup script** is cloud-init (user data) that runs when the server is installed.

1. On the server page, open the **Управление** (Manage) tab.
2. In **Скрипт запуска** (Startup script), click **Изменить** (Change), enter the script and save.

![Manage tab](../../../images/vm-tab-manage-1.png)

> [!WARNING]
> Changing the startup script changes the server state: **a running server is rebooted**, and **a stopped server is started**. Change the script during a maintenance window.

> [!NOTE]
> - The script can be at most **3072 bytes**. For larger setups, download the script from an external address, for example `curl -fsSL https://example.com/setup.sh | bash`.
> - The cloud doesn't return the previously set script, so the block says «Не возвращается облаком» (not returned by the cloud). Keep a copy of the script yourself.

> [!TIP]
> **See also:**
>
> - **[Server Management](settings.md)**
