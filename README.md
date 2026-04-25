# Kubernetes Lab — Complete DevOps Setup

A production-like multi-node Kubernetes lab built from scratch on local VMs.

## What Is Inside

| Phase | What Was Built |
|---|---|
| Phase 1 | Multi-node K8s cluster using kubeadm on VirtualBox VMs |
| Phase 2 | Observability stack - Prometheus + Grafana via Helm |
| Phase 3 | Custom Helm chart with templating, probes, resource limits |
| Phase 4 | Nginx Ingress + TLS via cert-manager |

## Prerequisites

- VirtualBox 7.x
- Vagrant 2.4.9+
- 16GB RAM minimum
- Mac or Linux

## Architecture

- k8s-master  192.168.56.10 Control Plane
- k8s-worker1 192.168.56.11 Worker
- k8s-worker2 192.168.56.12 Worker

## Tools Used

- kubeadm + containerd + Calico
- Helm 3
- Prometheus + Grafana
- ingress-nginx + cert-manager

## Author

Riaz - DevOps Engineer
