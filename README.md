# ☸️ Kubernetes Scheduling Deep Dive

> Hands-on implementation of advanced Kubernetes scheduling strategies and pod lifecycle behavior.

---

## 🚀 Project Summary

This repository demonstrates real-world Kubernetes scheduling scenarios focusing on how pods are assigned, controlled, and managed across cluster nodes.

It covers practical implementations that go beyond basics into production-like scheduling behaviors.

---

## 🔍 What’s Inside?

✔️ Controlling pod placement manually and dynamically  
✔️ Understanding scheduler decisions under constraints  
✔️ Handling node restrictions and pod evictions  
✔️ Applying resource-based prioritization  
✔️ Managing cluster-wide and node-level workloads  

---

## ⚙️ Core Concepts Implemented

### 🎯 Pod Placement Strategies
- `nodeName` → Direct scheduling (bypass scheduler)
- `nodeSelector` → Basic label matching
- Node Affinity:
  - `requiredDuringScheduling`
  - `preferredDuringScheduling`

---

### 🚧 Node Control Mechanisms
- Taints:
  - `NoSchedule`
  - `PreferNoSchedule`
  - `NoExecute`
- Tolerations

---

### 📊 Resource Management (QoS)
- Guaranteed  
- Burstable  
- BestEffort  

---

### 🧩 Specialized Workloads
- DaemonSet  
- Static Pods  

---

## 🧪 Practical Scenarios Covered

| Scenario | Outcome |
|--------|--------|
| Pod Pending | Missing labels |
| Pod Rejected | Taints |
| Pod Evicted | NoExecute |
| Pod Recreated | Controller |
| Resource Pressure | QoS |

---

## 🛠️ Requirements

- Kubernetes cluster (Minikube)
- kubectl
- Linux basics

---

## ▶️ How to Run

```bash
minikube start
kubectl apply -f .
