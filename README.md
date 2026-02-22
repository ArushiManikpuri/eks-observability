# 🚀 EKS Observability Stack (Prometheus + Grafana)

This project demonstrates how to build a production-style observability stack on Amazon EKS using:

- EKS (Managed Kubernetes)
- Managed Nodegroups
- Helm
- kube-prometheus-stack
- Prometheus Operator
- Alertmanager
- Grafana
- Node Exporter
- kube-state-metrics

The setup was built under Free Tier constraints and includes real-world debugging scenarios like pod density limits, ENI constraints, and PDB eviction handling.

---

# 🏗 Architecture Overview
                      ┌─────────────────────────────┐
                      │            AWS              │
                      │         Account             │
                      └──────────────┬──────────────┘
                                     │
                      ┌──────────────▼──────────────┐
                      │             VPC             │
                      │  Public + Private Subnets   │
                      └──────────────┬──────────────┘
                                     │
                      ┌──────────────▼──────────────┐
                      │      EKS Control Plane      │
                      │  (Managed by AWS Service)   │
                      └──────────────┬──────────────┘
                                     │
             ┌───────────────────────┼───────────────────────┐
             │                       │                       │
    ┌────────▼────────┐     ┌────────▼────────┐     ┌────────▼────────┐
    │   Worker Node   │     │   Worker Node   │     │   Worker Node   │
    │   (t3.small)    │     │   (t3.small)    │     │   (Optional)    │
    ├─────────────────┤     ├─────────────────┤     ├─────────────────┤
    │ kubelet         │     │ kubelet         │     │ kubelet         │
    │ kube-proxy      │     │ kube-proxy      │     │ kube-proxy      │
    │ aws-node (CNI)  │     │ aws-node (CNI)  │     │ aws-node (CNI)  │
    │ node-exporter   │     │ node-exporter   │     │ node-exporter   │
    │ Application Pods│     │ Application Pods│     │ Application Pods│
    └────────┬────────┘     └────────┬────────┘     └────────┬────────┘
             │                       │                       │
             └───────────────┬───────┴───────────────┬───────┘
                             │
                    ┌────────▼────────┐
                    │   Prometheus    │
                    │ (Time Series DB)│
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    Grafana      │
                    │ (Visualization) │
                    └─────────────────┘

                    





---

# 🔁 Metrics Flow

- Node metrics → node-exporter
- Cluster state → kube-state-metrics
- Kubernetes internals → kubelet / API server
- Prometheus scrapes all metrics
- Grafana visualizes Prometheus data

---

# 🛠 Setup Instructions

## 1️⃣ Create Cluster

```bash
eksctl create cluster \
  --name observability \
  --region us-east-1 \
  --without-nodegroup

# 🚀 Setup Instructions
1️⃣ Create Cluster

```bash
bash cluster/create-cluster.sh

2️⃣ Create NodeGroup
```bash
bash cluster/create-nodegroup.sh


3️⃣ Configure kubectl
bash cluster/update-kubeconfig.sh


4️⃣ Install Monitoring Stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --create-namespace \
  -f helm/custom-values.yaml
🌐 Access UIs
Prometheus
kubectl port-forward service/prometheus-operated -n monitoring 9090:9090

Open:
http://localhost:9090

Grafana
kubectl port-forward service/monitoring-grafana -n monitoring 8080:80

Open:
http://localhost:8080

Get admin password:

kubectl -n monitoring get secrets monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d ; echo  