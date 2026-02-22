# KCD Delhi 2026 Workshop - Multi-Cluster Istio Service Mesh

## 📋 Workshop Overview

Building a **production-grade multi-cluster Kubernetes service mesh** using Istio. Two independent Kubernetes clusters (cluster1 and cluster2) managed by Istio with secure multi-cluster communication.

---

## ✅ COMPLETED STEPS

### Step 1: Tool Installation ✅
- **Kind v0.31.0** - Kubernetes in Docker (for creating K8s clusters)
- **kubectl v1.34.4** - Kubernetes CLI tool
- **istioctl v1.28.3** - Istio control plane CLI
- **jq v1.7.1** - JSON query tool
- **Docker Hub Authentication** - Authenticated user: abhishek1ojha

**Status:** All tools installed and ready

---

### Step 2: Kubernetes Clusters Setup ✅

**Created:**
- **cluster1** (kind-cluster1) - Ready
- **cluster2** (kind-cluster2) - Ready

**Configuration:**
```
Network: Docker Host 172.18.0.0/16
Pod Networks:
  - Cluster1: 10.244.0.0/16
  - Cluster2: 10.245.0.0/16
Nodes: 1 control-plane per cluster
API Versions: v1.34.3
```

**Status:** Both clusters running and healthy

---

### Step 3: MetalLB Load Balancer ✅

**Purpose:** Provide external IP addresses for LoadBalancer services

**Configuration:**
```
Installed Version: v0.14.9
Layer 2 Protocol: ARP-based announcement

IP Pools:
  - Cluster1: 172.18.255.1 - 172.18.255.100
  - Cluster2: 172.18.255.101 - 172.18.255.200
```

**Error Fixed:**
- IPv6 vs IPv4 parsing issue
- Solution: Added jq filter `select(.Subnet | contains(":") | not)`

**Status:** MetalLB fully operational, assigning external IPs correctly

---

### Step 4: Istio Service Mesh Installation ✅

**Components Installed on Each Cluster:**

1. **Istiod** - Control plane daemon
   - Watches Kubernetes API
   - Generates sidecar configurations
   - Manages certificates
   - Enforces policies

2. **Ingress Gateway** - External traffic entry point
   - Handles North-South traffic
   - Manages external requests

3. **East-West Gateway** - Multi-cluster communication
   - Handles Cluster1 ↔ Cluster2 traffic
   - Special gateway for inter-cluster routing

**Version:** Istio 1.28.3

**Error Fixed:**
- East-West gateway timeout (5 minutes)
- Root cause: Service account creation timing race condition
- Solution: Re-ran installation (second attempt succeeded)

**Status:** Istio fully configured on both clusters

---

### Step 5: Multi-Cluster Trust Setup ✅

**Secrets Created:**

On **Cluster1:**
```
istio-ca-secret (Type: istio.io/ca-root)
  - ca-cert.pem: 1099 bytes
  - ca-key.pem: 1679 bytes
  - root-cert.pem: 1099 bytes

istio-remote-secret-cluster2 (Type: Opaque)
  - Contains Cluster2's kubeconfig: 2776 bytes
```

On **Cluster2:**
```
istio-ca-secret (Type: istio.io/ca-root)
  - Shared CA with Cluster1

istio-remote-secret-cluster1 (Type: Opaque)
  - Contains Cluster1's kubeconfig: 2776 bytes
```

**What This Enables:**
- Mutual TLS (mTLS) between clusters
- Cluster1 can authenticate to Cluster2's API
- Cluster2 can authenticate to Cluster1's API
- Secure cross-cluster service communication

**Status:** Multi-cluster trust established and verified

---

### Step 6: Namespace Configuration ✅

**Istio Sidecar Injection Label:**
```bash
kubectl label namespace default istio-injection=enabled \
  --context kind-cluster1
kubectl label namespace default istio-injection=enabled \
  --context kind-cluster2
```

**Effect:**
- New pods in `default` namespace automatically get Envoy sidecar proxy
- Enables transparent traffic interception
- Activates Istio features (routing, security, observability)

**Status:** Sidecar injection enabled on both clusters

---

### Step 7: Service Deployment (In Progress) ⏸️

**Attempted:**
- Nginx deployment with Istio sidecar
- Services exposed as ClusterIP
- Multi-cluster service discovery configured

**Current Status:**
- Pods created: ✓
- Services created: ✓
- Istio labels applied: ✓
- **Blocker:** Docker image pull rates limited initially
  - Fixed: Authenticated to Docker Hub (user: abhishek1ojha)
  - ImagePullSecret created on both clusters

**Next Step:** Delete stuck pods to force recreate with authentication

---

## 🔍 Current Infrastructure Status

