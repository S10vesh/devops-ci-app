# Server Setup and Ansible Deployment

## 1. Overview

The project uses Ansible to configure and deploy the devops-ci-app application to an Ubuntu virtual machine.

The control node runs Ubuntu through WSL2.
The managed node is an Ubuntu virtual machine running in VirtualBox.

Managed server:
- Hostname: devops-vm
- IP address: 192.168.56.101
- SSH user: devops
- SSH port: 22
- Operating system: Ubuntu 26.04 LTS

## 2. Architecture

Deployment architecture:

- WSL2: Ansible control node.
- VirtualBox: managed Ubuntu server.
- Docker Engine: application container runtime.
- GHCR: container image registry.
- Nginx: reverse proxy.
- Flask/Gunicorn: application server.

The application image is stored in:

ghcr.io/s10vesh/devops-ci-app

## 3. Ansible Structure

The Ansible project is located in the ansible directory.

Main files:

- ansible.cfg - Ansible configuration.
- site.yml - main deployment playbook.
- verify.yml - deployment verification playbook.
- requirements.yml - required Ansible collections.
- inventory/bootstrap.ini - initial connection inventory.
- inventory/prod.ini - production inventory.
- group_vars/all.yml - application variables.

## 4. Ansible Roles

The main playbook uses four roles.

### 4.1. Base

The base role:

- Checks the operating system and architecture.
- Removes the legacy Docker repository definition.
- Installs required system packages.
- Configures the official Docker repository.
- Installs Docker Engine and Docker plugins.
- Enables the Docker service.

Supported platform: Ubuntu 24.04 or newer, x86_64.

### 4.2. SSH

The SSH role:

- Creates the devops automation user.
- Configures SSH public-key authentication.
- Configures non-interactive sudo.
- Disables root login.
- Disables password authentication.
- Enables public-key authentication.
- Configures UFW firewall rules.

SSH management port: 22.
HTTP port: 80.

### 4.3. Nginx

The Nginx role:

- Installs Nginx.
- Deploys the application reverse-proxy configuration.
- Disables the default Nginx site.
- Enables the application site.
- Starts and enables the Nginx service.

Nginx listens on port 80 and forwards requests to:

http://127.0.0.1:5000

### 4.4. App

The application role:

- Adds the devops user to the Docker group.
- Pulls the reviewed application image from GHCR.
- Creates and starts the application container.
- Configures automatic container restart.
- Publishes port 5000 on localhost.
- Waits for the application health endpoint.

## 5. Application Configuration

Configuration is stored in:

ansible/group_vars/all.yml

Application image:

ghcr.io/s10vesh/devops-ci-app

Image tag:

a69bd35d3b7a4e7f58fbd820413e0f0787e79bf1

Container name:

devops-ci-app

Host port: 5000
Container port: 5000

## 6. Inventory Configuration

The production inventory is located at:

ansible/inventory/prod.ini

Connection parameters:

- Host: 192.168.56.101
- User: devops
- Port: 22
- Authentication: SSH private key

Private key location:

~/.ssh/devops_vm

The bootstrap inventory uses the initial student account.

## 7. Required Collections

Required collections are defined in requirements.yml:

- ansible.posix 1.6.2
- community.docker 4.5.0
- community.general 9.5.0

Install collections:

ansible-galaxy collection install -r requirements.yml

## 8. Deployment

Navigate to the Ansible directory:

cd ~/devops-ci-app-pr11/ansible

Run the main playbook:

ansible-playbook site.yml

The playbook configures the server and deploys the application.

## 9. Application Verification

Check the application through Nginx:

curl -i http://192.168.56.101/health

Expected response:

HTTP/1.1 200 OK

{"status":"ok"}

Check the application root:

curl -i http://192.168.56.101/

Check the running container:

ssh -i ~/.ssh/devops_vm devops@192.168.56.101 "docker ps"

## 10. Ansible Verification and Recovery

The verification playbook is:

ansible/verify.yml

Run:

ansible-playbook verify.yml

The playbook checks:

- Effective SSH configuration.
- Disabled password authentication.
- Application container state.
- Application health endpoint.
- Expected health response.

The verification playbook does not modify the managed server.

### 10.1. Testing Container Failure

Stop the application container:

ssh -i ~/.ssh/devops_vm devops@192.168.56.101 "docker stop devops-ci-app"

Run verification:

ansible-playbook verify.yml

The verification must detect that the container is not running and fail the corresponding assertion.

### 10.2. Application Recovery

Run the deployment playbook:

ansible-playbook site.yml

Ansible restores the application container.

Run verification again:

ansible-playbook verify.yml

Check the health endpoint:

curl --fail http://192.168.56.101/health

Expected response:

{"status":"ok"}

### 10.3. Testing an Invalid Image Version

An invalid image tag was temporarily specified in group_vars/all.yml.

The deployment failed at the image-pull task because the requested image did not exist in GHCR.

The existing application container remained available.

The original image tag was restored and the deployment was successfully executed again.

## 11. Idempotency

The main playbook was executed repeatedly.

The second successful execution reported:

changed=0
failed=0

The verification playbook also completed successfully without changing the server configuration.

This confirms that the configuration is applied idempotently.

## 12. Result

The server configuration and application deployment were completed successfully.

The application is available through Nginx on port 80.

Docker runs the Flask application container.
SSH access uses public-key authentication.
The UFW firewall is enabled.
Ansible provides automated configuration, deployment, verification and recovery.
