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

## **Task 3.5:**  Define **root input** variables:

Lo que se busca en esta seccion, es parametrizar un módulo de Terraform dentro del **main.tf** especificamente el module **"test-vpc-module"** para que sea **reutilizable y flexible en lugar de escribir valores fijos ("hardcodeados")** directamente dentro de la configuración principal del **main.tf**.

En concreto, el módulo **terraform-google-modules/network/google (llamado test-vpc-module en main.tf)** es una **"plantilla"** hecha por la comunidad Google para crear una red **VPC y sus subredes**, este modulo se encuentra en **main.tf**. Para que funcione, se debe pasar variables (project_id, network_name y subnets), estas variables se colocan en el archivo **(variables.tf)** y se leeran  module **"test-vpc-module"** dentro del **main.tf**.

**¿Qué se quiere lograr exactamente?**
El flujo tiene dos partes conectadas:

**Paso 3.5.1)** Crear variables en tu configuración raíz **(variables.tf)**:

Defines variables dentro del archivo **(variables.tf)** para , las cuales seran:

**project_id:** Variable del nombre del proyecto.

**network_name:**. Variable del nombre de red.

![Estructura Proyecto](images/03variables.png)

Para luego llamarlas desde el module **"test-vpc-module"** en **main.tf** en el siguiente paso.

**Paso 2)** Pasar esas variables al módulo **"test-vpc-module"** del **(main.tf)** desde el archivo **(variables.tf)** :

Dentro del module **"test-vpc-module"**, se cargan las variables desde **(variables.tf)** (**var.project_id**,**var.network_name**) al **main.tf**.

![Estructura Proyecto](images/04variablesentf.png)

## Task 3.6: Define root output values:

Modules also have output values, which are defined within the module with the output keyword. 
Module outputs are usually either passed to other parts of your configuration or defined as outputs in your root module. 

Navigate to the **outputs.tf** file inside of your configuration's directory. Verify that the file contains the following:

![File Outputs](images/05outputstf.png)


## Task 3.7:Provision infrastructure:

When using a new module for the first time, you must run either terraform init or terraform get to install the module. When either of these commands is run, Terraform installs any new modules in the .terraform/modules directory within your configuration's working directory. For local modules, Terraform creates a symlink to the module's directory. Because of this, any changes to local modules are effective immediately, without your having to re-run terraform get.

**Paso 3.7.1)** In Cloud Shell, navigate to your simple_project directory:

```text
cd ~/terraform-google-network/examples/simple_project
```

**Paso 3.7.2)**  Initialize your Terraform configuration:

```text
terraform init
```

```text
terraform apply
```

## Task 3.8: Clean up your infrastructure:

**Paso 3.8.1)** Destroy the infrastructure you created:

```text
terraform destroy
```

```text
cd ~
rm -rd terraform-google-network -f
```

## Task 3.9: Task 2. Build a module:

Terraform treats any local directory referenced in the source argument of a module block as a module. A typical file structure for a new module is

![Estructura Proyecto](images/01estructuraproyecto.png)

**Paso 3.9.1)** Create the directory for your new module:

```text
cd ~
touch main.tf
mkdir -p modules/gcs-static-website-bucket
```

**Paso 3.9.2)** Navigate to the module directory and run the following commands to create three empty files:

**website.tf**

**variables.tf**

**outputs.tf**

```text
cd modules/gcs-static-website-bucket
touch website.tf variables.tf outputs.tf
```

**Paso 3.9.3)** Inside the gcs-static-website-bucket directory, run the following command to create a file called README.md with the following content:

Para ademas de crear un archivo insertar informacion dentro del archivo usar el siguiente comando:

```text
tee -a ARCHIVO.MDF <<EOF
CONTENIDO
EOF
```

```text
tee -a README.md <<EOF
# GCS static website bucket

This module provisions Cloud Storage buckets configured for static website hosting.
EOF
```

**Paso 3.9.4)** Create another file called LICENSE with the following content:

Para ademas de crear un archivo insertar informacion dentro del archivo usar el siguiente comando:

```text
tee -a ARCHIVO.MDF <<EOF
CONTENIDO
EOF
```

```text
tee -a LICENSE <<EOF
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
EOF
```

**Paso 3.9.5)** Your current module directory structure should now look like this, use the linux commman **tree**:

