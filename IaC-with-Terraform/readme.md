# TECHNICAL LOG & AUTOMATION ENGINEERING GUIDE

## Infrastructure as Code with Terraform (GSP750)
**CCNP Miguelangel Luna**

---

## CONTENT:

[Google](https://www.google.com)

## 1. Introduction and Theoretical Framework

**Recurso:** Cualquier componente o entidad de infraestructura que deseas crear, actualizar o eliminar mediante código (como VM, redes, bases de datos, buckets de almacenamiento o registros DNS). 

**Iac:** is the process of **managing infrastructure in a file or files** rather than manually configuring resources in a user interface. **A resource** in this instance is any piece of infrastructure in a given environment, such as a VM, security group, network interface, etc.

**Scope** - Confirm what resources need to be created for a given project.

**Author** - Create the configuration file in HCL based on the **scoped parameters**.

**Initialize** - **Run terraform init** in the project directory with the configuration files. This downloads the correct provider plug-ins for the project.

**Plan & Apply** - Run terraform plan to verify creation process and then **terraform apply** to create real resources as well as the state file that compares future changes in your configuration files to what actually exists in your deployment environment.

## 2. Topology and BGP Neighbor Establishment

![BGP WEIGTH](images/01Topologia.jpg)

## 3. IMPLEMENTATION:

## Install Terraform

**3.1) Install Terraform:**

```text
cat <<'EOF' > ~/.customize_environment
# Set up HashiCorp repository and install Terraform
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
EOF
bash ~/.customize_environment
```

**3.2) To verify that Terraform has been installed correctly, run:**

```text
terraform --version
```

##  Task 1. Build infrastructure

**1.1) Create the main.tf file**

```text
touch main.tf
```
**1.2)** In the Editor, add the following content to the **main.tf file**.The PVC Network name will be  **name = "terraform-network".** 

```text
terraform {
  required_providers {
    google = {
      source = "hashicorp/google"
      version = "3.5.0"
    }
  }
}

provider "google" {

  project = "qwiklabs-gcp-03-a9f0cca790d4"
  region  = "us-west1"
  zone    = "us-west1-b"
}

resource "google_compute_network" "vpc_network" {
  name = "terraform-network"
}
```

**The terraform {} block** is required so Terraform knows **which provider to download from the Terraform Registry**. In the configuration above, **the google provider's** source is defined as hashicorp/google which is shorthand for **registry.terraform.io/hashicorp/google.**

You can also assign a version to each provider defined in the required_providers block. **The version argument is optional, but recommended**. It is used to constrain the provider to a specific version or a range of versions in order to prevent downloading a new provider that may possibly contain breaking changes. If the version isn't specified, Terraform automatically downloads the most recent provider during initialization.


**Providers:** The **provider block** is used to configure the named provider, in this case google. A provider is responsible for creating and managing resources. **Multiple provider blocks can exist if a Terraform configuration manages resources from different providers.**

##  Task 2. Initialization.

**2.1**) In the Cloud Shell terminal (click Open Terminal if needed), initialize your new Terraform configuration:

```text
terraform init
```

##  Creating resources.


**2.2**) In the Cloud Shell terminal (click Open Terminal if needed), initialize your new Terraform configuration:

```text
terraform apply
```

![Terraform Apply](images/02Terraformapply2.png)

The output has a + next to resource "google_compute_network" "vpc_network", meaning that Terraform will create this resource.

**If the plan was created successfully, Terraform will now pause and wait for approval before proceeding. If anything in the plan seems incorrect or dangerous, it is safe to abort here with no changes made to your infrastructure.**

Executing the plan takes a few minutes since Terraform waits for the network to be created successfully:

![Terraform Apply](images/01TFapply.png)

After this, **Terraform is all done!** You can go to the Cloud console to see the network you have provisioned.

In the Google Cloud console, from the Navigation menu, navigate to VPC network. You should see the The Network name **name = "terraform-network".**  has been provisioned, as configured in the **main.tf**.

![Terraform Created](images/03Terraformnetwork.png)

##  Task 3. Change the Infraestructure.

In the previous section, you created basic infrastructure with Terraform: a **VPC network**. In this section, **you're going to modify your configuration**, and see how Terraform handles change.

Infrastructure is continuously evolving, and Terraform was built to help manage and enact that change. As you change Terraform configurations, Terraform builds an execution plan that only modifies what is necessary to reach your desired state.

By using Terraform to change infrastructure, you can version control not only your configurations but also your state so you can see how the infrastructure evolves over time.

