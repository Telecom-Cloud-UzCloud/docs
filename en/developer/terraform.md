# Terraform

The **UzCloud Terraform provider** describes infrastructure as code: servers, disks, networks and VPCs, firewall rules, load balancers, Kubernetes clusters, object storage, backups and projects. The provider is published in the **[Terraform Registry](https://registry.terraform.io/providers/telecom-cloud-uzcloud/uzcloud/latest/docs)**, which documents every resource and data source.

## Requirements

- Terraform 1.0 or later.
- An **[API token](api.md#api-token)**.

## Configure the Provider

```hcl
terraform {
  required_providers {
    uzc = {
      source  = "telecom-cloud-uzcloud/uzcloud"
      version = ">= 1.2.0"
    }
  }
}

provider "uzc" {
  # project, region, cloud_provider and billing_cycle are inherited by resources that do not set them
  region         = "tashkent"
  cloud_provider = "nimbo"
  billing_cycle  = "hourly"
}
```

Pass the token through an environment variable so it does not end up in code:

```bash
export UZC_API_TOKEN=<token>
```

## Example: Project, SSH Key and Server

```hcl
resource "uzc_project" "web" {
  name = "web"
}

resource "uzc_ssh_key" "laptop" {
  name       = "laptop"
  public_key = file("~/.ssh/id_ed25519.pub")
  project    = uzc_project.web.slug
}

resource "uzc_virtual_machine" "web" {
  name    = "web-1"
  project = uzc_project.web.slug

  boot_source       = "image"
  template          = "ubuntu-2404"
  plan              = "optimal-line-2"
  storage_category  = "ssd-storage"
  blockstorage_plan = "standard-4"   # system disk plan, see the uzc_plans data source
  network_type      = "Isolated"

  is_public = true
  ssh_key   = uzc_ssh_key.laptop.slug
}
```

Valid values (slugs) for your account are returned by the `uzc_regions`, `uzc_templates`, `uzc_plans`, `uzc_storage_categories` and `uzc_billing_cycles` data sources.

Apply the configuration:

```bash
terraform init
terraform plan
terraform apply
```

## Things to Know

- **Operations are asynchronous.** The provider waits for the cloud to finish an operation and fails if it does not finish within `operation_timeout_minutes` (20 minutes by default, or the `UZC_OPERATION_TIMEOUT` variable).
- **Many attributes can't be changed in place.** Changing such an attribute recreates the resource — check `terraform plan` before `apply`. Each resource's Registry page lists which attributes force recreation.
- **Deleting a resource** is often submitted as a service cancellation request: the provider waits until the resource disappears.
- **A Kubernetes cluster** exports the `kubeconfig` attribute, so the `kubernetes` and `helm` providers can use a cluster created in the same run.
- **Debugging:** with `TF_LOG=DEBUG` the provider logs all API requests; passwords, keys and kubeconfigs are masked.

Ready-made scenarios — from a minimal server to a full stack with networking, storage and a load balancer — are in the **[examples](https://github.com/Telecom-Cloud-UzCloud/terraform-provider-uzcloud/tree/main/examples)** directory of the provider repository.

> [!TIP]
> **See also:**
>
> - **[API](api.md)**
> - **[CLI](cli.md)**