![Muestra estructura](images/06tree.png)

**Paso 3.9.6)** Add this Cloud Storage bucket resource to your **website.tf** file inside the **modules/gcs-static-website-bucket directory**:

```text
resource "google_storage_bucket" "bucket" {
  name               = var.name
  project            = var.project_id
  location           = var.location
  storage_class      = var.storage_class
  labels             = var.labels
  force_destroy      = var.force_destroy
  uniform_bucket_level_access = true

  versioning {
    enabled = var.versioning
  }

  dynamic "retention_policy" {
    for_each = var.retention_policy == null ? [] : [var.retention_policy]
    content {
      is_locked        = var.retention_policy.is_locked
      retention_period = var.retention_policy.retention_period
    }
  }

  dynamic "encryption" {
    for_each = var.encryption == null ? [] : [var.encryption]
    content {
      default_kms_key_name = var.encryption.default_kms_key_name
    }
  }

  dynamic "lifecycle_rule" {
    for_each = var.lifecycle_rules
    content {
      action {
        type          = lifecycle_rule.value.action.type
        storage_class = lookup(lifecycle_rule.value.action, "storage_class", null)
      }
      condition {
        age                   = lookup(lifecycle_rule.value.condition, "age", null)
        created_before        = lookup(lifecycle_rule.value.condition, "created_before", null)
        with_state            = lookup(lifecycle_rule.value.condition, "with_state", null)
        matches_storage_class = lookup(lifecycle_rule.value.condition, "matches_storage_class", null)
        num_newer_versions    = lookup(lifecycle_rule.value.condition, "num_newer_versions", null)
      }
    }
  }
}
```



**Paso 3.9.7)** Navigate to the variables.tf file in your module and add the following code:

```text
variable "name" {
  description = "The name of the bucket."
  type        = string
}

variable "project_id" {
  description = "The ID of the project to create the bucket in."
  type        = string
}

variable "location" {
  description = "The location of the bucket."
  type        = string
}

variable "storage_class" {
  description = "The Storage Class of the new bucket."
  type        = string
  default     = null
}

variable "labels" {
  description = "A set of key/value label pairs to assign to the bucket."
  type        = map(string)
  default     = null
}


variable "bucket_policy_only" {
  description = "Enables Bucket Policy Only access to a bucket."
  type        = bool
  default     = true
}

variable "versioning" {
  description = "While set to true, versioning is fully enabled for this bucket."
  type        = bool
  default     = true
}

variable "force_destroy" {
  description = "When deleting a bucket, this boolean option will delete all contained objects. If false, Terraform will fail to delete buckets which contain objects."
  type        = bool
  default     = true
}

variable "iam_members" {
  description = "The list of IAM members to grant permissions on the bucket."
  type = list(object({
    role   = string
    member = string
  }))
  default = []
}

variable "retention_policy" {
  description = "Configuration of the bucket's data retention policy for how long objects in the bucket should be retained."
  type = object({
    is_locked        = bool
    retention_period = number
  })
  default = null
}

variable "encryption" {
  description = "A Cloud KMS key that will be used to encrypt objects inserted into this bucket"
  type = object({
    default_kms_key_name = string
  })
  default = null
}

variable "lifecycle_rules" {
  description = "The bucket's Lifecycle Rules configuration."
  type = list(object({
    # Object with keys:
    # - type - The type of the action of this Lifecycle Rule. Supported values: Delete and SetStorageClass.
    # - storage_class - (Required if action type is SetStorageClass) The target Storage Class of objects affected by this Lifecycle Rule.
    action = any

    # Object with keys:
    # - age - (Optional) Minimum age of an object in days to satisfy this condition.
    # - created_before - (Optional) Creation date of an object in RFC 3339 (e.g. 2017-06-13) to satisfy this condition.
    # - with_state - (Optional) Match to live and/or archived objects. Supported values include: "LIVE", "ARCHIVED", "ANY".
    # - matches_storage_class - (Optional) Storage Class of objects to satisfy this condition. Supported values include: MULTI_REGIONAL, REGIONAL, NEARLINE, COLDLINE, STANDARD, DURABLE_REDUCED_AVAILABILITY.
    # - num_newer_versions - (Optional) Relevant only for versioned objects. The number of newer versions of an object to satisfy this condition.
    condition = any
  }))
  default = []
}
```