**3.1**) In the Editor, add a compute instance resource to **main.tf**, in this step we will create an instance called **name  = "terraform-instance"** with it`s feactures.

```text
resource "google_compute_instance" "vm_instance" {
  name         = "terraform-instance"
  machine_type = "e2-micro"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-12"
    }
  }

  network_interface {
    network = google_compute_network.vpc_network.name
    access_config {
    }
  }
}
```
**3.2**) Now run terraform apply to create the compute instance:

```text
terraform apply
```

![Terraform Created instance](images/04Terraformcreateinstance.png)


**3.3**) Changing resources, In addition to creating resources, Terraform can also make changes to those resources. Add a tags argument to your **vm_instance** resource in the **main.tf** file so that it looks like

```text
resource "google_compute_instance" "vm_instance" {
  name         = "terraform-instance"
  machine_type = "e2-micro"
  tags         = ["web", "dev"] # Add this line
  # ...
}
```

```text
terraform apply
```

##  Task 4. Destructive Changes.

**A destructive change:** is a change that requires the provider to replace the existing resource rather than updating it. This usually happens because the cloud provider doesn't support updating the resource in the way described by your configuration. **En este punto esta cambiando la imagen que utilizara la VM  image = "cos-cloud/cos-stable"** anteriormente teniamos  **image = "debian-cloud/debian-12"**.

**4.1**) Edit the **boot_disk block** inside the vm_instance resource in your **main.tf** configuration file and change it to the following:

```text
  boot_disk {
    initialize_params {
      image = "cos-cloud/cos-stable"
    }
  }
```

**4.2)** Now run terraform apply to create the compute instance:

```text
terraform apply
```

The **prefix -/+ means that Terraform will destroy and recreate the resource, rather than updating it in-place**. While some attributes can be updated in-place (which are shown with the ~ prefix), changing the boot disk image for an instance requires recreating it. Terraform and the Google Cloud provider handle these details for you, and the execution plan makes it clear what Terraform will do.

**4.3)** Destroy Infraesctructure:

```text
terraform destroy
```

**The - prefix indicates** that the instance and the network will be destroyed. As with apply, Terraform shows its execution plan and waits for approval before making any changes.

##  Task 5. Create resource dependencies.

In this section, you learn more about resource dependencies and how to use resource parameters to share information about one resource with other resources.

Real-world infrastructure has a diverse set of resources and resource types. Terraform configurations can contain multiple resources, multiple resource types, and these types can even span multiple providers.

In this section, you are shown a basic example of how to configure multiple resources and how to use resource attributes to configure other resources.

Run the following command to recreate your network and instance:

**5.1)**

```text
terraform apply
```
## Assign an static IP address:

**5.2)**  Add the following to your **main.tf** configuration file to assign a static IP to the VM instance:

```text
resource "google_compute_address" "vm_static_ip" {
  name = "terraform-static-ip"
}
```

Mejor se agrega la linea de la siguiente manera:

```text
sed -i '/resource "google_compute_instance" "vm_instance"/i resource "google_compute_address" "vm_static_ip" {\n  name = "terraform-static-ip"\n}\n' main.tf
```

Quedando el **main.tf** de la siguiente manera:

```text
terraform {
  required_providers {
    google = {
      source = "hashicorp/google"
      version = "3.5.0"
    }
  }
}

provider "google" {

  project = "qwiklabs-gcp-03-a9f0cca790d4"
  region  = "us-west1"
  zone    = "us-west1-b"
}

resource "google_compute_network" "vpc_network" {
  name = "terraform-network"
}
resource "google_compute_address" "vm_static_ip" {
  name = "terraform-static-ip"
}

resource "google_compute_instance" "vm_instance" {
  name         = "terraform-instance"
  machine_type = "e2-micro"
  tags         = ["web", "dev"] # Add this line
  boot_disk {
    initialize_params {
     image = "cos-cloud/cos-stable"
    }
  }

  network_interface {
    network = google_compute_network.vpc_network.name
    access_config {
    }
  }
}
```

**5.1)** Terraform plan:

Unlike terraform apply, the plan command will only show what would be changed, and never actually apply the changes directly. Notice that the only change you have made so far is to add a static IP. Next, you need to attach the IP address to your instance.

```text
terraform plan
```

**5.2)**  Update the network_interface configuration for your instance like so:

```text
  network_interface {
    network = google_compute_network.vpc_network.self_link
    access_config {
      nat_ip = google_compute_address.vm_static_ip.address
    }
  }