### Cluster1 (kind-cluster1)
```
Nodes:
  ✓ cluster1-control-plane (Ready)

Namespace: istio-system
  ✓ Istiod (1/1 Ready)
  ✓ Ingress Gateway (1/1 Ready)
  ✓ East-West Gateway (1/1 Ready)
  ✓ MetalLB Controller (1/1 Ready)
  ✓ MetalLB Speaker (1/1 Ready)

Namespace: default
  ✓ Istio sidecar injection enabled
  ⚠️ nginx pod (1/2 Ready - image pull pending)
  ⚠️ webserver pod (0/1 Ready - image pull pending)
```

### Cluster2 (kind-cluster2)
```
Nodes:
  ✓ cluster2-control-plane (Ready)

Namespace: istio-system
  ✓ Istiod (1/1 Ready)
  ✓ Ingress Gateway (1/1 Ready)
  ✓ East-West Gateway (1/1 Ready)
  ✓ MetalLB Controller (1/1 Ready)
  ✓ MetalLB Speaker (1/1 Ready)

Namespace: default
  ✓ Istio sidecar injection enabled
  ⚠️ nginx pod (0/1 Ready - image pull pending)
```

---

## 📋 Errors Encountered & Solutions

### Error 1: Kubectl Snap Confinement
```
Error: "This revision of snap "kubectl" was published using 
classic confinement..."

Solution: docker snap install kubectl --classic
```

### Error 2: MetalLB IPv6 vs IPv4
```
Error: "invalid CIDR 
fc00:f853:ccd:e793::/64.255.1-fc00:f853:ccd:e793::/64.255.100"

Root Cause: Kind network was created with IPv6, script expected IPv4

Solution: Modified 2-install-metallb.sh with jq filter:
  select(.Subnet | contains(":") | not)
  
This filters out IPv6 and only selects IPv4 subnet
```

### Error 3: East-West Gateway Timeout
```
Error: "resources not ready after 5m0s: 
deployments.apps "istio-eastwestgateway" not found"

Root Cause: Service account creation timing issue
  - istioctl install tried to create pods
  - Service account didn't exist yet
  - Kubernetes forbade pod creation

Solution: Re-ran the installation script
  - Second attempt found service account ready
  - Pods created successfully
```

### Error 4: Docker Hub Rate Limiting
```
Error: "429 Too Many Requests: You have reached your 
unauthenticated pull rate limit"

Root Cause: 100 pulls per 6 hours limit reached

Solution: 
  1. Authenticated: docker login -u abhishek1ojha
  2. Created imagePullSecret in both clusters:
     kubectl create secret docker-registry dockerhub-secret \
       --docker-username=abhishek1ojha \
       --docker-server=docker.io \
       --context=kind-cluster1/cluster2
```

---

## 🚀 TO CONTINUE LATER

### Immediate Next Steps:
1. **Delete stuck pods**
   ```bash
   kubectl delete pod nginx webserver --context=kind-cluster1 --grace-period=0 --force
   kubectl delete pod nginx --context=kind-cluster2 --grace-period=0 --force
   ```

2. **Verify imagePullSecret is referenced in pods**
   - Update simplt-script.sh to use imagePullSecrets
   - Or recreate pods with proper secret reference

3. **Redeploy with authentication**
   ```bash
   cd /home/abhsihek1ojha/workshop/kcd-delhi-2026-workshop
   bash simplt-script.sh
   ```

4. **Verify pods running**
   ```bash
   kubectl get pods --context=kind-cluster1
   kubectl get pods --context=kind-cluster2
   ```

5. **Test service connectivity**
   ```bash
   kubectl exec -it nginx --context=kind-cluster1 -- sh
   curl nginx.default  # Should work through Istio mesh
   ```

### Then Run Remaining Scripts:
```bash
# 5. Preload application images
bash 5.0-preload-app-images.sh

# 6. Deploy full sample application
bash 5.1-deploy-app.sh

# 7. Deploy product service to cluster2
bash 6-deploy-product-to-cluster2.sh
```

---

## 🎓 What Was Learned

### Technologies
- ✅ Kubernetes fundamentals (pods, services, namespaces)
- ✅ Istio service mesh architecture
- ✅ Sidecar proxy pattern (Envoy)
- ✅ Multi-cluster communication
- ✅ Service mesh security (mTLS)
- ✅ Load balancing (MetalLB)
- ✅ Docker image management

### Troubleshooting
- ✅ IPv6 vs IPv4 network issues
- ✅ Race conditions in distributed systems
- ✅ Docker registry rate limiting
- ✅ Kubernetes resource dependencies
- ✅ Service account permissions

### Real-World Patterns
- ✅ Namespace labeling for feature enablement
- ✅ ImagePullSecrets for authentication
- ✅ Multi-cluster certificates and trust
- ✅ Graceful error handling and retries

---

## 📊 Architecture Summary

