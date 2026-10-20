Welcome to the Chattter-infra wiki!
# 🚀 Engineering Journal: Infrastructure Automation with Terraform

## Introduction
Welcome to the core Infrastructure as Code (IaC) engineering journal for the **Chattter** platform! As an SRE, my goal for this layer was to completely eliminate manual environment management. 

Instead of configuring local containers or web engines by hand, this repository maps out our entire hardware and software state declaratively. By managing architecture through pure text blueprints, any engineering peer can recreate my exact local testing matrix instantly.

---

## 🏗️ Architectural Topology
This repository sits completely decoupled from my core application logic. It operates as the foundational base layer that hosts my application containers:

---
```text
           [ STATE & Blueprint Mappings ]
          +------------------------------+

          |      variables.tf Sheet      |
          |  ==========================  |
          |  * Port: var.external_port   |
          |  * Host: var.socket_path     |
          +------------------------------+
                         |
                         v Reads values into
          +------------------------------+

          |         main.tf Plan         |
          |  ==========================  |
          |   (Declarative HCL Logic)    |
          +------------------------------+
                         |
       [ terraform plan / terraform apply ]
                         |
                         v Signals changes to
+----------------------------------------------------+

|               macOS Sandbox Boundary               |
|  ================================================  |
|                                                    |
|   /Users/mrOwens/.docker/run/docker.sock (Gateway) |
|                         |                          |
|                         v Direct Injection         |
|                                                    |
|            [ Live Nginx Infrastructure ]           |
|            - Host Environment Port: 8080           |
|            - Internal Server Port: 80              |
+----------------------------------------------------+
```
## 💾 Core Infrastructure Blueprint (`main.tf`)
Using **Vim**, I established a deterministic build script leveraging the local Docker provider to manage containerized network endpoints.

```hcl
# 1. Platform Plugin Definitions
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0.1"
    }
  }
}

# 2. Target Provider Connection Hookup
provider "docker" {
  host = "unix:///Users/mrOwens/.docker/run/docker.sock"
}

# 3. Declarative Resource Manifests
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = false
}

resource "docker_container" "web_server" {
  image = docker_image.nginx.image_id
  name  = "chattter_local_webserver"

  ports {
    internal = 80
    external = 8080
  }
}
```
---

## ☁️ Layer 6: Cloud Scaling (Amazon Web Services - AWS)
To move from local environments to true production architecture, I configured the local terminal shell to securely authenticate into the AWS network infrastructure layer using the official AWS CLI package (`v2.15.49`).

### The Production Cloud Blueprint (`main.tf`)
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-west-1"
}

resource "aws_instance" "chattter_cloud_server" {
  ami           = "ami-0cbd40f694b804622" 
  instance_type = "t2.micro"
  tags = {
    Name = "Chattter-Cloud-Prod-Server"
  }
}
```

### Essential Commands Used:
* `aws configure`: Securely binds programmatic IAM encryption keys onto the host machine.
* `aws ec2 describe-instances`: Queries the remote Amazon compute plane to audit live state instances.
---

## ⚙️ Environment Configuration Layer (`.gitignore`)
Terraform generates heavy local caches and local state database mirrors (`terraform.tfstate`) that cache the exact current layout of the machine. To maintain strong security boundaries and prevent leaking file systems to the cloud, I locked down our Git tree with explicit exclusions:

```text
.terraform/
.terraform.lock.hcl
terraform.tfstate
terraform.tfstate.backup
```

---

## 🛠️ The Absolute Lifecycle Commands Reference
Operating this infrastructure relies on four immutable engineering phases executed directly via the terminal:

*   **`terraform init`**
    *   *SRE Action:* Provisions the directory, contacts the public registry, and pulls down the isolated compiled binaries for the `kreuzwerker/docker` provider plugin.
*   **`terraform plan`**
    *   *SRE Action:* Executes a dry-run architectural assessment. Computes discrepancies between your written intent (`main.tf`) and your active system to guarantee exact delta readouts (`+ to add, ~ to change, - to destroy`).
*   **`terraform apply`**
    *   *SRE Action:* Locks down system sockets, provisions network bindings, and brings our web services online instantly at `http://localhost:8080`.
*   **`terraform destroy`**
    *   *SRE Action:* Decommissions the environment cleanly. Stops running containers, purges host memory images, and prevents resource leakages, cleanly ensuring an `ERR_CONNECTION_REFUSED` state post-completion.

