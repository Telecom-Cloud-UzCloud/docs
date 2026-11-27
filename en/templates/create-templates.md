# Images and Templates

**Образы** (Images) contains the images servers are created from:

- **Мои шаблоны** (My templates) — your disk images with an installed system.
- **ISO** — your installation and boot ISO images — see **[ISO Images](../iso/import-iso.md)**.
- **Каталог** (Catalog) — ready-made cloud images available to all customers.

![Images](../../images/images-page.png)

A **template** is a ready-made disk image with an installed system in QCOW2, RAW, VHD or VMDK format. A server from a template is created in minutes and boots right away.

## Catalog

The **Каталог** (Catalog) tab shows the cloud images with the region and login user. Click **Создать сервер** (Create server) on an image card to open the server creation wizard with that image. You can search images by name or system.

![Image catalog](../../images/images-catalog.png)

## Register Your Own Template

The cloud downloads the image from a link itself. The link must be **public** and **direct**: no redirects or authentication, pointing to the `.qcow2`, `.img`, `.raw`, `.vhd` or `.vmdk` file itself.

1. On the **Мои шаблоны** (My templates) tab, click **Добавить шаблон** (Add template).
2. Select the **Проект** (Project) and **Регион** (Region) — the template is available only in that region.
3. Enter the **Ссылка на файл** (File link), **Название** (Name) and, optionally, **Описание** (Description).
4. Select the **Формат** (Format): **QCOW2** (the standard KVM format, most compact), **RAW**, **VHD** (Hyper-V / Xen) or **VMDK** (VMware).
5. Select the **Контроллер диска** (Disk controller): **VIRTIO** is fastest for Linux, **IDE** is for older systems and Windows without virtio drivers, **SCSI** is for systems that expect SCSI.
6. Select the **Операционная система** (Operating system) and **Версия** (Version). **Тип ОС (CloudStack)** (OS type) defines the virtual hardware; if unsure, keep **Other Linux (64-bit)**.

![Register a template](../../images/template-create-1.png)

7. Select additional options if needed:
   - **Образ поддерживает установку пароля** (Image supports password setup) — the image has cloud-init for password reset by the cloud;
   - **Требует аппаратную виртуализацию (HVM)** (Requires hardware virtualization);
   - **Изменение CPU/RAM без перезагрузки** (Change CPU/RAM without reboot).
8. Check the rate and click **Зарегистрировать** (Register).

![Template options](../../images/template-create-2.png)

The template appears in the list with the **Загрузка** (Downloading) status and progress. Template storage is billed hourly.

![My templates](../../images/templates-list.png)

> [!NOTE]
> If the link redirects (for example, a 302 response) or requires authentication, the download ends with the **Ошибка загрузки** (Download error) status. Delete the template and register it again with a direct link.

> [!IMPORTANT]
> You can't create a server from your own template in the console yet: the server creation wizard has no tab with your own images. Use the **[API](../developer/api.md)**, the **[CLI](../developer/cli.md)** (`uzc vm create <name> --template <template slug>`) or **[Terraform](../developer/terraform.md)** (the `template` attribute; your templates are listed by the `uzc_account_templates` data source).

To delete a template, click **…** → **Удалить** (Delete). Servers already created from it are not affected.

> [!TIP]
> **See also:**
>
> - **[Create a Virtual Machine](../compute/compute-instance.md)**
> - **[ISO Images](../iso/import-iso.md)**
