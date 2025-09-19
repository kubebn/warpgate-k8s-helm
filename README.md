# Warpgate Kubernetes Helm Chart

A comprehensive Helm chart for deploying [Warpgate](https://github.com/warp-tech/warpgate).

- SSH connection recording and auditing
- SSO integration
- Multi-protocol support (SSH, HTTP, MySQL, PostgreSQL)
- Web UI for administration

## Prerequisites

- Kubernetes 1.19+
- Helm 3.0+
- For PostgreSQL: [CloudNativePG Operator](https://cloudnative-pg.io/)
- For Ingress: NGINX Ingress Controller (recommended)
- For TLS: cert-manager (optional)

## Quick Start

### Basic Installation

```bash
# Add the repository (if available)
helm repo add warpgate <repository-url>
helm repo update

# Install with default values (SQLite backend)
helm install warpgate warpgate/warpgate \
  --create-namespace \
  --namespace warpgate \
  --set warpgate.adminPassword="your-secure-password"
```

### Installation with PostgreSQL

```bash
# Install CloudNativePG operator first
kubectl apply -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.20/releases/cnpg-1.20.0.yaml

# Install Warpgate with PostgreSQL
helm install warpgate warpgate/warpgate \
  --create-namespace \
  --namespace warpgate \
  --set warpgate.adminPassword="your-secure-password" \
  --set database.enabled=true \
  --set database.password="your-db-password"
```

### Installation with Ingress and SSO

```bash
helm install warpgate warpgate/warpgate \
  --create-namespace \
  --namespace warpgate \
  --set warpgate.adminPassword="your-secure-password" \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host="warpgate.yourdomain.com" \
  --set ingress.hosts[0].paths[0].path="/" \
  --set ingress.hosts[0].paths[0].pathType="Prefix" \
  --set ingress.tls[0].secretName="warpgate-tls" \
  --set ingress.tls[0].hosts[0]="warpgate.yourdomain.com" \
  --set warpgate.sso.enabled=true
```

## Configuration

### Core Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `namespace` | Kubernetes namespace | `warpgate` |
| `image.repository` | Warpgate image repository | `ghcr.io/warp-tech/warpgate` |
| `image.tag` | Image tag | `main` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `replicas` | Number of replicas | `1` |
| `warpgate.adminPassword` | Admin password (required) | `""` |

### Database Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `database.enabled` | Enable PostgreSQL database | `false` |
| `database.type` | Database type | `postgres` |
| `database.host` | Database host | `warpgate-pg-rw.warpgate.svc.cluster.local` |
| `database.port` | Database port | `5432` |
| `database.database` | Database name | `warpgate` |
| `database.username` | Database username | `warpgate` |
| `database.password` | Database password | `""` |
| `database.clusterName` | CloudNativePG cluster name | `warpgate-pg` |
| `database.instances` | Number of PostgreSQL instances | `1` |
| `database.image` | PostgreSQL image | `ghcr.io/cloudnative-pg/postgis:16` |
| `database.storage.size` | Database storage size | `5Gi` |
| `database.storage.storageClass` | Storage class | `""` |
| `database.monitoring.enablePodMonitor` | Enable PostgreSQL monitoring | `true` |

### SSO Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `warpgate.sso.enabled` | Enable SSO | `false` |
| `warpgate.sso.providers` | List of SSO providers | `[]` |
| `warpgate.sso.role_mappings.enabled` | Enable role mappings | `false` |
| `warpgate.sso.role_mappings.admin_group` | Admin group name | `Warpgate-Admins` |
| `warpgate.sso.role_mappings.user_group` | User group name | `Warpgate-Users` |
| `warpgate.sso.role_mappings.admin_role` | Admin role mapping | `warpgate:admin` |
| `warpgate.sso.role_mappings.user_role` | User role mapping | `warpgate:user` |

#### SSO Provider Example

```yaml
warpgate:
  sso:
    enabled: true
    # Role mappings configuration
    role_mappings:
      enabled: true
      admin_group: "Warpgate-Admins"
      user_group: "Warpgate-Users"
      admin_role: "warpgate:admin"
      user_role: "warpgate:user"
    providers:
      - name: google
        label: "Google Login"
        type: google
        client_id: "your-google-client-id"
        client_secret: "your-google-client-secret"
        scopes: "openid profile email groups"
      - name: azure
        label: "Microsoft Login"
        type: azure
        client_id: "your-azure-client-id"
        client_secret: "your-azure-client-secret"
        domain: "your-tenant.onmicrosoft.com"
        scopes: "openid profile email groups"
```

### Ingress Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress class name | `nginx` |
| `ingress.annotations` | Additional annotations | `{}` |
| `ingress.hosts` | Ingress hosts configuration | `[]` |
| `ingress.tls` | TLS configuration | `[]` |

### Storage and Resources

| Parameter | Description | Default |
|-----------|-------------|---------|
| `storage.size` | Persistent volume size | `1Gi` |
| `storage.storageClass` | Storage class | `""` |
| `resources.requests.memory` | Memory request | `128Mi` |
| `resources.requests.cpu` | CPU request | `100m` |
| `resources.limits.memory` | Memory limit | `256Mi` |
| `resources.limits.cpu` | CPU limit | `200m` |

### Services

| Parameter | Description | Default |
|-----------|-------------|---------|
| `services.http.type` | HTTP service type | `ClusterIP` |
| `services.http.port` | HTTP service port | `8085` |
| `services.ssh.type` | SSH service type | `ClusterIP` |
| `services.ssh.port` | SSH service port | `2222` |

### Security Features

- Non-root container execution (UID 1000)
- Read-only root filesystem where possible
- Security contexts with dropped capabilities
- Secure defaults for ingress (HTTPS backend, proper headers)

## Support

- [Warpgate Documentation](https://github.com/warp-tech/warpgate)
- [CloudNativePG Documentation](https://cloudnative-pg.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