*   **`terraform validate`**
    *   *SRE Action:* Scans the directory for structural syntax inconsistencies, unmapped parameters, or configuration errors before generating a plan.

### Decoupling Configuration (Variables)
To prevent environment drift and ensure configuration reuse, hardcoded properties were extracted into a dedicated `variables.tf` mapping sheet. This isolates system paths (`var.docker_socket_path`) and routing points (`var.web_server_external_port`) cleanly from core infrastructure logic.

---

## 🧠 SRE Post-Mortem & Critical Adjustments
*   **The Mac Sandbox Trap:** Unlike standardized Linux operating environments, Docker Desktop on Apple macOS routes its communication channel through a specific profile matrix (`/Users/mrOwens/.docker/run/docker.sock`). Overriding the root provider host block directly bypassed connection failures.
*   **Dependency Control via Version Managers:** To prevent environmental package updates from breaking older configurations, I dropped generic package handlers and stood up **`tfenv`**, allowing our terminal shell to cleanly pin and manage explicit runtime bounds (`v1.16.6`) globally.

---

## 💾 Core Production Cloud Blueprint (`main.tf`)
This configuration completely replaces the local container engine blocks, opting instead to provision isolated virtual hardware resources securely within Amazon's data centers:

```hcl
# 1. Cloud Provider Requirement Specifications
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# 2. Region Parameter Target Definitions
provider "aws" {
  region = "us-west-1"
}

# 3. Declarative Virtual Hardware Machine Manifests
resource "aws_instance" "chattter_cloud_server" {
  # The Amazon Machine Image ID for a basic Ubuntu 22.04 LTS server in us-west-1
  ami           = "ami-0cbd40f694b804622" 
  
  # t2.micro is selected to fit the 100% Free Tier compute balance allotment
  instance_type = "t2.micro"

  tags = {
    Name = "Chattter-Cloud-Prod-Server"
  }
}
```

---

## 🔐 The Security & Exclusions Mask (`.gitignore`)
Terraform handles sensitive security tokens and generates highly sensitive local tracking state files (`terraform.tfstate`) that mirror active cloud hardware assets. To ensure compliance and prevent credential leakage to the cloud, our version tree explicitly filters out these tracking layers:

```text
.terraform/
.terraform.lock.hcl
terraform.tfstate
terraform.tfstate.backup
```

---

## 🛠️ Complete SRE Commands Reference List
Managing this cloud pipeline relies on six distinct lifecycle commands executed sequentially from the terminal:

*   **`tfenv use 1.16.6`**
    *   *SRE Action:* Locks the terminal shell environment to use the exact pinned binary version signature of the toolchain.
*   **`aws configure`**
    *   *SRE Action:* Securely registers programmatic HMAC access keys right into your profile so your local machine can sign operations directly on the AWS network.
*   **`terraform init`**
    *   *SRE Action:* Initializes the workspace environment. Connects to the public HashiCorp Registry and securely compiles the `hashicorp/aws` integration plugin wrappers.
*   **`terraform validate`**
    *   *SRE Action:* Audits code structure for compliance, verifying HCL expression arguments before computing deltas.
*   **`terraform plan`**
    *   *SRE Action:* Executes a cloud dry-run. Queries active remote accounts and calculates architecture increments without altering resources (`1 to add, 0 to change, 0 to destroy`).
*   **`terraform apply`**
    *   *SRE Action:* Compiles infrastructure snapshots, interfaces with Amazon API networks, and launches our production system server instantly.
*   **`aws ec2 describe-instances`**
    *   *SRE Action:* Pulls live AWS server records down from the cloud straight into a json text string to verify the health and tracking metrics of active configurations.
*   **`terraform destroy`**
    *   *SRE Action:* Decommissions cloud networks safely. Tears down virtual hard drives, terminates active computing processors, and returns the AWS balance tracking back to a clean state.

---

## 🧠 SRE Post-Mortem & Architecture Decisions
*   **The Shared Configuration Trap:** Hardcoded system parameters and individual directory properties must be extracted into dedicated `variables.tf` parameter configurations to ensure modular design patterns and support seamless workspace multi-tenancy.
*   **Zero-Waste Cloud Hygiene:** Unused computing boxes must never sit idle in a running lifecycle state. Running the `terraform destroy` sequence is an absolute production mandate to guarantee total asset cleanup and clear billing footprints completely.