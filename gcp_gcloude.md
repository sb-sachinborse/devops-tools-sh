# GCP SRE / Platform Engineer Command Handbook

Terminal commands to **create, inspect, modify, update, manage and troubleshoot** GCP resources.
Focus: networking and GKE, with the rest of the platform covered.

> **Read this first**
> - Practice in a **sandbox project** with a **billing budget alert** set. Many commands here create paid resources (GKE, Cloud SQL, AlloyDB, Spanner, NAT, load balancers).
> - Flags change between gcloud releases. If a command errors, run `gcloud <command> --help`. The docs are the source of truth.
> - Values in `UPPERCASE` or `my-...` are placeholders. Replace them.
> - On an inherited project, start with the **Inspect** blocks. Read first, change later.
> - Prefer Terraform for anything permanent. Use `gcloud` for learning, debugging and emergency fixes (and then back-port the change into Terraform).

## Table of Contents

0. [Setup and conventions](#0-setup-and-conventions)
1. [Compute and orchestration](#1-compute-and-orchestration)
2. [Networking](#2-networking)
3. [Observability](#3-observability)
4. [IaC and CI/CD](#4-iac-and-cicd)
5. [Security and IAM](#5-security-and-iam)
6. [Reliability and DR](#6-reliability-and-dr)
7. [Data layer](#7-data-layer)
8. [Cost / FinOps](#8-cost--finops)
9. [Troubleshooting cheat sheet](#9-troubleshooting-cheat-sheet)
10. [Cleanup](#10-cleanup)

---

## 0. Setup and conventions

### Install and authenticate

```bash
# Install gcloud: https://cloud.google.com/sdk/docs/install
gcloud version
gcloud components update

# kubectl + the auth plugin GKE needs
gcloud components install kubectl
gcloud components install gke-gcloud-auth-plugin

# Login (human)
gcloud auth login
# Login for libraries/Terraform (Application Default Credentials)
gcloud auth application-default login

gcloud auth list                      # who am I?
gcloud config list                    # what project/region am I pointing at?
```

### Variables used throughout (edit once, reuse everywhere)

```bash
export PROJECT_ID="my-sandbox-project"
export PROJECT_NUMBER="$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')"
export REGION="asia-south1"           # Mumbai
export ZONE="asia-south1-a"
export NETWORK="prod-vpc"
export SUBNET="prod-subnet-mumbai"
export CLUSTER="prod-gke"
```

### Configurations (switch between dev / staging / prod safely)

```bash
gcloud config configurations create dev
gcloud config configurations list
gcloud config configurations activate dev

gcloud config set project $PROJECT_ID
gcloud config set compute/region $REGION
gcloud config set compute/zone $ZONE
```

### Enable the APIs you need

```bash
gcloud services list --enabled
gcloud services enable \
  compute.googleapis.com container.googleapis.com run.googleapis.com \
  artifactregistry.googleapis.com cloudbuild.googleapis.com \
  iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com \
  dns.googleapis.com networkmanagement.googleapis.com servicenetworking.googleapis.com \
  monitoring.googleapis.com logging.googleapis.com secretmanager.googleapis.com \
  cloudkms.googleapis.com sqladmin.googleapis.com alloydb.googleapis.com \
  spanner.googleapis.com bigquery.googleapis.com redis.googleapis.com \
  gkebackup.googleapis.com cloudresourcemanager.googleapis.com \
  cloudbilling.googleapis.com billingbudgets.googleapis.com recommender.googleapis.com
```

### Project inspection (first-day routine)

```bash
gcloud projects describe $PROJECT_ID
gcloud projects get-iam-policy $PROJECT_ID --format=json
gcloud compute project-info describe
gcloud compute regions list
gcloud compute zones list --filter="region:$REGION"
gcloud asset search-all-resources --scope=projects/$PROJECT_ID --page-size=200   # everything in the project (needs cloudasset API)
```

### kubectl context safety (avoid running a command on prod by mistake)

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context gke_${PROJECT_ID}_${REGION}_${CLUSTER}
kubectl config set-context --current --namespace=my-namespace
```

### Useful output formatting

```bash
gcloud compute instances list --format="table(name,zone.basename(),status,networkInterfaces[0].networkIP)"
gcloud compute instances list --filter="status=RUNNING AND labels.env=prod"
gcloud compute instances list --format=json | jq '.[].name'
gcloud compute instances list --sort-by=~creationTimestamp --limit=5
```

---

## 1. Compute and orchestration

### 1.1 GKE: Autopilot vs Standard

| | Autopilot | Standard |
|---|---|---|
| Nodes | Google manages | You manage node pools |
| Billing | Per pod resource requests | Per node (VM) |
| Control | Opinionated, limited (no privileged pods, restricted DaemonSets) | Full |
| Best for | Most app workloads, small teams | Special hardware, custom node config, tight cost tuning at scale |

Default recommendation: **Autopilot** unless you need something it forbids.

#### Create: Autopilot (private, regional)

```bash
gcloud container clusters create-auto $CLUSTER \
  --region=$REGION \
  --release-channel=regular \
  --network=$NETWORK \
  --subnetwork=$SUBNET \
  --cluster-secondary-range-name=pods \
  --services-secondary-range-name=services \
  --enable-private-nodes \
  --master-ipv4-cidr=172.16.0.0/28
```

#### Create: Standard (private, regional, Workload Identity, managed Prometheus)

```bash
gcloud container clusters create $CLUSTER \
  --region=$REGION \
  --release-channel=regular \
  --network=$NETWORK \
  --subnetwork=$SUBNET \
  --enable-ip-alias \
  --cluster-secondary-range-name=pods \
  --services-secondary-range-name=services \
  --enable-private-nodes \
  --master-ipv4-cidr=172.16.0.0/28 \
  --enable-master-authorized-networks \
  --master-authorized-networks=203.0.113.10/32 \
  --workload-pool=${PROJECT_ID}.svc.id.goog \
  --machine-type=e2-standard-4 \
  --num-nodes=1 \
  --enable-autoscaling --min-nodes=1 --max-nodes=3 \
  --enable-shielded-nodes \
  --logging=SYSTEM,WORKLOAD \
  --monitoring=SYSTEM \
  --enable-managed-prometheus
```

> For regional clusters `--num-nodes`, `--min-nodes`, `--max-nodes` are **per zone**.

#### Connect

```bash
gcloud container clusters get-credentials $CLUSTER --region=$REGION --project=$PROJECT_ID
kubectl get nodes -o wide
```

Private cluster with private endpoint only (access via bastion/VPN):

```bash
gcloud container clusters get-credentials $CLUSTER --region=$REGION --internal-ip
```

#### Inspect

```bash
gcloud container clusters list
gcloud container clusters describe $CLUSTER --region=$REGION
gcloud container clusters describe $CLUSTER --region=$REGION \
  --format="value(privateClusterConfig.enablePrivateNodes,privateClusterConfig.privateEndpoint,releaseChannel.channel,currentMasterVersion)"
gcloud container node-pools list --cluster=$CLUSTER --region=$REGION
gcloud container operations list --filter="status=RUNNING"      # upgrades/creates in progress
kubectl get nodes -L cloud.google.com/gke-nodepool,topology.kubernetes.io/zone
kubectl cluster-info
kubectl get --raw='/readyz?verbose'                               # API server health
```

#### Modify cluster settings

```bash
# Authorized networks (who can reach the API server)
gcloud container clusters update $CLUSTER --region=$REGION \
  --enable-master-authorized-networks \
  --master-authorized-networks=203.0.113.10/32,198.51.100.0/24

# Enable Workload Identity on an existing cluster
gcloud container clusters update $CLUSTER --region=$REGION \
  --workload-pool=${PROJECT_ID}.svc.id.goog

# Logging/monitoring scopes
gcloud container clusters update $CLUSTER --region=$REGION \
  --logging=SYSTEM,WORKLOAD --monitoring=SYSTEM

# Managed Prometheus
gcloud container clusters update $CLUSTER --region=$REGION --enable-managed-prometheus

# Vertical Pod Autoscaler (right-sizing recommendations)
gcloud container clusters update $CLUSTER --region=$REGION --enable-vertical-pod-autoscaling

# Cost allocation by namespace/label
gcloud container clusters update $CLUSTER --region=$REGION --enable-cost-allocation

# Labels
gcloud container clusters update $CLUSTER --region=$REGION --update-labels=env=prod,team=platform
```

### 1.2 Node pool strategy (Standard clusters)

Typical layout: a small **system pool** (on-demand, tainted for system workloads), an **app pool** (on-demand, autoscaled), and optional **spot pool** for batch/stateless.

```bash
# App pool (on-demand, autoscaled, surge upgrades)
gcloud container node-pools create app-pool \
  --cluster=$CLUSTER --region=$REGION \
  --machine-type=e2-standard-4 \
  --num-nodes=1 --enable-autoscaling --min-nodes=1 --max-nodes=5 \
  --disk-type=pd-balanced --disk-size=100 \
  --node-labels=workload=app \
  --max-surge-upgrade=1 --max-unavailable-upgrade=0 \
  --enable-autorepair --enable-autoupgrade

# Spot pool (cheap, can be preempted; tainted so only tolerant pods land here)
gcloud container node-pools create spot-pool \
  --cluster=$CLUSTER --region=$REGION \
  --machine-type=e2-standard-4 --spot \
  --num-nodes=0 --enable-autoscaling --min-nodes=0 --max-nodes=10 \
  --node-taints=cloud.google.com/gke-spot=true:NoSchedule \
  --node-labels=workload=batch

# Dedicated pool via taint (pods need matching toleration + nodeSelector)
gcloud container node-pools create gpu-or-special-pool \
  --cluster=$CLUSTER --region=$REGION \
  --machine-type=n2-standard-8 --num-nodes=1 \
  --node-taints=dedicated=special:NoSchedule \
  --node-labels=dedicated=special
```

Modify and manage:

```bash
gcloud container node-pools describe app-pool --cluster=$CLUSTER --region=$REGION

# Change autoscaling bounds
gcloud container node-pools update app-pool --cluster=$CLUSTER --region=$REGION \
  --enable-autoscaling --min-nodes=2 --max-nodes=8

# Manual resize (autoscaling off)
gcloud container clusters resize $CLUSTER --node-pool=app-pool --region=$REGION --num-nodes=3

# Change surge settings
gcloud container node-pools update app-pool --cluster=$CLUSTER --region=$REGION \
  --max-surge-upgrade=2 --max-unavailable-upgrade=0

# Change labels / taints (rolls the nodes)
gcloud container node-pools update app-pool --cluster=$CLUSTER --region=$REGION \
  --node-labels=workload=app,tier=web

# Delete
gcloud container node-pools delete spot-pool --cluster=$CLUSTER --region=$REGION
```

Drain and cordon (Kubernetes side) before maintenance:

```bash
kubectl cordon NODE_NAME
kubectl drain NODE_NAME --ignore-daemonsets --delete-emptydir-data --grace-period=60
kubectl uncordon NODE_NAME
```

### 1.3 Autoscaling (all layers)

| Layer | Tool | Command / object |
|---|---|---|
| Pods (count) | HPA | `kubectl autoscale` or HPA YAML |
| Pods (size) | VPA | `VerticalPodAutoscaler` object |
| Nodes | Cluster Autoscaler / Node auto-provisioning | node pool flags above |

```bash
# HPA
kubectl autoscale deployment web --cpu-percent=60 --min=2 --max=20
kubectl get hpa
kubectl describe hpa web

# Node auto-provisioning (Standard): let GKE create pools automatically
gcloud container clusters update $CLUSTER --region=$REGION \
  --enable-autoprovisioning \
  --min-cpu=1 --max-cpu=100 --min-memory=1 --max-memory=400

# Autoscaling profile: more aggressive scale-down to save cost
gcloud container clusters update $CLUSTER --region=$REGION \
  --autoscaling-profile=optimize-utilization
```

HPA on custom or Prometheus metrics needs the custom metrics adapter. Start with CPU/memory.

PodDisruptionBudget, which protects availability during node upgrades and drains:

```bash
kubectl create poddisruptionbudget web-pdb --selector=app=web --min-available=1
kubectl get pdb
```

### 1.4 Upgrades

```bash
# What versions are available in each channel?
gcloud container get-server-config --region=$REGION \
  --format="yaml(channels)"

# Current versions
gcloud container clusters describe $CLUSTER --region=$REGION \
  --format="value(currentMasterVersion,currentNodeVersion)"

# Upgrade control plane first
gcloud container clusters upgrade $CLUSTER --region=$REGION \
  --master --cluster-version=1.31.4-gke.1000        # use a version from get-server-config

# Then node pools, one at a time
gcloud container clusters upgrade $CLUSTER --region=$REGION \
  --node-pool=app-pool

# Watch / list / cancel
gcloud container operations list --filter="operationType=UPGRADE_NODES"
gcloud container operations describe OPERATION_ID --region=$REGION
gcloud container operations cancel OPERATION_ID --region=$REGION

# Roll back a node pool upgrade
gcloud container node-pools rollback app-pool --cluster=$CLUSTER --region=$REGION

# Maintenance window (e.g. Sat+Sun 02:00-08:00 UTC)
gcloud container clusters update $CLUSTER --region=$REGION \
  --maintenance-window-start=2026-12-05T02:00:00Z \
  --maintenance-window-end=2026-12-05T08:00:00Z \
  --maintenance-window-recurrence="FREQ=WEEKLY;BYDAY=SA,SU"

# Maintenance exclusion (e.g. freeze during a sale/launch)
gcloud container clusters update $CLUSTER --region=$REGION \
  --add-maintenance-exclusion-name=launch-freeze \
  --add-maintenance-exclusion-start=2026-12-20T00:00:00Z \
  --add-maintenance-exclusion-end=2026-12-31T00:00:00Z \
  --add-maintenance-exclusion-scope=no_minor_or_node_upgrades

gcloud container clusters update $CLUSTER --region=$REGION \
  --remove-maintenance-exclusion=launch-freeze

# Switch release channel
gcloud container clusters update $CLUSTER --region=$REGION --release-channel=stable
```

Upgrade checklist: check deprecated API usage first (`kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis`), confirm PDBs exist, upgrade lower environment first, upgrade during a window.

### 1.5 Cloud Run

```bash
# Deploy (first time and every update)
gcloud run deploy my-svc \
  --image=${REGION}-docker.pkg.dev/${PROJECT_ID}/my-repo/my-app:1.0.0 \
  --region=$REGION \
  --no-allow-unauthenticated \
  --min-instances=1 --max-instances=20 \
  --concurrency=80 \
  --cpu=1 --memory=512Mi \
  --timeout=60 \
  --set-env-vars=ENV=prod,LOG_LEVEL=info \
  --set-secrets=DB_PASSWORD=db-password:latest \
  --service-account=run-sa@${PROJECT_ID}.iam.gserviceaccount.com

# Public service
gcloud run services add-iam-policy-binding my-svc --region=$REGION \
  --member=allUsers --role=roles/run.invoker

# Private egress through your VPC (Direct VPC egress)
gcloud run deploy my-svc --region=$REGION --image=IMAGE \
  --network=$NETWORK --subnet=$SUBNET --vpc-egress=private-ranges-only

# Inspect
gcloud run services list
gcloud run services describe my-svc --region=$REGION
gcloud run revisions list --service=my-svc --region=$REGION
gcloud run services logs read my-svc --region=$REGION --limit=50

# Modify without redeploying an image
gcloud run services update my-svc --region=$REGION \
  --min-instances=2 --update-env-vars=LOG_LEVEL=debug

# Canary / traffic splitting
gcloud run deploy my-svc --image=IMAGE:2.0.0 --region=$REGION --no-traffic --tag=canary
gcloud run services update-traffic my-svc --region=$REGION --to-tags=canary=10
gcloud run services update-traffic my-svc --region=$REGION --to-latest        # promote
gcloud run services update-traffic my-svc --region=$REGION --to-revisions=my-svc-00005-abc=100   # rollback

# Jobs
gcloud run jobs create nightly --image=IMAGE --region=$REGION --tasks=1 --max-retries=2
gcloud run jobs execute nightly --region=$REGION --wait

# Delete
gcloud run services delete my-svc --region=$REGION
```

### 1.6 GCE Managed Instance Groups (MIG)

```bash
# Health check (also used by load balancer)
gcloud compute health-checks create http web-hc \
  --port=8080 --request-path=/healthz \
  --check-interval=10s --timeout=5s --healthy-threshold=2 --unhealthy-threshold=3

# Instance template (private VM, no external IP)
gcloud compute instance-templates create web-tpl-v1 \
  --machine-type=e2-standard-2 \
  --image-family=debian-12 --image-project=debian-cloud \
  --network=$NETWORK --subnet=$SUBNET --region=$REGION --no-address \
  --tags=web \
  --service-account=web-sa@${PROJECT_ID}.iam.gserviceaccount.com --scopes=cloud-platform \
  --metadata-from-file=startup-script=startup.sh \
  --shielded-secure-boot

# Regional MIG (spread across zones)
gcloud compute instance-groups managed create web-mig \
  --region=$REGION --template=web-tpl-v1 --size=3 \
  --health-check=web-hc --initial-delay=120

gcloud compute instance-groups set-named-ports web-mig --region=$REGION --named-ports=http:8080

# Autoscaling
gcloud compute instance-groups managed set-autoscaling web-mig --region=$REGION \
  --min-num-replicas=3 --max-num-replicas=15 \
  --target-cpu-utilization=0.6 --cool-down-period=90

# Autohealing (change health check later)
gcloud compute instance-groups managed update web-mig --region=$REGION \
  --health-check=web-hc --initial-delay=120

# Inspect
gcloud compute instance-groups managed list
gcloud compute instance-groups managed describe web-mig --region=$REGION
gcloud compute instance-groups managed list-instances web-mig --region=$REGION
gcloud compute instance-groups managed wait-until web-mig --region=$REGION --stable

# Rolling update to a new template (zero downtime)
gcloud compute instance-templates create web-tpl-v2 ...   # same flags, new image/script
gcloud compute instance-groups managed rolling-action start-update web-mig \
  --region=$REGION --version=template=web-tpl-v2 \
  --max-surge=3 --max-unavailable=0

# Canary: 2 versions side by side
gcloud compute instance-groups managed rolling-action start-update web-mig \
  --region=$REGION \
  --version=template=web-tpl-v1 \
  --canary-version=template=web-tpl-v2,target-size=10%

# Restart / replace VMs
gcloud compute instance-groups managed rolling-action restart web-mig --region=$REGION
gcloud compute instance-groups managed rolling-action replace web-mig --region=$REGION

# Recreate one bad instance
gcloud compute instance-groups managed recreate-instances web-mig --region=$REGION \
  --instances=web-mig-abcd

# Delete
gcloud compute instance-groups managed delete web-mig --region=$REGION
```

### 1.7 Single VM operations (Compute Engine)

```bash
gcloud compute instances create vm1 --zone=$ZONE --machine-type=e2-medium \
  --network=$NETWORK --subnet=$SUBNET --no-address --tags=ssh-iap

gcloud compute instances list
gcloud compute instances describe vm1 --zone=$ZONE
gcloud compute instances stop vm1 --zone=$ZONE
gcloud compute instances start vm1 --zone=$ZONE
gcloud compute instances reset vm1 --zone=$ZONE

# Resize (must be stopped)
gcloud compute instances set-machine-type vm1 --zone=$ZONE --machine-type=e2-standard-4

# Add disk / labels / tags / metadata
gcloud compute disks create data1 --size=200GB --type=pd-balanced --zone=$ZONE
gcloud compute instances attach-disk vm1 --disk=data1 --zone=$ZONE
gcloud compute instances add-labels vm1 --zone=$ZONE --labels=env=prod,owner=sre
gcloud compute instances add-tags vm1 --zone=$ZONE --tags=web
gcloud compute instances add-metadata vm1 --zone=$ZONE --metadata=foo=bar

# Resize disk (then grow filesystem inside the VM: sudo resize2fs /dev/sdb or xfs_growfs)
gcloud compute disks resize data1 --size=500GB --zone=$ZONE

# SSH with no public IP: Identity-Aware Proxy tunnel
gcloud compute ssh vm1 --zone=$ZONE --tunnel-through-iap
gcloud compute scp ./file.txt vm1:~ --zone=$ZONE --tunnel-through-iap

# Serial console output (when SSH/boot is broken)
gcloud compute instances get-serial-port-output vm1 --zone=$ZONE
gcloud compute instances tail-serial-port-output vm1 --zone=$ZONE

gcloud compute instances delete vm1 --zone=$ZONE
```

---

## 2. Networking

> GCP VPCs are **global**, subnets are **regional**. Firewall rules are **stateful** and per-VPC. Default: all ingress denied, all egress allowed.

### 2.1 VPC and subnet design

```bash
# Custom-mode VPC (never use auto-mode in production)
gcloud compute networks create $NETWORK \
  --subnet-mode=custom --bgp-routing-mode=global

# Subnet with secondary ranges for GKE pods/services, Private Google Access, flow logs
gcloud compute networks subnets create $SUBNET \
  --network=$NETWORK --region=$REGION \
  --range=10.0.0.0/20 \
  --secondary-range=pods=10.4.0.0/14,services=10.8.0.0/20 \
  --enable-private-ip-google-access \
  --enable-flow-logs --logging-flow-sampling=0.5 \
  --logging-aggregation-interval=interval-5-sec

# Inspect
gcloud compute networks list
gcloud compute networks describe $NETWORK
gcloud compute networks subnets list --network=$NETWORK
gcloud compute networks subnets describe $SUBNET --region=$REGION
gcloud compute networks subnets list-usable          # subnets you can use (incl. Shared VPC)

# Modify
gcloud compute networks subnets expand-ip-range $SUBNET --region=$REGION --prefix-length=19   # can only grow
gcloud compute networks subnets update $SUBNET --region=$REGION \
  --add-secondary-ranges=extra-pods=10.16.0.0/16
gcloud compute networks subnets update $SUBNET --region=$REGION --enable-private-ip-google-access
gcloud compute networks subnets update $SUBNET --region=$REGION \
  --enable-flow-logs --logging-flow-sampling=1.0

# Reserve static IPs
gcloud compute addresses create lb-ip --global --ip-version=IPV4        # external, global (for LB)
gcloud compute addresses create nat-ip-1 --region=$REGION               # external, regional (for NAT)
gcloud compute addresses create internal-ip --region=$REGION --subnet=$SUBNET --addresses=10.0.0.50
gcloud compute addresses list

# Delete
gcloud compute networks subnets delete $SUBNET --region=$REGION
gcloud compute networks delete $NETWORK
```

Planning tips: size pod ranges generously (a `/14` supports many nodes), never overlap with on-prem or peered VPCs, and keep a spare `/16` reserved for growth.

### 2.2 Firewall rules

```bash
# Allow SSH only from IAP (no public SSH)
gcloud compute firewall-rules create allow-iap-ssh \
  --network=$NETWORK --direction=INGRESS --action=ALLOW \
  --rules=tcp:22 --source-ranges=35.235.240.0/20 --target-tags=ssh-iap \
  --priority=1000

# Allow Google health checks (required for load balancer backends)
gcloud compute firewall-rules create allow-gfe-health-checks \
  --network=$NETWORK --direction=INGRESS --action=ALLOW \
  --rules=tcp:8080,tcp:80,tcp:443 \
  --source-ranges=130.211.0.0/22,35.191.0.0/16 --target-tags=web

# Internal traffic between tagged tiers (prefer service accounts over tags in prod)
gcloud compute firewall-rules create allow-web-to-db \
  --network=$NETWORK --direction=INGRESS --action=ALLOW --rules=tcp:5432 \
  --source-service-accounts=web-sa@${PROJECT_ID}.iam.gserviceaccount.com \
  --target-service-accounts=db-sa@${PROJECT_ID}.iam.gserviceaccount.com

# Explicit deny with higher priority (lower number wins)
gcloud compute firewall-rules create deny-all-egress-to-internet \
  --network=$NETWORK --direction=EGRESS --action=DENY --rules=all \
  --destination-ranges=0.0.0.0/0 --priority=65000

# Inspect
gcloud compute firewall-rules list --sort-by=priority \
  --format="table(name,network.basename(),direction,priority,sourceRanges.list():label=SRC,allowed[].map().firewall_rule().list():label=ALLOW,targetTags.list())"
gcloud compute firewall-rules describe allow-iap-ssh

# Modify
gcloud compute firewall-rules update allow-web-to-db --source-ranges=10.0.0.0/20 --rules=tcp:5432,tcp:6432
gcloud compute firewall-rules update allow-iap-ssh --disabled        # disable without deleting (safe test)
gcloud compute firewall-rules update allow-iap-ssh --no-disabled
gcloud compute firewall-rules update allow-iap-ssh --enable-logging --logging-metadata=include-all

# Delete
gcloud compute firewall-rules delete allow-iap-ssh
```

Network firewall policies (hierarchical, org/folder level):

```bash
gcloud compute network-firewall-policies list --global
gcloud compute network-firewall-policies describe POLICY --global
gcloud compute network-firewall-policies rules list POLICY --global
```

### 2.3 Routes

```bash
gcloud compute routes list --filter="network:$NETWORK" \
  --format="table(name,destRange,nextHopGateway,nextHopInstance,nextHopPeering,nextHopVpnTunnel,priority)"
gcloud compute routes describe ROUTE_NAME

# Custom static route (e.g. send traffic via an NVA/proxy VM)
gcloud compute routes create via-nva \
  --network=$NETWORK --destination-range=192.168.50.0/24 \
  --next-hop-instance=nva-vm --next-hop-instance-zone=$ZONE --priority=900

# Default internet route (only needed if deleted)
gcloud compute routes create default-internet \
  --network=$NETWORK --destination-range=0.0.0.0/0 \
  --next-hop-gateway=default-internet-gateway

gcloud compute routes delete via-nva
```

Effective routes for a specific VM (shows what the VM actually sees):

```bash
gcloud compute networks get-effective-firewalls $NETWORK
gcloud compute instances network-interfaces get-effective-firewalls vm1 --zone=$ZONE --network-interface=nic0
```

### 2.4 Cloud Router and Cloud NAT

Private VMs/pods with no external IP need Cloud NAT to reach the internet.

```bash
gcloud compute routers create nat-router --network=$NETWORK --region=$REGION

# Simple NAT with auto-allocated IPs
gcloud compute routers nats create nat-config \
  --router=nat-router --region=$REGION \
  --auto-allocate-nat-external-ips \
  --nat-all-subnet-ip-ranges \
  --enable-logging --log-filter=ERRORS_ONLY

# NAT with static IPs (so partners can allowlist you), dynamic port allocation
gcloud compute routers nats create nat-static \
  --router=nat-router --region=$REGION \
  --nat-external-ip-pool=nat-ip-1 \
  --nat-all-subnet-ip-ranges \
  --enable-dynamic-port-allocation \
  --min-ports-per-vm=128 --max-ports-per-vm=4096

# Inspect
gcloud compute routers list
gcloud compute routers describe nat-router --region=$REGION
gcloud compute routers nats list --router=nat-router --region=$REGION
gcloud compute routers get-nat-mapping-info nat-router --region=$REGION
gcloud compute routers get-status nat-router --region=$REGION

# Modify (fix port exhaustion: look for OUT_OF_RESOURCES / dropped connections in NAT logs)
gcloud compute routers nats update nat-config \
  --router=nat-router --region=$REGION \
  --min-ports-per-vm=256 --enable-dynamic-port-allocation --max-ports-per-vm=8192
gcloud compute routers nats update nat-config --router=nat-router --region=$REGION --enable-logging --log-filter=ALL

gcloud compute routers nats delete nat-config --router=nat-router --region=$REGION
```

### 2.5 Shared VPC

Host project owns the network, service projects use its subnets.

```bash
# Run as Shared VPC Admin at org/folder level
gcloud compute shared-vpc enable HOST_PROJECT_ID
gcloud compute shared-vpc associated-projects add SERVICE_PROJECT_ID --host-project=HOST_PROJECT_ID

# Inspect
gcloud compute shared-vpc get-host-project SERVICE_PROJECT_ID
gcloud compute shared-vpc list-associated-resources HOST_PROJECT_ID

# Grant subnet-level access to a team/service account (principle of least privilege)
gcloud compute networks subnets add-iam-policy-binding $SUBNET \
  --region=$REGION --project=HOST_PROJECT_ID \
  --member="group:team-a@example.com" --role="roles/compute.networkUser"

# GKE in service project also needs these on the host project:
#   service-SERVICE_PROJECT_NUMBER@container-engine-robot.iam.gserviceaccount.com -> roles/container.hostServiceAgentUser
#   SERVICE_PROJECT_NUMBER@cloudservices.gserviceaccount.com                      -> roles/compute.networkUser (on subnet)
gcloud projects add-iam-policy-binding HOST_PROJECT_ID \
  --member="serviceAccount:service-SERVICE_PROJECT_NUMBER@container-engine-robot.iam.gserviceaccount.com" \
  --role="roles/container.hostServiceAgentUser"

# Remove
gcloud compute shared-vpc associated-projects remove SERVICE_PROJECT_ID --host-project=HOST_PROJECT_ID
gcloud compute shared-vpc disable HOST_PROJECT_ID
```

### 2.6 VPC Peering and Private Services Access

```bash
# Peering (non-transitive; must be created from BOTH sides)
gcloud compute networks peerings create a-to-b \
  --network=vpc-a --peer-network=vpc-b --peer-project=PROJECT_B \
  --export-custom-routes --import-custom-routes
gcloud compute networks peerings create b-to-a \
  --network=vpc-b --peer-network=vpc-a --peer-project=PROJECT_A \
  --export-custom-routes --import-custom-routes

gcloud compute networks peerings list
gcloud compute networks peerings update a-to-b --network=vpc-a --import-custom-routes
gcloud compute networks peerings delete a-to-b --network=vpc-a

# Private Services Access (Cloud SQL private IP, Memorystore, AlloyDB use this)
gcloud compute addresses create google-managed-services-range \
  --global --purpose=VPC_PEERING --prefix-length=16 --network=$NETWORK
gcloud services vpc-peerings connect \
  --service=servicenetworking.googleapis.com \
  --ranges=google-managed-services-range --network=$NETWORK
gcloud services vpc-peerings list --network=$NETWORK
```

Running out of Private Services Access range is a classic Cloud SQL/AlloyDB creation failure. Allocate a larger range or add another one with `--ranges=range1,range2`.

### 2.7 Private Service Connect (PSC)

**A. Endpoint to Google APIs (keep API traffic private, one IP in your VPC):**

```bash
gcloud compute addresses create psc-google-apis-ip \
  --global --purpose=PRIVATE_SERVICE_CONNECT \
  --addresses=10.10.0.5 --network=$NETWORK

gcloud compute forwarding-rules create pscgoogleapis \
  --global --network=$NETWORK \
  --address=psc-google-apis-ip \
  --target-google-apis-bundle=all-apis

gcloud compute forwarding-rules list --global --filter="name=pscgoogleapis"
```

**B. Publish your own service (producer side):**

```bash
gcloud compute networks subnets create psc-nat-subnet \
  --network=$NETWORK --region=$REGION --range=10.99.0.0/24 --purpose=PRIVATE_SERVICE_CONNECT

gcloud compute service-attachments create my-service-attachment \
  --region=$REGION \
  --producer-forwarding-rule=my-internal-lb-rule \
  --connection-preference=ACCEPT_MANUAL \
  --consumer-accept-list=CONSUMER_PROJECT_ID=10 \
  --nat-subnets=psc-nat-subnet

gcloud compute service-attachments describe my-service-attachment --region=$REGION
gcloud compute service-attachments update my-service-attachment --region=$REGION \
  --consumer-accept-list=CONSUMER_PROJECT_ID=10,OTHER_PROJECT=5
```

**C. Consume a published service (consumer side):**

```bash
gcloud compute addresses create psc-consumer-ip --region=$REGION --subnet=$SUBNET
gcloud compute forwarding-rules create psc-consumer-endpoint \
  --region=$REGION --network=$NETWORK --address=psc-consumer-ip \
  --target-service-attachment=projects/PRODUCER_PROJECT/regions/$REGION/serviceAttachments/my-service-attachment
gcloud compute forwarding-rules describe psc-consumer-endpoint --region=$REGION \
  --format="value(pscConnectionStatus)"        # ACCEPTED / PENDING / REJECTED
```

### 2.8 Load balancer selection

| Need | Use |
|---|---|
| HTTP(S), global, CDN, WAF | **Global external Application LB** (`EXTERNAL_MANAGED`) |
| HTTP(S), single region, cheaper | Regional external Application LB |
| Internal HTTP(S) microservices | Regional internal Application LB |
| TCP/UDP, preserve client IP, any port | External passthrough Network LB |
| TCP with TLS offload / global TCP | External proxy Network LB |
| Internal TCP/UDP | Internal passthrough Network LB |
| On GKE | `Ingress` / **Gateway API** creates the above for you |

**Global external Application LB for a MIG backend (build it piece by piece):**

```bash
# 1. Backend service (references health check + instance group)
gcloud compute backend-services create web-backend \
  --global --load-balancing-scheme=EXTERNAL_MANAGED \
  --protocol=HTTP --port-name=http --health-checks=web-hc \
  --enable-logging --logging-sample-rate=1.0 \
  --connection-draining-timeout=60

gcloud compute backend-services add-backend web-backend --global \
  --instance-group=web-mig --instance-group-region=$REGION \
  --balancing-mode=UTILIZATION --max-utilization=0.8

# 2. URL map -> proxy -> forwarding rule
gcloud compute url-maps create web-map --default-service=web-backend

# HTTPS with Google-managed cert
gcloud compute ssl-certificates create web-cert --domains=app.example.com --global
gcloud compute target-https-proxies create web-https-proxy \
  --url-map=web-map --ssl-certificates=web-cert
gcloud compute forwarding-rules create web-https-fr \
  --global --load-balancing-scheme=EXTERNAL_MANAGED --network-tier=PREMIUM \
  --address=lb-ip --target-https-proxy=web-https-proxy --ports=443

# HTTP -> HTTPS redirect: create a second URL map with a redirect, then an http proxy + forwarding rule on :80

# 3. Cloud Armor (WAF / rate limiting)
gcloud compute security-policies create web-waf --description="edge protection"
gcloud compute security-policies rules create 1000 --security-policy=web-waf \
  --src-ip-ranges=198.51.100.0/24 --action=deny-403
gcloud compute security-policies rules create 2000 --security-policy=web-waf \
  --expression="evaluatePreconfiguredWaf('sqli-v33-stable')" --action=deny-403
gcloud compute backend-services update web-backend --global --security-policy=web-waf

# Inspect / debug
gcloud compute url-maps list
gcloud compute backend-services get-health web-backend --global       # THE command for 502/503
gcloud compute backend-services describe web-backend --global
gcloud compute forwarding-rules list --global
gcloud compute target-https-proxies list
gcloud compute ssl-certificates describe web-cert --global \
  --format="value(managed.status,managed.domainStatus)"             # ACTIVE or PROVISIONING

# Modify
gcloud compute backend-services update web-backend --global --timeout=60 --session-affinity=CLIENT_IP
gcloud compute health-checks update http web-hc --request-path=/ready --port=8080
gcloud compute url-maps add-path-matcher web-map --path-matcher-name=api \
  --default-service=api-backend --path-rules="/api/*=api-backend"
```

**Internal passthrough Network LB:**

```bash
gcloud compute backend-services create internal-be --region=$REGION \
  --load-balancing-scheme=INTERNAL --protocol=TCP --health-checks=tcp-hc --health-checks-region=$REGION
gcloud compute backend-services add-backend internal-be --region=$REGION \
  --instance-group=web-mig --instance-group-region=$REGION
gcloud compute forwarding-rules create internal-fr --region=$REGION \
  --load-balancing-scheme=INTERNAL --network=$NETWORK --subnet=$SUBNET \
  --ip-protocol=TCP --ports=5432 --backend-service=internal-be
```

**GKE Ingress with proper health check (BackendConfig):**

```yaml
apiVersion: cloud.google.com/v1
kind: BackendConfig
metadata:
  name: web-bc
spec:
  healthCheck:
    type: HTTP
    requestPath: /healthz
    port: 8080
  timeoutSec: 30
  connectionDraining:
    drainingTimeoutSec: 60
---
apiVersion: v1
kind: Service
metadata:
  name: web
  annotations:
    cloud.google.com/neg: '{"ingress": true}'
    cloud.google.com/backend-config: '{"default": "web-bc"}'
spec:
  type: ClusterIP
  selector: { app: web }
  ports: [{ port: 80, targetPort: 8080 }]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    kubernetes.io/ingress.global-static-ip-name: lb-ip
    networking.gke.io/managed-certificates: web-cert
spec:
  defaultBackend:
    service: { name: web, port: { number: 80 } }
```

```bash
kubectl apply -f ingress.yaml
kubectl get ingress web -w
kubectl describe ingress web          # look at annotations ingress.kubernetes.io/backends for HEALTHY/UNHEALTHY
```

Gateway API (the modern replacement for Ingress):

```bash
kubectl get gatewayclass
# Common classes: gke-l7-global-external-managed, gke-l7-regional-external-managed, gke-l7-rilb
kubectl get gateway,httproute -A
kubectl describe gateway my-gateway
```

### 2.9 Hybrid connectivity (HA VPN, Interconnect)

```bash
# --- HA VPN to on-prem ---
gcloud compute routers create vpn-router --network=$NETWORK --region=$REGION --asn=65001
gcloud compute vpn-gateways create ha-vpn-gw --network=$NETWORK --region=$REGION
gcloud compute external-vpn-gateways create onprem-gw --interfaces=0=203.0.113.1,1=203.0.113.2

gcloud compute vpn-tunnels create tunnel-0 --region=$REGION \
  --vpn-gateway=ha-vpn-gw --vpn-gateway-region=$REGION --interface=0 \
  --peer-external-gateway=onprem-gw --peer-external-gateway-interface=0 \
  --ike-version=2 --shared-secret="CHANGE_ME" --router=vpn-router
gcloud compute vpn-tunnels create tunnel-1 --region=$REGION \
  --vpn-gateway=ha-vpn-gw --vpn-gateway-region=$REGION --interface=1 \
  --peer-external-gateway=onprem-gw --peer-external-gateway-interface=1 \
  --ike-version=2 --shared-secret="CHANGE_ME" --router=vpn-router

# BGP sessions
gcloud compute routers add-interface vpn-router --region=$REGION \
  --interface-name=if-0 --vpn-tunnel=tunnel-0 --ip-address=169.254.0.1 --mask-length=30
gcloud compute routers add-bgp-peer vpn-router --region=$REGION \
  --peer-name=bgp-0 --interface=if-0 --peer-ip-address=169.254.0.2 --peer-asn=65002

# Inspect
gcloud compute vpn-tunnels list
gcloud compute vpn-tunnels describe tunnel-0 --region=$REGION --format="value(status,detailedStatus)"
gcloud compute routers get-status vpn-router --region=$REGION        # BGP state + learned routes
gcloud compute routers get-status vpn-router --region=$REGION --format="yaml(result.bgpPeerStatus)"

# Advertise custom ranges (e.g. PSC/PSA ranges) to on-prem
gcloud compute routers update vpn-router --region=$REGION \
  --advertisement-mode=custom --set-advertisement-groups=all_subnets \
  --set-advertisement-ranges=10.99.0.0/24

# --- Interconnect (inspect side; provisioning involves a provider/colo) ---
gcloud compute interconnects list
gcloud compute interconnects attachments list
gcloud compute interconnects attachments describe ATTACHMENT --region=$REGION \
  --format="value(state,operationalStatus)"
```

### 2.10 Cloud DNS

```bash
# Private zone for internal names
gcloud dns managed-zones create internal-zone \
  --dns-name="corp.internal." --visibility=private \
  --networks=$NETWORK --description="Internal service names"

gcloud dns record-sets create db.corp.internal. --zone=internal-zone \
  --type=A --ttl=300 --rrdatas=10.0.0.50
gcloud dns record-sets update db.corp.internal. --zone=internal-zone \
  --type=A --ttl=300 --rrdatas=10.0.0.51
gcloud dns record-sets list --zone=internal-zone
gcloud dns record-sets delete db.corp.internal. --zone=internal-zone --type=A

# Forward queries for on-prem domain to on-prem DNS
gcloud dns managed-zones create onprem-fwd \
  --dns-name="onprem.example.com." --visibility=private --networks=$NETWORK \
  --forwarding-targets=192.168.1.10,192.168.1.11 --description="Forward to on-prem"

# Allow on-prem to resolve GCP private zones (inbound forwarding)
gcloud dns policies create inbound-policy \
  --networks=$NETWORK --enable-inbound-forwarding --description="Inbound DNS"

# Inspect
gcloud dns managed-zones list
gcloud dns policies list
```

### 2.11 Network troubleshooting toolkit

**Connectivity Tests (learn this first. It tells you which rule/route blocks you):**

```bash
gcloud network-management connectivity-tests create vm-to-db \
  --source-instance=projects/$PROJECT_ID/zones/$ZONE/instances/vm1 \
  --destination-ip-address=10.0.0.50 --destination-port=5432 --protocol=TCP

gcloud network-management connectivity-tests describe vm-to-db \
  --format="yaml(reachabilityDetails.result,reachabilityDetails.traces)"
gcloud network-management connectivity-tests rerun vm-to-db
gcloud network-management connectivity-tests list
gcloud network-management connectivity-tests delete vm-to-db

# Pod -> something: use the node's VM as the source or test with kubectl debug below
```

**Logs (Firewall rule logging and VPC flow logs must be enabled first):**

```bash
# Denied by firewall
gcloud logging read 'logName:"compute.googleapis.com%2Ffirewall" AND jsonPayload.disposition="DENIED"' \
  --limit=20 --freshness=1h --format="table(timestamp,jsonPayload.connection.src_ip,jsonPayload.connection.dest_ip,jsonPayload.connection.dest_port,jsonPayload.rule_details.reference)"

# Flow logs for one destination
gcloud logging read 'logName:"compute.googleapis.com%2Fvpc_flows" AND jsonPayload.connection.dest_ip="10.0.0.50"' \
  --limit=20 --freshness=30m

# Cloud NAT drops
gcloud logging read 'resource.type="nat_gateway" AND jsonPayload.allocation_status="DROPPED"' --limit=20 --freshness=1h

# Load balancer errors
gcloud logging read 'resource.type="http_load_balancer" AND httpRequest.status>=500' \
  --limit=20 --freshness=1h --format="table(timestamp,httpRequest.status,jsonPayload.statusDetails,httpRequest.requestUrl)"
```

**From inside a VM:**

```bash
curl -v http://10.0.0.50:8080/healthz
curl -sv https://app.example.com -o /dev/null
nc -zv 10.0.0.50 5432
nslookup db.corp.internal
dig +short app.example.com
dig @169.254.169.254 db.corp.internal          # query the metadata DNS server directly
traceroute -n 10.0.0.50
mtr -rwn 10.0.0.50
ip route; ip addr
sudo tcpdump -i any -nn host 10.0.0.50 and port 5432
curl -H "Metadata-Flavor: Google" http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email
```

**From inside a cluster (ephemeral debug pods):**

```bash
kubectl run netshoot --rm -it --image=nicolaka/netshoot --restart=Never -- bash
# inside: curl, dig, nslookup, nc, traceroute, tcpdump

kubectl debug node/NODE_NAME -it --image=nicolaka/netshoot
kubectl exec -it POD -- nslookup kubernetes.default
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
```

**Network Intelligence Center extras:**

```bash
gcloud recommender insights list --insight-type=google.compute.firewall.Insight \
  --project=$PROJECT_ID --location=global        # unused / shadowed firewall rules
```

---

## 3. Observability

### 3.1 Logging

```bash
# Read logs (the single most useful command)
gcloud logging read 'resource.type="k8s_container" AND resource.labels.cluster_name="'$CLUSTER'" AND severity>=ERROR' \
  --limit=50 --freshness=1h --format=json

gcloud logging read 'resource.type="k8s_container" AND resource.labels.namespace_name="prod" AND textPayload:"timeout"' \
  --limit=20 --freshness=30m

# Cloud Run
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="my-svc" AND severity>=ERROR' --limit=20

# Who changed what (Admin Activity audit log)
gcloud logging read 'logName:"cloudaudit.googleapis.com%2Factivity" AND protoPayload.methodName:"compute.firewalls"' \
  --limit=10 --freshness=7d \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName,protoPayload.resourceName)"

# Live tail
gcloud beta logging tail 'resource.type="k8s_container" AND severity>=WARNING'
```

**Logging cost control (usually the biggest observability bill):**

```bash
# See where volume comes from
gcloud logging sinks list
gcloud logging buckets list
gcloud logging sinks describe _Default

# Exclude noisy logs from the _Default sink (health checks, debug)
gcloud logging sinks update _Default \
  --add-exclusion=name=exclude-healthchecks,filter='resource.type="http_load_balancer" AND httpRequest.requestUrl:"/healthz"'
gcloud logging sinks update _Default \
  --add-exclusion=name=exclude-debug,filter='severity<=DEBUG'
gcloud logging sinks update _Default --remove-exclusions=exclude-debug

# Shorten retention (default 30 days)
gcloud logging buckets update _Default --location=global --retention-days=14

# Route high-volume/audit logs cheaply to Cloud Storage or BigQuery
gcloud storage buckets create gs://${PROJECT_ID}-log-archive --location=$REGION --uniform-bucket-level-access
gcloud logging sinks create archive-sink storage.googleapis.com/${PROJECT_ID}-log-archive \
  --log-filter='severity>=INFO AND resource.type="k8s_container"'
# Grant the sink's writer identity access to the bucket
WRITER=$(gcloud logging sinks describe archive-sink --format='value(writerIdentity)')
gcloud storage buckets add-iam-policy-binding gs://${PROJECT_ID}-log-archive \
  --member="$WRITER" --role=roles/storage.objectCreator

# Custom log bucket with its own retention
gcloud logging buckets create app-logs --location=global --retention-days=7
gcloud logging buckets update app-logs --location=global --retention-days=30

# Log-based metric (alert on a log pattern)
gcloud logging metrics create payment_errors \
  --description="Payment failures" \
  --log-filter='resource.type="k8s_container" AND textPayload:"payment failed"'
gcloud logging metrics list
```

Tip: in the console, **Logs Explorer → Log Analytics** and the Logs Storage page show which services produce the most bytes. Fix at the source (reduce app verbosity) before filtering.

### 3.2 Monitoring: notification channels and alert policies

```bash
# Notification channel (email)
gcloud beta monitoring channels create \
  --display-name="SRE on-call email" --type=email \
  --channel-labels=email_address=oncall@example.com
gcloud beta monitoring channels list --format="table(name,displayName,type)"
```

Alert policy as a file (example: GKE container restarts):

```json
{
  "displayName": "Pod restarts high",
  "combiner": "OR",
  "conditions": [{
    "displayName": "restart count > 3 in 10m",
    "conditionThreshold": {
      "filter": "resource.type=\"k8s_container\" AND metric.type=\"kubernetes.io/container/restart_count\"",
      "aggregations": [{"alignmentPeriod": "600s", "perSeriesAligner": "ALIGN_DELTA"}],
      "comparison": "COMPARISON_GT",
      "thresholdValue": 3,
      "duration": "0s"
    }
  }],
  "notificationChannels": ["projects/PROJECT_ID/notificationChannels/CHANNEL_ID"],
  "documentation": {"content": "Runbook: https://wiki.example.com/runbooks/pod-restarts", "mimeType": "text/markdown"}
}
```

```bash
gcloud alpha monitoring policies create --policy-from-file=restarts-policy.json
gcloud alpha monitoring policies list --format="table(name,displayName,enabled)"
gcloud alpha monitoring policies describe POLICY_ID
gcloud alpha monitoring policies update POLICY_ID --no-enabled      # silence temporarily
gcloud alpha monitoring policies update POLICY_ID --enabled
gcloud alpha monitoring policies delete POLICY_ID

# Dashboards
gcloud monitoring dashboards list
gcloud monitoring dashboards create --config-from-file=dashboard.json
gcloud monitoring dashboards describe DASHBOARD_ID --format=json > dashboard.json
gcloud monitoring dashboards update DASHBOARD_ID --config-from-file=dashboard.json
gcloud monitoring dashboards delete DASHBOARD_ID

# Snoozes (maintenance windows for alerts)
gcloud monitoring snoozes list
gcloud monitoring snoozes create --display-name="Planned upgrade" \
  --criteria-policies=POLICY_ID --start-time=2026-12-06T02:00:00Z --end-time=2026-12-06T04:00:00Z
```

Uptime check via REST:

```bash
curl -s -X POST "https://monitoring.googleapis.com/v3/projects/$PROJECT_ID/uptimeCheckConfigs" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" -H "Content-Type: application/json" \
  -d '{
    "displayName": "app homepage",
    "monitoredResource": {"type": "uptime_url", "labels": {"project_id": "'$PROJECT_ID'", "host": "app.example.com"}},
    "httpCheck": {"path": "/healthz", "port": 443, "useSsl": true, "validateSsl": true},
    "period": "60s", "timeout": "10s"
  }'
```

### 3.3 Managed Service for Prometheus

```bash
# Enable on GKE
gcloud container clusters update $CLUSTER --region=$REGION --enable-managed-prometheus
kubectl get pods -n gmp-system
kubectl get pods -n gke-gmp-system
```

Scrape your app with a `PodMonitoring`:

```yaml
apiVersion: monitoring.googleapis.com/v1
kind: PodMonitoring
metadata:
  name: web-monitoring
  namespace: prod
spec:
  selector:
    matchLabels:
      app: web
  endpoints:
  - port: metrics        # container port name
    interval: 30s
    path: /metrics
```

```bash
kubectl apply -f podmonitoring.yaml
kubectl get podmonitoring -A
kubectl describe podmonitoring web-monitoring -n prod     # status shows scrape success/failure
```

Query with PromQL from Cloud Monitoring → Metrics Explorer → PromQL, or Grafana using the **Managed Prometheus frontend UI** proxy. Cost control: limit `interval`, drop high-cardinality labels, and use `metricRelabeling` to drop unneeded series.

### 3.4 SLOs and error budgets

Define the SLI first (for example, good requests / total requests), then the target (99.9%), then the window (30 days). Error budget at 99.9% over 30 days is about 43 minutes.

```bash
TOKEN=$(gcloud auth print-access-token)

# 1. Create a service
curl -s -X POST "https://monitoring.googleapis.com/v3/projects/$PROJECT_ID/services?serviceId=checkout" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"displayName":"Checkout","custom":{}}'

# 2. Create an availability SLO
curl -s -X POST "https://monitoring.googleapis.com/v3/projects/$PROJECT_ID/services/checkout/serviceLevelObjectives?serviceLevelObjectiveId=avail-999" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{
    "displayName": "99.9% availability (30d)",
    "goal": 0.999,
    "rollingPeriod": "2592000s",
    "serviceLevelIndicator": {"requestBased": {"goodTotalRatio": {
      "goodServiceFilter": "metric.type=\"loadbalancing.googleapis.com/https/request_count\" resource.type=\"https_lb_rule\" metric.labels.response_code_class=\"200\"",
      "totalServiceFilter": "metric.type=\"loadbalancing.googleapis.com/https/request_count\" resource.type=\"https_lb_rule\""
    }}}
  }'

# List
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://monitoring.googleapis.com/v3/projects/$PROJECT_ID/services/checkout/serviceLevelObjectives"
```

**Alert on burn rate, not raw errors.** Common pairs: page at **14.4x** burn over 1h (and 5m), ticket at **6x** over 6h (and 30m). Create these in the console (SLO page → Create SLO alert) or via an alert policy with a `conditionThreshold` on `select_slo_burn_rate(...)`.

### 3.5 Alert design rules

- Page only on **symptoms users feel** (error rate, latency, availability burn), not causes (CPU 80%).
- Every page has a **runbook link** in `documentation.content`.
- Use **multi-window** conditions to avoid flapping.
- Review monthly: delete alerts nobody acted on.

---

## 4. IaC and CI/CD

### 4.1 Terraform workflow

```bash
terraform version
terraform init                       # download providers, configure backend
terraform init -upgrade              # bump provider versions within constraints
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
terraform apply -target=google_compute_firewall.allow_iap     # last resort only
terraform destroy

terraform output
terraform output -json
terraform providers
terraform graph | dot -Tpng > graph.png
```

State bucket (remote state with locking):

```bash
gcloud storage buckets create gs://${PROJECT_ID}-tfstate \
  --location=$REGION --uniform-bucket-level-access --public-access-prevention
gcloud storage buckets update gs://${PROJECT_ID}-tfstate --versioning
```

```hcl
terraform {
  required_version = ">= 1.6"
  required_providers {
    google = { source = "hashicorp/google", version = "~> 6.0" }
  }
  backend "gcs" {
    bucket = "my-sandbox-project-tfstate"
    prefix = "network/prod"
  }
}
provider "google" {
  project = var.project_id
  region  = var.region
}
```

State surgery and inherited infrastructure:

```bash
terraform state list
terraform state show google_compute_network.vpc
terraform state mv google_compute_network.old google_compute_network.new     # rename without recreate
terraform state rm google_compute_instance.legacy                            # stop managing, don't destroy
terraform import google_compute_network.vpc projects/$PROJECT_ID/global/networks/$NETWORK
terraform force-unlock LOCK_ID                                               # stuck lock after crash

# Import with generated config (Terraform 1.5+): write an `import {}` block, then:
terraform plan -generate-config-out=generated.tf

terraform workspace list
terraform workspace new staging
terraform workspace select prod

# Detect manual changes (drift)
terraform plan -refresh-only
```

Recommended structure:

```
infra/
  modules/            # reusable: vpc, gke, cloudsql, iam
  envs/
    dev/   main.tf backend.tf terraform.tfvars
    prod/  main.tf backend.tf terraform.tfvars
```

Rules of thumb: one state per environment per blast-radius boundary (network, platform, apps), pin provider versions, run `plan` in CI on pull requests, `apply` only from the main branch.

### 4.2 Landing zone building blocks (org, folders, projects)

```bash
gcloud organizations list
gcloud resource-manager folders create --display-name="prod" --organization=ORG_ID
gcloud resource-manager folders list --organization=ORG_ID
gcloud projects create team-a-prod --folder=FOLDER_ID --name="Team A Prod"
gcloud billing accounts list
gcloud billing projects link team-a-prod --billing-account=BILLING_ACCOUNT_ID
gcloud projects move team-a-prod --folder=OTHER_FOLDER_ID
gcloud projects delete team-a-prod                  # 30-day recovery window
gcloud projects undelete team-a-prod
```

Typical hierarchy: Org → folders (`prod`, `nonprod`, `shared`) → projects (network host, logging, security, workloads). Org policies and IAM are applied at folder level.

### 4.3 Artifact Registry

```bash
gcloud artifacts repositories create my-repo \
  --repository-format=docker --location=$REGION --description="App images" \
  --immutable-tags

gcloud artifacts repositories list
gcloud artifacts repositories describe my-repo --location=$REGION

# Push an image
gcloud auth configure-docker ${REGION}-docker.pkg.dev
docker build -t ${REGION}-docker.pkg.dev/${PROJECT_ID}/my-repo/my-app:1.0.0 .
docker push ${REGION}-docker.pkg.dev/${PROJECT_ID}/my-repo/my-app:1.0.0

gcloud artifacts docker images list ${REGION}-docker.pkg.dev/${PROJECT_ID}/my-repo --include-tags
gcloud artifacts docker tags list ${REGION}-docker.pkg.dev/${PROJECT_ID}/my-repo/my-app
gcloud artifacts docker images delete ${REGION}-docker.pkg.dev/${PROJECT_ID}/my-repo/my-app:0.9.0 --delete-tags

# IAM: nodes/runtime service accounts need reader; CI needs writer
gcloud artifacts repositories add-iam-policy-binding my-repo --location=$REGION \
  --member="serviceAccount:gke-nodes@${PROJECT_ID}.iam.gserviceaccount.com" --role=roles/artifactregistry.reader

# Cleanup policy (control storage cost). policy.json example below
gcloud artifacts repositories set-cleanup-policies my-repo --location=$REGION --policy=policy.json
```

`policy.json`:

```json
[
  {"name": "delete-old-untagged", "action": {"type": "Delete"},
   "condition": {"tagState": "untagged", "olderThan": "14d"}},
  {"name": "keep-latest-10", "action": {"type": "Keep"},
   "mostRecentVersions": {"keepCount": 10}}
]
```

### 4.4 Cloud Build

```bash
# One-off build
gcloud builds submit --tag=${REGION}-docker.pkg.dev/${PROJECT_ID}/my-repo/my-app:$(git rev-parse --short HEAD) .
gcloud builds submit --config=cloudbuild.yaml --substitutions=_ENV=prod .

# Inspect
gcloud builds list --limit=10
gcloud builds describe BUILD_ID
gcloud builds log BUILD_ID
gcloud builds cancel BUILD_ID

# Triggers
gcloud builds triggers create github \
  --name=build-on-main --repo-owner=MY_ORG --repo-name=my-app \
  --branch-pattern='^main$' --build-config=cloudbuild.yaml \
  --region=$REGION
gcloud builds triggers list --region=$REGION
gcloud builds triggers run build-on-main --branch=main --region=$REGION
gcloud builds triggers update github build-on-main --region=$REGION --branch-pattern='^release/.*$'
gcloud builds triggers delete build-on-main --region=$REGION
```

`cloudbuild.yaml` example (build, push, deploy to GKE):

```yaml
steps:
- name: gcr.io/cloud-builders/docker
  args: ['build','-t','${_REGION}-docker.pkg.dev/$PROJECT_ID/my-repo/my-app:$SHORT_SHA','.']
- name: gcr.io/cloud-builders/docker
  args: ['push','${_REGION}-docker.pkg.dev/$PROJECT_ID/my-repo/my-app:$SHORT_SHA']
- name: gcr.io/google.com/cloudsdktool/cloud-sdk
  entrypoint: bash
  args:
  - -c
  - |
    gcloud container clusters get-credentials prod-gke --region=${_REGION}
    kubectl set image deployment/web web=${_REGION}-docker.pkg.dev/$PROJECT_ID/my-repo/my-app:$SHORT_SHA
substitutions:
  _REGION: asia-south1
options:
  logging: CLOUD_LOGGING_ONLY
```

Build service account needs `roles/artifactregistry.writer` and `roles/container.developer`. Use a dedicated service account for builds in production.

### 4.5 GitOps: Config Sync (GKE Enterprise / Fleet)

```bash
gcloud services enable gkehub.googleapis.com anthosconfigmanagement.googleapis.com

# Register cluster to the fleet
gcloud container clusters update $CLUSTER --region=$REGION --fleet-project=$PROJECT_ID
gcloud container fleet memberships list

# Enable Config Management and configure sync
gcloud container fleet config-management enable
```

`apply-spec.yaml`:

```yaml
applySpecVersion: 1
spec:
  configSync:
    enabled: true
    sourceFormat: unstructured
    syncRepo: https://github.com/MY_ORG/platform-config
    syncBranch: main
    policyDir: clusters/prod
    secretType: none        # or token / ssh / gcpserviceaccount
```

```bash
gcloud container fleet config-management apply --membership=$CLUSTER --config=apply-spec.yaml
gcloud container fleet config-management status
nomos status                                    # if nomos CLI installed
kubectl get rootsyncs,reposyncs -A
kubectl describe rootsync root-sync -n config-management-system
```

### 4.6 GitOps: Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd

# Initial admin password and access
argocd admin initial-password -n argocd
kubectl -n argocd port-forward svc/argocd-server 8080:443 &
argocd login localhost:8080 --username admin --insecure

# Add an app (Git repo -> cluster namespace) with auto-sync and self-heal
argocd app create web \
  --repo https://github.com/MY_ORG/platform-config.git \
  --path apps/web --dest-server https://kubernetes.default.svc --dest-namespace prod \
  --sync-policy automated --auto-prune --self-heal

argocd app list
argocd app get web
argocd app diff web
argocd app sync web
argocd app history web
argocd app rollback web 3
argocd app set web --revision v1.4.0
argocd app delete web
```

Config Sync vs Argo CD: Config Sync is Google-managed and fleet-aware (good for platform config, policies across many clusters). Argo CD gives app teams a UI and richer rollout workflows. Many companies run both.

---

## 5. Security and IAM

### 5.1 Service accounts and least privilege

```bash
# Create a dedicated service account per workload
gcloud iam service-accounts create web-sa --display-name="Web app runtime"
gcloud iam service-accounts list
gcloud iam service-accounts describe web-sa@${PROJECT_ID}.iam.gserviceaccount.com

# Grant a narrow role
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:web-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"

# Better: grant on the resource, not the project
gcloud storage buckets add-iam-policy-binding gs://my-bucket \
  --member="serviceAccount:web-sa@${PROJECT_ID}.iam.gserviceaccount.com" --role="roles/storage.objectViewer"

# Conditional binding (time-limited access)
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="user:dev@example.com" --role="roles/compute.admin" \
  --condition='expression=request.time < timestamp("2026-12-31T00:00:00Z"),title=temp-admin'

# Inspect
gcloud projects get-iam-policy $PROJECT_ID \
  --flatten="bindings[].members" \
  --filter="bindings.members:serviceAccount:web-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
  --format="table(bindings.role)"
gcloud projects get-iam-policy $PROJECT_ID \
  --flatten="bindings[].members" --filter="bindings.role:roles/owner" --format="value(bindings.members)"

# Remove
gcloud projects remove-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:web-sa@${PROJECT_ID}.iam.gserviceaccount.com" --role="roles/cloudsql.client"

# "Why can't X do Y?" Policy Troubleshooter
gcloud policy-troubleshoot iam //cloudresourcemanager.googleapis.com/projects/$PROJECT_ID \
  --principal-email=web-sa@${PROJECT_ID}.iam.gserviceaccount.com \
  --permission=cloudsql.instances.connect

# Find over-permissioned principals
gcloud recommender recommendations list \
  --recommender=google.iam.policy.Recommender \
  --project=$PROJECT_ID --location=global --format="table(name,description)"

# Custom role
gcloud iam roles create podReader --project=$PROJECT_ID \
  --title="Pod Reader" --permissions=container.pods.get,container.pods.list --stage=GA
gcloud iam roles update podReader --project=$PROJECT_ID --add-permissions=container.pods.getLogs
gcloud iam roles describe roles/container.developer          # see what a predefined role contains
gcloud iam list-testable-permissions //cloudresourcemanager.googleapis.com/projects/$PROJECT_ID | head
```

**No service account keys.** Use impersonation, Workload Identity, or WIF:

```bash
gcloud iam service-accounts keys list --iam-account=web-sa@${PROJECT_ID}.iam.gserviceaccount.com
gcloud iam service-accounts keys delete KEY_ID --iam-account=web-sa@${PROJECT_ID}.iam.gserviceaccount.com

# Impersonate instead of downloading a key
gcloud iam service-accounts add-iam-policy-binding deployer@${PROJECT_ID}.iam.gserviceaccount.com \
  --member="user:me@example.com" --role=roles/iam.serviceAccountTokenCreator
gcloud compute instances list --impersonate-service-account=deployer@${PROJECT_ID}.iam.gserviceaccount.com
```

### 5.2 GKE Workload Identity (pods access GCP APIs without keys)

```bash
kubectl create namespace prod
kubectl create serviceaccount web-ksa -n prod

# Direct principal binding (simplest, no GSA annotation needed)
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --role=roles/storage.objectViewer \
  --member="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${PROJECT_ID}.svc.id.goog/subject/ns/prod/sa/web-ksa"

# Classic method: bind KSA to a Google SA
gcloud iam service-accounts add-iam-policy-binding web-sa@${PROJECT_ID}.iam.gserviceaccount.com \
  --role=roles/iam.workloadIdentityUser \
  --member="serviceAccount:${PROJECT_ID}.svc.id.goog[prod/web-ksa]"
kubectl annotate serviceaccount web-ksa -n prod \
  iam.gke.io/gcp-service-account=web-sa@${PROJECT_ID}.iam.gserviceaccount.com

# Test from a pod
kubectl run wi-test -n prod --rm -it --image=google/cloud-sdk:slim \
  --overrides='{"spec":{"serviceAccountName":"web-ksa"}}' -- gcloud auth list
```

Pitfall: node pools must have `GKE_METADATA` enabled (default when cluster has a workload pool). Existing node pools may need `gcloud container node-pools update POOL --workload-metadata=GKE_METADATA`.

### 5.3 Workload Identity Federation (CI/CD and external systems, no keys)

GitHub Actions example:

```bash
gcloud iam workload-identity-pools create github-pool \
  --location=global --display-name="GitHub Actions"

gcloud iam workload-identity-pools providers create-oidc github-provider \
  --location=global --workload-identity-pool=github-pool \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.repository_owner=assertion.repository_owner" \
  --attribute-condition="assertion.repository_owner=='MY_ORG'"

gcloud iam service-accounts add-iam-policy-binding deployer@${PROJECT_ID}.iam.gserviceaccount.com \
  --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github-pool/attribute.repository/MY_ORG/my-repo"

gcloud iam workload-identity-pools providers describe github-provider \
  --location=global --workload-identity-pool=github-pool --format="value(name)"
```

Workflow side:

```yaml
permissions: { contents: read, id-token: write }
steps:
- uses: google-github-actions/auth@v2
  with:
    workload_identity_provider: projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/github-pool/providers/github-provider
    service_account: deployer@PROJECT_ID.iam.gserviceaccount.com
- uses: google-github-actions/setup-gcloud@v2
- run: gcloud container clusters list
```

### 5.4 Organization policies

```bash
gcloud org-policies list --project=$PROJECT_ID
gcloud org-policies describe iam.disableServiceAccountKeyCreation --project=$PROJECT_ID --effective
gcloud org-policies list-custom-constraints --organization=ORG_ID
```

`policy.yaml`:

```yaml
name: projects/PROJECT_ID/policies/iam.disableServiceAccountKeyCreation
spec:
  rules:
  - enforce: true
```

```bash
gcloud org-policies set-policy policy.yaml
gcloud org-policies delete iam.disableServiceAccountKeyCreation --project=$PROJECT_ID
```

Constraints worth enforcing:

| Constraint | Purpose |
|---|---|
| `iam.disableServiceAccountKeyCreation` | No downloadable SA keys |
| `compute.vmExternalIpAccess` | Block public IPs on VMs |
| `compute.requireOsLogin` | SSH via IAM, not metadata keys |
| `compute.requireShieldedVm` | Secure boot on VMs |
| `gcp.resourceLocations` | Keep data in allowed regions |
| `storage.publicAccessPrevention` | No public buckets |
| `sql.restrictPublicIp` | Cloud SQL private only |

### 5.5 VPC Service Controls (data exfiltration perimeter)

```bash
gcloud access-context-manager policies list --organization=ORG_ID
export ACM_POLICY=POLICY_ID

# Access level (e.g. allow corporate IP range)
gcloud access-context-manager levels create corp_ips --policy=$ACM_POLICY \
  --title="Corporate IPs" --basic-level-spec=level.yaml

# Create a perimeter in DRY-RUN first (logs violations without blocking)
gcloud access-context-manager perimeters dry-run create data-perimeter --policy=$ACM_POLICY \
  --perimeter-title="Data perimeter" --perimeter-type=regular \
  --perimeter-resources=projects/$PROJECT_NUMBER \
  --perimeter-restricted-services=storage.googleapis.com,bigquery.googleapis.com \
  --perimeter-access-levels=accessPolicies/$ACM_POLICY/accessLevels/corp_ips

gcloud access-context-manager perimeters list --policy=$ACM_POLICY
gcloud access-context-manager perimeters describe data-perimeter --policy=$ACM_POLICY

# Review violations for a week, then enforce
gcloud logging read 'protoPayload.metadata.@type="type.googleapis.com/google.cloud.audit.VpcServiceControlAuditMetadata"' \
  --limit=20 --freshness=7d
gcloud access-context-manager perimeters dry-run enforce data-perimeter --policy=$ACM_POLICY

# Modify
gcloud access-context-manager perimeters update data-perimeter --policy=$ACM_POLICY \
  --add-resources=projects/OTHER_PROJECT_NUMBER --add-restricted-services=secretmanager.googleapis.com
```

Pitfall: CI/CD, Terraform runners and Cloud Build outside the perimeter get blocked. Plan ingress/egress rules before enforcing.

### 5.6 Secrets (Secret Manager) and KMS

```bash
gcloud secrets create db-password --replication-policy=automatic
printf 's3cr3t' | gcloud secrets versions add db-password --data-file=-
gcloud secrets versions access latest --secret=db-password
gcloud secrets list
gcloud secrets versions list db-password
gcloud secrets versions disable 1 --secret=db-password
gcloud secrets versions destroy 1 --secret=db-password
gcloud secrets add-iam-policy-binding db-password \
  --member="serviceAccount:web-sa@${PROJECT_ID}.iam.gserviceaccount.com" --role=roles/secretmanager.secretAccessor
gcloud secrets delete db-password

# Rotation reminder via Pub/Sub topic (rotate by new version; app reads :latest)
gcloud secrets update db-password --next-rotation-time=2027-03-01T00:00:00Z --rotation-period=7776000s \
  --add-topics=projects/$PROJECT_ID/topics/secret-rotation

# Mount secrets in GKE with the Secret Manager add-on (CSI driver)
gcloud container clusters update $CLUSTER --region=$REGION --enable-secret-manager

# Customer-managed encryption keys (CMEK)
gcloud kms keyrings create app-ring --location=$REGION
gcloud kms keys create app-key --location=$REGION --keyring=app-ring \
  --purpose=encryption --rotation-period=90d --next-rotation-time=2027-03-01T00:00:00Z
gcloud kms keys list --location=$REGION --keyring=app-ring
```

Never put secrets in env vars in manifests, Terraform variables committed to git, or container images.

### 5.7 Audit and posture

```bash
gcloud projects get-iam-policy $PROJECT_ID --format=json | jq '.auditConfigs'
gcloud logging read 'logName:"cloudaudit.googleapis.com%2Factivity" AND protoPayload.methodName="SetIamPolicy"' \
  --limit=20 --freshness=7d
gcloud scc findings list ORG_ID --source=- --filter='state="ACTIVE" AND severity="HIGH"' 2>/dev/null   # Security Command Center, if enabled
```

---

## 6. Reliability and DR

### 6.1 Define targets first

| Term | Meaning | Drives |
|---|---|---|
| **SLO** | Reliability target, e.g. 99.9% | Alerting, release pace |
| **RTO** | Max acceptable time to recover | Architecture (warm vs cold standby) |
| **RPO** | Max acceptable data loss | Backup frequency, replication type |

| Pattern | Cost | RTO | RPO |
|---|---|---|---|
| Backup and restore | Low | Hours | Hours |
| Pilot light (data replicated, compute off) | Medium | 30-60 min | Minutes |
| Warm standby (scaled-down copy running) | Higher | Minutes | Seconds-minutes |
| Active-active multi-region | Highest | Near zero | Near zero |

### 6.2 Disk and VM backups

```bash
# Manual snapshot
gcloud compute disks snapshot data1 --zone=$ZONE \
  --snapshot-names=data1-$(date +%Y%m%d) --storage-location=$REGION

# Scheduled snapshots (daily, keep 14 days)
gcloud compute resource-policies create snapshot-schedule daily-14d \
  --region=$REGION --max-retention-days=14 \
  --on-source-disk-delete=keep-auto-snapshots \
  --daily-schedule --start-time=02:00 --storage-location=$REGION
gcloud compute disks add-resource-policies data1 --zone=$ZONE --resource-policies=daily-14d

# Inspect / restore
gcloud compute snapshots list --sort-by=~creationTimestamp --limit=10
gcloud compute disks create data1-restored --zone=$ZONE --source-snapshot=data1-20261205
gcloud compute instances detach-disk vm1 --disk=data1 --zone=$ZONE
gcloud compute instances attach-disk vm1 --disk=data1-restored --zone=$ZONE
gcloud compute snapshots delete data1-20261001

# Machine images (whole VM: disks + config)
gcloud compute machine-images create vm1-image --source-instance=vm1 --source-instance-zone=$ZONE
```

### 6.3 Cloud Storage resilience

```bash
# Dual-region bucket with turbo replication (RPO 15 min), versioning and soft delete
gcloud storage buckets create gs://${PROJECT_ID}-critical \
  --location=asia1 --uniform-bucket-level-access --public-access-prevention \
  --rpo=ASYNC_TURBO --soft-delete-duration=7d
gcloud storage buckets update gs://${PROJECT_ID}-critical --versioning

# Lifecycle (move to colder storage, delete old versions)
cat > lifecycle.json <<'JSON'
{"rule":[
 {"action":{"type":"SetStorageClass","storageClass":"NEARLINE"},"condition":{"age":30}},
 {"action":{"type":"Delete"},"condition":{"daysSinceNoncurrentTime":30,"isLive":false}}
]}
JSON
gcloud storage buckets update gs://${PROJECT_ID}-critical --lifecycle-file=lifecycle.json

# Retention lock (compliance, cannot shorten once locked)
gcloud storage buckets update gs://${PROJECT_ID}-critical --retention-period=30d

# Restore a deleted/overwritten object
gcloud storage ls --all-versions gs://${PROJECT_ID}-critical/path/file.txt
gcloud storage cp gs://${PROJECT_ID}-critical/path/file.txt#GENERATION gs://${PROJECT_ID}-critical/path/file.txt
gcloud storage restore gs://${PROJECT_ID}-critical/path/file.txt#GENERATION   # soft-deleted objects

# Cross-bucket copy / sync
gcloud storage rsync -r gs://src-bucket gs://dr-bucket
```

### 6.4 GKE: backup and multi-zone/region resilience

```bash
# Backup for GKE
gcloud container clusters update $CLUSTER --region=$REGION --update-addons=BackupRestore=ENABLED

gcloud container backup-restore backup-plans create prod-daily \
  --project=$PROJECT_ID --location=$REGION \
  --cluster=projects/$PROJECT_ID/locations/$REGION/clusters/$CLUSTER \
  --all-namespaces --include-secrets --include-volume-data \
  --cron-schedule="0 3 * * *" --backup-retain-days=30

gcloud container backup-restore backup-plans list --location=$REGION
gcloud container backup-restore backups create manual-$(date +%Y%m%d) \
  --backup-plan=prod-daily --location=$REGION
gcloud container backup-restore backups list --backup-plan=prod-daily --location=$REGION

# Restore into a DR cluster
gcloud container backup-restore restore-plans create restore-to-dr \
  --project=$PROJECT_ID --location=$REGION \
  --backup-plan=projects/$PROJECT_ID/locations/$REGION/backupPlans/prod-daily \
  --cluster=projects/$PROJECT_ID/locations/asia-south2/clusters/dr-gke \
  --all-namespaces \
  --namespaced-resource-restore-mode=delete-and-restore \
  --volume-data-restore-policy=restore-volume-data-from-backup \
  --cluster-resource-conflict-policy=use-existing-version
gcloud container backup-restore restores create restore-$(date +%Y%m%d) \
  --restore-plan=restore-to-dr --backup=BACKUP_NAME --location=$REGION
```

Spread workloads across zones (cluster is regional) and use topology spread constraints plus PDBs:

```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: ScheduleAnyway
  labelSelector: { matchLabels: { app: web } }
```

### 6.5 Failure-mode analysis (table to fill for each service)

| Failure | Detect (signal) | Impact | Mitigation | Tested? |
|---|---|---|---|---|
| Pod crash | restart alert | Brief | Replicas >= 2, probes | |
| Node loss | NotReady event | Capacity | Autoscaler, PDB | |
| Zone outage | LB backend unhealthy | 1/3 capacity | Regional cluster/MIG | |
| Region outage | Uptime check fails | Full | DR region, DNS/LB failover | |
| DB primary fail | Cloud SQL failover event | Seconds-minutes | HA config, retry logic | |
| Bad deploy | Error-rate burn alert | Variable | Canary, rollback command | |
| Expired cert/secret | Cert expiry alert | Outage | Managed certs, rotation | |
| Quota exhausted | Quota alert | Scaling stops | Quota alerts, increase early | |
| Accidental deletion | Audit log | Data loss | Deletion protection, backups | |

### 6.6 Game-day drills (safe ways to practice failure)

```bash
# Kill a pod / drain a node
kubectl delete pod -l app=web --field-selector=status.phase=Running --wait=false
kubectl drain NODE --ignore-daemonsets --delete-emptydir-data

# Simulate a VM maintenance event or stop a zone's instance
gcloud compute instances simulate-maintenance-event vm1 --zone=$ZONE
gcloud compute instance-groups managed delete-instances web-mig --region=$REGION --instances=web-mig-abcd

# Force a Cloud SQL failover
gcloud sql instances failover prod-db

# Break and fix a firewall rule
gcloud compute firewall-rules update allow-gfe-health-checks --disabled
gcloud compute backend-services get-health web-backend --global
gcloud compute firewall-rules update allow-gfe-health-checks --no-disabled

# Quota check
gcloud compute project-info describe --format="table(quotas.metric,quotas.usage,quotas.limit)"
gcloud compute regions describe $REGION --format="table(quotas.metric,quotas.usage,quotas.limit)"
```

### 6.7 Incident response: first 15 minutes

```bash
# 1. What changed recently? (deploys, IAM, firewall, config)
gcloud logging read 'logName:"cloudaudit.googleapis.com%2Factivity" AND severity>=NOTICE' \
  --limit=30 --freshness=2h \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName,protoPayload.resourceName)"
kubectl rollout history deployment/web -n prod

# 2. What is broken?
kubectl get pods -A | grep -v -E 'Running|Completed'
kubectl get events -A --sort-by=.lastTimestamp | tail -30
kubectl top nodes; kubectl top pods -A --sort-by=memory | head
gcloud compute backend-services get-health web-backend --global
gcloud container operations list --filter="status=RUNNING"
gcloud sql operations list --instance=prod-db --limit=5

# 3. Mitigate first, root-cause later
kubectl rollout undo deployment/web -n prod
kubectl scale deployment/web -n prod --replicas=10
gcloud run services update-traffic my-svc --region=$REGION --to-revisions=PREVIOUS=100
gcloud compute firewall-rules update RULE --no-disabled
```

Roles: **Incident Commander** (decides), **Ops lead** (hands on keyboard), **Comms** (status updates). Write a timeline as you go.

Postmortem template (blameless):

```
Title / date / duration / severity
Summary (2-3 sentences, user impact)
Timeline (UTC): detection, escalation, mitigation, resolution
Root cause and trigger (what, not who)
What went well / what went badly / where we got lucky
Action items (owner, priority, due date): detection, prevention, mitigation, process
Error budget consumed
```

---

## 7. Data layer

### 7.1 Cloud SQL (PostgreSQL / MySQL)

```bash
# HA, private IP only, PITR, backups, deletion protection
gcloud sql instances create prod-db \
  --database-version=POSTGRES_16 --edition=ENTERPRISE \
  --tier=db-custom-4-16384 --region=$REGION \
  --availability-type=REGIONAL \
  --storage-type=SSD --storage-size=100GB --storage-auto-increase \
  --network=projects/$PROJECT_ID/global/networks/$NETWORK --no-assign-ip \
  --backup-start-time=21:00 --enable-point-in-time-recovery \
  --retained-backups-count=14 --retained-transaction-log-days=7 \
  --maintenance-window-day=SUN --maintenance-window-hour=22 --maintenance-release-channel=production \
  --deletion-protection

# Inspect
gcloud sql instances list
gcloud sql instances describe prod-db \
  --format="yaml(state,settings.availabilityType,settings.tier,ipAddresses,failoverReplica,settings.backupConfiguration)"
gcloud sql operations list --instance=prod-db --limit=10
gcloud sql databases list --instance=prod-db
gcloud sql users list --instance=prod-db
gcloud sql flags list --database-version=POSTGRES_16 | head -30

# Modify
gcloud sql instances patch prod-db --tier=db-custom-8-32768                      # restarts
gcloud sql instances patch prod-db --database-flags=max_connections=500,log_min_duration_statement=500
gcloud sql instances patch prod-db --storage-size=200GB                          # can grow, never shrink
gcloud sql instances patch prod-db --maintenance-window-day=SAT --maintenance-window-hour=20
gcloud sql instances patch prod-db --insights-config-query-insights-enabled       # Query Insights

# Users / databases
gcloud sql databases create appdb --instance=prod-db
gcloud sql users create appuser --instance=prod-db --password='CHANGE_ME'
gcloud sql users set-password appuser --instance=prod-db --password='NEW_PASS'

# Connect (Auth Proxy is the standard; works with private IP from a VM/GKE in the VPC)
cloud-sql-proxy ${PROJECT_ID}:${REGION}:prod-db --private-ip --port=5432 &
psql "host=127.0.0.1 port=5432 user=appuser dbname=appdb"

# Backups and recovery
gcloud sql backups create --instance=prod-db --description="pre-migration"
gcloud sql backups list --instance=prod-db
gcloud sql backups restore BACKUP_ID --restore-instance=prod-db                  # overwrites target!
gcloud sql instances clone prod-db prod-db-pitr --point-in-time="2026-12-05T10:15:00Z"   # safer: PITR into a NEW instance

# Read replicas / HA operations
gcloud sql instances create prod-db-replica --master-instance-name=prod-db --region=$REGION --tier=db-custom-4-16384
gcloud sql instances create prod-db-dr --master-instance-name=prod-db --region=asia-south2   # cross-region replica
gcloud sql instances failover prod-db                         # test HA
gcloud sql instances promote-replica prod-db-dr               # DR promotion (breaks replication)

# Export / import
gcloud sql export sql prod-db gs://${PROJECT_ID}-dumps/appdb.sql --database=appdb
gcloud sql import sql prod-db gs://${PROJECT_ID}-dumps/appdb.sql --database=appdb

# Delete (must disable protection)
gcloud sql instances patch prod-db --no-deletion-protection
gcloud sql instances delete prod-db
```

**Operational pitfalls:**
- HA protects against zone failure, **not** against bad queries or accidental deletes. You still need backups and PITR.
- Connection limits: pods x pool size can exceed `max_connections`. Use a pooler (PgBouncer) or the Auth Proxy with sane pool sizes.
- Storage auto-increase is one-way. Disk can never shrink.
- Maintenance causes a short outage. Set a window and test app reconnect logic.
- Private IP needs Private Services Access range (see 2.6). Exhausted range blocks new instances.
- Replica lag during heavy writes: monitor `cloudsql.googleapis.com/database/replication/replica_lag`.
- Failover resets connections. Apps must retry.

### 7.2 AlloyDB

```bash
gcloud alloydb clusters create prod-alloy --region=$REGION \
  --password='CHANGE_ME' --network=projects/$PROJECT_ID/global/networks/$NETWORK

gcloud alloydb instances create prod-alloy-primary --cluster=prod-alloy --region=$REGION \
  --instance-type=PRIMARY --cpu-count=4 --availability-type=REGIONAL

gcloud alloydb instances create prod-alloy-read --cluster=prod-alloy --region=$REGION \
  --instance-type=READ_POOL --cpu-count=4 --read-pool-node-count=2

gcloud alloydb clusters list --region=$REGION
gcloud alloydb instances list --cluster=prod-alloy --region=$REGION
gcloud alloydb instances describe prod-alloy-primary --cluster=prod-alloy --region=$REGION

# Modify
gcloud alloydb instances update prod-alloy-primary --cluster=prod-alloy --region=$REGION --cpu-count=8
gcloud alloydb instances update prod-alloy-read --cluster=prod-alloy --region=$REGION --read-pool-node-count=3
gcloud alloydb instances update prod-alloy-primary --cluster=prod-alloy --region=$REGION \
  --database-flags=max_connections=1000

# Backups and recovery
gcloud alloydb backups create manual-backup --cluster=prod-alloy --region=$REGION
gcloud alloydb backups list --region=$REGION
gcloud alloydb clusters restore restored-alloy --region=$REGION \
  --backup=projects/$PROJECT_ID/locations/$REGION/backups/manual-backup \
  --network=projects/$PROJECT_ID/global/networks/$NETWORK

# Failover test
gcloud alloydb instances failover prod-alloy-primary --cluster=prod-alloy --region=$REGION

# Delete
gcloud alloydb instances delete prod-alloy-read --cluster=prod-alloy --region=$REGION
gcloud alloydb clusters delete prod-alloy --region=$REGION --force
```

Pitfalls: needs Private Services Access, AlloyDB Auth Proxy for connectivity from outside the VPC, and read pool endpoints are separate from the primary endpoint.

### 7.3 Spanner

```bash
gcloud spanner instance-configs list           # regional-asia-south1, asia1, nam-eur-asia1, etc.

gcloud spanner instances create prod-spanner \
  --config=regional-asia-south1 --description="Prod" --processing-units=100 --edition=ENTERPRISE

gcloud spanner databases create appdb --instance=prod-spanner \
  --ddl='CREATE TABLE Users (UserId STRING(36) NOT NULL, Email STRING(255)) PRIMARY KEY (UserId)'

gcloud spanner instances list
gcloud spanner instances describe prod-spanner
gcloud spanner databases list --instance=prod-spanner

# Schema change / query
gcloud spanner databases ddl update appdb --instance=prod-spanner \
  --ddl='ALTER TABLE Users ADD COLUMN CreatedAt TIMESTAMP'
gcloud spanner databases ddl describe appdb --instance=prod-spanner
gcloud spanner databases execute-sql appdb --instance=prod-spanner --sql='SELECT COUNT(*) FROM Users'

# Scale
gcloud spanner instances update prod-spanner --processing-units=500
gcloud spanner instances update prod-spanner \
  --autoscaling-min-processing-units=100 --autoscaling-max-processing-units=1000 \
  --autoscaling-high-priority-cpu-target=65 --autoscaling-storage-target=90

# Backups
gcloud spanner backups create b1 --instance=prod-spanner --database=appdb --retention-period=7d --async
gcloud spanner backups list --instance=prod-spanner
gcloud spanner backup-schedules create nightly --instance=prod-spanner --database=appdb \
  --cron="0 2 * * *" --retention-duration=14d --backup-type=full-backup
gcloud spanner databases restore --source-backup=b1 --source-instance=prod-spanner \
  --destination-database=appdb-restored --destination-instance=prod-spanner

# Delete protection
gcloud spanner databases update appdb --instance=prod-spanner --enable-drop-protection
gcloud spanner databases delete appdb --instance=prod-spanner
```

Pitfalls: hotspotting (never use monotonically increasing primary keys, use UUIDs or bit-reversed IDs), keep CPU under 65% (regional) for headroom, minimum cost is higher than other DBs, and DDL changes are asynchronous.

### 7.4 BigQuery

```bash
bq ls
bq mk --dataset --location=asia-south1 --default_table_expiration=7776000 ${PROJECT_ID}:analytics
bq mk --table analytics.events ts:TIMESTAMP,user_id:STRING,event:STRING
bq mk --table --time_partitioning_field=ts --time_partitioning_type=DAY \
  --clustering_fields=user_id --require_partition_filter analytics.events_part ts:TIMESTAMP,user_id:STRING,event:STRING

bq show --format=prettyjson analytics.events
bq head -n 10 analytics.events

# Cost-safe querying
bq query --use_legacy_sql=false --dry_run 'SELECT * FROM analytics.events_part WHERE DATE(ts) = "2026-12-01"'   # prints bytes scanned
bq query --use_legacy_sql=false --maximum_bytes_billed=10000000000 \
  'SELECT event, COUNT(*) c FROM analytics.events_part WHERE DATE(ts) >= "2026-12-01" GROUP BY event'

# Load / export
bq load --source_format=CSV --autodetect analytics.events gs://${PROJECT_ID}-data/events.csv
bq extract --destination_format=NEWLINE_DELIMITED_JSON analytics.events gs://${PROJECT_ID}-data/export-*.json

# Modify
bq update --default_table_expiration=2592000 analytics
bq update --description="Event data" analytics.events
bq query --use_legacy_sql=false 'ALTER TABLE analytics.events ADD COLUMN IF NOT EXISTS country STRING'

# Recovery: time travel (default 7 days)
bq cp analytics.events@-3600000 analytics.events_restored       # 1 hour ago (offset in ms)
bq query --use_legacy_sql=false \
  'SELECT * FROM analytics.events FOR SYSTEM_TIME AS OF TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 2 HOUR)'

# Jobs and access
bq ls -j -n 20
bq show -j JOB_ID
bq show --format=prettyjson analytics | jq '.access'
bq rm -t analytics.events_restored
bq rm -r -f -d ${PROJECT_ID}:analytics
```

Pitfalls: `SELECT *` on large tables, no partition filter, unbounded streaming inserts, and forgetting dataset location (cannot join across locations). Move heavy steady workloads to capacity pricing (slot reservations) once on-demand spend is high and predictable:

```bash
bq mk --reservation --project_id=$PROJECT_ID --location=asia-south1 --edition=ENTERPRISE --slots=100 prod-slots
bq mk --reservation_assignment --reservation_id=${PROJECT_ID}:asia-south1.prod-slots \
  --job_type=QUERY --assignee_id=$PROJECT_ID --assignee_type=PROJECT
```

### 7.5 Memorystore (Redis / Valkey)

```bash
# Redis Standard tier (HA with replica), private service access
gcloud redis instances create prod-cache --region=$REGION \
  --tier=STANDARD --size=5 --redis-version=redis_7_2 \
  --network=$NETWORK --connect-mode=PRIVATE_SERVICE_ACCESS \
  --replica-count=1 --read-replicas-mode=READ_REPLICAS_ENABLED \
  --transit-encryption-mode=SERVER_AUTHENTICATION --enable-auth \
  --maintenance-window-day=SUNDAY --maintenance-window-hour=22

gcloud redis instances list --region=$REGION
gcloud redis instances describe prod-cache --region=$REGION \
  --format="yaml(host,port,state,tier,memorySizeGb,readEndpoint,authEnabled)"
gcloud redis instances get-auth-string prod-cache --region=$REGION

# Modify
gcloud redis instances update prod-cache --region=$REGION --size=10          # scale up, brief impact
gcloud redis instances update prod-cache --region=$REGION --redis-config=maxmemory-policy=allkeys-lru

# Test HA failover
gcloud redis instances failover prod-cache --region=$REGION --data-protection-mode=limited-data-loss

# Backup/restore via export (RDB)
gcloud redis instances export gs://${PROJECT_ID}-dumps/cache.rdb prod-cache --region=$REGION
gcloud redis instances import gs://${PROJECT_ID}-dumps/cache.rdb prod-cache --region=$REGION

# Memorystore Cluster (sharded; uses PSC)
gcloud redis clusters create prod-cache-cluster --region=$REGION \
  --shard-count=3 --replica-count=1 \
  --network=projects/$PROJECT_ID/global/networks/$NETWORK
gcloud redis clusters list --region=$REGION

gcloud redis instances delete prod-cache --region=$REGION
```

Pitfalls: Redis is not a durable database unless you designed for it, set `maxmemory-policy` deliberately, memory fragmentation means plan for headroom (keep usage below ~80%), and failover drops connections so clients need reconnect/backoff.

---

## 8. Cost / FinOps

### 8.1 Budgets and alerts

```bash
gcloud billing accounts list
gcloud billing budgets create --billing-account=BILLING_ACCOUNT_ID \
  --display-name="Prod monthly budget" \
  --budget-amount=1000USD \
  --filter-projects=projects/$PROJECT_ID \
  --threshold-rule=percent=0.5 \
  --threshold-rule=percent=0.9 \
  --threshold-rule=percent=1.0 \
  --threshold-rule=percent=1.0,basis=forecasted-spend
gcloud billing budgets list --billing-account=BILLING_ACCOUNT_ID
gcloud billing budgets update BUDGET_ID --billing-account=BILLING_ACCOUNT_ID --budget-amount=1500USD
gcloud billing budgets delete BUDGET_ID --billing-account=BILLING_ACCOUNT_ID
```

### 8.2 Billing export analysis (BigQuery)

Enable **Billing export → Detailed usage cost** to a BigQuery dataset in the console first. Then:

```bash
BQ_TABLE='`my-billing-project.billing.gcp_billing_export_resource_v1_XXXXXX`'

# Top services last 30 days (net of credits)
bq query --use_legacy_sql=false "
SELECT service.description AS service,
       ROUND(SUM(cost + IFNULL((SELECT SUM(c.amount) FROM UNNEST(credits) c),0)),2) AS net_cost
FROM $BQ_TABLE
WHERE usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY service ORDER BY net_cost DESC LIMIT 15"

# Cost by project and SKU
bq query --use_legacy_sql=false "
SELECT project.id, sku.description, ROUND(SUM(cost),2) AS cost
FROM $BQ_TABLE
WHERE usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY 1,2 ORDER BY cost DESC LIMIT 25"

# Network egress hunting
bq query --use_legacy_sql=false "
SELECT service.description, sku.description, ROUND(SUM(cost),2) AS cost, ROUND(SUM(usage.amount_in_pricing_units),0) AS units
FROM $BQ_TABLE
WHERE usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
  AND (LOWER(sku.description) LIKE '%egress%' OR LOWER(sku.description) LIKE '%inter region%' OR LOWER(sku.description) LIKE '%nat gateway%')
GROUP BY 1,2 ORDER BY cost DESC LIMIT 20"

# Cost by label (needs consistent labeling)
bq query --use_legacy_sql=false "
SELECT l.value AS team, ROUND(SUM(cost),2) AS cost
FROM $BQ_TABLE, UNNEST(labels) l
WHERE l.key='team' AND usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY team ORDER BY cost DESC"

# Day-over-day spike detection
bq query --use_legacy_sql=false "
SELECT DATE(usage_start_time) d, service.description s, ROUND(SUM(cost),2) cost
FROM $BQ_TABLE
WHERE usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 14 DAY)
GROUP BY d, s ORDER BY d DESC, cost DESC LIMIT 50"
```

### 8.3 Rightsizing and waste hunting

```bash
# Recommender: oversized / idle resources
gcloud recommender recommendations list --project=$PROJECT_ID --location=$ZONE \
  --recommender=google.compute.instance.MachineTypeRecommender \
  --format="table(name.basename(),description,primaryImpact.costProjection.cost.units)"
gcloud recommender recommendations list --project=$PROJECT_ID --location=$ZONE \
  --recommender=google.compute.instance.IdleResourceRecommender
gcloud recommender recommendations list --project=$PROJECT_ID --location=$ZONE \
  --recommender=google.compute.disk.IdleResourceRecommender
gcloud recommender recommendations list --project=$PROJECT_ID --location=$REGION \
  --recommender=google.compute.address.IdleResourceRecommender
gcloud recommender recommendations list --project=$PROJECT_ID --location=$REGION \
  --recommender=google.cloudsql.instance.IdleRecommender
gcloud recommender recommendations list --project=$PROJECT_ID --location=$REGION \
  --recommender=google.cloudsql.instance.OverprovisionedRecommender

# Manual waste checks
gcloud compute disks list --filter="-users:*" --format="table(name,zone.basename(),sizeGb,type.basename())"   # unattached disks
gcloud compute addresses list --filter="status=RESERVED" --format="table(name,address,region.basename())"    # unused static IPs
gcloud compute instances list --filter="status=TERMINATED" --format="table(name,zone.basename(),machineType.basename())"
gcloud compute snapshots list --filter="creationTimestamp<-P90D" --format="table(name,diskSizeGb,creationTimestamp)"
gcloud compute forwarding-rules list --format="table(name,region.basename(),IPAddress,target.basename())"    # orphaned LBs
gcloud compute images list --no-standard-images --filter="creationTimestamp<-P180D"

# Kubernetes right-sizing
kubectl top pods -A --sort-by=cpu | head -20
kubectl get vpa -A                                                # VPA recommendations (recommendation mode)
kubectl describe vpa web-vpa | sed -n '/Recommendation/,$p'
kubectl get pods -A -o custom-columns='NS:.metadata.namespace,POD:.metadata.name,CPU_REQ:.spec.containers[*].resources.requests.cpu,MEM_REQ:.spec.containers[*].resources.requests.memory'

# Auto stop/start of non-prod VMs (office hours, IST)
gcloud compute resource-policies create instance-schedule office-hours \
  --region=$REGION --vm-start-schedule="0 8 * * 1-5" --vm-stop-schedule="0 20 * * 1-5" --timezone=Asia/Kolkata
gcloud compute instances add-resource-policies vm1 --zone=$ZONE --resource-policies=office-hours

# Labels for cost attribution
gcloud projects update $PROJECT_ID --update-labels=env=prod,team=platform,cost-center=1234
gcloud compute instances add-labels vm1 --zone=$ZONE --labels=env=prod,team=platform
```

Quick wins list: delete unattached disks/IPs/old snapshots, move non-prod to Spot and scheduled shutdown, right-size using recommender, use Autopilot or bin-packing with `optimize-utilization`, shorten log retention, and put cleanup policies on Artifact Registry.

### 8.4 Committed Use Discounts (CUDs)

```bash
# Resource-based commitment (specific vCPU/memory in a region)
gcloud compute commitments create web-cud --region=$REGION --plan=12-month \
  --resources=vcpu=16,memory=64GB --type=GENERAL_PURPOSE_E2
gcloud compute commitments list
gcloud compute commitments describe web-cud --region=$REGION

# Commitment recommendations
gcloud recommender recommendations list --billing-account=BILLING_ACCOUNT_ID --location=global \
  --recommender=google.compute.commitment.UsageCommitmentRecommender
```

Guidance: commit only to your stable baseline (look at the minimum usage over 3 months, not the average). Flexible (spend-based) CUDs are bought in the Billing console and cover more services at a lower discount. Resource-based CUDs have the higher discount but lock the machine family and region. Commitments cannot be cancelled, so start at 50-70% of the baseline.

### 8.5 Egress traps and fixes

| Trap | Why it costs | Fix |
|---|---|---|
| Cross-zone traffic (pod-to-pod, VM-to-DB) | Charged per GB between zones | Topology-aware routing, co-locate chatty services |
| Cross-region traffic | Higher per GB | Keep tiers in one region, replicate asynchronously |
| Internet egress | Per GB, tiered | Cloud CDN, compression, Standard Network Tier where acceptable |
| Cloud NAT data processing | Per GB processed + hourly | Private Google Access / PSC for Google APIs so they bypass NAT |
| Pulling images from another region/Docker Hub | Egress + NAT | Artifact Registry in same region, remote repo cache |
| Logs/metrics across regions | Egress | Regional log buckets |
| Multi-region buckets read from one region | Egress / replication | Regional bucket near compute |
| LB cross-region failover | Premium tier egress | Plan capacity, review tiers |

```bash
# Standard Tier IPs are cheaper where global anycast is not needed
gcloud compute addresses create std-ip --region=$REGION --network-tier=STANDARD

# Keep Google API traffic off NAT
gcloud compute networks subnets update $SUBNET --region=$REGION --enable-private-ip-google-access

# Cloud CDN on a backend service
gcloud compute backend-services update web-backend --global --enable-cdn --cache-mode=CACHE_ALL_STATIC
```

---

## 9. Troubleshooting cheat sheet

### 9.1 kubectl essentials

```bash
kubectl get pods -A -o wide
kubectl get pods -n prod --field-selector=status.phase!=Running
kubectl describe pod POD -n prod                    # read the Events section at the bottom first
kubectl logs POD -n prod -c CONTAINER --tail=100
kubectl logs POD -n prod --previous                 # crashed container's last logs
kubectl logs -l app=web -n prod --all-containers --tail=50 -f
kubectl exec -it POD -n prod -- sh
kubectl get events -n prod --sort-by=.lastTimestamp
kubectl top nodes; kubectl top pods -n prod
kubectl get svc,endpoints,ingress -n prod
kubectl port-forward svc/web 8080:80 -n prod
kubectl rollout status deployment/web -n prod
kubectl rollout history deployment/web -n prod
kubectl rollout undo deployment/web -n prod
kubectl rollout restart deployment/web -n prod
kubectl auth can-i create deployments -n prod --as=system:serviceaccount:prod:web-ksa
kubectl get pod POD -n prod -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}'
kubectl debug POD -n prod -it --image=busybox --target=CONTAINER     # attach debug container
kubectl api-resources | grep -i gateway
kubectl explain deployment.spec.strategy
```

### 9.2 Symptom to first command

| Symptom | First checks |
|---|---|
| Pod `Pending` | `kubectl describe pod` (Events): resources, taints, PVC, quota. Autopilot: check pod requests. |
| `CrashLoopBackOff` | `kubectl logs POD --previous`, exit code, probes, env/secrets |
| `ImagePullBackOff` | image name/tag, Artifact Registry IAM on node SA, private cluster has NAT/PGA |
| `OOMKilled` | `kubectl describe pod` (Reason), raise memory limit, check leak |
| Service unreachable | `kubectl get endpoints svc`: empty = selector/readiness issue |
| Ingress 502/503 | `gcloud compute backend-services get-health`, health check path/port, firewall for `130.211.0.0/22` and `35.191.0.0/16`, readiness probe |
| Ingress stuck creating | `kubectl describe ingress`, quota (forwarding rules, IPs), static IP name |
| DNS failing in pod | `kubectl exec ... nslookup`, kube-dns/CoreDNS pods, NetworkPolicy blocking port 53 |
| Pod cannot reach internet | Cloud NAT config and logs, private cluster, egress firewall |
| Cannot reach GKE API | authorized networks, private endpoint, IAM `roles/container.viewer`, auth plugin installed |
| Node `NotReady` | `kubectl describe node`, serial console, disk/memory pressure, Cloud Logging for kubelet |
| Upgrade stuck | PDB blocking drain, `gcloud container operations list`, surge quota |
| VM unreachable | firewall rules and tags, routes, Connectivity Test, serial console, OS firewall |
| `Permission denied` | `gcloud policy-troubleshoot iam`, audit log `status.message`, org policy, VPC-SC violation |
| Quota exceeded | `gcloud compute regions describe`, request increase, check leaked resources |
| Sudden cost spike | billing export day-over-day query, NAT/egress SKUs, log volume |
| Cloud SQL connection errors | `max_connections`, proxy/private IP, authorized networks, failover/maintenance in `gcloud sql operations list` |

### 9.3 Learning loop (fastest way to get good)

1. Build the lab: VPC, 2 subnets, Cloud NAT, a private VM, GKE Autopilot, a load balancer, Cloud SQL.
2. Break one thing at a time (firewall, probe path, IAM role, NAT, memory limit, DNS).
3. Diagnose using only logs, Connectivity Tests and `describe` commands.
4. Fix, then write a 5-line note: symptom, cause, command that revealed it, fix.
5. Re-create the lab with Terraform, then break it again.

---

## 10. Cleanup

Always clean up lab resources to stop charges. Order matters (dependencies first):

```bash
# Kubernetes workloads and load balancers first (Ingress/Services create GCP LBs)
kubectl delete ingress,svc --all -n prod
gcloud container clusters delete $CLUSTER --region=$REGION --quiet

# Compute and load balancing
gcloud compute forwarding-rules delete web-https-fr --global --quiet
gcloud compute target-https-proxies delete web-https-proxy --quiet
gcloud compute url-maps delete web-map --quiet
gcloud compute backend-services delete web-backend --global --quiet
gcloud compute instance-groups managed delete web-mig --region=$REGION --quiet
gcloud compute instance-templates delete web-tpl-v1 --quiet
gcloud compute health-checks delete web-hc --quiet
gcloud compute addresses delete lb-ip --global --quiet

# Data
gcloud sql instances patch prod-db --no-deletion-protection && gcloud sql instances delete prod-db --quiet
gcloud redis instances delete prod-cache --region=$REGION --quiet

# Network
gcloud compute routers nats delete nat-config --router=nat-router --region=$REGION --quiet
gcloud compute routers delete nat-router --region=$REGION --quiet
gcloud compute firewall-rules list --filter="network:$NETWORK" --format="value(name)" | xargs -r gcloud compute firewall-rules delete --quiet
gcloud compute networks subnets delete $SUBNET --region=$REGION --quiet
gcloud compute networks delete $NETWORK --quiet

# Or, simplest for a throwaway lab: delete the whole project
gcloud projects delete $PROJECT_ID
```

Verify nothing is still billing:

```bash
gcloud asset search-all-resources --scope=projects/$PROJECT_ID --format="table(assetType,name)"
gcloud compute addresses list; gcloud compute disks list; gcloud compute forwarding-rules list
```

---

### References

- gcloud reference: https://cloud.google.com/sdk/gcloud/reference
- GKE troubleshooting: https://cloud.google.com/kubernetes-engine/docs/troubleshooting
- VPC troubleshooting and Connectivity Tests: https://cloud.google.com/network-intelligence-center/docs/connectivity-tests
- Google SRE books: https://sre.google/books/
- Architecture Framework: https://cloud.google.com/architecture/framework