```
┌─────────────────────────────────────────────┐
│     Host Machine (Linux)                    │
│     Docker Network: 172.18.0.0/16          │
├─────────────────────────────────────────────┤
│                                             │
│  ┌───────────────────┐  ┌─────────────────┐│
│  │ Cluster1          │  │ Cluster2        ││
│  │                   │  │                 ││
│  │ Pods: 10.244/16   │  │ Pods: 10.245/16 ││
│  │ MetalLB: 255.1-100│  │ MetalLB: 255.101││
│  │                   │  │                 ││
│  │ ┌───────────────┐ │  │ ┌─────────────┐ ││
│  │ │ Istio Control │◄┼──┼─┤ Istio      │ ││
│  │ │ (Istiod)      │ │  │ │ Control    │ ││
│  │ └───────────────┘ │  │ └─────────────┘ ││
│  │ ┌───────────────┐ │  │ ┌─────────────┐ ││
│  │ │ Envoy         │ │  │ │ Envoy       │ ││
│  │ │ Gateways      │◄┼──┼─┤ Gateways   │ ││
│  │ └───────────────┘ │  │ └─────────────┘ ││
│  │ ┌───────────────┐ │  │ ┌─────────────┐ ││
│  │ │ App Pods      │ │  │ │ App Pods    │ ││
│  │ │ +Sidecar      │ │  │ │ +Sidecar    │ ││
│  │ └───────────────┘ │  │ └─────────────┘ ││
│  └───────────────────┘  └─────────────────┘│
│         ▲                      ▲            │
│         │   Shared CA Cert     │            │
│         └──────────────────────┘            │
│                                             │
└─────────────────────────────────────────────┘
```

---

## 🔐 Credentials & Access

**Docker Hub:**
- Username: abhishek1ojha
- Status: Authenticated locally
- Rate Limit: 200 pulls per 6 hours

**Kubernetes Contexts:**
```bash
kubectl config current-context          # Show current
kubectl config use-context kind-cluster1  # Switch to cluster1
kubectl config use-context kind-cluster2  # Switch to cluster2
```

**Cluster Access:**
```bash
# Cluster1
kubectl --context=kind-cluster1 get nodes
kubectl --context=kind-cluster1 get pods -A

# Cluster2  
kubectl --context=kind-cluster2 get nodes
kubectl --context=kind-cluster2 get pods -A
```

---

## 📁 Key Files

```
/home/abhsihek1ojha/workshop/kcd-delhi-2026-workshop/

Scripts:
├── 0-install-kind.sh                 ✅ Completed
├── 0-install-istioctl.sh             ✅ Completed (manual)
├── 1-cluster-setup.sh                ✅ Completed
├── 1.2-preload-images.sh             ✅ Completed
├── 2-install-metallb.sh              ✅ Completed (fixed)
├── 3-istio-cluster-setup.sh          ✅ Completed (fixed)
├── 4-istio-secrets.sh                ✅ Completed
├── 5.0-preload-app-images.sh         ⏸️  Pending
├── 5.1-deploy-app.sh                 ⏸️  Pending
├── 6-deploy-product-to-cluster2.sh   ⏸️  Pending
└── simplt-script.sh                  ⏸️  In progress (auth needed)

Configs:
├── configs/kind/
│   ├── cluster1-config.yaml
│   └── cluster2-config.yaml
├── configs/istio/
│   ├── cluster1.yaml
│   ├── cluster2.yaml
│   ├── eastwest-gateway-cluster1.yaml
│   ├── eastwest-gateway-cluster2.yaml
│   └── expose-services.yaml
└── configs/metallb/
    ├── metallb-cluster1.yaml
    └── metallb-cluster2.yaml
```

---

## ⏱️ Time Summary

```
Total Workshop Time: ~2 hours

Breakdown:
- Installation & Setup: 45 minutes
- Troubleshooting & Fixes: 45 minutes
- Learning & Documentation: 30 minutes
```

---

## 🎯 Success Criteria - Status Check

- [x] Both Kubernetes clusters created
- [x] Istio installed on both clusters
- [x] MetalLB load balancer working
- [x] Multi-cluster communication enabled
- [x] Sidecar injection configured
- [x] Docker Hub authentication working
- [ ] Sample applications deployed
- [ ] Cross-cluster traffic verified
- [ ] Istio routing policies tested

---

## 📞 Quick Reference Commands

```bash
# Check status
kubectl get nodes --context=kind-cluster1
kubectl get pods -A --context=kind-cluster1
kubectl get svc -A --context=kind-cluster1

# Check Istio
istioctl analyze --context=kind-cluster1
istioctl proxy-status --context=kind-cluster1

# View logs
kubectl logs -n istio-system deploy/istiod --context=kind-cluster1
kubectl logs -n istio-system deploy/metallb-controller --context=kind-cluster1

# Debug pods
kubectl describe pod <name> --context=kind-cluster1
kubectl logs <pod-name> --context=kind-cluster1
```

---

**Last Updated:** February 21, 2026
**Status:** Workshop Infrastructure Ready (Pending Application Deployment)
**Next Action:** Continue when ready with immediate next steps above
