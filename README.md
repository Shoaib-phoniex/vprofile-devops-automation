# VProfile DevOps Automation

Multi-tier Java application deployment using manual and automated infrastructure provisioning with Vagrant, VirtualBox, Ansible, Jenkins and Linux.

## Project Overview

This project demonstrates infrastructure provisioning and deployment automation for a multi-tier Java web application.

## Technologies Used

- Vagrant
- VirtualBox
- Ansible
- Jenkins
- Maven
- Java
- Spring MVC
- Spring Security
- Spring Data JPA
- JSP
- Apache Tomcat
- MySQL
- Memcached
- RabbitMQ
- Elasticsearch
- Linux

## Prerequisites

- JDK 17 or 21
- Maven 3.9
- MySQL 8
- Vagrant
- VirtualBox
- Ansible
- Jenkins

## Database Setup

The project uses MySQL as its database.

Database dump file:

`src/main/resources/db_backup.sql`

Import the database dump using:

```bash
mysql -u <user_name> -p accounts < src/main/resources/db_backup.sql
```

## Project Structure

- `ansible/` – Ansible configuration and provisioning playbooks.
- `vagrant/` – Vagrant configurations for infrastructure provisioning.
- `src/` – Java application source code.
- `Jenkinsfile` – Jenkins pipeline configuration.
- `pom.xml` – Maven project configuration.

## Infrastructure

The project uses Vagrant and VirtualBox to create virtual machines and Ansible to automate configuration management.

The infrastructure includes separate servers for application, web, database and supporting services.

## Author

Shoaib Ahmed