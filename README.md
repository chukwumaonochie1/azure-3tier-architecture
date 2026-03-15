# Azure 3-Tier Architecture Lab

## Architecture Diagram
![Architecture Diagram](architecture-diagram/architecture-diagram.png)

## Project Overview

This project demonstrates the deployment of a secure **3-tier architecture in Microsoft Azure**. The environment consists of a **Web Tier**, **Application Tier**, and **Database Tier**, each deployed in separate subnets with **Network Security Groups (NSGs)** controlling traffic between layers.

A **Public Azure Load Balancer** distributes traffic across two web servers while internal services communicate through private networking.

This lab simulates a real-world enterprise architecture used in production environments.

---

# Architecture

Client → Azure Load Balancer → Web Tier → App Tier → Database Tier

---

# Components

## Web Tier

* 2 Ubuntu Virtual Machines
* Apache Web Server installed
* Public traffic enters through Azure Load Balancer
* Each VM serves a unique webpage to demonstrate load balancing

## Application Tier

* Internal Ubuntu VM
* No public IP address
* Only accessible from the Web Tier subnet

## Database Tier

* Ubuntu VM running MySQL
* Private access only
* Accepts connections exclusively from the Application Tier subnet

---

# Networking

## Virtual Network

A single Azure Virtual Network hosts all three tiers.

Subnets created:

* subnet-web
* subnet-app
* subnet-db

Each tier is isolated at the subnet level to enforce security boundaries.

---

# Security

Network Security Groups enforce **least privilege network access**.

## Web Tier NSG

Allows:

* HTTP (80) from the internet
* HTTPS (443) from the internet
* SSH from my IP address only

## App Tier NSG

Allows:

* Traffic from Web subnet to App tier

## DB Tier NSG

Allows:

* MySQL (3306) only from the App subnet

This prevents direct access to internal services from the internet.

---

# Load Balancer

An **Azure Public Load Balancer** distributes traffic between:

* vm-web-01
* vm-web-02

Health probes monitor the web servers to ensure only healthy instances receive traffic.

---

# Connectivity Validation

Several connectivity tests were performed to verify network security rules.

* Web → App communication
* App → Database communication
* MySQL service listening on internal interface
* Public access limited to Load Balancer only

---

# Screenshots

## Resource Group Overview

![Resource Group Overview](screenshots/resource-group/rg-overview.png)

![Resource Group Overview 2](screenshots/resource-group/rg-overview-2.png)

---

## Virtual Network

![Virtual Network](screenshots/networking/VNet-Overview.png)

---

## Subnet Configuration

![Subnet Configuration](screenshots/networking/VNet-Subnets.png)

---

## Load Balancer Backend Pool

![Backend Pool](screenshots/load-balancer/backend-pool.png)

---

## Health Probe

![Health Probe](screenshots/load-balancer/health-probe.png)

---

## Load Balancing Rules

![Load Balancing Rules](screenshots/load-balancer/loab-balancing-rules.png)

---

## Web Tier NSG

![Web NSG](screenshots/security/nsg-web-inbound-rules.png)

---

## App Tier NSG

![App NSG](screenshots/security/nsg-app-inbound-rules.png)

---

## DB Tier NSG

![DB NSG](screenshots/security/nsg-db-inbound-rules.png)

---

## Web → App Connectivity Test

![Web to App](screenshots/connectivity-tests/web-to-app-connectivity-test.png)

---

## App → DB Connectivity Test

![App to DB](screenshots/connectivity-tests/pp-to-db-connectivity-success.png)

---

# Final Results

## Web Server 1

![Web Server 1](screenshots/final-results/Web-Server1-LB-pip.png)

---

## Web Server 2

![Web Server 2](screenshots/final-results/Web-Server2-LB-pip.png)

---

## VM Web 01 Overview

![VM Web 01](screenshots/compute/vm-web-1-overview.png)

---

## VM Web 02 Overview

![VM Web 02](screenshots/compute/vm-web-2-overview.png)

---

## App VM Overview

![App VM](screenshots/compute/vm-app-01-overview.png)

---

## Database VM Overview

![DB VM](screenshots/compute/db-vm-overview.png)

---

## MySQL Running

![MySQL Running](screenshots/connectivity-tests/db-mysql-running.png)

---

# Key Skills Demonstrated

Azure Virtual Networking
Subnet Design
Network Security Groups (NSGs)
Azure Load Balancer
Linux Server Administration
MySQL Deployment
Network Troubleshooting
Three-Tier Architecture Design

---

# Lessons Learned

This project reinforced best practices for designing **secure cloud infrastructure** including:

* Network segmentation
* Layer isolation
* Load balanced front-end architecture
* Internal service communication
* Security through NSG rules

---

# Future Improvements

Possible enhancements include:

* Azure Application Gateway
* Azure Bastion for secure VM access
* Private Endpoints for database security
* Infrastructure as Code (Terraform or Bicep)

---
