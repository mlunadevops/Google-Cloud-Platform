# TECHNICAL LOG & AUTOMATION ENGINEERING GUIDE

## Interact with Terraform Modules GSP751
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

Los modulos pueden ser guardados en servicios como **Amazon S3** (Simple Storage Service) o los **buckets de Google Cloud Storage**, restricciones de seguridad.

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

**Task 3.1** Use modules from the [Terraform Registry Page](https://registry.terraform.io/modules/terraform-google-modules/network/google/3.3.0):

![Obtener Link script](images/01tfmodule.png)

¿Qué significa este código?

```text
module "network" {
  source  = "terraform-google-modules/network/google"
  version = "2.5.0"
}
```

## Create a Terraform configuration

To start, run the following commands in Cloud Shell to clone the example simple project from the Google Terraform modules GitHub repository and switch to the v6.0.1 branch:

**Task 3.2** Clone the repo: Clonamos un repo que ya tiene una plantilla para los modulos en GCP.

```text
git clone https://github.com/terraform-google-modules/terraform-google-network
cd terraform-google-network
git checkout tags/v6.0.1 -b v6.0.1
```
Con el comado tree de linux podemos ver la estructura del proyecto:

**Task 3.3:** Estructura del proyecto, con el comando **tree** de linux:

![Estructura Proyecto](images/01estructuraproyecto.png)

**Task 3.4:** In the Editor, navigate to **terraform-google-network/examples/simple_project**, and open the **main.tf** file usin **cat**.

![Estructura Proyecto](images/02maintf.png)


module **"test-vpc-module"** defines a **Virtual Private Cloud (VPC)**, which provides networking services for the rest of your infrastructure.

**Task 3.5:**  Define **root input** variables:

Lo que se busca en esta seccion, es parametrizar un módulo de Terraform dentro del **main.tf** especificamente el module **"test-vpc-module"** para que sea **reutilizable y flexible en lugar de escribir valores fijos ("hardcodeados")** directamente dentro de la configuración principal del **main.tf**.

En concreto, el módulo **terraform-google-modules/network/google (llamado test-vpc-module en main.tf)** es una **"plantilla"** ya hecha por la comunidad Google para crear una red **VPC y sus subredes**, este modulo se encuentra en **main.tf**. Para que funcione, se debe pasar ciertos datos obligatorios (project_id, network_name y subnets) y opcionales (mtu, logs, etc.), estas variables se cargan en el archivo **(variables.tf)** y luego se leen desde el  module **"test-vpc-module"** dentro del **main.tf**.

**¿Qué se quiere lograr exactamente?**
El flujo tiene dos partes conectadas:

**Paso 1)** Crear variables en tu configuración raíz **(variables.tf)**:

Defines variables propias de tu proyecto (**cproject_id** y **network_name**) con valores por defecto (default). Esto centraliza los valores que podrías cambiar en el futuro sin tener que buscar dentro de todo el código del **main.tf**.

**Paso 2)** Pasar esas variables al módulo **(main.tf)**:

Dentro del bloque module **"test-vpc-module"**, conectas los argumentos que espera el módulo con tus variables desde el **(variables.tf)** (var.project_id, var.network_name) y ajustas la región **(REGION)** de cada subred.




Using input variables with modules is very similar to how you use variables in any Terraform configuration. A common pattern is to identify which module input variables you might want to change in the future, and then create matching variables in your configuration's **variables.tf** file with sensible default values. Those variables can then be passed to the module block as arguments.

In the Cloud Shell Editor, still in the same directory, navigate to variables.tf.

Update the project_id variable to set the default value to your Project ID:

![Estructura Proyecto](images/03variables.png)
