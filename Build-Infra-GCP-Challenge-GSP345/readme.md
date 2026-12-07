# TECHNICAL LOG & AUTOMATION ENGINEERING GUIDE

**BUSCAR CHAT GEMINI CON LA SIGUIENTE INFO:** Dame la topologia del lab Build Infrastructure with Terraform on Google Cloud: Challenge Lab (GSP345) para entender en que consiste este Lab. Enlace de la info: https://gemini.google.com/app/ce185cf0ce366ff5


## Interact with Terraform Modules GSP345
**CCNP Miguelangel Luna**

---

## CONTENIDOS:

| Case | Title | Description |
| :--- | :--- | :--- |
| **01** | [Claude & n8n AI Agents](./case-01-Google-Auth/) | Agentes Claude . |

[Terraform Fundamentals GSP751](https://www.skills.google/focuses/15836?catalog_rank=%7B"rank"%3A1%2C"num_filters"%3A0%2C"has_search"%3Atrue%7D&locale=en&parent=catalog&search_id=107575797)

## 1. Introduction and Theoretical Framework

**What is a Terraform module?:** Is a set of Terraform configuration files in a single directory, this is a module, example:

```text
├── LICENSE
├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
```

   
## 2. Topology

## 3. IMPLEMENTATION:

**3.1) Instalar Terraform:**

```text
curl -s https://raw.githubusercontent.com/mlunadevops/Google-Cloud-Platform/refs/heads/main/Interact-with-Terraform-Modules-GSP751/scripts/tfinstall.sh | bash
```

## Task 3. Build the infrastructure:

**Un módulo:** es un conjunto de recursos ya preparados para realizar una tarea específica. Analogía sencilla: Imagina que quieres construir una casa:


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



