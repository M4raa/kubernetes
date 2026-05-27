# Kubernetes

![minikube](https://img.shields.io/badge/minikube-v1.38.1-blue)
![kubectl](https://img.shields.io/badge/kubectl-v1.34.1-blue)
![k3d](https://img.shields.io/badge/k3d-v5.8.3-blue)
![helm](https://img.shields.io/badge/helm-v4.2.0-blue)
![k9s](https://img.shields.io/badge/k9s-v0.50.18-blue)
![docker](https://img.shields.io/badge/docker-v28.5.1-blue)
![os](https://img.shields.io/badge/OS-Windows_11-blue)
![shell](https://img.shields.io/badge/shell-PowerShell_5.1-blue)

---

## Práctica 1 · Hello Minikube

Tutorial de introducción a Kubernetes usando Minikube. Se despliega una aplicación de ejemplo, se expone como servicio y se exploran los comandos básicos de kubectl.

Referencia: https://kubernetes.io/docs/tutorials/hello-minikube/

### Pasos realizados

**1. Iniciar el clúster y verificar estado**

```powershell
minikube start --driver=docker
minikube status
```

![minikube status](k1_assets/1-minikube-status.jpg)

**2. Crear el Deployment y verificar el Pod**

```powershell
kubectl create deployment hello-node `
  --image=registry.k8s.io/e2e-test-images/agnhost:2.53 `
  -- /agnhost netexec --http-port=8080
kubectl get pods
```

![kubectl get pods](k1_assets/2-kubectl-get-pods.jpg)

**3. Consultar logs del Pod**

```powershell
kubectl logs <nombre-del-pod>
```

![kubectl logs](k1_assets/3-kubectl-logs.jpg)

**4. Exponer el servicio**

```powershell
kubectl expose deployment hello-node --type=LoadBalancer --port=8080
kubectl get services
```

![kubectl get services](k1_assets/4-kubectl-get-services.jpg)

**5. Acceder a la aplicación**

```powershell
minikube service hello-node
```

![minikube service tunnel](k1_assets/5-lanzar-contenedor.jpg)

![aplicación en el navegador](k1_assets/6-servicio-corriendo-ok.jpg)

**6. Addon metrics-server**

```powershell
minikube addons enable metrics-server
kubectl get pod,svc -n kube-system
```

![kube-system con metrics-server](k1_assets/7-metric-server.jpg)

**7. Limpieza**

```powershell
kubectl delete service hello-node
kubectl delete deployment hello-node
```

---

## Práctica 2 · Kubernetes Basics

Tutorial de fundamentos de Kubernetes en 6 módulos: despliegue, exploración, exposición, labels, escalado y rolling updates.

Referencia: https://kubernetes.io/docs/tutorials/kubernetes-basics/

### Pasos realizados

**Módulo 1 · Clúster — verificar el nodo**

```powershell
kubectl get nodes
```

![kubectl get nodes](k2_assets/1-kubectl-get-pods.jpg)

**Módulo 2 · Desplegar la aplicación**

```powershell
kubectl create deployment kubernetes-bootcamp `
  --image=docker.io/jocatalin/kubernetes-bootcamp:v1
kubectl get deployments
kubectl get pods -o wide
```

![deployment y pod running](k2_assets/2-deployment-y-pod.jpg)

**Módulos 3 y 4 · Explorar y exponer**

```powershell
kubectl describe pods
$pod = kubectl get pods -o jsonpath='{.items[0].metadata.name}'
kubectl exec $pod -- env
kubectl expose deployment/kubernetes-bootcamp --type="NodePort" --port 8080
kubectl get services
kubectl label pods $pod version=v1
kubectl get pods -l version=v1
```

**Módulo 5 · Escalar**

```powershell
kubectl scale deployments/kubernetes-bootcamp --replicas=4
kubectl get pods -o wide
```

![4 pods running](k2_assets/3-running-pods.jpg)

Verificación del load balancing entre los 4 pods:

```powershell
$pod = kubectl get pods -o jsonpath='{.items[0].metadata.name}'
for ($i=1; $i -le 4; $i++) { kubectl exec $pod -- curl -s http://kubernetes-bootcamp:8080 }
```

![load balancing](k2_assets/4-load-balancing.jpg)

**Módulo 6 · Rolling update a v2**

```powershell
kubectl set image deployments/kubernetes-bootcamp `
  kubernetes-bootcamp=docker.io/jocatalin/kubernetes-bootcamp:v2
kubectl rollout status deployments/kubernetes-bootcamp
```

![rolling update completado](k2_assets/5-rolling-update.jpg)

![v2 activo](k2_assets/6-v2.jpg)

**Módulo 6b · Rollback a v1**

```powershell
kubectl rollout undo deployments/kubernetes-bootcamp
kubectl describe deployment kubernetes-bootcamp | Select-String "Image:"
```

![rollback a v1](k2_assets/7-rollback-v1.jpg)

**Limpieza**

```powershell
kubectl delete deployments/kubernetes-bootcamp
kubectl delete services/kubernetes-bootcamp
```

---

## Práctica 3 · PoC K3s HA Cluster

Despliegue de un clúster K3s en alta disponibilidad con 2 control planes y 2 workers usando k3d. Stack completo con etcd embebido, Traefik, Vault, Prometheus y demo de Docker a Kubernetes.

### Estructura del repositorio

```
PoC/
├── assets/
│   ├── 1-nodos-cluster.jpg   # Captura de los 4 nodos del clúster HA
│   ├── 2-graphana.jpg        # Captura del dashboard de Grafana
│   ├── 3-vault.jpg           # Captura de la UI de Vault
│   ├── 4-kubernetes.jpg      # Captura de la app Flask + Redis en el navegador
│   └── 5-k9s.jpg             # Captura de K9s con todos los namespaces
├── app/
│   ├── app.py                # Aplicación Flask con contador de visitas via Redis
│   ├── requirements.txt      # Dependencias Python: flask y redis
│   └── Dockerfile            # Imagen basada en python:3-slim, expone puerto 80
└── manifests/
    ├── redis.yaml            # Deployment + Service de Redis (puerto 6379)
    └── app.yaml              # Deployment (3 réplicas) + Service NodePort de la app
```

### Arquitectura

| Nodo | Rol |
|---|---|
| k3d-k3s-lab-server-0 | control-plane + etcd |
| k3d-k3s-lab-server-1 | control-plane + etcd |
| k3d-k3s-lab-agent-0 | worker |
| k3d-k3s-lab-agent-1 | worker |

### Requisitos

- Docker Desktop en ejecución
- `k3d` instalado (`winget install k3d.k3d`)
- `helm` instalado (`winget install Helm.Helm`)
- `kubectl` instalado

### Variables de entorno

```powershell
$env:CLUSTER_NAME = "k3s-lab"
$env:GRAFANA_PASS = "admin"
$env:VAULT_TOKEN  = "root"
$env:APP_IMAGE    = "friendlyhello:latest"
```

### Pasos realizados

**1. Clúster HA — 2 control planes + 2 workers**

```powershell
k3d cluster create $env:CLUSTER_NAME --servers 2 --agents 2 --wait
kubectl config set-cluster k3d-$env:CLUSTER_NAME --server=https://127.0.0.1:<puerto>
kubectl get nodes -o wide
```

![nodos del clúster HA](PoC/assets/1-nodos-cluster.jpg)

**2. Traefik**

Incluido por defecto en K3s. Verificar:

```powershell
kubectl get pods -n kube-system | Select-String "traefik"
```

**3. Prometheus + Grafana**

```powershell
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack `
  -n monitoring --create-namespace --set grafana.adminPassword=$env:GRAFANA_PASS
kubectl wait --for=condition=ready pod --all -n monitoring --timeout=180s
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# http://localhost:3000  |  admin / admin
```

![Grafana dashboard](PoC/assets/2-graphana.jpg)

**4. Vault**

```powershell
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault hashicorp/vault -n vault --create-namespace --set "server.dev.enabled=true"
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=vault -n vault --timeout=120s
kubectl port-forward svc/vault 8200:8200 -n vault
# http://localhost:8200  |  Token: root
```

![Vault UI](PoC/assets/3-vault.jpg)

**5. Demo Flask + Redis**

```powershell
docker build -t $env:APP_IMAGE PoC/app
k3d image import $env:APP_IMAGE -c $env:CLUSTER_NAME
kubectl apply -f PoC/manifests/redis.yaml
kubectl apply -f PoC/manifests/app.yaml
kubectl wait --for=condition=available deployment/redis deployment/friendlyhello --timeout=60s
kubectl port-forward svc/friendlyhello 8081:80
# http://localhost:8081
```

![app Flask + Redis en Kubernetes](PoC/assets/4-kubernetes.jpg)

**6. K9s — observación del clúster**

```powershell
winget install Derailed.k9s
k9s
# Pulsar 0 para ver todos los namespaces
```

![K9s todos los namespaces](PoC/assets/5-k9s.jpg)

### Limpieza

```powershell
k3d cluster delete $env:CLUSTER_NAME
```
