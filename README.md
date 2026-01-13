# S3 Bucket: quanghung

## Overview

| Property | Value |
|----------|-------|
| **Bucket Name** | `quanghung` |
| **Environment** | dev |
| **Region** | us-east-1 |
| **Owner** | group:default/platform-team |
| **Created** | ${{ "" | now }} |

## Configuration

- **Versioning**: false
- **Encryption**: true
- **Public Access**: false

## Description

hello


## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Backstage  │────▶│   GitHub    │────▶│   ArgoCD    │────▶│  Crossplane │
│  (Created)  │     │  (This Repo)│     │   (Sync)    │     │  (Provision)│
└─────────────┘     └─────────────┘     └─────────────┘     └──────┬──────┘
                                                                    │
                                                                    ▼
                                                            ┌─────────────┐
                                                            │   AWS S3    │
                                                            │   Bucket    │
                                                            └─────────────┘
```

## Files

- `manifests/s3-claim.yaml` - Crossplane S3Bucket claim
- `catalog-info.yaml` - Backstage catalog entity
- `.github/workflows/deploy-infrastructure.yaml` - Deployment workflow

## Links

- [AWS S3 Console](https://console.aws.amazon.com/s3/buckets/quanghung)
- [ArgoCD Application](https://argocd.example.com/applications/s3-quanghung)
- [Backstage Component](http://backstage.example.com/catalog/default/component/s3-quanghung)

## Managed By

This resource is managed via GitOps:
1. Changes to this repository trigger ArgoCD sync
2. ArgoCD applies Crossplane claims to Kubernetes
3. Crossplane provisions/updates AWS resources

**Do not modify AWS resources directly!** Make changes through this repository.
