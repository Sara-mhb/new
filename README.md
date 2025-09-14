
This documentation provides a comprehensive overview of the MySQL Ansible role, with a Mermaid diagram illustrating the setup flow, detailed feature descriptions, and clear instructions for usage and configuration.

---

# MySQL Docker Container Ansible Role
![banner.png](docs/banner.png)

## 📑 Table of Contents

- [🔄 Complete MySQL Setup Flow](#-complete-mysql-setup-flow)
- [🚀 Features](#-features)
- [📋 Requirements](#-requirements)
    - [Ansible Version](#ansible-version)
    - [Collections](#collections)
    - [Target Host Requirements](#target-host-requirements)
    - [Network Requirements](#network-requirements)
- [🛠 Installation](#-installation)
    - [Install Required Collections](#install-required-collections)
    - [Install the Role](#install-the-role)
- [📖 Usage](#-usage)
    - [Basic Playbook Example](#basic-playbook-example)
    - [Inventory Configuration](#inventory-configuration)
- [🔧 Variables](#-variables)
    - [Required Variables](#required-variables)
    - [Optional Variables](#optional-variables)
- [🔍 MySQL Configuration Architecture](#-mysql-configuration-architecture)
- [🛡️ Security Best Practices](#%EF%B8%8F-security-best-practices)
    - [User Permissions](#user-permissions)
- [👥 Contributing](#-contributing)

## Overview

This Ansible role, **mysql_role**, automates the deployment and configuration of a MySQL server running in a Docker container. It supports:

* **Dockerized MySQL Deployment**: Deploys a MySQL 9.4 container with custom configurations.
* **Database and User Management**: Creates application databases and users with specified privileges.
* **Configuration Management**: Manages MySQL configuration files (`my.cnf`) and directories.
* **Customizable Settings**: Supports flexible configuration through variables for ports, bindings, and directories.
* **Secure Setup**: Ensures proper ownership and permissions for MySQL directories and files.
* **Idempotent Operations**: Safely re-runs without causing unintended changes.

## 🔄 Complete MySQL Setup Flow

```mermaid
flowchart TD
    START([🚀 Start MySQL Role]) --> INIT_START[🔍 Load Variables]
    
    %% Initialization Phase
    INIT_START --> INIT_VARS[📦 Load Default Container Variables]
    INIT_VARS --> INIT_MERGE[🔄 Merge Docker Variables]
    INIT_MERGE --> INIT_PACKAGES[📦 Install Python MySQL Libraries]
    
    %% Docker Container Setup
    INIT_PACKAGES --> DOCKER_START[🐳 Setup Docker Container]
    DOCKER_START --> DOCKER_ROLE[📦 Include Docker Container Role]
    DOCKER_ROLE --> DOCKER_DIRS[📁 Create Container Directories]
    DOCKER_DIRS --> DOCKER_RUN[🚀 Run MySQL Container]
    
    %% MySQL Configuration Phase
    DOCKER_RUN --> CONFIG_START[⚙️ Configure MySQL]
    CONFIG_START --> CONFIG_DIRS[📁 Create Config Include Directory]
    CONFIG_DIRS --> CONFIG_MY_CNF[📄 Copy my.cnf Template]
    CONFIG_MY_CNF --> CONFIG_DATADIR[📁 Create Data Directory]
    CONFIG_DATADIR --> CONFIG_RESTART{🔄 Restart Required?}
    CONFIG_RESTART -->|"✅ Yes"| CONFIG_NOTIFY[🔔 Notify Restart MySQL]
    CONFIG_RESTART -->|"❌ No"| DB_START
    
    %% Database Creation Phase
    CONFIG_NOTIFY --> DB_START[🗄️ Create Databases]
    DB_START --> DB_LOOP{🔁 Databases Defined?}
    DB_LOOP -->|"✅ Yes"| DB_CREATE[🗄️ Create Database]
    DB_LOOP -->|"❌ No"| USER_START
    DB_CREATE --> DB_LOOP
    
    %% User Creation Phase
    USER_START[👤 Create Users] --> USER_LOOP{🔁 Users Defined?}
    USER_LOOP -->|"✅ Yes"| USER_CREATE[👤 Create User with Privileges]
    USER_LOOP -->|"❌ No"| COMPLETE
    USER_CREATE --> USER_LOOP
    
    %% Completion
    COMPLETE([🎊 MySQL Setup Complete! 🎊])
    
    %% Styling
    classDef initPhase fill:#e8f5e8,stroke:#4caf50,stroke-width:2px,color:#000
    classDef dockerPhase fill:#e3f2fd,stroke:#2196f3,stroke-width:2px,color:#000
    classDef configPhase fill:#fff3e0,stroke:#ff9800,stroke-width:2px,color:#000
    classDef dbPhase fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px,color:#000
    classDef userPhase fill:#e0f2f1,stroke:#00695c,stroke-width:2px,color:#000
    classDef startEnd fill:#e1f5fe,stroke:#01579b,stroke-width:3px,color:#000
    classDef decision fill:#fff8e1,stroke:#f57f17,stroke-width:2px,color:#000
    
    class INIT_START,INIT_VARS,INIT_MERGE,INIT_PACKAGES initPhase
    class DOCKER_START,DOCKER_ROLE,DOCKER_DIRS,DOCKER_RUN dockerPhase
    class CONFIG_START,CONFIG_DIRS,CONFIG_MY_CNF,CONFIG_DATADIR,CONFIG_RESTART,CONFIG_NOTIFY configPhase
    class DB_START,DB_LOOP,DB_CREATE dbPhase
    class USER_START,USER_LOOP,USER_CREATE userPhase
    class START,COMPLETE startEnd
    class CONFIG_RESTART,DB_LOOP,USER_LOOP decision
```

## 🚀 Features

- **Dockerized MySQL**: Deploys MySQL 9.4 in a Docker container with a custom user and group.
- **Dynamic Configuration**: Generates `my.cnf` from a Jinja2 template with customizable settings.
- **Database Creation**: Automatically creates databases with specified encoding and collation.
- **User Management**: Configures MySQL users with fine-grained privileges.
- **Secure File Management**: Ensures proper ownership and permissions for MySQL directories and configuration files.
- **Flexible Variables**: Supports customization of ports, bind addresses, and directories.
- **Idempotent Design**: Safely re-runs tasks without duplicating effort or causing errors.
- **Logging Control**: Option to suppress sensitive data (e.g., passwords) in logs.

## 📋 Requirements

### Ansible Version

- Ansible 2.15+

### Collections

```yaml
collections:
  - community.mysql
  - community.docker
  - ansible.builtin
```

### Target Host Requirements

- Docker installed and running
- Python MySQL library (`python3-pymysql`)
- Required packages automatically installed by role: `mysql-server`, `mysql-client`, `python3-pymysql`

### Network Requirements

- SSH connectivity to the target host
- MySQL port (default: 3306) accessible for database connections
- Docker registry access for pulling the MySQL image (if not locally cached)

## 🛠 Installation

### Install Required Collections

```bash
ansible-galaxy collection install community.mysql
ansible-galaxy collection install community.docker
```

### Install the Role

```bash
# Via Git
git clone https://codebase.vaslapp.com/devops/vasl/ansible/roles/mysql_role.git roles/mysql_role

# Or download and extract to your roles directory
```

## 📖 Usage

### Basic Playbook Example

```yaml
---
- name: Configure MySQL on the database VM
  hosts: db
  become: yes
  gather_facts: yes
  roles:
    - mysql_role
```

### Inventory Configuration

```yaml
[db]
db_host ansible_host=192.168.1.100 ansible_user=admin ansible_ssh_private_key_file=/path/to/key
```

## 🔧 Variables

### Required Variables

| Variable | Description | Example |
| :-- | :-- | :-- |
| **MySQL Configuration** |  |  |
| `mysql_server_container_image_name` | Docker image for MySQL | `"artifacts.devops.vasl/mysql"` |
| `mysql_server_container_image_tag` | Image tag (version) | `"9.4-rootless-2"` |
| `mysql_server_container_base_dir` | Base directory for container configs | `"/mnt/containers"` |
| `mysql_admin_user` | MySQL admin username | `"mysql"` |
| `mysql_admin_password` | MySQL admin password | `"12345"` |
| `mysql_config_file` | Path to `my.cnf` | `"/etc/mysql/my.cnf"` |
| `mysql_datadir` | MySQL data directory | `"/var/lib/mysql"` |

### Optional Variables

| Variable | Description | Default | When Required |
| :-- | :-- | :-- | :-- |
| **Container Configuration** |  |  |  |
| `mysql_server_container_recreate` | Recreate container on run | `false` | When container needs recreation |
| `mysql_port` | MySQL port | `"3306"` | Custom port configuration |
| `mysql_bind_address` | Bind address for MySQL | `"127.0.0.1"` | Custom network binding |
| **Database Configuration** |  |  |  |
| `mysql_databases` | List of databases to create | `[]` | When creating databases |
| `mysql_databases[].name` | Database name | None | When creating databases |
| `mysql_databases[].encoding` | Database encoding | `"utf8mb4"` | Custom encoding |
| `mysql_databases[].collation` | Database collation | `"utf8mb4_unicode_ci"` | Custom collation |
| **User Configuration** |  |  |  |
| `mysql_users` | List of users to create | `[]` | When creating users |
| `mysql_users[].name` | Username | None | When creating users |
| `mysql_users[].password` | User password | None | When creating users |
| `mysql_users[].host` | Host for user access | `"localhost"` | Custom host access |
| **Security** |  |  |  |
| `mysql_server_users_no_log` | Suppress user password logging | `false` | When hiding sensitive data |

## 🔍 MySQL Configuration Architecture

The role follows a modular approach to configure MySQL in a Docker container:

```mermaid
sequenceDiagram
    participant C as Ansible Controller
    participant H as Target Host
    participant D as Docker Container
    
    C->>H: Load variables and install dependencies
    H->>D: Deploy MySQL container
    C->>H: Create config include directory
    C->>H: Copy my.cnf template
    C->>H: Create data directory
    H->>D: Apply configuration (restart if needed)
    C->>D: Create databases
    C->>D: Create users with privileges
    D->>C: Confirm setup complete
```

**Key Points:**
- Variables are merged and validated before execution.
- Docker container is deployed with predefined user/group IDs (1526).
- Configuration files and directories are set with appropriate permissions.
- Databases and users are created idempotently using `community.mysql` tasks.

## 🛡️ Security Best Practices

### User Permissions

```yaml
# Recommended configuration
mysql_admin_user: "mysql"
mysql_admin_password: "secure_password"  # Use a strong, unique password
mysql_users:
  - name: app_user
    password: "secure_password"
    host: "localhost"
    state: present
```

**Security Notes:**
- Use strong, unique passwords for `mysql_admin_password` and user passwords.
- Restrict `mysql_bind_address` to `127.0.0.1` unless external access is required.
- Set `mysql_server_users_no_log: true` to prevent password logging.
- Secure SSH keys for Ansible access with proper permissions (600).
- Ensure MySQL data and config directories have restricted permissions (`0755` for directories, `0644` for `my.cnf`).

## 👥 Contributing

**Author:** Sara-Mohebtash - [s.mohebtash@vasl.ir](mailto:your.email@example.com)

Contributions are welcome! Please submit pull requests or issues to the repository at [https://codebase.vaslapp.com/devops/vasl/ansible/roles/mysql_role](https://codebase.vaslapp.com/devops/vasl/ansible/roles/mysql_role).

---
