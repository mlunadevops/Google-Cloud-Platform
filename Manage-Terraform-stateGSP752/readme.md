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

**3.2) To verify that Terraform has been installed correctly, run::**

```text
terraform --version
```

**Part 3:** Use the pyATS Testing Library

**3.1) Install pyATS**

Inside the virtual environment (make sure you see (csr1kv) in your terminal), run:

```text
pip3 install pyats[full]
```


**3.2) Verify the installation**

Verify that it was installed correctly by running:

```text
pyats --help
```
