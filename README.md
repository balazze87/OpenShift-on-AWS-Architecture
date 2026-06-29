# OpenShift on AWS — VPC Architecture

This repository contains the high level architecture and traffic flow of the OpenShift cluster hosted on AWS. The architecture follows a secure, highly available, and scalable design spanning 3 Availability Zones with Classic ELB routing, OpenShift Router pods, and VPC Endpoint-based S3 access.

---

## Architecture Diagram

![OpenShift on AWS — VPC Architecture](./openshift-aws-architecture.png)

---

## Architecture Summary

- Users access the OpenShift application via a Classic Router ELB deployed across 3 AZs.
- OpenShift Router pods (router-default) run on Worker Nodes and match requests using hostname/path via HAProxy.
- Application pods run in Private Subnets (Application Tier) across 3 AZs.
- Control Plane (Master nodes) runs in Private Subnets with no public IPs — accessible only via Internal API NLB.
- Outbound internet access from pods is routed through NAT Gateways (one per AZ).
- S3 access is handled privately via a VPC Endpoint (Gateway type) — no internet required.
- Openshift IPI installation Method.
---

## Infrastructure Details

| Parameter | Value |
|---|---|
| **Region** | eu-north-1 |
| **VPC CIDR** | XX (XX.0.0.0/16) |
| **Availability Zones** | 3 (AZ: eu-north-1a, eu-north-1b, eu-north-1c) |
| **OpenShift Cluster Type** | IPI (Installer Provisioned Infrastructure) |
| **Control Plane** | Master-0, Master-1, Master-2 (Private Subnets) |

---

## Components and Their Purpose

| Component | Purpose |
|---|---|
| **Router ELB (Classic ELB)** | Internet-facing load balancer deployed across 3 AZs; routes external traffic to OpenShift Router pods on NodePort 80/443. |
| **OpenShift Router Pod (router-default)** | Runs on each Worker Node; matches incoming requests to Routes using HAProxy (hostname/path). |
| **OpenShift Route** | Defines hostname/path rules for routing traffic to backend Services. |
| **Service (ClusterIP)** | Internal Kubernetes service (172.30.x.x) that load balances traffic to application pod endpoints. |
| **Endpoints (Pod IPs)** | kube-proxy / IPVS forwards traffic from Service to selected Pod. |
| **Pods (Application)** | Application workloads running in private subnets (10.128.x.x). |
| **Master Nodes (Control Plane)** | OpenShift control plane nodes — no public IPs, accessible only via Internal API NLB. |
| **External API NLB (XX-ext)** | Internet-facing NLB for external `oc/kubectl` API access on TCP 6443. |
| **Internal API NLB (XX-int)** | Internal NLB for internal API access on TCP 6443. |
| **NAT Gateway (One per AZ)** | Provides outbound internet access for pods and worker nodes in private subnets. |
| **VPC Endpoint (Gateway — S3)** | Enables private S3 access from pods without traversing the internet. |
| **Route Tables** | Per-AZ route tables controlling traffic flow within the VPC. |
| **Amazon S3** | Object storage accessed privately via VPC Endpoint. |

---

## Traffic Flows

### A. Application Access Flow (Internet → Pod)

```
User (Internet)
  → DNS
  → Router ELB (Classic ELB)
  → Router Pod (NodePort / HAProxy match)
  → Route (hostname/path)
  → Service (ClusterIP)
  → Pod (Application)
```

### B. Outbound Internet Access Flow (Pod → Internet)

```
Pod
  → Worker Node (ENI 10.x.x.x)
  → Route Table (0.0.0.0/0)
  → NAT Gateway
  → Elastic IP (XX.x.x.x)
  → Internet
```

### C. S3 Access Flow (Pod → S3 via VPC Endpoint)

```
Pod
  → Worker Node
  → Route Table (pl-XX)
  → VPC Endpoint (vpce-XX)
  → Amazon S3
```

## Key Benefits

- High availability across 3 Availability Zones.
- Secure control plane with no public IP exposure — API access via Internal NLB only.
- Private S3 access via VPC Gateway Endpoint — no internet traversal.
- HAProxy-based OpenShift Router for flexible hostname/path-based routing.
- Per-AZ NAT Gateways for resilient outbound internet access.
- IPI (Installer Provisioned Infrastructure) for automated cluster lifecycle management.