```

```text
terraform plan -out static_ip
```

**5.3)**  Run terraform apply "static_ip" to see how Terraform plans to apply this change:

```text
terraform apply "static_ip"
```

## 6 Explore implicit and explicit dependencies.

By studying the resource attributes used in **interpolation expressions, Terraform can automatically infer when one resource depends on another**. In the example above, the reference to **google_compute_address.vm_static_ip.address** creates an implicit dependency on the **google_compute_address named vm_static_ip**.

**Terraform uses this dependency information to determine the correct order in which to create and update different resources**. In the example above, Terraform knows that the vm_static_ip must be created before the vm_instance is updated to use it.

Implicit dependencies via interpolation expressions are the primary way to inform Terraform about these relationships, and should be used whenever possible.

**Sometimes there are dependencies between resources that are not visible to Terraform. The depends_on argument can be added to any resource and accepts a list of resources to create explicit dependencies for**.

**For example, perhaps an application you run on your instance expects to use a specific Cloud Storage bucket, but that dependency is configured inside the application code and thus not visible to Terraform. In that case, you can use depends_on to explicitly declare the dependency.**


**6.1)**  Add a Cloud Storage bucket and an instance with an explicit dependency on the bucket by adding the following to main.tf:

```text
# New resource for the storage bucket our application will use.
resource "google_storage_bucket" "example_bucket" {
  name     = "PROJECT_ID"
  location = "US"

  website {
    main_page_suffix = "index.html"
    not_found_page   = "404.html"
  }
}

# Create a new instance that uses the bucket
resource "google_compute_instance" "another_instance" {
  # Tells Terraform that this VM instance must be created only after the
  # storage bucket has been created.
  depends_on = [google_storage_bucket.example_bucket]

  name         = "terraform-instance-2"
  machine_type = "e2-micro"

  boot_disk {
    initialize_params {
      image = "cos-cloud/cos-stable"
    }
  }

  network_interface {
    network = google_compute_network.vpc_network.self_link
    access_config {
    }
  }
}
```

You may wonder where in your configuration these resources should go. **The order that resources are defined in a terraform configuration file has no effect on how Terraform applies your changes**. Organize your configuration files in a way that makes the most sense for you and your team.

**6.2)** Now run terraform plan and terraform apply to see these changes in action:

```text
terraform plan
terraform apply
```

## 7 Provision infrastructure.

The compute instance you launched at this point is based on the Google image given, but has no additional software installed or configuration applied.

Google Cloud allows customers to manage their own [Custom Operating Systems](https://cloud.google.com/compute/docs/images/create-delete-deprecate-private-images)  custom operating system images. This can be a great way to ensure that the instances you provision with Terraform are pre-configured based on your needs. [Packer ](https://www.packer.io/)  is the perfect tool for this and includes a [builder for Google Cloud ](https://www.packer.io/docs/builders/googlecompute.html)  .

Terraform uses provisioners to upload files, run shell scripts, or install and trigger other software like configuration management tools.

```text
resource "google_compute_instance" "vm_instance" {
  name         = "terraform-instance"
  machine_type = "e2-micro"
  tags         = ["web", "dev"]

  provisioner "local-exec" {
    command = "echo ${self.name}:  ${self.network_interface[0].access_config[0].nat_ip} >> ip_address.txt"
  }

  # ...
}
```

This adds a provisioner block within the resource block. Multiple provisioner blocks can be added to define multiple provisioning steps. **Terraform supports many provisioners**, but for this example you are using the **local-exec provisioner**.

**The local-exec provisioner** executes a command locally on the machine running Terraform, not the VM instance itself. You're using this provisioner versus the others so we don't have to worry about specifying any connection info right now.

This also shows a more complex example of string interpolation than you've seen before. Each VM instance can have multiple network interfaces, so refer to the first one with network_interface[0], count starting from 0, as most programming languages do. Each network interface can have multiple access_config blocks as well, so once again you specify the first one.


**7.1)**Run terraform apply:

```text
terraform apply
```

At this point, the output may be confusing at first.

Terraform found nothing to do - and if you check, you'll find that there's no ip_address.txt file on your local machine.

Terraform treats provisioners differently from other arguments. Provisioners only run when a resource is created, but adding a provisioner does not force that resource to be destroyed and recreated.

Use terraform taint to tell Terraform to recreate the instance:

```text
terraform taint google_compute_instance.vm_instance
```
A tainted resource will be destroyed and recreated during the next apply.

Run terraform apply now:

```text
terraform apply
```

Verify everything worked by looking at the contents of the ip_address.txt file.
It contains the IP address, just as you asked.
