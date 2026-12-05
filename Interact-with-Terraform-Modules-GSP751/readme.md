# TECHNICAL LOG & AUTOMATION ENGINEERING GUIDE

## Interact with Terraform Modules GSP751
**CCNP Miguelangel Luna**

---

## CONTENIDOS:

| Case | Title | Description |
| :--- | :--- | :--- |
| **01** | [Claude & n8n AI Agents](./case-01-Google-Auth/) | Agentes Claude . |

[Terraform Fundamentals GSP156](https://www.skills.google/focuses/1208?catalog_rank=%7B%22rank%22%3A1%2C%22num_filters%22%3A0%2C%22has_search%22%3Atrue%7D&locale=en&parent=catalog&search_id=107416744)

## 1. Introduction and Theoretical Framework

**What is a Terraform module?:** Is a set of Terraform configuration files in a single directory, this is a module, example:

```text
├── LICENSE
├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
```
**IMPORTANT** Where you run terraform **init/plan/apply** is the **Root Module**

**Calling Modules:** Terraform commands only directly use the configuration files in one directory, which is usually the current **working directory**. However, your configuration can use module blocks to call modules in other directories. A module that is called by another configuration is sometimes referred to as a **"child module"** of that configuration.

```text
project/
├── main.tf          <-- Root module
├── variables.tf
└── modules/
    └── vpc/
        ├── main.tf  <-- Child module
        └── outputs.tf
```

Module best practices:

It is recommended that every Terraform practitioner use modules by following these best practices:

**1)** Start writing your configuration with a plan for modules.

**2)** Use local modules to organize and encapsulate your code.

**3)** Use the public Terraform Registry to find useful modules.

   
## 2. Topology

## 3. IMPLEMENTATION:

**3.1) Instalar Terraform:**

```text
curl -s https://raw.githubusercontent.com/mlunadevops/Google-Cloud-Platform/refs/heads/main/Interact-with-Terraform-Modules-GSP751/scripts/tfinstall.sh | bash
```

## Task 3. Build the infrastructure:

**Un módulo:** es un conjunto de recursos ya preparados para realizar una tarea específica. Analogía sencilla: Imagina que quieres construir una casa:

**Recurso =** un ladrillo.
**Módulo =** una casa prefabricada.

En este punto vamos a utilizar la plantilla de modulo que vamos a descargar desde [Terraform Registry Page](https://registry.terraform.io/modules/terraform-google-modules/network/google/3.3.0):

Task 3.1 Use modules from the [Terraform Registry Page](https://registry.terraform.io/modules/terraform-google-modules/network/google/3.3.0):

![Obtener Link script](images/01tfmodule.png)

¿Qué significa este código?

```text
module "network" {
  source  = "terraform-google-modules/network/google"
  version = "2.5.0"
}
```


