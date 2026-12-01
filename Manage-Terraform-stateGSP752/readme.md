# TECHNICAL LOG & AUTOMATION ENGINEERING GUIDE

## MANAGE TERRAFORM STATE (GSP752)
**CCNP Miguelangel Luna**

---

## CONTENIDOS:

| Case | Title | Description |
| :--- | :--- | :--- |
| **01** | [Claude & n8n AI Agents](./case-01-Google-Auth/) | Agentes Claude . |

[Google](https://www.google.com)

## 1. Introduction and Theoretical Framework

**Purpose of Terraform state:** State is a necessary requirement for Terraform to function. People sometimes ask whether Terraform can work without state or not use state and just inspect cloud resources on every run. In the scenarios where Terraform may be able to get away without state, doing so would require shifting massive amounts of complexity from one place (state) to another place (the replacement concept). This section explains why Terraform state is required.

**Metadata:** to tracking the mappings between resources and remote objects, Terraform must also track metadata such as resource dependencies. Terraform mantiene la informacion de dependencias entre recursos, cuando se va a destruir un recurso el entiende que debe destruir primero para evitar inconsistencias, para esto mantiene la copia mas reciente del estado de la infraestructura.

**Sincronizacion:** Terraform guarda el estado de la infraestructura en un archivo en directorio de trabajo, cuando un equipo de DEVOPS hace cambios en infraestructura debe tener acceso al mismo archivo de de la infraestructura.

**State Looking:** Cuando Terraform esta escribiendo cambios coloca un bloque para evitar inconsistencias de escrituras con otros devops.

**Workspace:** Each Terraform configuration has an associated backend that defines how operations are executed and where persistent data such as the Terraform state is stored

## 2. Topology and BGP Neighbor Establishment

![BGP WEIGTH](images/01Topologia.jpg)

## 3. IMPLEMENTATION:


**3.1) Install Terraform::**

```text
cat <<'EOF' > ~/.customize_environment
# Set up HashiCorp repository and install Terraform
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
EOF
bash ~/.customize_environment
```

**3.2) To verify that Terraform has been installed correctly, run::** A backend in Terraform determines how state is loaded and how an operation such as apply is executed. This abstraction enables non-local file state storage, remote execution, etc

```text
terraform --version
```

## Task 1. Work with backends

**3.3)** define dónde se almacena el archivo de estado **(terraform.tfstate)** y cómo Terraform lee, escribe y bloquea ese estado durante sus operaciones. **Cada configuración de Terraform usa un único backend**; si no indicas ninguno, emplea por defecto el backend local, que guarda el estado en tu disco

Tipos comunes de backend

• **Local:** guarda terraform.tfstate en el directorio local. Es útil para pruebas individuales, pero no para equipos ni producción.
• **Remoto (nube y plataformas):** almacena el estado en servicios como Amazon S3, Azure Blob Storage, Google Cloud Storage o Terraform Cloud. Para equipos y producción, se recomienda un backend remoto con cifrado, control de versiones y bloqueo de estado

Add a local backend:

```text
touch main.tf
```

**3.4)** Copy the following Cloud Storage bucket resource code into your main.tf configuration file.

Verify that it was installed correctly by running:

```text
provider "google" {
  project     = "# REPLACE WITH YOUR PROJECT ID"
  region      = "REGION"
}

resource "google_storage_bucket" "test-bucket-for-state" {
  name        = "# REPLACE WITH YOUR PROJECT ID"
  location    = "US"
  uniform_bucket_level_access = true
}
```

**3.5)** Add a local backend to your **main.tf** file:

This references a terraform.tfstate file in the **terraform/state** directory. To specify a different file path, change the path variable.

Terraform must initialize any configured backend before use. To do this, **you must run terraform init**. The **terraform init command** should be run by any member of your team on any Terraform configuration as a first step. It is safe to execute multiple times and performs all the setup actions required for a Terraform environment, including initializing the backend.

The init command must be called:

On any new environment that configures a backend
On any change of the backend configuration (including type of backend)
On removing backend configuration completely

You don't need to remember these exact cases. Terraform will detect when initialization is required and present an error message in that situation. Terraform doesn't auto-initialize because it might require additional information from the user or perform state migrations, etc.

```text
terraform {
  backend "local" {
    path = "terraform/state/terraform.tfstate"
  }
}
```

**3.6)** On the Cloud Shell toolbar, click Open Terminal, then run the following command to initialize Terraform:

```text
terraform init
```

**3.7)** Run the following command to apply the changes and enter yes at the prompt to confirm:

```text
terraform apply
```

**3.8)** Run the following command to examine your state file:

```text
terraform show
```

## Add a Cloud Storage backend

**A Cloud Storage backend:** stores the state as an object in a configurable prefix in a given bucket on Cloud Storage. This backend also supports state locking. This locks your state for all operations that could write state. This prevents others from acquiring the lock and potentially corrupting your state.

State locking happens automatically on all operations that could write state. You won't see any message that it is happening. If state locking fails, Terraform does not continue. You can disable state locking for most commands with the -lock flag, but this is not recommended.

```text
terraform show
```

Navigate back to your **main.tf** file in the Editor. You will now replace the current local backend with a gcs backend.

```textterraform {
  backend "gcs" {
    bucket  = "BUCKET_NAME"
    prefix  = "terraform/state"
  }
}
```

**3.9)** Run the following command to initialize your backend again, this time to automatically migrate the state:

```text
terraform init -migrate-state
```

**3.10)**

Enter yes at the prompt to confirm.

In the Cloud Console, in the Navigation menu, click **Cloud Storage > Buckets**.

Click on your bucket and navigate to the file **terraform/state/default.tfstate**. Your state file now exists in a Cloud Storage bucket!

```text
terraform init -migrate-state
```


## Refresh the state:

The terraform refresh command is used to reconcile the state Terraform knows about (via its state file) with the real-world infrastructure. This can be used to detect any drift from the last-known state and to update the state file.

This does not modify infrastructure, but does modify the state file. If the state is changed, this may cause changes to occur during the next plan or apply.




