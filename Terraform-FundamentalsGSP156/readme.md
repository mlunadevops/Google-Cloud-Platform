# TECHNICAL LOG & AUTOMATION ENGINEERING GUIDE

## Terraform Fundamentals GSP156
**CCNP Miguelangel Luna**

---

## CONTENIDOS:

| Case | Title | Description |
| :--- | :--- | :--- |
| **01** | [Claude & n8n AI Agents](./case-01-Google-Auth/) | Agentes Claude . |

[Terraform Fundamentals GSP156](https://www.skills.google/focuses/1208?catalog_rank=%7B%22rank%22%3A1%2C%22num_filters%22%3A0%2C%22has_search%22%3Atrue%7D&locale=en&parent=catalog&search_id=107416744)

## 1. Introduction and Theoretical Framework

**Terraform:** is a tool for building, changing, and versioning infrastructure safely and efficiently. Terraform can manage existing, popular service providers and custom in-house solutions.

Herramientas: 

**1.** VS Code + Terraform Extension.

**2.** Terraform Graph.

**3.** Terragrunt.

**4.** OpenTofu

**A Resource:**  Is any infrastructure component that Terraform creates or manages, such as a VM, network, disk, or database.

**main.tf:** Archivo donde se guarda toda la topologia.

Una buena practica para el **main.tf**, es en realidad, que no sea un solo archivo si no que sean varios archivos, de esta manera Terraform automatically reads all .tf files in the directory, so you do not need one huge **main.tf**.

For example:

**provider.tf** → provider configuration
**network.tf** → VPC, subnets, gateways
**compute.tf** → EC2 instances, VMs
**variables.tf** → input variables
**outputs.tf** → outputs

```text
terraform-project/

├── main.tf
├── provider.tf
├── network.tf
├── compute.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

Configuration files describe to Terraform the components needed to run a single application or your entire data center. Terraform generates an execution plan describing what it will do to reach the desired state, and then executes it to build the described infrastructure. As the configuration changes, Terraform can determine what changed and create incremental execution plans that can be applied.

The infrastructure Terraform can manage includes both low-level components such as compute instances, storage, and networking, and high-level components such as DNS entries and SaaS features.

**Infrastructure as code (IaC):** Infrastructure is described using a high-level configuration syntax. This allows a blueprint of your data center to be versioned and treated as you would any other code. Additionally, infrastructure can be shared and re-used.

**Execution plans:** Terraform has a planning step in which it generates an execution plan. The execution plan shows what Terraform will do when you execute the apply command. This lets you avoid any surprises when Terraform manipulates infrastructure.

**Resource graph:** Terraform builds a graph of all your resources and parallelizes the creation and modification of any non-dependent resources. Because of this, Terraform builds infrastructure as efficiently as possible, and operators get insight into dependencies in their infrastructure.

**Change automation:** Complex changesets can be applied to your infrastructure with minimal human interaction. With the previously mentioned execution plan and resource graph, you know exactly what Terraform will change and in what order, which helps you avoid many possible human errors.


## 2. Topology and BGP Neighbor Establishment

## 3. IMPLEMENTATION:

**3.1) Instalar Terraform:**

Obtener el enlace **(Link)**:

En GitHub, abre el archivo del script, haz clic en **Raw** y copia la **URL**:

**3.1.1)** Descargar el script con curl: **curl -O**

**3.1.2)** Descargar el script con wget: **wget**

**3.1.3)** Ejecutar el script con curl: **curl -s**

Para obtener el link del script, navegar a donde esta el script, como muestra la siguiente imagen: 

A) Navegar donde esta el script.

B) Click en **raw**.

![Obtener Link script](images/02Link.png)


```text
curl -s https://raw.githubusercontent.com/mlunadevops/Google-Cloud-Platform/main/Terraform-FundamentalsGSP156/scripts/tfinstall.sh | bash
```

**3.2)** To verify that Terraform has been installed correctly, run:

```text
terraform --version
```

## Task 4. Build the infrastructure

With Terraform installed, you can immediately start creating some infrastructure.

**Configuration:** The set of files used to describe infrastructure in Terraform is simply known as a **Terraform configuration**. In this section, you will write your first configuration to launch a single VM instance. The format of the configuration files can be found in the Terraform Language Documentation. We recommend using JSON for creating configuration files.

In Cloud Shell, create an empty configuration file named **instance.tf** with the following command:

```text
touch instance.tf
```

**4.1)** Click the **instance.tf** file and add the following content in it:

```text
resource "google_compute_instance" "default" {
  project      = "Project ID"
  zone         = "zone"
  name         = "terraform"
  machine_type = "e2-medium"
  boot_disk {
    initialize_params {
      image = "Debian image ID"
    }
  }
  network_interface {
    network = "default"
    access_config {
    }
  }
}
```

## Task 5. Initialization:

**5.1)** Create an execution plan:

```text
terraform init
```

**5.2)** Create an execution plan:

```text
terraform plan
```

**5.3)** Aplicar cambios:

```text
terraform apply
```

**5.4)** In Cloud Shell, run the following command to inspect the current state:

```text
terraform show
```

Agregar un recurso por linea de comandos:

Opción 2: Agregarlo desde la terminal
Ejecuta este comando en Cloud Shell para insertarlo justo antes de resource "google_compute_instance":

```text
sed -i '/resource "google_compute_instance" "vm_instance"/i resource "google_compute_address" "vm_static_ip" {\n  name = "terraform-static-ip"\n}\n' main.tf
```
