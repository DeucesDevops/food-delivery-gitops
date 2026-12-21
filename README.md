# food-delivery-gitops

Everything ArgoCD deploys to the food delivery cluster (Project 2, weeks 4–10).
Nothing here is applied by hand except the two bootstrap files.

```
bootstrap/          dev.yaml (root Applications) and oci-repos.yaml: the only things you kubectl apply
platform-apps/      one ArgoCD Application per cluster add-on (Helm chart + values from platform/)
platform/<addon>/   values.yaml for each add-on, plus manifests/ that need its CRDs
applicationsets/    services-<env>: one Application per file in apps/<env>/
namespaces/food/    default-deny network policy, RabbitMQ, gp3 storage class
charts/service/     the one Helm chart every service uses
apps/dev, prod/     one values file per service: image tag, port, env, secrets, who may call it
```

## Week 4 → 5: install ArgoCD, then hand over to Git

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace
kubectl apply -n argocd -f bootstrap/oci-repos.yaml -f bootstrap/dev.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
kubectl -n argocd port-forward svc/argocd-server 8080:443     # https://localhost:8080, user admin
```

ArgoCD then installs every add-on in `platform-apps/` in sync-wave order, and every service in `apps/dev/`.
Test self-heal: `kubectl -n food scale deploy/payments --replicas=0` and watch ArgoCD put it back.

## Fill in before the first sync

Search for `REPLACE` (`grep -rn REPLACE .`). The values come from `food-delivery-infra` outputs:

| File | Value |
| --- | --- |
| `platform/aws-load-balancer-controller/values.yaml` | `vpc_id` |
| `platform/karpenter/values.yaml` | `karpenter_queue_name` |
| `platform/karpenter/manifests/nodepool.yaml` | `karpenter_node_role_name` |
| `platform/velero/values.yaml` | `velero_bucket` |
| `apps/*/orders.yaml` | the RDS secret name and `db_endpoint` |
| `apps/*/*.yaml` | the shared account ID in the image repository |
| `apps/*/gateway.yaml` | `certificate_arn` and your hostname (optional) |
| `bootstrap/*.yaml`, `applicationsets/*` | your GitHub username, if not DeucesDevops |

Create these in AWS Secrets Manager (dev account) first:

| Secret | Contents |
| --- | --- |
| `food/rabbitmq` | `{"username": "food", "password": "<long random>"}` |
| `monitoring/grafana-admin` | `{"username": "admin", "password": "<long random>"}` |
| `monitoring/alertmanager-slack` | `{"url": "https://hooks.slack.com/services/..."}` |

## Deploys

- **Dev:** `food-delivery-app` CI sets `image.tag` in `apps/dev/<service>.yaml`; ArgoCD deploys it.
- **Prod:** Actions > promote > pick a service. It opens a pull request copying dev's tag to `apps/prod/`. Merge to deploy.
  (Prod needs its own cluster and a `bootstrap/prod.yaml` pointing at `applicationsets/prod`; build that once dev works.)

## Chart versions

`platform-apps/*.yaml` use version ranges (for example `>=1.8.0`) so ArgoCD picks the newest
release when you start. After the first successful sync, replace each range with the exact version
ArgoCD installed (shown on the Application page) so upgrades only happen when you choose.

## Weekly map

| Week | What to look at |
| --- | --- |
| 4 | `charts/service`, the load balancer controller, ExternalDNS |
| 5 | `bootstrap/`, `applicationsets/`, self-heal |
| 6 | `platform/external-secrets`, `platform/kyverno/policies`, HPAs, `namespaces/food/network-policies.yaml` |
| 7 | `platform/kube-prometheus-stack` (dashboards, rules, Slack, the SLO) |
| 8 | `platform/loki`, `platform/alloy`, `platform/tempo` |
| 9 | `platform/opencost`, `platform/karpenter` (spot, consolidation) |
| 10 | `platform/velero` |

## Project 3, week 6: Crossplane

Terraform built the platform; Crossplane lets teams ask the platform for a database with a
Kubernetes object, so the same GitOps flow that deploys their app creates their database.

| File | What it is |
| --- | --- |
| `platform-apps/crossplane.yaml` | Installs Crossplane (wave 1) |
| `platform-apps/crossplane-config.yaml` | Syncs `platform/crossplane/config` (wave 2) |
| `config/providers.yaml` | AWS RDS and EC2 providers with Pod Identity, and the patch-and-transform function |
| `config/xrd.yaml` | The API: `PostgresDatabase` with `size`, `storageGB`, `databaseName` |
| `config/composition.yaml` | What it becomes in AWS: subnet group, security group, RDS instance, connection Secret |
| `examples/orders-db.yaml` | A team's request, to apply by hand |

Steps:
1. Merge the Crossplane PR in `food-delivery-infra` first and apply it (the Pod Identity role).
2. Put `vpc_id`, `private_subnet_ids` and `vpc_cidr` from its outputs into `config/composition.yaml`.
3. Merge this. Check: `kubectl get providers` shows both HEALTHY, and `kubectl get xrd` shows ESTABLISHED.
4. Apply the example, watch it become READY (about 10 minutes), read the Secret, then delete it.
5. Compare with the Backstage "add a database" template from week 5: the template opened a
   Terraform pull request; this is a Kubernetes object reconciled forever. Note which you'd offer
   a client, and why.
