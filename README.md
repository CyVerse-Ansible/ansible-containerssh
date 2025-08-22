# ContainerSSH Ansible Role

This Ansible role installs and configures ContainerSSH with GitHub OAuth2 authentication and GitHub organization-based authorization. ContainerSSH provides secure SSH access to Kubernetes pods with authentication through GitHub.

## Features

- **GitHub OAuth2 Authentication**: Secure authentication using GitHub accounts
- **Organization-based Authorization**: Restrict access to specific GitHub organization members
- **Kubernetes Backend**: Dynamic pod creation for SSH sessions
- **HAProxy Load Balancing**: TCP load balancing for SSH connections
- **Configurable Security**: Customizable banners, logging, and security settings

## Requirements

- Ansible 2.9+
- Kubernetes cluster access
- Root privileges on target hosts
- GitHub OAuth2 application configured

## Role Variables

### Required Variables

These variables must be set in your inventory or playbook:

```yaml
CONTAINERSSH_OAUTH2_CLIENT_ID: "your_github_oauth2_client_id"
CONTAINERSSH_OAUTH2_CLIENT_SECRET: "your_github_oauth2_client_secret"
CONTAINERSSH_OAUTH2_REQUIRE_ORG_MEMBERSHIP: "your_github_organization_name"
```

### Optional Variables

#### Installation and Paths
```yaml
# ContainerSSH installation directory
CONTAINERSSH_INSTALL_DIR: "/opt/containerssh"

# Host key file location
CONTAINERSSH_HOST_KEY_FILE: "/opt/containerssh/host.key"

# Kubernetes namespace for ContainerSSH
CONTAINERSSH_NAMESPACE: "default"

# Namespace for guest pods
CONTAINERSSH_GUEST_NAMESPACE: "containerssh-guests"
```

#### SSH Configuration
```yaml
# SSH banner displayed to users
CONTAINERSSH_BANNER: "UNAUTHORIZED ACCESS TO THIS DEVICE IS PROHIBITED"

# SSH port exposed by HAProxy
CONTAINERSSH_EXPOSE_PORT: 2222

# Default container image for guest pods
CONTAINERSSH_CONTAINER_IMAGE_DEFAULT: "containerssh/containerssh-guest-image"
```

#### OAuth2 Configuration
```yaml
# OAuth2 provider (currently supports "github")
CONTAINERSSH_OAUTH2_PROVIDER: "github"

# GitHub organization membership requirement
CONTAINERSSH_OAUTH2_REQUIRE_ORG_MEMBERSHIP: "your_org_name"
```

#### Logging and Debugging
```yaml
# Log level (debug, info, warn, error)
CONTAINERSSH_LOG_LEVEL: "debug"
```

#### Kubernetes Chart Versions
```yaml
# Ingress NGINX chart version
INGRESS_NGINX_CHART_VERSION: "4.12.3"

# Ingress HAProxy chart version
INGRESS_HAPROXY_CHART_VERSION: "1.44.6"
```

## Example Inventory

```yaml
all:
  hosts:
    cssh-host:
      ansible_host: your-server-ip
      ansible_user: root
      ansible_connection: ssh
  children:
    containerssh:
      hosts:
        cssh-host:
          CONTAINERSSH_OAUTH2_CLIENT_ID: "your_client_id"
          CONTAINERSSH_OAUTH2_CLIENT_SECRET: "your_client_secret"
          CONTAINERSSH_OAUTH2_REQUIRE_ORG_MEMBERSHIP: "your_org"
          CONTAINERSSH_BANNER: "Welcome to ContainerSSH - Authorized Users Only"
          CONTAINERSSH_LOG_LEVEL: "info"
          CONTAINERSSH_EXPOSE_PORT: 2222
```

## Example Playbook

```yaml
- name: Deploy ContainerSSH
  hosts: containerssh
  become: true
  gather_facts: true
  tasks:
    - name: Import ContainerSSH role
      ansible.builtin.import_role:
        name: cyverse-ansible.containerssh
```

## GitHub OAuth2 Setup

1. Create a new OAuth2 application in your GitHub organization
2. Set the callback URL to: `http://your-server:2222/auth/callback`
3. Note the Client ID and Client Secret
4. Ensure the application has access to organization membership

## What Gets Installed

- **ContainerSSH**: Core SSH server with OAuth2 authentication
- **HAProxy**: TCP load balancer for SSH connections
- **Kubernetes Resources**: 
  - ConfigMaps for ContainerSSH configuration
  - Secrets for host keys and certificates
  - Services and deployments
  - RBAC rules and service accounts

## Security Features

- **Host Key Generation**: Automatic RSA key generation for SSH host identification
- **OAuth2 Authentication**: Secure GitHub-based authentication
- **Organization Restriction**: Access limited to specified GitHub organization members
- **Kubernetes RBAC**: Proper role-based access control for pod creation
- **Secure File Permissions**: Host keys and configs with restricted permissions

## Usage

After deployment, users can connect via SSH:

```bash
ssh -p 2222 username@your-server
```

Users will be redirected to GitHub for authentication and must be members of the specified organization to access the system.

## Troubleshooting

- Check ContainerSSH logs: `kubectl logs -n default -l app=containerssh`
- Verify HAProxy status: `systemctl status haproxy`
- Check Kubernetes resources: `kubectl get all -n default`
- Verify OAuth2 configuration in GitHub application settings

## License

Unlicensed for now.git
