# Startup Script

The **startup script** is cloud-init (user data) that runs when the server is installed.

1. On the server page, open the **Управление** (Manage) tab.
2. In **Скрипт запуска** (Startup script), click **Изменить** (Change), enter the script and save.

![Manage tab](../../../images/vm-tab-manage-1.png)

> [!NOTE]
> The cloud doesn't return the previously set script, so the block says «Не возвращается облаком» (not returned by the cloud). The script runs when the server is installed, not on a server that is already running.

> [!TIP]
> **See also:**
>
> - **[Server Management](settings.md)**
