
# Daily Progress Report — November 19, 2026

## Project: Highly Available Three-Tier Application on Kubernetes

**Week:** Week 2 — CI/CD and Database Migration  
**Date:** November 19, 2026  
**Status:** CloudNativePG setup completed; database migration in progress.

---

## 1. Installed CloudNativePG Operator

Installed CloudNativePG Operator version 1.30.2 using:

```bash
kubectl apply --server-side -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.30/releases/cnpg-1.30.2.yaml
```

### What was accomplished?

- Installed the CloudNativePG operator.
- Created the required Kubernetes Custom Resource Definitions (CRDs).
- Installed the controller and supporting RBAC resources.
- Verified that the controller Pod was running.

Verification:

```bash
kubectl get pods -n cnpg-system
```

Result: `cnpg-controller-manager` was running successfully (`1/1 Running`).

---

## 2. Created CloudNativePG PostgreSQL Cluster

Created the configuration file:

`k8s/cnpg-cluster.yaml`

Configured the following:

| Configuration | Value |
|---|---|
| Cluster name | `todo-postgres` |
| Namespace | `junior-devops` |
| PostgreSQL instances | 1 |
| Storage size | 1Gi |
| StorageClass | standard |
| CPU request and limit | 500m |
| Memory request and limit | 512Mi |

Validated and applied the configuration successfully.

### Cluster verification

```bash
kubectl get cluster -n junior-devops
```

The cluster reached:

- `Ready: True`
- `Ready Instances: 1`
- `Phase: Cluster in healthy state`

The primary PostgreSQL Pod:

`todo-postgres-1`

Status: `1/1 Running`

---

## 3. Verified Persistent Storage

Checked the PostgreSQL PersistentVolumeClaim:

```bash
kubectl get pvc -n junior-devops
```

Results:

| Property | Value |
|---|---|
| PVC | `todo-postgres-1` |
| Status | Bound |
| Capacity | 1Gi |
| Access Mode | RWO |
| StorageClass | standard |

This confirms that PostgreSQL has persistent storage allocated through Kubernetes.

---

## 4. Verified PostgreSQL Connectivity

Executed:

```bash
kubectl exec -it todo-postgres-1 -n junior-devops -- psql -U postgres -c "SELECT version();"
```

Successfully retrieved the PostgreSQL version:

**PostgreSQL 18.7**

This confirmed that the new PostgreSQL instance was operational and accepting local database queries.

---

## 5. Inspected CloudNativePG Services and Secrets

Executed:

```bash
kubectl get services,secrets -n junior-devops
```

Discovered the following CNPG services:

| Service | Purpose |
|---|---|
| `todo-postgres-rw` | Routes connections to the primary instance for read/write operations |
| `todo-postgres-ro` | Routes connections to read-only instances |
| `todo-postgres-r` | Routes connections to any available PostgreSQL instance |

Also discovered the generated application Secret:

`todo-postgres-app`

It contains the credentials for the default CNPG application user.

---

## 6. Inspected Existing PostgreSQL Database

Before migrating, inspected the existing Docker PostgreSQL database.

Database: `todo_db`  
Username: `todo_user`

Checked the number of records:

```bash
docker exec junior-devops-postgres psql -U todo_user -d todo_db -c "SELECT COUNT(*) FROM todos;"
```

Result: **4 records**

Listed the existing records:

```bash
docker exec junior-devops-postgres psql -U todo_user -d todo_db -c "SELECT id, task, completed, created_at FROM todos ORDER BY id;"
```

Existing Todo records:

| ID | Task | Completed |
|---|---|---|
| 2 | Test PostgreSQL persistence | False |
| 3 | learn Kubernetes | False |
| 4 | learn docker | False |
| 5 | CICD pipeline | False |

All four records were present in the original database.

---

## 7. Created Logical Database Backup

Created a backup directory and generated a PostgreSQL logical dump:

```bash
mkdir -p backups && docker exec junior-devops-postgres pg_dump -U todo_user -d todo_db --no-owner --no-privileges > backups/todo_db_backup.sql
```

Verified the backup:

```bash
ls -lh backups/todo_db_backup.sql
```

Result:

`backups/todo_db_backup.sql` — approximately 2.1 KB.

Inspected the backup contents:

```bash
grep -nE 'COPY public.todos|INSERT INTO|setval|restrict' backups/todo_db_backup.sql
```

Confirmed that the backup contains:

- Existing `todos` table data.
- PostgreSQL COPY data section.
- Sequence information.
- Sequence's last value, 5, meaning the next generated Todo ID should be 6.

**Important:** The original PostgreSQL Docker container and its persistent volume have not been deleted or modified as part of the migration.

The backup file should remain private and should not be committed to the public Git repository.

---

## 8. Inspected Existing Backend Database Configuration

Inspected:

`k8s/backend-deployment.yaml`

Confirmed that the backend currently expects:

| Environment Variable | Current Configuration |
|---|---|
| `DB_HOST` | `junior-devops-postgres` |
| `DB_PORT` | `5432` |
| `DB_NAME` | `todo_db` |
| `DB_USER` | `todo_user` |
| `DB_PASSWORD` | Retrieved from `junior-devops-db-secret` |

The application uses environment variables for database connectivity, so changing the database destination does not require rewriting the Python backend code.

---

## 9. Started Creating CNPG DatabaseRole

Created:

`k8s/cnpg-role.yaml`

The objective is to create a PostgreSQL user named:

`todo_user`

Initially, the configuration used `spec.password`, but Kubernetes rejected it:

```text
strict decoding error: unknown field "spec.password"
```

To understand the installed CRD, inspected its schema:

```bash
kubectl explain databaserole.spec --api-version=postgresql.cnpg.io/v1
```

Discovered that the correct supported field is:

`passwordSecret`

Further inspected it:

```bash
kubectl explain databaserole.spec.passwordSecret --api-version=postgresql.cnpg.io/v1
```

Confirmed that it requires the name of an existing Kubernetes Secret of type `kubernetes.io/basic-auth`, containing:

- `username`
- `password`

### Created the password Secret

Generated a random password without displaying it:

```bash
PASSWORD="$(openssl rand -base64 32)" && kubectl create secret generic todo-user-password --namespace junior-devops --type=kubernetes.io/basic-auth --from-literal=username=todo_user --from-literal=password="$PASSWORD" && unset PASSWORD
```

Result:

```text
secret/todo-user-password created
```

Updated `k8s/cnpg-role.yaml` to use:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: DatabaseRole

metadata:
  name: todo-user
  namespace: junior-devops

spec:
  name: todo_user

  cluster:
    name: todo-postgres

  login: true

  passwordSecret:
    name: todo-user-password
```

Successfully validated the corrected configuration using:

```bash
kubectl apply --dry-run=server -f k8s/cnpg-role.yaml
```

Result: **Dry-run successful.**

The actual `DatabaseRole` has not yet been applied.

---

## 10. Current Project Status

### Completed today

- [x] Installed CloudNativePG Operator 1.30.2.
- [x] Created the `todo-postgres` PostgreSQL cluster.
- [x] Verified PostgreSQL Pod health.
- [x] Verified persistent storage.
- [x] Tested PostgreSQL connectivity.
- [x] Inspected CNPG services and generated Secrets.
- [x] Inspected the original database.
- [x] Confirmed four existing Todo records.
- [x] Created a logical database backup.
- [x] Inspected backend database configuration.
- [x] Created the `todo-user-password` Kubernetes Secret.
- [x] Corrected and validated the DatabaseRole YAML.

### Pending

- [ ] Apply the `DatabaseRole` configuration.
- [ ] Verify the PostgreSQL user was created successfully.
- [ ] Create the `todo_db` database.
- [ ] Restore the existing four Todo records.
- [ ] Verify the restored data and sequence.
- [ ] Connect the backend to the CNPG PostgreSQL service.
- [ ] Test Todo CRUD operations through the application.
- [ ] Verify application functionality after database migration.

---

## 11. Next Session — Starting Point

Resume from **Step 29.7: Apply the DatabaseRole**.

Command:

```bash
kubectl apply -f k8s/cnpg-role.yaml
```

After applying, verify that CNPG reconciles the role successfully.

Then proceed with creating `todo_db`, restoring the backup, and connecting the backend to:

`todo-postgres-rw`

---

## 12. Important Notes

- Keep the original Docker PostgreSQL container and volume intact until migration is completely verified.
- Never expose Kubernetes Secret values or database passwords.
- Do not commit the database backup to a public repository.
- Preserve existing Minikube resources and the `devops-fresh` profile.
- Keep resource consumption low because the development laptop has 8 GB RAM.
- PostgreSQL currently has one instance. High availability through additional replicas remains pending.

**Today's milestone:** Successfully deployed and verified a Kubernetes-managed PostgreSQL cluster and prepared the existing Todo database for migration.

# Week 2 – Day 9: CloudNativePG Database Migration

**Date:** November 20, 2026  
**Project:** Highly Available Three-Tier Application on Kubernetes

## 1. Today's Objective

Migrate the existing Todo application's PostgreSQL database from a standalone Docker container to a Kubernetes-managed CloudNativePG cluster and connect the backend to the new database.

## 2. Create and Verify the Database

Created the CNPG Database resource using:

`k8s/cnpg-database.yaml`

Configuration:
- Database resource: `todo-db`
- PostgreSQL database: `todo_db`
- Owner: `todo_user`
- Cluster: `todo-postgres`
- Reclaim policy: `retain`

Commands:

```bash
kubectl apply --dry-run=server -f k8s/cnpg-database.yaml

kubectl apply -f k8s/cnpg-database.yaml

kubectl describe database todo-db -n junior-devops
```

**Result:** Database successfully created. `Applied: true`.

## 3. Verify the Empty Database

Before migration, checked whether the target database contained tables.

```bash
kubectl exec -it todo-postgres-1 -n junior-devops -- psql -U postgres -d todo_db -c "\dt"
```

Result: No tables found. Database was ready for restoration.

## 4. Restore the PostgreSQL Backup

Previously created backup:

`backups/todo_db_backup.sql`

Restored the backup into CloudNativePG using:

```bash
{ printf 'SET ROLE todo_user;\n'; cat backups/todo_db_backup.sql; } | kubectl exec -i todo-postgres-1 -n junior-devops -- psql -v ON_ERROR_STOP=1 -U postgres -d todo_db
```

### Important operations

- `SET ROLE todo_user`: Ensures restored database objects belong to the application role.
- `CREATE TABLE`: Created the Todo table.
- `CREATE SEQUENCE`: Created the ID sequence.
- `COPY 4`: Restored four Todo records.
- `setval = 6`: Restored the sequence position.

**Result:** Backup successfully restored without SQL errors.

## 5. Verify Migrated Records

Command:

```bash
kubectl exec -it todo-postgres-1 -n junior-devops -- psql -U postgres -d todo_db -c "SELECT id, task, completed FROM todos ORDER BY id;"
```

Verified records:

| ID | Task | Completed |
|---|---|---|
| 2 | Test PostgreSQL persistence | false |
| 3 | learn Kubernetes | false |
| 4 | learn docker | false |
| 5 | CICD pipeline | false |

**Result:** All four original records successfully migrated.

## 6. Connect Backend to CloudNativePG

Updated:

`k8s/backend-deployment.yaml`

Updated database environment variables:

```yaml
env:
  - name: DB_HOST
    value: todo-postgres-rw
  - name: DB_PORT
    value: "5432"
  - name: DB_NAME
    value: todo_db
  - name: DB_USER
    value: todo_user
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: todo-user-password
        key: password
```

The backend now connects to the CNPG read/write service instead of the old standalone PostgreSQL service.

Validated and applied:

```bash
kubectl apply --dry-run=server -f k8s/backend-deployment.yaml

kubectl apply -f k8s/backend-deployment.yaml
```

## 7. Verify Backend Deployment

Checked rollout:

```bash
kubectl rollout status deployment/junior-devops-backend -n junior-devops
```

Result: Deployment successfully rolled out.

Checked Pods:

```bash
kubectl get pods -n junior-devops
```

Observed status:

| Component | Ready | Restarts |
|---|---|---|
| Backend | 1/1 | 0 |
| Frontend | 1/1 | 11 |
| CNPG PostgreSQL | 1/1 | 7 |

Backend was running successfully.

## 8. Check Backend Logs

Command:

```bash
kubectl logs deployment/junior-devops-backend -n junior-devops --tail=50
```

Result:
- Flask application started successfully.
- Running on port 5001.
- No startup errors shown.

## 9. Test Backend and Database Connectivity

Executed the Todo API from inside the backend Pod:

```bash
kubectl exec deployment/junior-devops-backend -n junior-devops -- python -c "import urllib.request; r=urllib.request.urlopen('http://127.0.0.1:5001/todos'); print('HTTP Status:', r.status); print(r.read().decode())"
```

Output:

```json
{
  "todos": [
    {"completed": false, "id": 2, "task": "Test PostgreSQL persistence"},
    {"completed": false, "id": 3, "task": "learn Kubernetes"},
    {"completed": false, "id": 4, "task": "learn docker"},
    {"completed": false, "id": 5, "task": "CICD pipeline"}
  ]
}
```

**HTTP Status: 200**

Result:
- Backend successfully connected to CloudNativePG.
- All four migrated records were returned.
- Original record IDs were preserved.
- Database authentication and connectivity worked.

## 10. Pending Tasks

1. Investigate why the CNPG PostgreSQL Pod has restarted seven times.
2. Check PostgreSQL Pod events, previous container state, and exit reason.
3. Test creating new Todo records through the API.
4. Test updating and deleting Todo records.
5. Verify the frontend works with the migrated database.
6. Verify data persistence after backend and database restarts.
7. Keep the original Docker PostgreSQL container and volume untouched until the migration is completely verified.

## 11. Today's Final Outcome

**Successfully migrated the existing Todo database from standalone Docker PostgreSQL to CloudNativePG in Kubernetes.**

The Kubernetes backend now communicates with the new CNPG database and successfully retrieves all four migrated Todo records.

**Next session:** Investigate PostgreSQL Pod restarts and perform complete CRUD and persistence testing.

---

**Week 2 Progress: CNPG database migration and backend integration completed successfully.**


# DevOps Project Progress — 23 November 2026

## Today's Objective

Prepare the backend Deployment for Kubernetes Horizontal Pod Autoscaling (HPA) by configuring CPU and memory resources, enabling Metrics Server, and verifying Kubernetes resource metrics.

## 1. Backend Resource Configuration

Initially checked the backend Deployment's resource configuration:

```bash
kubectl get deployment junior-devops-backend -n junior-devops -o jsonpath='{.spec.template.spec.containers[*].resources}'
```

**Output:** `{}`

This confirmed that CPU and memory requests and limits were not configured.

Updated `k8s/backend-deployment.yaml` with the following settings:

| Resource | Value |
|---|---|
| Replicas | 2 |
| CPU Request | 100m |
| CPU Limit | 500m |
| Memory Request | 128Mi |
| Memory Limit | 256Mi |

Preserved the existing:
- Backend Docker image
- Container port (5001)
- PostgreSQL connection configuration
- Kubernetes Secret reference for the database password

Applied the updated Deployment:

```bash
kubectl apply -f k8s/backend-deployment.yaml
```

Checked the rollout:

```bash
kubectl rollout status deployment/junior-devops-backend -n junior-devops
```

**Result:** Backend Deployment successfully rolled out.

## 2. Enabled Metrics Server

Checked whether Metrics Server was already installed:

```bash
kubectl get deployment metrics-server -n kube-system
```

Metrics Server was not found.

Enabled the Minikube Metrics Server addon:

```bash
minikube addons enable metrics-server -p devops-fresh
```

**Result:** Metrics Server addon successfully enabled.

Initially, the Metrics API was unavailable. Checked the Metrics Server Pod:

```bash
kubectl get pods -n kube-system | grep metrics-server
```

Output:

```text
metrics-server-9d74bb658-vmrz6   1/1   Running   0   100s
```

The Metrics Server Pod was running successfully.

## 3. Verified Kubernetes Resource Metrics

Executed:

```bash
kubectl top pods -n junior-devops
```

Successfully retrieved CPU and memory usage.

Observed output:

| Pod | CPU Usage | Memory Usage |
|---|---:|---:|
| Backend Replica 1 | 1m | 31Mi |
| Backend Replica 2 | 1m | 31Mi |
| Frontend Replica 1 | 0m | 10Mi |
| Frontend Replica 2 | 0m | 12Mi |
| todo-postgres-1 | 24m | 88Mi |
| todo-postgres-2 | 24m | 108Mi |

**Result:** Metrics Server is working, and Kubernetes can retrieve live CPU and memory metrics from the Pods.

## 4. Current Project Status

- Backend Deployment configured with 2 replicas.
- CPU and memory requests configured.
- CPU and memory limits configured.
- Backend Deployment rollout completed successfully.
- Minikube Metrics Server addon enabled.
- Metrics Server Pod running successfully.
- Kubernetes Metrics API working.
- `kubectl top pods` successfully displaying resource usage.

## 5. Next Task — Horizontal Pod Autoscaling (HPA)

The next planned task is to configure Horizontal Pod Autoscaling for the backend.

Planned HPA configuration:

| Setting | Value |
|---|---|
| Target Deployment | junior-devops-backend |
| Minimum Replicas | 2 |
| Maximum Replicas | 4 |
| Target CPU Utilization | 50% |

HPA will automatically scale backend Pods based on CPU utilization.

**Note:** HPA configuration has not yet been created or applied. It is pending for the next session.

## Commands Completed Today

```bash
kubectl get deployment junior-devops-backend -n junior-devops -o jsonpath='{.spec.template.spec.containers[*].resources}'

kubectl apply -f k8s/backend-deployment.yaml

kubectl rollout status deployment/junior-devops-backend -n junior-devops

kubectl get deployment metrics-server -n kube-system

minikube addons enable metrics-server -p devops-fresh

kubectl get pods -n kube-system | grep metrics-server

kubectl top pods -n junior-devops
```

---

**Today's Achievement:** Successfully configured backend resource requests and limits, enabled Metrics Server, and verified live Kubernetes resource metrics. Ready to proceed with HPA configuration in the next session.


# Week 2 – Day 2 Progress Report

**Date:** November 24, 2026  
**Project:** Highly Available Three-Tier Application on Kubernetes  
**Status:** Database setup and controlled switchover completed

---

## 1. Today's Objectives

Today's work focused on completing the PostgreSQL High Availability setup using CloudNativePG (CNPG), configuring database replicas, and testing a controlled primary switchover.

## 2. Minikube Environment

Started the existing Minikube cluster:

```bash
minikube start -p devops-fresh
```

Enabled Metrics Server:

```bash
minikube addons enable metrics-server -p devops-fresh
```

Checked resource utilization:

```bash
kubectl top nodes
kubectl top pods -n junior-devops
```

Checked node capacity and resource allocation:

```bash
kubectl describe node devops-fresh
```

The node was Ready, with MemoryPressure and DiskPressure conditions set to False.

## 3. Horizontal Pod Autoscaling (HPA)

Configured HPA for the backend deployment.

**Configuration:**
- Minimum replicas: 2
- Maximum replicas: 4
- Target CPU utilization: 50%

**Testing performed:**
- Increased backend CPU utilization using a load test.
- Observed the backend scale from 2 to 4 replicas.
- Stopped the load test.
- Observed the replicas scale back from 4 to 2.

HPA scaling was successfully tested.

## 4. CloudNativePG – Three Database Instances

Updated the CNPG cluster configuration in:

`k8s/cnpg-cluster.yaml`

Changed the instance count to:

```yaml
spec:
  instances: 3
```

Applied the configuration:

```bash
kubectl apply -f k8s/cnpg-cluster.yaml
```

**Final database architecture:**

| Instance | Role |
|---|---|
| todo-postgres-1 | Replica |
| todo-postgres-2 | Primary |
| todo-postgres-3 | Replica |

The cluster contains:
- 1 Primary PostgreSQL instance.
- 2 Standby PostgreSQL instances.
- Streaming replication between the primary and replicas.

Verified replication:

```bash
kubectl exec -n junior-devops todo-postgres-1 -- psql -U postgres -d postgres -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"
```

Both replicas were in `streaming` state with asynchronous replication.

## 5. CNPG Status Verification

Installed the CloudNativePG kubectl plugin (version 1.30.2).

Checked the cluster status:

```bash
kubectl cnpg status todo-postgres -n junior-devops
```

**Verified results:**
- Total instances: 3
- Ready instances: 3
- Cluster status: Healthy
- One Primary instance.
- Two Standby instances.
- Both replicas streaming.
- Zero replication lag at the time of verification.

## 6. Controlled Primary Switchover

Initially, the primary instance was:

`todo-postgres-1`

Performed a controlled switchover by promoting the second instance:

```bash
kubectl cnpg promote -n junior-devops todo-postgres todo-postgres-2
```

Checked the cluster status again:

```bash
kubectl cnpg status todo-postgres -n junior-devops
```

**Result after switchover:**

| Instance | Updated Role |
|---|---|
| todo-postgres-1 | Standby |
| todo-postgres-2 | Primary |
| todo-postgres-3 | Standby |

The switchover was successful.

The cluster returned to a healthy state with all three instances ready.

**Important:** This was a planned, controlled switchover. An unexpected primary failure and automatic failover have not yet been tested.

## 7. Backend Database Connectivity

The backend connects to PostgreSQL through the CNPG read-write service:

```text
DB_HOST=todo-postgres-rw
DB_PORT=5432
DB_NAME=todo_db
DB_USER=todo_user
```

The database password is provided through a Kubernetes Secret.

After the primary changed from `todo-postgres-1` to `todo-postgres-2`, the backend continued using the same service name.

Verified that the backend could still retrieve the existing Todo records after the switchover.

**Result:** Backend database connectivity and existing data access were successful.

## 8. Current Database Architecture

```text
             Frontend
                 |
                 v
          Flask Backend
          (2 Replicas)
                 |
                 v
        todo-postgres-rw
                 |
                 v
       CloudNativePG Cluster
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Primary   Replica   Replica
    Instance  Instance  Instance
       2         1         3
```

All three PostgreSQL instances are currently running on the same Minikube node.

This demonstrates database replication and controlled primary switchover, but does not provide protection against failure of the entire Kubernetes node.

## 9. Today's Achievements

- [x] Started the existing Minikube environment.
- [x] Enabled Metrics Server.
- [x] Configured and tested backend HPA.
- [x] Increased CNPG cluster size to three instances.
- [x] Configured one primary and two standby replicas.
- [x] Verified PostgreSQL streaming replication.
- [x] Installed the CNPG kubectl plugin.
- [x] Verified the cluster health.
- [x] Successfully performed a controlled primary switchover.
- [x] Verified backend access to existing database records after switchover.

## 10. Remaining Week 2 Tasks

The following work is planned for the next session:

- [ ] Configure GitLab CI/CD pipeline.
- [ ] Automate Docker image building.
- [ ] Automate Docker image publishing.
- [ ] Verify the remaining Week 2 deliverables.
- [ ] Update project documentation.

---

**End of Day 2 – November 24, 2026**

**Progress:** PostgreSQL High Availability setup, replication, controlled switchover, and backend data verification completed.

# Week 2 – Day 3 Progress

**Date:** 25 November 2026  
**Project:** Highly Available Three-Tier Application on Kubernetes  
**Focus:** GitLab Runner Installation and Minikube Network Troubleshooting

## 1. GitLab Runner Installation

- Updated Ubuntu package information using `sudo apt-get update`.
- Added the official GitLab Runner package repository.
- Installed GitLab Runner version **19.6.1** successfully.
- GitLab Runner is installed but has not yet been registered with the GitLab project.

Installation command:

```bash
sudo apt-get install gitlab-runner
```

## 2. Minikube Startup Issue

After installing GitLab Runner, its installation cleanup process deleted several unused Docker networks, including the `devops-fresh` network.

When attempting to start the existing Minikube profile, the following error occurred:

```text
failed to set up container networking:
network ... not found
```

This happened because the existing Minikube container was configured to use the deleted Docker network.

## 3. Troubleshooting Performed

### Step 1: Inspected the existing Minikube container

```bash
docker inspect devops-fresh --format '{{json .NetworkSettings.Networks}}'
```

Confirmed that:
- The original Minikube container still exists.
- Its previous IP configuration is `192.168.58.2`.
- Its Docker network reference was missing.

### Step 2: Inspected container labels

```bash
docker inspect devops-fresh --format 'Labels: {{json .Config.Labels}}'
```

Confirmed that the container belongs to the original Minikube profile `devops-fresh`.

### Step 3: Checked available Docker networks

```bash
docker network ls
```

Observed that the `devops-fresh` network was missing.

### Step 4: Inspected Minikube configuration

```bash
cat ~/.minikube/profiles/devops-fresh/config.json
```

Verified the existing configuration:

- Profile: `devops-fresh`
- Driver: Docker
- Kubernetes version: `v1.35.1`
- CPU: 2
- Memory: 2048 MB
- Existing node IP: `192.168.58.2`
- Nodes: 1

### Step 5: Checked network routes

```bash
ip route
```

Verified that the WSL network uses `172.19.64.0/20`.

### Step 6: Inspected existing Docker network subnets

```bash
docker network inspect $(docker network ls -q) --format '{{.Name}}: {{range .IPAM.Config}}{{.Subnet}} gateway={{.Gateway}}{{end}}'
```

Existing networks included:

- bridge: `172.17.0.0/16`
- ecommerce-devops-platform_default: `172.24.0.0/16`
- junior-devops-network: `172.25.0.0/16`

The original Minikube subnet `192.168.58.0/24` was not in use by these networks.

### Step 7: Recreated the missing Docker network

Executed:

```bash
docker network create \
  --driver=bridge \
  --subnet=192.168.58.0/24 \
  --gateway=192.168.58.1 \
  devops-fresh
```

The Docker network was successfully created.

## 4. Current Status

### Completed Today

- GitLab Runner v19.6.1 installed.
- Official GitLab Runner repository configured.
- Identified the missing Minikube Docker network.
- Inspected the original Minikube container and configuration.
- Checked existing Docker subnet allocations.
- Recreated the `devops-fresh` Docker network.

### Pending

- Successfully start the existing Minikube cluster.
- Verify Kubernetes nodes and existing workloads.
- Register GitLab Runner with the GitLab project.
- Create the application Helm chart.
- Configure GitLab Container Registry.
- Create the GitLab CI/CD pipeline.

## 5. Next Session Plan

1. Continue troubleshooting Minikube startup using the latest error output.
2. Restore access to the existing Kubernetes cluster without deleting the profile.
3. Verify existing application and database resources.
4. Register GitLab Runner.
5. Prepare the Helm chart.
6. Configure the GitLab CI/CD pipeline.

## Important Notes

- Do not delete or recreate the existing Minikube profile.
- Preserve existing application containers, database data and Docker volumes.
- The original Minikube container and profile configuration were found to be intact during inspection.
- The Docker network was recreated, but successful Minikube startup has not yet been verified.
- GitLab Runner is installed but CI/CD execution has not started.

**Today's Outcome:** GitLab Runner installation was completed, and the missing Docker network was restored. Minikube startup troubleshooting remains in progress.


# Week 2 – Day 4: GitLab Runner & Kubernetes RBAC Configuration

**Date:** November 26, 2026  
**Project:** Highly Available Three-Tier Application on Kubernetes  
**Focus:** GitLab Runner integration with Kubernetes and RBAC security configuration

---

## 1. Today's Objective

The main objective was to configure GitLab Runner to communicate with our local Minikube Kubernetes cluster securely.

We want GitLab Runner to execute our CI/CD pipeline, build Docker images, and deploy our application to Kubernetes using Helm.

Before allowing automated deployments, we needed to configure the required tools and Kubernetes permissions.

## 2. Verified Required Tools

We verified that the GitLab Runner Linux user could access the following tools.

| Tool | Purpose | Status |
|---|---|---|
| Docker | Build container images | Verified |
| kubectl | Communicate with Kubernetes | Verified |
| Helm v4.3.0 | Deploy applications using Helm | Verified |

### Verify Docker access

```bash
sudo -u gitlab-runner docker version
```

### Verify kubectl access

```bash
sudo -u gitlab-runner kubectl --kubeconfig=/etc/gitlab-runner/.kube/config get nodes
```

### Verify Helm access

```bash
sudo -u gitlab-runner helm version
```

**Helm output:**

```text
Version: v4.3.0
```

## 3. Fixed Kubernetes Kubeconfig Permission Issues

Initially, GitLab Runner could not access the Kubernetes configuration and Minikube certificates.

### Problem

The original kubeconfig referenced certificate files inside:

```text
/home/teja/.minikube/
```

The `gitlab-runner` Linux user did not have permission to access those files.

We inspected the directory permissions:

```bash
ls -ld /etc/gitlab-runner
```

The directory had `700` permissions and was owned by root.

### Solution

Allowed directory traversal:

```bash
sudo chmod 711 /etc/gitlab-runner
```

Copied the required certificates:

```bash
sudo cp /home/teja/.minikube/profiles/devops-fresh/client.crt /etc/gitlab-runner/.kube/

sudo cp /home/teja/.minikube/profiles/devops-fresh/client.key /etc/gitlab-runner/.kube/

sudo cp /home/teja/.minikube/ca.crt /etc/gitlab-runner/.kube/
```

Updated ownership and permissions:

```bash
sudo chown gitlab-runner:gitlab-runner \
/etc/gitlab-runner/.kube/client.crt \
/etc/gitlab-runner/.kube/client.key \
/etc/gitlab-runner/.kube/ca.crt

sudo chmod 600 \
/etc/gitlab-runner/.kube/client.crt \
/etc/gitlab-runner/.kube/client.key \
/etc/gitlab-runner/.kube/ca.crt
```

Updated the certificate paths in the kubeconfig:

```bash
sudo sed -i \
-e 's|/home/teja/.minikube/profiles/devops-fresh/client.crt|/etc/gitlab-runner/.kube/client.crt|g' \
-e 's|/home/teja/.minikube/profiles/devops-fresh/client.key|/etc/gitlab-runner/.kube/client.key|g' \
-e 's|/home/teja/.minikube/ca.crt|/etc/gitlab-runner/.kube/ca.crt|g' \
/etc/gitlab-runner/.kube/config
```

### Verification

```bash
sudo -u gitlab-runner kubectl \
--kubeconfig=/etc/gitlab-runner/.kube/config get nodes
```

Output:

```text
NAME          STATUS   ROLES           VERSION
devops-fresh  Ready    control-plane   v1.35.1
```

This confirmed that GitLab Runner could communicate with Minikube.

However, this configuration used personal administrator credentials. We decided to replace them with a restricted Kubernetes ServiceAccount.

## 4. Created a Dedicated Kubernetes ServiceAccount

### What is a ServiceAccount?

A ServiceAccount is an identity used by applications and automation tools to communicate with the Kubernetes API.

Instead of allowing GitLab Runner to use personal administrator credentials, we created a dedicated identity.

**ServiceAccount name:** `gitlab-deployer`  
**Namespace:** `junior-devops`

Command:

```bash
kubectl create serviceaccount gitlab-deployer \
-n junior-devops
```

Verification:

```bash
kubectl get serviceaccount gitlab-deployer \
-n junior-devops
```

The ServiceAccount was created successfully.

## 5. Created a Kubernetes Role

### What is a Role?

A Kubernetes Role defines the permissions that an identity can have within a particular namespace.

We inspected the existing application resources:

```bash
kubectl get deployments,services,hpa,configmaps,secrets \
-n junior-devops
```

Based on the resources required for deployment, we created:

```text
k8s/gitlab-deployer-role.yaml
```

### Role configuration

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: gitlab-deployer-role
  namespace: junior-devops

rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]

  - apiGroups: [""]
    resources: ["services", "configmaps", "secrets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]

  - apiGroups: ["autoscaling"]
    resources: ["horizontalpodautoscalers"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]

  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

Applied the Role:

```bash
kubectl apply -f k8s/gitlab-deployer-role.yaml
```

### Added additional read-only permissions

Helm and deployment verification may need to inspect Pods, Events and ReplicaSets.

We added read-only access to these resources:

```bash
kubectl patch role gitlab-deployer-role -n junior-devops \
--type=json \
-p='[{"op":"add","path":"/rules/-","value":{"apiGroups":[""],"resources":["pods","events"],"verbs":["get","list","watch"]}},{"op":"add","path":"/rules/-","value":{"apiGroups":["apps"],"resources":["replicasets"],"verbs":["get","list","watch"]}}]'
```

## 6. Created a Kubernetes RoleBinding

### What is a RoleBinding?

A RoleBinding connects a Role to a ServiceAccount and grants that identity the permissions defined in the Role.

Created:

```text
k8s/gitlab-deployer-rolebinding.yaml
```

Configuration:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: gitlab-deployer-binding
  namespace: junior-devops

subjects:
  - kind: ServiceAccount
    name: gitlab-deployer
    namespace: junior-devops

roleRef:
  kind: Role
  name: gitlab-deployer-role
  apiGroup: rbac.authorization.k8s.io
```

Applied:

```bash
kubectl apply -f k8s/gitlab-deployer-rolebinding.yaml
```

Now the ServiceAccount was connected to the Role.

### Understanding the relationship

```text
ServiceAccount
gitlab-deployer
       |
       |
       v
RoleBinding
gitlab-deployer-binding
       |
       |
       v
Role
gitlab-deployer-role
       |
       |
       v
Permissions inside junior-devops namespace
```

## 7. Verified Kubernetes RBAC Permissions

We used `kubectl auth can-i` to verify whether the ServiceAccount had the expected permissions.

### Check 1: Create Deployments

```bash
kubectl auth can-i create deployments \
--as=system:serviceaccount:junior-devops:gitlab-deployer \
-n junior-devops
```

Output:

```text
yes
```

### Check 2: Update Deployments

```bash
kubectl auth can-i update deployments \
--as=system:serviceaccount:junior-devops:gitlab-deployer \
-n junior-devops
```

Output:

```text
yes
```

### Check 3: Create Services

```bash
kubectl auth can-i create services \
--as=system:serviceaccount:junior-devops:gitlab-deployer \
-n junior-devops
```

Output:

```text
yes
```

### Check 4: Access another namespace

```bash
kubectl auth can-i create deployments \
--as=system:serviceaccount:junior-devops:gitlab-deployer \
-n default
```

Output:

```text
no
```

### Check 5: List Pods

```bash
kubectl auth can-i list pods \
--as=system:serviceaccount:junior-devops:gitlab-deployer \
-n junior-devops
```

Output:

```text
yes
```

**Result:** The ServiceAccount has the required permissions in `junior-devops`, but does not have permission to create Deployments in the `default` namespace.

This demonstrates namespace-scoped access control using Kubernetes RBAC.

## 8. Generated a ServiceAccount Token

A ServiceAccount token is used to authenticate with the Kubernetes API.

Generated a temporary token:

```bash
kubectl create token gitlab-deployer \
-n junior-devops \
--duration=24h
```

The command succeeded.

The token is temporary and expires after 24 hours.

**Security:** The token should never be committed to Git or shared publicly.

## 9. Created and Tested a Restricted Kubeconfig

We created a separate kubeconfig for the new ServiceAccount.

File location:

```text
/tmp/gitlab-deployer-config
```

The kubeconfig was configured with:

- Kubernetes API server address from the current Minikube context.
- Minikube CA certificate.
- `gitlab-deployer` ServiceAccount token.
- Dedicated Kubernetes context.
- Default namespace set to `junior-devops`.

### Tested access to the project namespace

```bash
kubectl --kubeconfig=/tmp/gitlab-deployer-config \
get pods -n junior-devops
```

Output showed all seven Pods running:

```text
junior-devops-backend       2 Pods Running
junior-devops-frontend      2 Pods Running
todo-postgres               3 Pods Running
```

### Tested access to the default namespace

```bash
kubectl --kubeconfig=/tmp/gitlab-deployer-config \
get pods -n default
```

Output:

```text
Error from server (Forbidden):
pods is forbidden
```

**Result:** Both tests behaved as expected. The restricted kubeconfig successfully authenticates as `gitlab-deployer` and Kubernetes enforces the namespace permissions.

---

## 10. Today's Achievements

| Task | Status |
|---|---|
| Verified Docker access for GitLab Runner | Completed |
| Verified kubectl access | Completed |
| Verified Helm access | Completed |
| Fixed kubeconfig certificate permissions | Completed |
| Created dedicated ServiceAccount | Completed |
| Created Kubernetes Role | Completed |
| Created Kubernetes RoleBinding | Completed |
| Verified namespace-scoped RBAC | Completed |
| Generated temporary ServiceAccount token | Completed |
| Created restricted kubeconfig | Completed |
| Tested restricted namespace access | Completed |
| Installed restricted kubeconfig for GitLab Runner | Pending |

---

## 11. Pending Work – Next Session

We stopped after successfully testing the restricted kubeconfig.

### Step 1: Install the restricted kubeconfig

Copy the tested kubeconfig to the GitLab Runner directory:

```bash
sudo cp /tmp/gitlab-deployer-config \
/etc/gitlab-runner/.kube/config

sudo chown gitlab-runner:gitlab-runner \
/etc/gitlab-runner/.kube/config

sudo chmod 600 \
/etc/gitlab-runner/.kube/config
```

Then verify:

```bash
sudo -u gitlab-runner kubectl \
--kubeconfig=/etc/gitlab-runner/.kube/config \
get pods -n junior-devops
```

Also verify that access to the `default` namespace is denied.

**Note:** The token is valid for only 24 hours. Generate a fresh token if it has expired.

### Step 2: Prepare Helm Chart

Organize our application Kubernetes resources into a Helm chart.

### Step 3: Configure GitLab Container Registry

Configure the registry to store backend and frontend Docker images.

### Step 4: Create GitLab CI/CD Pipeline

Create:

```text
.gitlab-ci.yml
```

Planned stages:

1. Test
2. Build
3. Push
4. Deploy

### Step 5: Execute the pipeline

Push a code change to GitLab and verify that the pipeline automatically builds, pushes and deploys the updated application.

---

## 12. Important Security Notes

1. The temporary ServiceAccount token expires after 24 hours.
2. The current Role grants access to Secrets in the `junior-devops` namespace. This includes database credentials, so we should review whether these permissions can be narrowed.
3. The GitLab Runner registration token was exposed earlier and must be rotated before running CI/CD jobs.
4. Never commit kubeconfig files, authentication tokens, database passwords or other sensitive credentials to Git.
5. Keep GitLab Runner restricted to the trusted project.

---

## 13. Important Concepts Learned Today

| Concept | Explanation |
|---|---|
| GitLab Runner | Executes CI/CD pipeline jobs |
| Kubeconfig | Contains Kubernetes connection and authentication configuration |
| ServiceAccount | Identity used by automation tools and applications |
| Role | Defines namespace-level permissions |
| RoleBinding | Connects a Role to an identity |
| RBAC | Role-Based Access Control |
| ServiceAccount Token | Authenticates the ServiceAccount with Kubernetes |
| Namespace-scoped permissions | Restricts access to a particular namespace |

### Key Learning

**Principle of Least Privilege:** An automation tool should receive only the permissions required to perform its job.

We applied this principle by creating a dedicated Kubernetes ServiceAccount for GitLab Runner instead of using personal administrator credentials.

---

**End of Day 4 – November 26, 2026**

**Next session:** Complete the restricted GitLab Runner Kubernetes authentication setup and begin Helm Chart preparation.

# Helm Chart Setup – Progress Notes

**Project:** Junior DevOps – Highly Available Three-Tier Application  
**Date:** November 27, 2026  
**Status:** Helm chart created and validated; deployment pending.

---

## 1. Objective

The objective of this phase is to convert the existing Kubernetes YAML manifests into a Helm chart.

Helm helps us manage Kubernetes resources using reusable templates and centralized configuration values.

This will also help us automate application deployments through our GitLab CI/CD pipeline.

## 2. Helm Chart Directory Structure

Created the following directory structure:

```text
helm/
└── junior-devops-ha-app/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── backend-deployment.yaml
        ├── backend-service.yaml
        ├── backend-hpa.yaml
        ├── frontend-deployment.yaml
        └── frontend-service.yaml
```

## 3. Chart.yaml

Created `Chart.yaml` to define the Helm chart metadata.

```yaml
apiVersion: v2
name: junior-devops-ha-app
description: Helm chart for the Junior DevOps three-tier application
type: application
version: 0.1.0
appVersion: "1.0.0"
```

### Important fields

- `apiVersion`: Helm chart API version.
- `name`: Chart name.
- `description`: Description of the chart.
- `type`: Application chart.
- `version`: Helm chart version.
- `appVersion`: Application version.

## 4. values.yaml

Created `values.yaml` to maintain configurable values centrally instead of hardcoding them in Kubernetes templates.

```yaml
namespace: junior-devops

backend:
  replicaCount: 2
  image:
    repository: junior-devops-ha-app-backend
    tag: latest
    pullPolicy: Never
  service:
    type: ClusterIP
    port: 5001
    targetPort: 5001
  hpa:
    enabled: true
    minReplicas: 2
    maxReplicas: 4
    cpuUtilization: 50
  database:
    host: todo-postgres-rw
    port: "5432"
    name: todo_db
    user: todo_user
    existingSecret: todo-user-password
    secretKey: password

frontend:
  replicaCount: 2
  image:
    repository: junior-devops-ha-app-frontend
    tag: k8s-v1
    pullPolicy: Never
  service:
    type: NodePort
    port: 80
    targetPort: 80
    nodePort: 30080
```

### Important points

1. Backend HPA is enabled with a minimum of 2 and maximum of 4 replicas.
2. Frontend Deployment uses 2 replicas.
3. Backend database credentials are referenced from the existing Kubernetes Secret `todo-user-password`.
4. No database password is stored directly in Helm values.
5. Current image settings use local Minikube images. These will be changed to GitLab Container Registry images during CI/CD configuration.

## 5. Kubernetes YAML Converted into Helm Templates

Converted five existing Kubernetes manifests into Helm templates.

### Backend Deployment

File: `templates/backend-deployment.yaml`

- Uses Helm variables for image, ports and database configuration.
- References the existing database Secret.
- Preserves existing CPU and memory requests and limits.
- Does not specify `spec.replicas`, because the HPA manages backend scaling.

### Backend Service

File: `templates/backend-service.yaml`

- Service type: ClusterIP
- Port: 5001
- Target port: 5001

### Backend HPA

File: `templates/backend-hpa.yaml`

- Uses `autoscaling/v2`.
- Minimum replicas: 2.
- Maximum replicas: 4.
- Target CPU utilization: 50%.
- Uses a Helm conditional to create the HPA only when `backend.hpa.enabled` is true.

### Frontend Deployment

File: `templates/frontend-deployment.yaml`

- Replicas: 2.
- Container port: 80.
- Preserves existing resource requests and limits.
- Uses configurable image repository and tag.

### Frontend Service

File: `templates/frontend-service.yaml`

- Service type: NodePort.
- Service port: 80.
- Target port: 80.
- NodePort: 30080.

## 6. Helm Validation

### A. Helm Lint

Executed:

```bash
helm lint helm/junior-devops-ha-app
```

Output:

```text
==> Linting helm/junior-devops-ha-app
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

**Result:** Successful.

The icon message is only a recommendation, not an error.

### B. Helm Template

Executed:

```bash
helm template junior-devops helm/junior-devops-ha-app
```

Helm successfully generated all five Kubernetes resources:

1. Backend Service
2. Frontend Service
3. Backend Deployment
4. Frontend Deployment
5. Backend HPA

Verified that Helm correctly replaced template variables with values from `values.yaml`.

**Result:** Successful.

### C. Helm Server-Side Dry Run

Executed:

```bash
helm upgrade --install junior-devops \
  helm/junior-devops-ha-app \
  --namespace junior-devops \
  --take-ownership \
  --dry-run=server \
  --debug
```

Important output:

```text
Release "junior-devops" does not exist. Installing it now.

STATUS: pending-install
REVISION: 1
DESCRIPTION: Dry run complete
```

**Result:** Dry run completed successfully.

No actual Helm installation was performed.

## 7. Understanding Helm

The basic Helm workflow:

```text
Chart.yaml
    |
    v
values.yaml
    |
    v
templates/
    |
    v
Helm
    |
    v
Generated Kubernetes YAML
    |
    v
Kubernetes Cluster
```

- `Chart.yaml` contains chart metadata.
- `values.yaml` contains configurable values.
- `templates/` contains Kubernetes YAML with Helm expressions.
- Helm combines these files and generates Kubernetes manifests.
- Helm deploys or updates resources when an installation or upgrade command is executed.

One important benefit is that we can change an image tag during CI/CD without manually editing the Deployment template.

Example:

```bash
helm upgrade --install junior-devops \
  ./helm/junior-devops-ha-app \
  --namespace junior-devops \
  --set backend.image.tag=a82f91c
```

Here, `a82f91c` is an example commit-based image tag.

## 8. Current Project Status

| Task | Status |
|---|---|
| Helm directory structure | Completed |
| Chart.yaml | Completed |
| values.yaml | Completed |
| Backend Deployment template | Completed |
| Backend Service template | Completed |
| Backend HPA template | Completed |
| Frontend Deployment template | Completed |
| Frontend Service template | Completed |
| Helm lint | Passed |
| Helm template | Passed |
| Server-side dry run | Passed |
| Actual Helm installation | Pending |
| Existing resource adoption | Pending |
| GitLab CI/CD pipeline | Pending |

## 9. Important: Existing Kubernetes Resources

Our application is already running in the `junior-devops` namespace.

Existing resources include:

- Backend Deployment: 2 replicas.
- Frontend Deployment: 2 replicas.
- Backend Service: ClusterIP.
- Frontend Service: NodePort 30080.
- Backend HPA: Minimum 2, maximum 4.
- CNPG PostgreSQL cluster: 3 instances.

These resources were originally created using Kubernetes manifests and are not yet managed by Helm.

We discovered that our installed Helm version supports:

```bash
--take-ownership
```

This option allows Helm to adopt existing Kubernetes resources.

However, we have not performed the actual adoption yet.

**Important:** The existing application and database resources have not been modified by today's Helm preparation and validation steps.

## 10. Next Steps – November 28, 2026

Continue from the following point:

1. Take configuration backups of the five existing application resources.
2. Review the backups.
3. Safely adopt existing resources into Helm using `--take-ownership`.
4. Verify that all Deployments, Services and HPA remain healthy.
5. Test frontend and backend application functionality.
6. Confirm that the Helm release is installed successfully.
7. Continue GitLab CI/CD pipeline configuration.

### Expected CI/CD Workflow

```text
Developer pushes code to GitLab
              |
              v
       GitLab CI Pipeline
              |
              v
        Lint and Test
              |
              v
       Build Docker Images
              |
              v
   Push Images to GitLab Registry
              |
              v
       Helm Upgrade/Install
              |
              v
      Kubernetes Deployment
              |
              v
       Verify Application
```

---

**End of November 27 progress notes.**

**Next starting point:** Back up the five existing Kubernetes application resources before performing the actual Helm adoption.

# Helm Adoption & Application Verification – Progress Report

**Project:** Junior DevOps – Highly Available Three-Tier Application  
**Date:** November 30, 2026  
**Status:** Helm adoption completed successfully.

---

## 1. Objective

The main objective of this phase was to integrate Helm into our existing Kubernetes application deployment.

Previously, our frontend and backend Kubernetes resources were managed manually using `kubectl apply`.

We converted the existing Kubernetes manifests into a Helm chart and today successfully transferred management of those existing resources to Helm without deleting or recreating the application.

## 2. Started the Existing Minikube Cluster

Resumed the project by starting the existing Minikube profile.

Command:

```bash
minikube start -p devops-fresh
```

Verified the Kubernetes resources in the `junior-devops` namespace.

```bash
kubectl get deployments,services,hpa -n junior-devops
```

### Initial application status

| Component | Configuration |
|---|---|
| Backend Deployment | 2 replicas |
| Frontend Deployment | 2 replicas |
| Backend Service | ClusterIP, port 5001 |
| Frontend Service | NodePort, port 30080 |
| Backend HPA | Minimum 2, maximum 4 |
| PostgreSQL | CNPG cluster with 3 instances |

## 3. Verified Application and Database Pods

Executed:

```bash
kubectl get pods -n junior-devops -o wide
```

Verified the following:

| Component | Pods | Status |
|---|---:|---|
| Backend | 2 | Running |
| Frontend | 2 | Running |
| PostgreSQL | 3 | Running |
| **Total** | **7** | **All Ready** |

All seven pods were running and ready.

## 4. Backed Up Existing Kubernetes Resources

Before transferring resource management to Helm, created configuration backups.

Command:

```bash
mkdir -p backups/pre-helm
```

Backed up the following five resources:

1. Backend Deployment
2. Frontend Deployment
3. Backend Service
4. Frontend Service
5. Backend HPA

Backup commands:

```bash
kubectl get deployment junior-devops-backend \
  -n junior-devops -o yaml \
  > backups/pre-helm/backend-deployment.yaml

kubectl get deployment junior-devops-frontend \
  -n junior-devops -o yaml \
  > backups/pre-helm/frontend-deployment.yaml

kubectl get service junior-devops-backend \
  -n junior-devops -o yaml \
  > backups/pre-helm/backend-service.yaml

kubectl get service junior-devops-frontend \
  -n junior-devops -o yaml \
  > backups/pre-helm/frontend-service.yaml

kubectl get hpa junior-devops-backend-hpa \
  -n junior-devops -o yaml \
  > backups/pre-helm/backend-hpa.yaml
```

Verified backups:

```bash
ls -lh backups/pre-helm/
```

All five configuration backups were created successfully.

## 5. Checked Existing Helm Ownership

Before adoption, checked whether the existing Deployments already contained Helm ownership metadata.

Backend Deployment:

```bash
kubectl get deployment junior-devops-backend -n junior-devops \
  -o jsonpath='{.metadata.annotations.meta\.helm\.sh/release-name}{"\n"}'
```

Frontend Deployment:

```bash
kubectl get deployment junior-devops-frontend -n junior-devops \
  -o jsonpath='{.metadata.annotations.meta\.helm\.sh/release-name}{"\n"}'
```

Both commands returned empty output.

This confirmed that the Deployments were not previously managed by Helm.

Also checked existing Helm releases:

```bash
helm list -n junior-devops
```

No existing Helm release was found.

## 6. Actual Helm Resource Adoption

Our installed Helm version supports the `--take-ownership` option.

This option allows Helm to adopt existing Kubernetes resources even when they do not have Helm ownership metadata.

Executed:

```bash
helm upgrade --install junior-devops \
  helm/junior-devops-ha-app \
  --namespace junior-devops \
  --take-ownership
```

### Installation output

```text
Release "junior-devops" does not exist. Installing it now.

NAME: junior-devops
NAMESPACE: junior-devops
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
```

**Result: Successful.**

Helm successfully created the release and adopted the five existing application resources.

### Resources adopted by Helm

| Resource | Name |
|---|---|
| Backend Deployment | junior-devops-backend |
| Backend Service | junior-devops-backend |
| Backend HPA | junior-devops-backend-hpa |
| Frontend Deployment | junior-devops-frontend |
| Frontend Service | junior-devops-frontend |

The CNPG PostgreSQL cluster and its resources remain outside this Helm chart.

## 7. Verified Helm Release

Executed:

```bash
helm list -n junior-devops
```

Output:

```text
NAME            NAMESPACE       REVISION   STATUS
junior-devops   junior-devops   1          deployed
```

Chart information:

- Release name: `junior-devops`
- Namespace: `junior-devops`
- Chart: `junior-devops-ha-app-0.1.0`
- Application version: `1.0.0`
- Revision: `1`
- Status: `deployed`

## 8. Verified Kubernetes Resources After Adoption

Executed:

```bash
kubectl get pods,deployments,services,hpa -n junior-devops
```

### Final resource status

| Resource | Expected | Verified |
|---|---:|---:|
| Backend pods | 2 | 2 Running |
| Frontend pods | 2 | 2 Running |
| PostgreSQL pods | 3 | 3 Running |
| Backend Deployment | 2/2 | 2/2 |
| Frontend Deployment | 2/2 | 2/2 |
| Backend HPA | 2–4 | 2 replicas |

Service configuration remained unchanged:

- Backend Service: ClusterIP, port 5001.
- Frontend Service: NodePort, port 30080.

The existing pods remained in place after Helm adoption; no Deployment rollout was triggered by this operation.

## 9. Application Functionality Verification

After Helm adoption, tested the frontend application.

Used frontend port-forwarding:

```bash
kubectl port-forward service/junior-devops-frontend \
  8082:80 -n junior-devops
```

Opened:

```text
http://127.0.0.1:8082
```

Verified that:

- Todo application loaded successfully.
- Existing Todo records were displayed.
- Adding tasks worked.
- Deleting tasks worked.

### Backend API verification

Initially, testing the backend through local port 5001 returned HTTP 500.

However, both backend replicas were running and their logs showed successful requests from the frontend.

After identifying that local port 5001 was already occupied, used an alternative local port.

Started port-forwarding:

```bash
kubectl port-forward --address 127.0.0.1 \
  service/junior-devops-backend 5002:5001 \
  -n junior-devops
```

Tested:

```bash
curl -i http://127.0.0.1:5002/todos
```

### API response

```text
HTTP/1.1 200 OK
Content-Type: application/json
```

The API successfully returned existing Todo records.

Example response:

```json
{
  "todos": [
    {
      "completed": false,
      "id": 2,
      "task": "Test PostgreSQL persistence"
    },
    {
      "completed": false,
      "id": 3,
      "task": "learn Kubernetes"
    },
    {
      "completed": false,
      "id": 4,
      "task": "learn docker"
    },
    {
      "completed": false,
      "id": 5,
      "task": "CICD pipeline"
    }
  ]
}
```

**Result:** Backend API successfully returned HTTP 200 using local port 5002.

The original port 5001 issue was avoided using an alternative port. Its exact cause was not conclusively established.

---

## 10. What We Achieved

The major achievement today was successfully transitioning from manually managed Kubernetes resources to Helm-managed application deployments.

### Before Helm

```text
Kubernetes YAML files
        |
        v
   kubectl apply
        |
        v
Kubernetes Resources
```

### After Helm

```text
Chart.yaml
     |
     v
 values.yaml
     |
     v
  templates/
     |
     v
    Helm
     |
     v
Helm Release
     |
     v
Kubernetes Resources
```

Helm now manages the five application resources through the release named `junior-devops`.

This provides a foundation for automated deployments through GitLab CI/CD.

## 11. Current Project Progress

| Task | Status |
|---|---|
| Three-tier application | Completed |
| Kubernetes Deployments and Services | Completed |
| Backend HPA | Completed |
| CNPG PostgreSQL cluster | Completed |
| Database migration | Completed |
| GitLab repository | Completed |
| GitLab Runner setup | Completed |
| Runner Kubernetes access | Completed |
| Helm chart creation | Completed |
| Helm lint validation | Passed |
| Helm template validation | Passed |
| Helm server-side dry run | Passed |
| Helm resource adoption | Completed |
| Application verification after adoption | Completed |
| GitLab CI/CD pipeline | Pending |

## 12. Next Steps – GitLab CI/CD Pipeline

The next major phase is implementing the GitLab CI/CD pipeline.

Planned workflow:

```text
Developer pushes code to GitLab
              |
              v
       GitLab CI Pipeline
              |
              v
         Lint and Test
              |
              v
       Build Docker Images
              |
              v
   Push Images to GitLab Registry
              |
              v
      Use Commit SHA Tags
              |
              v
       Helm Upgrade/Install
              |
              v
      Kubernetes Deployment
              |
              v
       Verify Application
```

### Planned CI/CD stages

1. **Test:** Run application linting and tests.
2. **Build:** Build backend and frontend Docker images.
3. **Push:** Push images to GitLab Container Registry.
4. **Deploy:** Deploy updated application using Helm.
5. **Verify:** Check Kubernetes rollout and application health.

Important requirements:

- Use Git commit SHA for Docker image tags instead of `latest`.
- Keep secrets outside Git and Docker images.
- Use the existing self-hosted GitLab Runner.
- Use the restricted Kubernetes ServiceAccount for deployment.
- Keep the CNPG database independently managed.
- Deploy application updates using Helm.

---

**End of November 30, 2026 progress report.**

**Next starting point:** Begin GitLab CI/CD pipeline configuration and integrate GitLab Container Registry with the existing Helm chart.


Junior DevOps HA Application --- Daily Progress Report
Date: 1 December 2026
Project: Junior DevOps HA Application
Namespace: junior-devops
1. Today's objective
Integrate the application with GitLab Container Registry and verify that
Kubernetes can deploy and run the frontend and backend using images
stored in the private registry.
2. Work completed
2.1 Docker image build and tagging
Built the frontend and backend Docker images locally.

Created GitLab Registry tags:
docker tag junior-devops-backend:local-test \
  registry.gitlab.com/tejagandham18/junior-devops-ha-app/backend:local-test

docker tag junior-devops-frontend:local-test \
  registry.gitlab.com/tejagandham18/junior-devops-ha-app/frontend:local-test
2.2 GitLab Container Registry authentication
Created a GitLab Deploy Token with the following permissions:
- read_registry
- write_registry
Authenticated Docker with GitLab:
docker login registry.gitlab.com
Result: Docker login succeeded.
Security note: The Deploy Token is a credential. Do not commit it to
Git, paste it into project documentation, or share it in screenshots.

2.3 Pushed images to GitLab Container Registry
Successfully pushed both images:
docker push registry.gitlab.com/tejagandham18/junior-devops-ha-app/backend:local-test

docker push registry.gitlab.com/tejagandham18/junior-devops-ha-app/frontend:local-test
Registry image references:
  Component                           Image
  Backend                             registry.gitlab.com/tejagandham18/junior-devops-ha-app/backend:local-test
Frontend                            registry.gitlab.com/tejagandham18/junior-devops-ha-app/frontend:local-test
Both pushes completed successfully and returned image digests.
2.4 Created Kubernetes registry pull Secret
Checked for the Secret:
kubectl get secret gitlab-registry -n junior-devops
It did not exist, so created it using the Deploy Token credentials:
kubectl create secret docker-registry gitlab-registry \
  --docker-server=registry.gitlab.com \
  --docker-username="$REGISTRY_USER" \
  --docker-password="$REGISTRY_TOKEN" \
  --docker-email="noreply@example.com" \
  -n junior-devops
The username and token were entered interactively and the shell
variables were unset afterwards.

Verified the Secret:
kubectl get secret gitlab-registry -n junior-devops
Result:
- Name: gitlab-registry
- Type: kubernetes.io/dockerconfigjson
- Namespace: junior-devops
This Secret allows Kubernetes to authenticate when pulling private
images from GitLab Container Registry.
2.5 Updated Helm values
Updated:

helm/junior-devops-ha-app/values.yaml

Changed the backend and frontend image repositories to their GitLab
Registry paths, set both tags to local-test, and changed the pull
policy to IfNotPresent.

The Helm values also reference the registry pull Secret:
imagePullSecrets:
  - name: gitlab-registry
Preserved the existing database configuration, service settings, replica
counts, and HPA settings.
2.6 Validated the Helm chart
Ran:
helm lint helm/junior-devops-ha-app
Result: 1 chart(s) linted, 0 chart(s) failed.

Rendered the Kubernetes manifests without deploying:
helm template junior-devops helm/junior-devops-ha-app \
  --namespace junior-devops
Verified in the rendered manifests:
- Backend and frontend image references point to GitLab Container
  Registry.
- Both Deployments reference gitlab-registry.
- imagePullPolicy is IfNotPresent.
- Backend HPA minimum is 2 and maximum is 4.
- Frontend replica count is 2.
- Backend database settings still use todo-postgres-rw and the
  existing todo-user-password Secret.
2.7 Resolved Helm upgrade ownership conflict
The first Helm upgrade reported conflicts because
kubectl-client-side-apply previously managed the Deployment image and
image pull policy fields.

Resolved the conflict with:
helm upgrade junior-devops helm/junior-devops-ha-app \
  --namespace junior-devops \
  --force-conflicts \
  --wait \
  --timeout 5m
Result:
- Release: junior-devops
- Namespace: junior-devops
- Status: deployed
- Revision: 3
- Description: Upgrade complete
2.8 Verified Pods and Services
Ran:
kubectl get pods -n junior-devops -o wide
Observed all seven Pods in Running state:

  Component             Running Pods
  Backend                          2
Frontend                         2
PostgreSQL / CNPG                3
Total                    7

The newly deployed frontend and backend Pods showed 1/1 Running and
zero restarts at the time of verification.

Checked Services:
kubectl get svc -n junior-devops
Confirmed the backend ClusterIP Service, frontend NodePort Service, and
CNPG database services were present. The frontend NodePort is 30080;
the backend Service port is 5001; the CNPG read-write Service is
todo-postgres-rw.
2.9 Tested the application
Port 8080 was already serving Jenkins, so it was not reused.

Started a port-forward on local port 8081:
kubectl port-forward svc/junior-devops-frontend 8081:80 \
  -n junior-devops
Opened:

http://localhost:8081

Result: The TODO application opened successfully. TODO CRUD
operations were tested and confirmed working.
3. Final status
  Area                                        Status
  Backend Docker image built and tagged       Completed
Frontend Docker image built and tagged      Completed
Docker authenticated with GitLab Registry   Completed
Backend image pushed to GitLab Registry     Completed
Frontend image pushed to GitLab Registry    Completed
Kubernetes registry pull Secret created     Completed
Helm values updated for GitLab images       Completed
Helm lint and template validation           Passed
Helm upgrade using GitLab images            Completed
Frontend and backend Pods verified          Passed
Three CNPG Pods verified Running            Passed
Frontend access verified                    Passed
TODO CRUD testing                           Passed
4. Important distinction: manual deployment vs automated CI/CD
Today's work successfully tested this manual workflow:

Local Docker build → GitLab Registry push → Kubernetes registry Secret
→ Helm upgrade → application verification

This is an important part of the CI/CD implementation, but it does
not mean the complete automated GitLab CI/CD pipeline has been
executed.

The .gitlab-ci.yml configuration exists, but GitLab.com account
verification is currently blocking pipeline execution. The GitLab
pipeline has therefore not yet been proven end-to-end.

The images pushed today use the temporary test tag local-test. The
intended pipeline will use commit-specific image tags such as
$CI_COMMIT_SHORT_SHA.
5. Pending work
1. Resolve the GitLab.com account-verification restriction or choose an
   acceptable alternative CI execution route.
2. Complete and validate the automated build, test, and push jobs.
3. Complete the automated Helm deployment job.
4. Test the full commit → pipeline → build → push → deploy workflow.
5. Verify CNPG automatic failover; a controlled switchover was tested
   previously, but automatic failover is still pending verification.
6. Complete remaining Week 2 documentation and evidence.
6. Important notes for the next session
- Project directory: ~/junior-devops-ha-app
- Kubernetes context/profile: devops-fresh
- Kubernetes namespace: junior-devops
- Helm release: junior-devops
- Helm chart: helm/junior-devops-ha-app
- GitLab project: tejagandham18/junior-devops-ha-app
- GitLab Registry host: registry.gitlab.com
- Registry pull Secret: gitlab-registry
- Frontend test URL while port-forward is running:
  http://localhost:8081
The kubectl port-forward process must remain running in its terminal
while using that local URL. Stop it with Ctrl+C when finished.

The Kubernetes deployer ServiceAccount kubeconfig uses a time-limited
token (previously generated for 24 hours). Check or refresh that token
before a future CI deployment if it has expired.

Do not commit .env, registry tokens, kubeconfig files, database
backups, or other secrets.
7. Today's achievement
Successfully deployed and tested the TODO application using private
Docker images stored in GitLab Container Registry, with Helm managing
the Kubernetes deployment.

The application and database Pods were healthy at the end of today's
session, and CRUD testing passed.



# DevOps Project – Daily Progress Report

**Date:** December 2, 2026  
**Project:** Junior DevOps – Highly Available Three-Tier Application on Kubernetes  
**Focus:** GitHub Integration and GitHub Actions Self-Hosted Runner Setup

---

## 1. Today's Objectives

The main objective was to configure GitHub as our source-code repository and set up GitHub Actions as an alternative CI/CD automation platform.

We selected GitHub Actions because GitLab CI pipeline execution was blocked by GitLab account verification requirements.

We decided to retain GitLab Container Registry for storing Docker images and use GitHub Actions for pipeline orchestration.

---

## 2. GitHub Repository Creation

Created a new private GitHub repository:

**Repository:** `junior-devops-ha-app`

**URL:** https://github.com/tejagandham18/junior-devops-ha-app

- Repository visibility: Private
- Default branch: `main`
- GitLab repository was preserved.
- GitHub was added as a second Git remote.

### Configured Git Remotes

```bash
git remote add github git@github.com:tejagandham18/junior-devops-ha-app.git
```

Verified using:

```bash
git remote -v
```

Configured remotes:

- `gitlab` – Existing GitLab repository.
- `github` – New GitHub repository.

Both repositories can be accessed from the same local project.

---

## 3. SSH Authentication Configuration

Initially encountered:

```text
git@github.com: Permission denied (publickey).
```

The existing SSH key was configured for GitLab but was not automatically selected for GitHub.

Inspected existing SSH files:

```bash
ls -la ~/.ssh
```

Reused the existing SSH key:

- `gitlab_key`
- `gitlab_key.pub`

Added the public key to GitHub SSH Keys settings.

Configured SSH using:

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/gitlab_key
    IdentitiesOnly yes
```

Set permissions:

```bash
chmod 600 ~/.ssh/config
```

Verified GitHub authentication successfully.

```bash
ssh -T git@github.com
```

Also verified repository access:

```bash
git ls-remote github
```

**Result:** GitHub SSH authentication successful.

---

## 4. Project Files Prepared and Pushed to GitHub

Inspected untracked project files and identified 11 configuration files that needed to be added.

### Files Added

**Docker and CI configuration:**
- `.dockerignore`
- `.gitlab-ci.yml`

**Helm charts:**
- `helm/junior-devops-ha-app/Chart.yaml`
- `helm/junior-devops-ha-app/templates/backend-deployment.yaml`
- `helm/junior-devops-ha-app/templates/backend-hpa.yaml`
- `helm/junior-devops-ha-app/templates/backend-service.yaml`
- `helm/junior-devops-ha-app/templates/frontend-deployment.yaml`
- `helm/junior-devops-ha-app/templates/frontend-service.yaml`
- `helm/junior-devops-ha-app/values.yaml`

**Kubernetes RBAC:**
- `k8s/gitlab-deployer-role.yaml`
- `k8s/gitlab-deployer-rolebinding.yaml`

### Security Check

Checked the configuration files for common credential patterns.

The only match was:

```yaml
existingSecret: todo-user-password
```

This is a Kubernetes Secret reference, not an actual password.

No actual credentials were identified by this check.

### Formatting Correction

Encountered Windows-style CRLF line endings in two Kubernetes YAML files.

Corrected them using:

```bash
sed -i 's/\r$//' k8s/gitlab-deployer-role.yaml k8s/gitlab-deployer-rolebinding.yaml
```

Verified formatting:

```bash
git --no-pager diff --cached --check
```

**Result:** Formatting check passed.

### Git Commit

Created the commit:

```bash
git commit -m "Add Helm charts and CI/CD configuration"
```

Commit details:

- Commit ID: `9a1853d`
- 11 files changed
- 290 insertions

Pushed the project to GitHub:

```bash
git push -u github main
```

**Result:** Successfully pushed the project to GitHub.

---

## 5. GitHub Actions Self-Hosted Runner Setup

### Why a Self-Hosted Runner?

Our Kubernetes cluster is running locally through Minikube in WSL Ubuntu.

A self-hosted runner allows GitHub Actions to execute pipeline jobs directly inside our existing WSL environment.

This allows the pipeline to access our existing tools:

- Docker
- Git
- kubectl
- Helm
- Minikube Kubernetes cluster

### Runner Installation

Navigated to:

GitHub Repository → Settings → Actions → Runners → New self-hosted runner.

Selected:

- Operating System: Linux
- Architecture: x64

Created a separate runner directory:

```bash
mkdir actions-runner && cd actions-runner
```

Downloaded GitHub Actions Runner version `2.338.2`.

Verified the SHA-256 checksum:

```text
actions-runner-linux-x64-2.338.2.tar.gz: OK
```

Extracted the package:

```bash
tar xzf ./actions-runner-linux-x64-2.338.2.tar.gz
```

### Runner Registration

Successfully connected the runner to the GitHub repository.

Runner configuration:

| Configuration | Value |
|---|---|
| Runner name | wsl-ubuntu-devops |
| Runner group | Default |
| Operating system | Linux |
| Architecture | X64 |
| Labels | self-hosted, Linux, X64 |
| Work folder | _work |

### Starting the Runner

Started the runner using:

```bash
./run.sh
```

Received:

```text
Connected to GitHub

Current runner version: '2.338.2'

Listening for Jobs
```

Verified the runner in:

GitHub Repository → Settings → Actions → Runners.

**Result:** Runner successfully registered and displayed as Idle/Online.

---

## 6. Current Architecture

Our planned CI/CD architecture:

1. Developer pushes code to GitHub.
2. GitHub Actions detects the push event.
3. GitHub Actions assigns jobs to our self-hosted WSL runner.
4. Runner validates the application.
5. Docker builds backend and frontend images.
6. Images are pushed to GitLab Container Registry.
7. Helm deploys the updated application to Minikube.
8. Kubernetes runs the updated three-tier application.

### Technology Responsibilities

| Technology | Responsibility |
|---|---|
| GitHub | Source-code repository |
| GitHub Actions | CI/CD orchestration |
| Self-hosted Runner | Executes pipeline jobs |
| Docker | Builds container images |
| GitLab Container Registry | Stores Docker images |
| Helm | Manages Kubernetes deployments |
| Kubernetes | Runs the application |
| CNPG | Manages PostgreSQL cluster |

---

## 7. Current Progress

| Task | Status |
|---|---|
| GitHub repository creation | Completed |
| GitHub remote configuration | Completed |
| SSH authentication | Completed |
| Project push to GitHub | Completed |
| Helm and Kubernetes files pushed | Completed |
| GitHub Actions runner installation | Completed |
| Runner registration | Completed |
| Runner online verification | Completed |
| First GitHub Actions workflow | Pending |
| Docker build automation | Pending |
| Registry push automation | Pending |
| Kubernetes deployment automation | Pending |

---

## 8. Next Session – December 3, 2026

We stopped at Step 21.

### Step 21: Create the First GitHub Actions Workflow

Create the workflow directory:

```bash
cd ~/junior-devops-ha-app
mkdir -p .github/workflows
```

Create the workflow file:

```bash
nano .github/workflows/ci-cd.yml
```

### Planned Workflow Development

**Stage 1 – Environment Verification**
- Verify Python.
- Verify Git.
- Verify Docker.
- Verify kubectl.
- Verify Helm.
- Confirm that the self-hosted runner can execute jobs.

**Stage 2 – Continuous Integration**
- Validate backend Python code.
- Run application tests.

**Stage 3 – Docker Image Build**
- Build backend Docker image.
- Build frontend Docker image.
- Tag images using Git commit SHA.

**Stage 4 – Container Registry**
- Configure GitHub Actions Secrets.
- Authenticate with GitLab Container Registry.
- Push backend and frontend images.

**Stage 5 – Continuous Deployment**
- Configure Kubernetes access securely.
- Deploy using Helm.
- Verify Kubernetes rollout.
- Verify application functionality.

---

## 9. Runner Shutdown and Restart

The runner is currently running interactively through `./run.sh`.

To stop it safely at the end of the session:

```text
Ctrl + C
```

This stops the runner process without unregistering or deleting it.

To restart it during the next session:

```bash
cd ~/junior-devops-ha-app/actions-runner
./run.sh
```

Keep the runner terminal open while executing GitHub Actions workflows.

---

## 10. Final Summary

Successfully connected our existing DevOps project to GitHub while preserving the original GitLab repository.

Configured SSH authentication, pushed the required Helm and Kubernetes configuration files, installed GitHub Actions Runner in WSL Ubuntu, and verified that the runner is online.

**Today's major achievement:** GitHub Actions self-hosted runner is ready to execute jobs.

**Remaining objective:** Build and test the complete automated CI/CD pipeline using GitHub Actions, Docker, GitLab Container Registry, Helm and Kubernetes.


# Junior DevOps HA Application – Project Progress Report

**Project:** Highly Available Three-Tier Application on Kubernetes  
**Progress Updated:** December 4, 2026  
**Status:** Core Infrastructure and CI/CD Completed – Final Phase In Progress

---

## 1. Project Overview

The objective of this project is to design and deploy a highly available three-tier application using Docker, Kubernetes, CloudNativePG, GitHub Actions, GitLab Container Registry, Helm, Prometheus and Grafana.

The application consists of:

- **Frontend:** User interface served through Nginx.
- **Backend:** Flask REST API.
- **Database:** PostgreSQL managed using CloudNativePG (CNPG).

The project focuses on containerization, Kubernetes orchestration, database high availability, automated CI/CD, monitoring, autoscaling and failure recovery.

---

## 2. Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | PostgreSQL |
| Containerization | Docker |
| Container Orchestration | Kubernetes |
| Local Kubernetes | Minikube |
| Database High Availability | CloudNativePG |
| Package Management | Helm |
| Source Code Management | Git and GitHub |
| CI/CD | GitHub Actions |
| Container Registry | GitLab Container Registry |
| Autoscaling | Kubernetes HPA |
| Metrics | Kubernetes Metrics Server |
| Monitoring | Prometheus and Grafana (Pending) |
| Load Testing | k6 (Pending) |

---

## 3. Work Completed

### 3.1 Three-Tier Application

- Developed the frontend using HTML, CSS and JavaScript.
- Developed REST APIs using Python Flask.
- Integrated the backend with PostgreSQL.
- Implemented Todo CRUD operations:
  - Create Todo
  - Read Todos
  - Update Todo
  - Delete Todo
- Implemented application health endpoints.
- Verified frontend and backend communication.
- Verified application functionality through the Kubernetes deployment.

### 3.2 Docker Containerization

- Created a backend Dockerfile.
- Created a frontend Dockerfile.
- Built Docker images for both application components.
- Verified Docker image builds.
- Configured `.dockerignore` to exclude unnecessary files and sensitive information from build contexts.

### 3.3 Kubernetes Deployment

- Created and configured the Minikube Kubernetes environment.
- Deployed frontend and backend workloads.
- Configured Kubernetes Services.
- Configured application environment variables.
- Configured Kubernetes Secrets for database credentials.
- Deployed the application using Helm.
- Configured two backend replicas and two frontend replicas.
- Verified application availability and CRUD operations.

### 3.4 PostgreSQL High Availability Using CloudNativePG

- Installed the CloudNativePG operator.
- Created a PostgreSQL cluster named `todo-postgres`.
- Configured three PostgreSQL instances.
- Configured persistent volume claims.
- Created the database and application database role.
- Migrated the existing PostgreSQL database into CNPG.
- Restored the database backup.
- Verified the restored Todo records through the backend API.
- Configured read-write, read-only and read services.
- Performed a controlled primary switchover.
- Verified that the application continued working after the controlled switchover.

**Important:** Unexpected primary failure and automatic failover testing are still pending.

### 3.5 Horizontal Pod Autoscaling

- Enabled Kubernetes Metrics Server.
- Configured Horizontal Pod Autoscaling for the backend.
- Configured minimum replicas: 2.
- Configured maximum replicas: 4.
- Configured CPU utilization target: 50%.
- Previously generated application load and observed backend scaling from two to four replicas.
- Verified that the replicas scaled back down after load reduced.

### 3.6 GitHub Actions CI/CD Pipeline

Implemented an automated CI/CD pipeline using a self-hosted GitHub Actions runner on WSL Ubuntu.

The pipeline currently performs four major jobs:

1. **Backend Tests**
   - Installs Python dependencies.
   - Checks Python compilation.
   - Executes automated unit tests.

2. **Docker Build and Push**
   - Builds backend Docker images.
   - Builds frontend Docker images.
   - Tags images using the Git commit SHA.
   - Pushes images to GitLab Container Registry.

3. **Environment Verification**
   - Checks Python, Git and Docker.
   - Verifies kubectl connectivity.
   - Verifies Helm installation.
   - Checks Kubernetes nodes.
   - Checks the Helm release.

4. **Automated Kubernetes Deployment**
   - Uses Helm to deploy the newly built images.
   - Updates backend and frontend image tags.
   - Waits for Helm deployment completion.
   - Verifies backend and frontend rollouts.
   - Displays application pod status.

### 3.7 Automated Backend Testing

Created the test suite in `tests/test_app.py`.

Implemented 10 automated tests covering:

- Home endpoint.
- Health endpoint.
- Database connection failure.
- Get all Todos.
- Create Todo.
- Reject empty Todo.
- Update Todo.
- Update nonexistent Todo.
- Delete Todo.
- Delete nonexistent Todo.

All 10 tests passed locally and in GitHub Actions.

**Note:** Database interactions in these unit tests are mocked. They validate backend response handling and application logic, not actual PostgreSQL persistence.

### 3.8 GitLab Container Registry

Configured GitLab Container Registry for storing application images.

Configured GitHub repository secrets:

- `REGISTRY_USER`
- `REGISTRY_PASSWORD`

Successfully pushed backend and frontend images using commit-specific tags.

Verified that both image repositories contain the expected tags.

---

## 4. Current Kubernetes Deployment Status

**Namespace:** `junior-devops`

Latest verified pod status:

| Component | Replicas | Ready |
|---|---:|---:|
| Backend | 2 | 2/2 |
| Frontend | 2 | 2/2 |
| PostgreSQL | 3 | 3/3 |
| **Total** | **7** | **7/7** |

All seven pods were Running and Ready during the latest verification.

### Latest deployed images

**Backend:**
`registry.gitlab.com/tejagandham18/junior-devops-ha-app/backend:1c1909c`

**Frontend:**
`registry.gitlab.com/tejagandham18/junior-devops-ha-app/frontend:1c1909c`

Both deployments were verified using:

```bash
kubectl get deployments -n junior-devops -o wide
```

The image tags were also verified using:

```bash
kubectl get deployments -n junior-devops \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{range .spec.template.spec.containers[*]}{"  "}{.image}{"\n"}{end}{end}'
```

---

## 5. Latest CI/CD Pipeline Result

**GitHub Actions:** Successful

**Latest deployment commit:** `1c1909c`

All four pipeline jobs completed successfully:

| Pipeline Job | Result |
|---|---|
| Run Backend Tests | Passed |
| Build and Push Docker Images | Passed |
| Verify WSL Runner and Kubernetes | Passed |
| Deploy Application to Kubernetes | Passed |

The pipeline now supports the following automated workflow:

```text
Developer Pushes Code
         |
         v
   GitHub Repository
         |
         v
  Backend Unit Tests
         |
         v
   Docker Image Build
         |
         v
 GitLab Container Registry
         |
         v
 Environment Verification
         |
         v
   Helm Deployment
         |
         v
 Kubernetes Rollout Checks
         |
         v
 Application Deployed
```

---

## 6. Remaining Work

The following five major work areas remain before final project completion.

### 6.1 Database Automatic Failover Testing

- Identify the current PostgreSQL primary.
- Verify the current CNPG cluster health.
- Simulate an unexpected primary failure safely.
- Observe automatic replica promotion.
- Verify the new primary.
- Verify backend database connectivity after failover.
- Document failover observations and recovery results.

### 6.2 Prometheus and Grafana Monitoring

- Install and configure Prometheus.
- Configure Kubernetes metrics collection.
- Install Grafana.
- Connect Grafana to Prometheus.
- Create dashboards for:
  - CPU utilization.
  - Memory utilization.
  - Pod status.
  - Backend replicas.
  - HPA activity.
  - Application health.

### 6.3 k6 Load Testing

- Install and configure k6.
- Create load-testing scripts.
- Generate traffic against application endpoints.
- Measure response times.
- Measure request success and failure rates.
- Observe backend HPA scaling.
- Record load-testing results.

### 6.4 Failure and Resilience Testing

- Test backend pod failure and recovery.
- Verify application availability during rolling updates.
- Observe load distribution across backend replicas.
- Test database recovery.
- Evaluate node-drain behaviour where supported by the cluster topology.
- Record test results.

### 6.5 Documentation and Final Demonstration

- Prepare the final README.
- Create the project architecture diagram.
- Document installation and deployment steps.
- Document CI/CD workflow.
- Capture GitHub Actions evidence.
- Capture Kubernetes deployment evidence.
- Include database failover and load-testing results.
- Prepare project demonstration steps.
- Review all assignment acceptance criteria.

---

## 7. Seven-Day Completion Plan

| Day | Planned Activity |
|---|---|
| Day 1 | CNPG automatic failover testing |
| Day 2 | Prometheus installation and configuration |
| Day 3 | Grafana setup and dashboards |
| Day 4 | k6 load testing and HPA verification |
| Day 5 | Failure and resilience testing |
| Day 6 | README, architecture diagram and screenshots |
| Day 7 | Final verification and project demonstration |

An additional buffer day may be required for troubleshooting.

---

## 8. Important Infrastructure Considerations

- Existing Minikube profile: `devops-fresh`.
- Kubernetes namespace: `junior-devops`.
- CNPG cluster: `todo-postgres`.
- Existing database data and PVCs must be preserved.
- Existing Docker containers and unrelated projects must not be disturbed.
- The current Minikube environment uses a single Kubernetes node.
- Three PostgreSQL instances provide database-level redundancy, but the single-node Kubernetes environment does not provide node-level high availability.
- Database automatic failover must be tested separately from the controlled switchover already completed.

---

## 9. Current Project Status

**Completed:**
- Three-tier application.
- Docker containerization.
- Kubernetes deployment.
- CNPG PostgreSQL cluster configuration.
- Database migration.
- Controlled database switchover.
- Backend HPA configuration and earlier scaling test.
- Automated backend unit tests.
- GitHub Actions CI/CD.
- GitLab Container Registry integration.
- Automated Helm deployment.
- Successful deployment verification.

**Pending:**
- Unexpected database failure and automatic failover.
- Prometheus and Grafana.
- Formal k6 load testing.
- Remaining resilience tests.
- Final documentation and demonstration.

### Final Summary

The core three-tier application, Kubernetes deployment, PostgreSQL cluster configuration and automated CI/CD pipeline have been implemented successfully.

The project is now entering its final phase, focusing on database failover validation, monitoring, performance testing, resilience and documentation.

**Last Progress Update:** December 4, 2026.

DevOps Project Daily Progress – December 5, 2026
1. Work Completed Today
Today, we recovered the Kubernetes environment after a Minikube node reboot, verified the PostgreSQL cluster and application data, and successfully tested CloudNativePG automatic primary failover.
1.1 Recovered the Minikube Environment
Started the existing Minikube profile:
minikube start -p devops-fresh
Verified that the Kubernetes node was ready:
kubectl get nodes
The node devops-fresh returned to the Ready state.

We inspected Kubernetes events and found a node reboot event. The reboot caused Kubernetes workloads, including the backend, frontend, CloudNativePG operator, and PostgreSQL pods, to restart.

Result: The existing Minikube environment recovered. No database PVCs or application data were deleted.
1.2 Verified the CloudNativePG Cluster
Checked the PostgreSQL cluster:
kubectl get cluster todo-postgres -n junior-devops
The cluster reported:
- PostgreSQL instances configured: 3
- Ready instances: 3
- Cluster status: Cluster in healthy state
- Primary instance at the time: todo-postgres-2
This confirmed that all three PostgreSQL instances were ready before the failover test.
1.3 Verified Existing Application Data Before Failover
Forwarded the backend service port:
kubectl port-forward svc/junior-devops-backend 5001:5001 -n junior-devops
In another terminal, requested the TODO records:
curl http://localhost:5001/todos
The backend returned these existing records:
ID	Task	Completed
2	Test PostgreSQL persistence	No
3	learn Kubernetes	No
4	learn docker	No
5	CICD pipeline	No


Result: The backend could read all four existing records from PostgreSQL before failover.
2. PostgreSQL Automatic Failover Test
2.1 Objective
Verify that CloudNativePG automatically promotes a healthy replica when the current PostgreSQL primary pod becomes unavailable.

Initial primary: todo-postgres-2
2.2 Simulated Primary Pod Failure
Deleted only the current primary pod:
kubectl delete pod todo-postgres-2 -n junior-devops
Observed response:
pod "todo-postgres-2" deleted from junior-devops namespace
This simulated a primary pod failure. The command deleted the pod, not its persistent volume claim (PVC).
2.3 Verified Automatic Promotion
Checked the cluster status:
kubectl get cluster todo-postgres -n junior-devops
CloudNativePG selected todo-postgres-1 as the new primary.

The cluster description showed these events:
Normal  FailingOver     Current primary isn't healthy, initiating a failover from todo-postgres-2
Normal  FailoverTarget  Failing over from todo-postgres-2 to todo-postgres-1
The cluster description also reported:
- Current primary: todo-postgres-1
- Timeline ID: 3
- All three PostgreSQL instances listed as healthy
- All three PVCs listed as healthy
Kubernetes recreated the deleted pod todo-postgres-2.
2.4 Waited for Full Cluster Recovery
Initially, the cluster showed:
INSTANCES   READY   STATUS
3           3       Waiting for the instances to become active
Monitored the cluster until it reported:
INSTANCES   READY   STATUS
3           3       Cluster in healthy state
Command used:
kubectl get cluster todo-postgres -n junior-devops -w
Result: All three PostgreSQL instances returned to a healthy state, with todo-postgres-1 remaining the primary.
2.5 Verified Data After Failover
After the cluster returned to a healthy state, queried the backend again:
curl http://localhost:5001/todos
The backend returned the same four records:
- ID 2 – Test PostgreSQL persistence
- ID 3 – learn Kubernetes
- ID 4 – learn docker
- ID 5 – CICD pipeline
Result: The original TODO records remained accessible through the backend after automatic primary failover.
3. Test Summary
Test	Result
Minikube node recovery	Passed
CloudNativePG cluster has 3 ready instances	Passed
Backend reads existing TODO records before failover	Passed
Primary pod failure simulation	Passed
Automatic promotion of a replica	Passed
Replacement of the deleted PostgreSQL pod	Passed
All 3 PostgreSQL instances return to healthy state	Passed
Existing TODO records accessible after failover	Passed


4. Important Environment Limitation
The Kubernetes environment used for this test is a single-node Minikube cluster. All three PostgreSQL instances are scheduled on the same Kubernetes node.

This test demonstrates PostgreSQL instance-level automatic failover managed by CloudNativePG. It does not demonstrate node-level high availability or protection against failure of the single Minikube node.
5. Next Tasks
The following assignment work remains:
1. Configure Prometheus metrics collection.
2. Configure Grafana dashboards for Kubernetes, backend, and PostgreSQL monitoring.
3. Run load tests and verify Horizontal Pod Autoscaler (HPA) behavior.
4. Perform additional application resilience tests, including backend pod failure and rolling updates.
5. Complete final documentation, architecture details, and acceptance checks.
6. Final Outcome
On December 5, 2026, the Minikube environment was recovered, the three-instance CloudNativePG cluster was verified, and an automatic PostgreSQL primary failover was successfully exercised. The cluster returned to a healthy state, and all four existing TODO records remained accessible through the backend API.

Prometheus Monitoring Setup – December 5, 2026
1. Objective
Install Prometheus monitoring in the existing Minikube Kubernetes environment for the Junior DevOps project. The installation uses a separate monitoring namespace and Helm release so that the application and PostgreSQL releases remain separate.
2. Environment and pre-installation checks
- Minikube profile/context: devops-fresh
- Application namespace: junior-devops
- Monitoring namespace: monitoring
- Project directory: ~/junior-devops-ha-app
Checked existing Helm releases:
helm list -A
Existing releases were devops-dashboard in default, ecommerce-app in default, and junior-devops in junior-devops.

Checked for existing monitoring pods:
kubectl get pods -A | grep -Ei 'prometheus|grafana|alertmanager|kube-state'
No matching pods were returned.
3. Inspected the Prometheus chart
Used Prometheus Community Helm chart version 31.0.2.

Downloaded its default values:
helm show values oci://ghcr.io/prometheus-community/charts/prometheus --version 31.0.2 > /tmp/prometheus-default-values.yaml
Inspected component settings:
grep -n -A 12 -E '^(alertmanager:|server:|kube-state-metrics:|prometheus-node-exporter:|prometheus-pushgateway:)' /tmp/prometheus-default-values.yaml
Inspected resource, persistence and retention settings:
grep -n -A 15 -B 3 -E 'resources:|persistentVolume:|retention:' /tmp/prometheus-default-values.yaml | head -100
sed -n '537,610p' /tmp/prometheus-default-values.yaml
The chart defaults included Alertmanager, kube-state-metrics, Node Exporter and Pushgateway. The Prometheus PVC default was 8Gi, and the default retention period was 15 days.
4. Created the custom Prometheus values file
Created the configuration directory and file:
mkdir -p monitoring
nano monitoring/prometheus-values.yaml
Contents of monitoring/prometheus-values.yaml:
# Lightweight Prometheus configuration for Minikube

alertmanager:
  enabled: false

prometheus-pushgateway:
  enabled: false

kube-state-metrics:
  enabled: true

prometheus-node-exporter:
  enabled: true

server:
  retention: "3d"
  retentionSize: "1GB"

  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

  persistentVolume:
    enabled: true
    accessModes:
      - ReadWriteOnce
    size: 2Gi
    storageClass: standard
Configuration summary:
Setting	Value
Prometheus server	Enabled
Alertmanager	Disabled
Pushgateway	Disabled
kube-state-metrics	Enabled
Node Exporter	Enabled
CPU request / limit	100m / 500m
Memory request / limit	256Mi / 512Mi
Retention	3 days, maximum 1GB
Persistent storage	Enabled, 2Gi
Storage class	standard
Access mode	ReadWriteOnce


The resource requests and limits above configure the Prometheus server. They are not limits for every subchart component.
5. Validated the Helm templates
Rendered the manifests locally without installing:
helm template prometheus oci://ghcr.io/prometheus-community/charts/prometheus \
  --version 31.0.2 \
  --namespace monitoring \
  -f monitoring/prometheus-values.yaml \
  > /tmp/prometheus-rendered.yaml
Counted the generated Kubernetes resource kinds:
grep '^kind:' /tmp/prometheus-rendered.yaml | sort | uniq -c
Observed:
2 kind: ClusterRole
2 kind: ClusterRoleBinding
1 kind: ConfigMap
1 kind: DaemonSet
2 kind: Deployment
1 kind: PersistentVolumeClaim
3 kind: Service
3 kind: ServiceAccount
6. Installed Prometheus
Created the monitoring namespace:
kubectl create namespace monitoring
Installed the chart:
helm upgrade --install prometheus \
  oci://ghcr.io/prometheus-community/charts/prometheus \
  --version 31.0.2 \
  --namespace monitoring \
  -f monitoring/prometheus-values.yaml \
  --wait \
  --timeout 5m
Observed Helm result:
Release "prometheus" does not exist. Installing it now.
NAME: prometheus
NAMESPACE: monitoring
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
Prometheus service DNS name inside the cluster:
prometheus-server.monitoring.svc.cluster.local
7. Verified pods and persistent storage
Checked monitoring pods:
kubectl get pods -n monitoring
Observed:
NAME                                            READY   STATUS
prometheus-kube-state-metrics-67dff9b54-xjlcx   1/1     Running
prometheus-prometheus-node-exporter-z8mqn       1/1     Running
prometheus-server-5b799b5786-xhpd5              2/2     Running
Checked persistent volume claims:
kubectl get pvc -n monitoring
Observed:
NAME                STATUS   CAPACITY   ACCESS MODES   STORAGECLASS
prometheus-server   Bound    2Gi        RWO            standard
Result: Prometheus server, kube-state-metrics and Node Exporter pods were Running. The Prometheus server PVC was Bound with 2Gi capacity.
8. Current stopping point
Prometheus is installed, and its pods and persistent storage have been verified.

The Prometheus dashboard has not yet been opened, and metrics queries have not yet been executed. Therefore, installation and pod health are verified, but successful metric scraping is not yet confirmed.

To resume, run:
kubectl port-forward svc/prometheus-server 9090:80 -n monitoring
Keep that terminal open, then open:
http://localhost:9090
In the Prometheus expression browser, execute:
up
A value of 1 for a target indicates that Prometheus is successfully scraping that target.

Then execute:
kube_pod_info
This should return Kubernetes pod information if those metrics are being collected.
9. Next tasks
1. Open the Prometheus dashboard at http://localhost:9090.
2. Run up and inspect scrape target results.
3. Run kube_pod_info to verify Kubernetes pod metrics.
4. Install/configure Grafana and connect it to Prometheus.
5. Build dashboards for Kubernetes workloads, backend CPU/memory and PostgreSQL health.
6. Use the dashboards during load testing and HPA verification.
10. Final outcome
On December 5, 2026, Prometheus Community chart version 31.0.2 was installed successfully in the dedicated monitoring namespace. The Prometheus server, kube-state-metrics and Node Exporter pods were verified as Running, and the Prometheus 2Gi persistent volume claim was verified as Bound.

Resume next time by opening the Prometheus dashboard and validating metrics. Do not repeat the installation unless later checks show it is necessary.

Grafana Monitoring Progress --- 7 December 2026
Project context
This work is part of the Junior DevOps --- Highly Available Three-Tier
Application on Kubernetes project.

The application runs in the Kubernetes namespace junior-devops and
contains a frontend, backend, and PostgreSQL managed by CloudNativePG
(CNPG). Prometheus and Grafana are installed in the separate
monitoring namespace.
Monitoring architecture
Kubernetes cluster
       |
       v
Prometheus (collects and stores metrics)
       |
       v
Grafana (queries Prometheus and visualizes metrics)
       |
       v
Junior DevOps Kubernetes Monitoring dashboard
Grafana's Prometheus data source URL:
http://prometheus-server.monitoring.svc.cluster.local
Completed setup
Prometheus
- Installed using Prometheus Community Helm chart version 31.0.2.
- Namespace: monitoring.
- Prometheus server pod verified Running (2/2).
- Prometheus PVC verified Bound (2Gi).
- Query up returned active scrape targets.
- Kubernetes metrics such as kube_pod_info and
  kube_pod_status_ready are available.
Grafana
- Installed using Helm chart grafana/grafana, version 10.5.15.
- Namespace: monitoring.
- Helm release: grafana.
- Grafana pod verified Running (1/1).
- Grafana PVC verified Bound (1Gi, StorageClass standard).
- Grafana service: grafana, ClusterIP, port 80.
- Admin credentials are stored in Kubernetes Secret grafana-admin.
  The password is not stored in this document or the repository.
- A provisioned data source named Prometheus connects Grafana to
  Prometheus.
- Grafana successfully queried the Prometheus API.
Chart note: Helm displayed a deprecation warning for Grafana chart
version 10.5.15. Installation succeeded, but chart
maintenance/migration should be reviewed later.
Accessing Grafana
Run this in WSL:
kubectl port-forward svc/grafana 3000:80 -n monitoring
Then open http://localhost:3000. Keep the port-forward terminal open
while using Grafana.

The Grafana admin username is admin. Retrieve the password locally
when needed:
kubectl get secret grafana-admin -n monitoring \
  -o jsonpath='{.data.admin-password}' | base64 --decode
echo
Do not commit the password or Secret data to Git.

Prometheus port-forwarding is not required for Grafana to query
Prometheus. Grafana uses the in-cluster service URL. Prometheus
port-forwarding is only needed when opening the Prometheus UI directly
in a browser.
Grafana dashboard progress
Dashboard name:
Junior DevOps - Kubernetes Monitoring
The dashboard has been saved.
  Panel                   Status                  Notes
  Application Pod         Completed               Uses
Readiness                                       kube_pod_status_ready
filtered to namespace
junior-devops. Seven
Ready pod series were
observed at the time of
verification. Historical
graph drops may show
earlier periods when pods
were not Ready.

  Backend Ready Replicas  Completed               Stat panel. Query
returned 2 Ready
backend replicas at the
time of verification.

  Kubernetes Pod CPU      In progress / not saved Raw cAdvisor CPU metrics
Usage                                           exist, but the
application-specific CPU
query currently returns
no data.

  Kubernetes Memory Usage Not started             Actual memory usage query
has not yet been
successfully established
for this namespace.

  HPA Autoscaling         Not started             Panel not created yet.
PostgreSQL Health       Not started             Panel not created yet.
The first two panels are saved. The CPU panel should not be marked
complete until a correct query returns data and the panel is saved.
CPU panel investigation --- current stopping point
Goal
Create a CPU usage panel for workloads in the junior-devops namespace,
ideally grouped by Kubernetes pod.
What has been confirmed
1. The raw metric container_cpu_usage_seconds_total exists in
   Prometheus.
2. Its observed scrape job is kubernetes-nodes-cadvisor.
3. The raw cAdvisor series include labels such as instance, job,
   id, cpu, and metrics_path.
4. In the cAdvisor output inspected so far, the expected namespace
   and pod labels were not present.
5. A CPU query filtered by namespace, container, and image
   returned No data, because those labels were absent from the
   inspected cAdvisor series:
sum by (pod) (
  rate(container_cpu_usage_seconds_total{
    namespace="junior-devops",
    container!="",
    image!=""
  }[5m])
) * 1000
6. This query returned cluster-wide CPU data:
sum by (pod) (
  rate(container_cpu_usage_seconds_total{
    id=~".*kubepods.*",
    cpu="total"
  }[5m])
) * 1000
Important: the inspected cAdvisor series did not consistently have a
pod label. Treat this as a cluster/container-level view, not a
verified per-pod CPU dashboard.
7. kube_pod_info{namespace="junior-devops"} returned Kubernetes pod
   metadata:
   - 2 backend pods
   - 2 frontend pods
   - 3 PostgreSQL pods
8. kube_pod_container_info{namespace="junior-devops"} returned
   container metadata with namespace, pod, container, and
   container_id labels.
9. container_id values from kube_pod_container_info were in the
   form:
docker://<container-id>
10. This label_replace expression successfully created an additional
    id label without the docker:// prefix:
label_replace(
  kube_pod_container_info{
    namespace="junior-devops"
  },
  "id", "$1", "container_id", "docker://(.*)"
)
The output confirmed that the normalized id label was created
correctly.
CPU join attempts that returned No data
This join attempt returned no data:
sum by (pod) (
  rate(
    container_cpu_usage_seconds_total{
      id=~".*docker-.*",
      cpu="total"
    }[5m]
  )
  * on (id) group_left (namespace, pod, container)
  label_replace(
    kube_pod_container_info{
      namespace="junior-devops"
    },
    "id", "$1", "container_id", "docker://(.*)"
  )
) * 1000
A direct matching test also returned no matching IDs:
count by (id) (
  container_cpu_usage_seconds_total{cpu="total"}
  * on (id)
  group_left
  label_replace(
    kube_pod_container_info{namespace="junior-devops"},
    "id", "$1", "container_id", "docker://(.*)"
  )
)
Current conclusion
The CPU metric and Kubernetes container metadata both exist. The
label_replace normalization also works. However, the direct PromQL
join between the cAdvisor CPU series and normalized Kubernetes container
metadata produced no matching IDs.

The exact cause has not yet been established. Do not assume the IDs
are equal just because the normalized metadata IDs look plausible. The
next diagnostic is to compare one complete id label from the raw
cAdvisor metric with one complete normalized id label from
kube_pod_container_info.
Next steps when resuming
Do not make Prometheus configuration changes or reinstall components
yet.
1. In Grafana Explore, run the raw cAdvisor query:
container_cpu_usage_seconds_total{
  cpu="total",
  id=~".*docker.*"
}
2. Switch to Table view and copy one complete id label from a current
   cAdvisor series.
3. Run the normalized Kubernetes metadata query:
label_replace(
  kube_pod_container_info{namespace="junior-devops"},
  "id", "$1", "container_id", "docker://(.*)"
)
4. Copy one complete id label from the normalized result.
5. Compare the two IDs exactly. Check whether they refer to the same
   running container and whether the cAdvisor series is current rather
   than stale.
6. Only after confirming the exact ID relationship, construct and test
   the final CPU query.
7. Once the CPU query returns correct application-specific data, add it
   to the Grafana dashboard and save the panel.
Remaining Grafana panels
After CPU monitoring is resolved:
1. Kubernetes Memory Usage --- use actual memory usage metrics, not
   resource requests.
2. HPA Autoscaling --- show desired/current replicas and scaling
   activity.
3. PostgreSQL Health --- show CNPG instance/pod readiness and
   database health.
Important safety and workflow notes
- Work incrementally: explain the purpose of a command before asking
  to run it.
- Verify each query before adding it to a dashboard.
- Do not label cluster-wide metrics as application-specific.
- Do not confuse memory requests with actual memory consumption.
- Do not store Grafana passwords, Kubernetes Secret values, or tokens
  in Git.
- Do not delete or recreate the Minikube profile, namespaces, PVCs, or
  unrelated workloads as part of this monitoring work.
- Stopping a kubectl port-forward process only closes local browser
  access; it does not stop Prometheus or Grafana inside Kubernetes.

# DevOps Project Progress – 08 December 2026

## 1. Today's Objectives

Today's main objectives were:

- Recover Grafana and Prometheus monitoring services.
- Complete all Grafana dashboard panels.
- Verify CloudNativePG database health.
- Check application readiness before load testing.
- Prepare for k6 load testing.

---

## 2. Grafana and Prometheus Recovery

### Problem Identified

Grafana and Prometheus monitoring pods were in an Error state.

Investigation revealed:

- Minikube node was healthy.
- MemoryPressure: False
- DiskPressure: False
- PIDPressure: False
- Node status: Ready
- Grafana initialization container failed with permission errors.

Grafana error:

```text
chown: /var/lib/grafana/csv: Permission denied
chown: /var/lib/grafana/png: Permission denied
chown: /var/lib/grafana/pdf: Permission denied
```

### Root Cause

The Grafana `init-chown-data` initialization container could not change ownership of directories inside the existing Minikube hostpath persistent volume.

### Solution Implemented

Updated:

`monitoring/grafana-values.yaml`

Added:

```yaml
initChownData:
  enabled: false
```

Applied the configuration:

```bash
helm upgrade grafana grafana/grafana \
  --version 10.5.15 \
  --namespace monitoring \
  -f monitoring/grafana-values.yaml \
  --wait \
  --timeout 5m
```

Helm upgrade completed successfully.

### Verification

```bash
kubectl get pods -n monitoring
```

All four monitoring pods recovered:

- Grafana: 1/1 Running
- Prometheus Server: 2/2 Running
- Kube State Metrics: 1/1 Running
- Node Exporter: 1/1 Running

Grafana dashboard was accessible again.

**Important:** Existing Grafana dashboard data and PVC were preserved. No PVC or PV was deleted.

---

## 3. Grafana Dashboard Completion

Completed all six dashboard panels.

| No. | Dashboard Panel | Status |
|---|---|---|
| 1 | Application Pod Readiness | Completed |
| 2 | Backend Ready Replicas | Completed |
| 3 | Kubernetes Pod CPU Usage | Completed |
| 4 | Kubernetes Pod Memory Usage | Completed |
| 5 | Backend HPA - Current vs Desired Replicas | Completed |
| 6 | PostgreSQL Pod Readiness | Completed |

### Panel 1: Application Pod Readiness

Prometheus query:

```promql
kube_pod_status_ready{
  namespace="junior-devops",
  condition="true"
}
```

Monitors readiness of application pods.

### Panel 2: Backend Ready Replicas

Displays the number of ready backend replicas.

### Panel 3: Kubernetes Pod CPU Usage

CPU metrics did not initially contain Kubernetes pod labels.

Resolved this by matching container IDs from:

- `container_cpu_usage_seconds_total`
- `kube_pod_container_info`

Verified CPU query:

```promql
sum by (pod) (
  label_replace(
    rate(
      container_cpu_usage_seconds_total{
        cpu="total",
        id=~".*docker-.*"
      }[5m]
    ),
    "cid", "$1", "id", ".*docker-([0-9a-f]+)\\.scope"
  )
  * on (cid) group_left (namespace, pod, container)
  label_replace(
    kube_pod_container_info{
      namespace="junior-devops",
      container_id!=""
    },
    "cid", "$1", "container_id", "docker://(.*)"
  )
) * 1000
```

Unit: Millicores (mCPU).

Successfully displayed backend, frontend and PostgreSQL pod CPU usage.

### Panel 4: Kubernetes Pod Memory Usage

Verified memory query:

```promql
sum by (pod) (
  label_replace(
    container_memory_working_set_bytes{
      id=~".*docker-.*"
    },
    "cid", "$1", "id", ".*docker-([0-9a-f]+)\\.scope"
  )
  * on (cid) group_left (namespace, pod, container)
  label_replace(
    kube_pod_container_info{
      namespace="junior-devops",
      container_id!=""
    },
    "cid", "$1", "container_id", "docker://(.*)"
  )
) / 1024 / 1024
```

Unit: MiB.

Successfully displayed memory usage for backend, frontend and PostgreSQL pods.

### Panel 5: Backend HPA - Current vs Desired Replicas

Used two Prometheus queries in the same panel.

Current replicas:

```promql
kube_horizontalpodautoscaler_status_current_replicas{
  namespace="junior-devops",
  horizontalpodautoscaler="junior-devops-backend-hpa"
}
```

Desired replicas:

```promql
kube_horizontalpodautoscaler_status_desired_replicas{
  namespace="junior-devops",
  horizontalpodautoscaler="junior-devops-backend-hpa"
}
```

Legend names:

- Current Replicas
- Desired Replicas

Successfully displayed scaling history, including a scaling event from 2 to 4 replicas and back to 2.

Note: Direct HPA CPU utilization metrics were not available under the metric names tested. Kubernetes HPA status was verified separately using `kubectl get hpa`.

### Panel 6: PostgreSQL Pod Readiness

Prometheus query:

```promql
kube_pod_status_ready{
  namespace="junior-devops",
  pod=~"todo-postgres-[0-9]+",
  condition="true"
}
```

Successfully identified all three PostgreSQL pods.

- todo-postgres-1
- todo-postgres-2
- todo-postgres-3

All three pods were Ready.

---

## 4. CloudNativePG Database Health Verification

Command:

```bash
kubectl get cluster todo-postgres -n junior-devops
```

Result:

```text
NAME            AGE   INSTANCES   READY   STATUS                     PRIMARY
todo-postgres   19d   3           3       Cluster in healthy state   todo-postgres-1
```

Verified:

- PostgreSQL instances: 3
- Ready instances: 3
- Cluster status: Healthy
- Current primary: todo-postgres-1

---

## 5. Application and HPA Baseline Verification

Commands:

```bash
kubectl get pods -n junior-devops
kubectl get hpa -n junior-devops
```

### Application Pod Status

| Component | Running Pods |
|---|---:|
| Backend | 2 |
| Frontend | 2 |
| PostgreSQL | 3 |
| Total | 7 |

All seven application pods were Running and Ready.

### HPA Configuration

```text
NAME                        REFERENCE                          TARGETS       MINPODS   MAXPODS   REPLICAS
junior-devops-backend-hpa   Deployment/junior-devops-backend   cpu: 1%/50%   2         4         2
```

Verified:

- Minimum replicas: 2
- Maximum replicas: 4
- Current replicas: 2
- Current CPU utilization: 1%
- CPU target: 50%

The backend was operating at its minimum replica count before load testing.

---

## 6. k6 Load Testing Preparation

Checked whether k6 was installed:

```bash
k6 version
```

Result:

```text
Command 'k6' not found
```

k6 is not installed yet.

### Next Task

Install k6 in WSL Ubuntu using the official Debian package repository.

Installation was not started today.

---

## 7. Next Session Plan

Resume from k6 installation.

Planned sequence:

1. Install k6 in WSL.
2. Verify k6 installation.
3. Create a k6 load-testing script.
4. Generate controlled HTTP traffic against the backend.
5. Monitor backend CPU usage in Grafana.
6. Observe HPA scaling from 2 toward 4 replicas.
7. Stop the load test.
8. Verify that backend replicas scale down.
9. Record load-testing results.

After load testing, continue with:

- Pod failure and recovery testing.
- PostgreSQL primary failure and automatic failover testing.
- Data persistence verification.
- Final project documentation.
- README and architecture documentation.

---

## 8. Current Project Status

| Area | Status |
|---|---|
| Flask backend | Completed |
| Frontend | Completed |
| Kubernetes deployment | Completed |
| Helm deployment | Completed |
| GitHub Actions CI/CD | Completed |
| GitLab Container Registry | Completed |
| CloudNativePG deployment | Completed |
| Database migration and restoration | Completed |
| PostgreSQL failover testing | Previously completed |
| Prometheus monitoring | Completed |
| Grafana monitoring | Completed |
| Six Grafana dashboard panels | Completed |
| k6 installation | Pending |
| Load testing and HPA verification | Pending |
| Final resilience testing | Pending |
| Final documentation | Pending |

**Today's stopping point:** Ready to install k6 and begin controlled load testing in the next session.

**Important:** Preserve the existing Minikube profile `devops-fresh`, application workloads, PostgreSQL cluster and persistent volumes. Do not delete or recreate them unnecessarily.

# DevOps Project – Daily Progress Report

**Date:** 09 December 2026  
**Project:** Highly Available Three-Tier Application on Kubernetes  
**Environment:** WSL2, Docker Desktop, Minikube, Kubernetes, CloudNativePG

---

## 1. Today's Objectives

1. Install and configure k6 for backend load testing.
2. Execute backend load tests.
3. Verify Kubernetes HPA autoscaling.
4. Investigate PostgreSQL instability.
5. Restore reliable CPU metrics collection.

## 2. Work Completed

### 2.1 k6 Installation

Successfully installed k6 in the WSL environment.

- Version: `v2.4.0`
- Package installation completed successfully.
- Resolved Ubuntu package dependency issues before installation.

Verification:

```bash
k6 version
```

### 2.2 Backend Load Test Script

Created the load-testing directory and script:

```text
load-tests/
└── backend-load-test.js
```

Test script:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 5,
  duration: '60s',
};

export default function () {
  const response = http.get('http://localhost:5001/health');

  check(response, {
    'status is 200': (r) => r.status === 200,
    'database is connected': (r) =>
      r.json('database') === 'connected',
  });

  sleep(1);
}
```

Backend port forwarding:

```bash
kubectl port-forward svc/junior-devops-backend 5001:5001 -n junior-devops
```

**Test observation:**

- Initial k6 test returned HTTP failures.
- Further investigation identified intermittent HTTP 503 responses.
- Response body sometimes showed:

```json
{
  "database": "disconnected",
  "status": "unhealthy"
}
```

Manual curl requests sometimes returned HTTP 200 with the database connected.

**Conclusion:** Load testing is not yet successfully completed because backend database connectivity is intermittent.

---

## 3. Metrics Server Investigation and Fix

### 3.1 Problem Identified

Metrics Server was running but had experienced 18 restarts.

Its events showed:

- Readiness probe failures.
- Liveness probe timeouts.
- HTTP 500 responses.
- Delayed responses to `/livez` and `/readyz`.

The original probe configuration used a one-second timeout.

### 3.2 Configuration Change

Updated Metrics Server liveness and readiness probe timeouts to five seconds.

Command:

```bash
kubectl patch deployment metrics-server -n kube-system --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"metrics-server","livenessProbe":{"timeoutSeconds":5},"readinessProbe":{"timeoutSeconds":5}}]}}}}'
```

Verified rollout:

```bash
kubectl rollout status deployment/metrics-server -n kube-system
```

Result:

```text
deployment "metrics-server" successfully rolled out
```

New pod:

```text
metrics-server-6675bdc46-ngw78
1/1 Running
0 restarts
```

### 3.3 CPU Metrics Verification

Command:

```bash
kubectl top pods -n junior-devops
```

CPU metrics were successfully returned for backend, frontend and PostgreSQL pods.

### 3.4 HPA Verification

Command:

```bash
kubectl get hpa -n junior-devops
```

Result:

```text
NAME                        REFERENCE                          TARGETS       MINPODS   MAXPODS   REPLICAS
junior-devops-backend-hpa   Deployment/junior-devops-backend   cpu: 1%/50%   2         4         2
```

**Conclusion:** Metrics Server is working, and HPA is receiving CPU metrics again. Actual autoscaling under load is still pending.

---

## 4. PostgreSQL Investigation

Database cluster:

```text
todo-postgres
```

Managed by CloudNativePG operator version `1.30.2`.

PostgreSQL version: 18.

### 4.1 Initial Cluster Status

The cluster initially reported:

```text
INSTANCES: 3
READY:     3
STATUS:    Cluster in healthy state
PRIMARY:   todo-postgres-1
```

All three PVCs were reported healthy.

### 4.2 Problems Identified

PostgreSQL pods experienced repeated liveness and readiness probe failures.

Observed errors:

```text
context deadline exceeded
```

```text
connection reset by peer
```

```text
EOF
```

```text
HTTP probe failed with statuscode: 500
```

Kubernetes also reported:

```text
Container postgres failed liveness probe,
will be restarted
```

The primary PostgreSQL pod had accumulated 27 restarts.

### 4.3 Infrastructure Investigation

Checked Kubernetes node:

```bash
kubectl describe node devops-fresh
```

Node conditions:

| Condition | Status |
|---|---|
| MemoryPressure | False |
| DiskPressure | False |
| PIDPressure | False |
| Ready | True |

Node resource usage:

- CPU: 31%
- Memory: 47%

Actual PostgreSQL pod consumption was relatively low:

| Pod | CPU | Memory |
|---|---:|---:|
| todo-postgres-1 | 39m | 83Mi |
| todo-postgres-2 | 35m | 79Mi |
| todo-postgres-3 | 45m | 75Mi |

The Kubernetes API readiness checks also passed:

```bash
kubectl get --raw='/readyz?verbose'
```

Result:

```text
readyz check passed
```

### 4.4 CloudNativePG Operator Investigation

Checked operator logs:

```bash
kubectl logs deployment/cnpg-controller-manager -n cnpg-system --since=30m --tail=80
```

The supplied logs showed successful operator startup and leader-election acquisition. They did not establish the cause of the PostgreSQL restarts.

### 4.5 Cluster Configuration Update

Updated the liveness-related configuration:

```bash
kubectl patch cluster todo-postgres -n junior-devops --type=merge -p '{"spec":{"livenessProbeTimeout":60,"probes":{"liveness":{"isolationCheck":{"enabled":true,"connectionTimeout":2000,"requestTimeout":2000}}}}}'
```

Verified the saved values:

```bash
kubectl get cluster todo-postgres -n junior-devops -o jsonpath='{.spec.livenessProbeTimeout}{"\n"}{.spec.probes.liveness.isolationCheck.connectionTimeout}{"\n"}{.spec.probes.liveness.isolationCheck.requestTimeout}{"\n"}'
```

Output:

```text
60
2000
2000
```

The configuration was accepted and verified, but database stability has not yet been confirmed.

---

## 5. Current Project Status at the End of Today

### PostgreSQL Cluster

Latest status:

```text
NAME            INSTANCES   READY   STATUS
todo-postgres   3           2       Primary instance is being restarted without a switchover
```

Latest pod status:

| Pod | Status |
|---|---|
| todo-postgres-1 | Completed |
| todo-postgres-2 | Running, 1/1 |
| todo-postgres-3 | Running, 1/1 |

The primary instance is currently undergoing recovery.

**Important:** Do not delete PostgreSQL pods, PVCs, or the CNPG cluster. Preserve the existing database data.

### Backend

- Two backend replicas running.
- HPA configured for 2–4 replicas.
- CPU target: 50%.
- Database connectivity still needs verification.

### Frontend

- Two frontend replicas running.
- Both pods are currently Ready.

### Monitoring

- Prometheus deployed.
- Grafana deployed.
- Metrics Server rollout completed successfully.
- HPA CPU metrics available.

---

## 6. Pending Tasks for Next Session

### Priority 1 – PostgreSQL Recovery

- [ ] Inspect `todo-postgres-1` pod description.
- [ ] Identify why the primary container stopped.
- [ ] Allow CloudNativePG to recover the primary safely.
- [ ] Verify all three PostgreSQL instances are Ready.
- [ ] Verify the application database is accessible.
- [ ] Check for new liveness and readiness failures.

### Priority 2 – Backend Load Testing

- [ ] Verify backend `/health` endpoint.
- [ ] Confirm database connectivity.
- [ ] Run k6 load test.
- [ ] Review HTTP request success rate and response times.

### Priority 3 – HPA Autoscaling

- [ ] Monitor HPA during k6 execution.
- [ ] Verify backend replica scaling from 2 towards 4.
- [ ] Confirm replicas scale down after load decreases.
- [ ] Record CPU utilization and replica counts.

### Priority 4 – Documentation

- [ ] Record k6 test results.
- [ ] Document HPA scaling verification.
- [ ] Update monitoring screenshots.
- [ ] Update project README and final assignment documentation.

---

## 7. Starting Point for the Next Session

Start by inspecting the PostgreSQL primary pod:

```bash
kubectl describe pod todo-postgres-1 -n junior-devops
```

Focus on:

- Container State
- Last State
- Exit Code
- Restart Count
- Events

Do not restart Minikube or manually delete PostgreSQL resources before investigating the primary's recovery state.

---

## 8. Key Learning Outcomes

Today's work provided practical experience with:

1. Installing and configuring k6.
2. Writing HTTP load-testing scripts.
3. Kubernetes liveness and readiness probes.
4. Metrics Server and Kubernetes resource metrics.
5. Horizontal Pod Autoscaling.
6. CloudNativePG operator management.
7. PostgreSQL high-availability concepts.
8. Kubernetes pod events and troubleshooting.
9. Persistent volume protection during database recovery.

**End-of-day summary:** Metrics Server and HPA CPU metrics have been restored. PostgreSQL primary recovery and successful k6 load testing remain the immediate priorities for the next session.


# Day 2 – Kubernetes Load Testing and HPA Autoscaling

## 1. Overview

Today, we focused on testing the performance of our three-tier application deployed on Kubernetes.

Our main objectives were:

- Troubleshoot the HTTP 503 errors encountered during laptop-based k6 testing.
- Execute k6 load tests from inside Kubernetes.
- Verify backend health and database connectivity under load.
- Configure and validate Horizontal Pod Autoscaling (HPA).
- Verify that Kubernetes automatically increases backend replicas when CPU utilization increases.

## 2. Troubleshooting the Initial k6 Testing Approach

Initially, we executed k6 from our local laptop using `kubectl port-forward` to access the backend service.

However, we repeatedly encountered:

```text
HTTP 503 Service Unavailable

{
  "database": "disconnected",
  "status": "unhealthy"
}
```

Interestingly, manually accessing the backend health endpoint returned a successful response:

```json
{
  "database": "connected",
  "status": "healthy"
}
```

This indicated inconsistent results between our manual health checks and laptop-based load testing.

### Solution: Running k6 Inside Kubernetes

We changed our testing approach by running k6 inside the Kubernetes cluster.

Instead of accessing the backend through port-forwarding, we used its internal Kubernetes Service DNS:

```text
http://junior-devops-backend.junior-devops.svc.cluster.local:5001/health
```

We created a ConfigMap to provide the k6 test script to the testing pod.

```bash
kubectl create configmap backend-k6-script \
  --from-file=backend-load-test.js=load-tests/backend-load-test.js \
  -n junior-devops
```

**Why did we change the approach?**

- To avoid depending on the problematic port-forward testing path.
- To access the backend through its internal Kubernetes Service.
- To perform load testing from within the cluster.
- To validate backend health and database connectivity under simulated traffic.

**Note:** The exact root cause of the original HTTP 503 errors was not conclusively identified. Moving k6 inside Kubernetes provided a reliable testing path, but does not prove that port-forwarding was the underlying cause.

## 3. k6 Smoke Test

We started with a small test to verify that the internal testing setup was working correctly.

| Configuration | Value |
|---|---:|
| Virtual Users (VUs) | 1 |
| Test Duration | 10 seconds |

### Results

| Metric | Result |
|---|---:|
| HTTP Requests | 9 |
| Checks Passed | 18/18 |
| HTTP Failures | 0 |
| Average Response Time | 116.49 ms |

**Result:** Successful.

Both HTTP status and database connectivity checks passed.

## 4. Standard Load Test

After the smoke test, we increased the number of virtual users.

| Configuration | Value |
|---|---:|
| Virtual Users (VUs) | 5 |
| Test Duration | 60 seconds |

### Results

| Metric | Result |
|---|---:|
| HTTP Requests | 276 |
| Checks Passed | 552/552 |
| HTTP Failures | 0 |
| Average Response Time | 90.91 ms |
| Median Response Time | 26.1 ms |
| 95th Percentile (P95) | 488.69 ms |
| Maximum Response Time | 1.69 seconds |

**Result:** Successful.

The backend successfully handled the simulated traffic, and all checks passed.

## 5. Horizontal Pod Autoscaling (HPA)

We configured and verified Kubernetes Horizontal Pod Autoscaling for the backend deployment.

### HPA Configuration

| Setting | Value |
|---|---:|
| Minimum Replicas | 2 |
| Maximum Replicas | 4 |
| CPU Utilization Target | 50% |
| Backend CPU Request | 100m |
| Backend CPU Limit | 500m |
| Backend Memory Request | 128Mi |
| Backend Memory Limit | 256Mi |

HPA automatically adjusts the number of backend pods based on resource utilization.

### Monitoring HPA

We used:

```bash
kubectl get hpa -n junior-devops -w
```

This command continuously displays CPU utilization and the current replica count.

## 6. HPA Load Test – 20 Virtual Users

We performed a higher-load test to verify whether Kubernetes could automatically scale the backend.

| Configuration | Value |
|---|---:|
| Virtual Users (VUs) | 20 |
| Test Duration | 90 seconds |

### k6 Results

| Metric | Result |
|---|---:|
| HTTP Requests | 1,637 |
| Checks Passed | 3,274/3,274 |
| HTTP Failures | 0 |
| Average Response Time | 105.94 ms |
| Median Response Time | 14.08 ms |
| 95th Percentile (P95) | 319.74 ms |
| Maximum Response Time | 5.48 seconds |

**Result:** Successful.

Both checks passed:

- HTTP status is 200.
- Database is connected.

There were no HTTP failures during this test.

## 7. HPA Autoscaling Verification

During the 20-user load test, backend CPU utilization increased.

Observed CPU utilization:

```text
1% → 32% → 96%
```

Our configured CPU target was 50%.

When CPU utilization increased beyond the target, Kubernetes automatically scaled the backend deployment.

### Scaling Demonstration

Before load testing:

```text
Backend Replicas: 2
```

During load testing:

```text
Backend Replicas: 4
```

Kubernetes created two additional backend pods.

We verified that all four backend pods reached Running and Ready status.

### Final HPA Verification

```text
NAME                         REFERENCE                     TARGETS    MINPODS   MAXPODS   REPLICAS
junior-devops-backend-hpa    Deployment/backend            15%/50%    2         4         4
```

The backend deployment was verified with:

```text
READY:      4/4
UP-TO-DATE: 4
AVAILABLE:  4
```

**Important:** The CPU utilization had reduced to 15%, but the deployment still had four replicas at the time of our final check. HPA scale-down was not independently verified.

## 8. Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes environment |
| kubectl | Kubernetes resource management |
| CloudNativePG | PostgreSQL cluster management |
| PostgreSQL | Application database |
| ConfigMap | Providing the k6 test script |
| k6 | Load and performance testing |
| HPA | Automatic backend scaling |
| Metrics Server | Providing CPU and memory metrics |
| Prometheus | Metrics collection |
| Grafana | Monitoring and visualization |

## 9. Key Achievements Today

- Successfully troubleshot inconsistent laptop-based k6 testing results.
- Changed the load-testing approach to run k6 inside Kubernetes.
- Configured the k6 script to use internal Kubernetes Service DNS.
- Completed a successful smoke test.
- Completed a successful 5-user load test.
- Completed a successful 20-user load test.
- Verified backend health and database connectivity during load testing.
- Observed zero HTTP failures in the successful in-cluster tests.
- Verified HPA autoscaling from 2 to 4 backend replicas.
- Confirmed that all four backend replicas became Ready.

## 10. Remaining Tasks

The following tasks are planned for the next development session:

1. Perform a controlled PostgreSQL primary failover test.
2. Verify that a standby replica is promoted successfully.
3. Verify application database connectivity after failover.
4. Capture screenshots and testing evidence.
5. Complete the final project documentation.

## 11. Conclusion

Today, we successfully validated the backend using k6 performance testing and demonstrated Kubernetes Horizontal Pod Autoscaling.

We executed tests with 1, 5 and 20 virtual users. All successful in-cluster tests completed with 100% of their checks passing and zero HTTP failures.

We also demonstrated automatic backend scaling from two to four replicas when CPU utilization increased beyond the configured 50% target.

This work demonstrates practical experience with Kubernetes service networking, performance testing, troubleshooting, resource monitoring and automatic scaling.


DevOps Project Notes -- 11 December 2026
1. Session objective
Continue the Junior DevOps Engineering Assignment: a highly available
three-tier application deployed on Kubernetes. Today's work focused on
identifying the application's PostgreSQL database, verifying its data,
creating a correct database backup, and beginning replication checks
before a future failover test.
2. Confirmed application database
The CloudNativePG cluster is todo-postgres in the junior-devops
namespace.

  Database    Owner         Tables
  app       app         No application tables
todo_db   todo_user   public.todos

The application database is todo_db. The todos table contains these
columns:
  Column                  Type                         Nullable / default
  id                    bigint                     NOT NULL; sequence
default

  task                  text                       NOT NULL

  completed             boolean                    Default false
created_at            timestamp with time zone   Default
CURRENT_TIMESTAMP
A count query returned 4 records in public.todos.
Commands used
Check tables:
DB_PASSWORD=$(kubectl get secret todo-user-password \
  -n junior-devops \
  -o jsonpath='{.data.password}' | base64 -d)

kubectl exec -n junior-devops todo-postgres-1 -c postgres -- \
  env PGPASSWORD="$DB_PASSWORD" \
  psql -h 127.0.0.1 -U todo_user -d todo_db -c "\dt"

unset DB_PASSWORD
Inspect the table and count records:
DB_PASSWORD=$(kubectl get secret todo-user-password \
  -n junior-devops \
  -o jsonpath='{.data.password}' | base64 -d)

kubectl exec -n junior-devops todo-postgres-1 -c postgres -- \
  env PGPASSWORD="$DB_PASSWORD" \
  psql -h 127.0.0.1 -U todo_user -d todo_db -c "\d todos"

kubectl exec -n junior-devops todo-postgres-1 -c postgres -- \
  env PGPASSWORD="$DB_PASSWORD" \
  psql -h 127.0.0.1 -U todo_user -d todo_db -c \
  "SELECT COUNT(*) AS total_records FROM todos;"

unset DB_PASSWORD
3. Created and verified the correct database backup
Created a dump of todo_db from the PostgreSQL pod and saved it in the
project repository:

backups/cnpg-todo-db-backup.sql

Command used:
DB_PASSWORD=$(kubectl get secret todo-user-password \
  -n junior-devops \
  -o jsonpath='{.data.password}' | base64 -d)

kubectl exec -n junior-devops todo-postgres-1 -c postgres -- \
  env PGPASSWORD="$DB_PASSWORD" \
  pg_dump -h 127.0.0.1 -U todo_user -d todo_db \
  > backups/cnpg-todo-db-backup.sql

unset DB_PASSWORD
Verified the dump:
ls -lh backups/cnpg-todo-db-backup.sql

grep -E 'CREATE TABLE|COPY public.todos|PostgreSQL database dump complete' \
  backups/cnpg-todo-db-backup.sql
Verification results:
- File size: approximately 2.3 KB.
- Contains CREATE TABLE public.todos.
- Contains
  COPY public.todos (id, task, completed, created_at) FROM stdin;.
- Contains -- PostgreSQL database dump complete --.
These checks confirm that the dump includes the table definition and
data section and that pg_dump completed. The dump has not yet been
restored or independently tested.
Earlier backup files
- backups/todo_db_backup.sql is the older migration backup created
  on 19 November.
- backups/cnpg-current-backup.sql was created during earlier
  troubleshooting but targeted the default postgres database because
  the assumed environment variables were empty. It is not the correct
  application database backup.
- Both older files were left untouched.
4. Confirmed backend database configuration
Inspected the running backend deployment:
kubectl exec -n junior-devops deployment/junior-devops-backend -- \
  sh -c 'echo "DB_HOST=$DB_HOST"; echo "DB_NAME=$DB_NAME"; echo "DB_USER=$DB_USER"; echo "DB_PORT=$DB_PORT"'
Output:
DB_HOST=todo-postgres-rw
DB_NAME=todo_db
DB_USER=todo_user
DB_PORT=5432
The backend is configured to connect to todo_db through the CNPG
read-write service todo-postgres-rw.
5. Replication check -- unresolved
Attempted to inspect connected replicas using PostgreSQL's
pg_stat_replication view on todo-postgres-1:
DB_PASSWORD=$(kubectl get secret todo-user-password \
  -n junior-devops \
  -o jsonpath='{.data.password}' | base64 -d)

kubectl exec -n junior-devops todo-postgres-1 -c postgres -- \
  env PGPASSWORD="$DB_PASSWORD" \
  psql -h 127.0.0.1 -U todo_user -d todo_db -c \
  "SELECT application_name, client_addr, state, sync_state
   FROM pg_stat_replication;"

unset DB_PASSWORD
Result:
(0 rows)
The queried instance did not report connected streaming standbys in
pg_stat_replication at that moment. This alone does not prove
replication is broken. We have not yet confirmed whether
todo-postgres-1 is currently the primary or checked the roles of all
PostgreSQL instances.

No PostgreSQL pods were restarted or deleted during this check.
6. Next session -- resume from here
The next command has not been run yet. First inspect the CNPG
cluster status and PostgreSQL pod roles:
echo "========== CNPG CLUSTER STATUS =========="

kubectl get cluster todo-postgres -n junior-devops

echo ""
echo "========== POSTGRES POD ROLES =========="

kubectl get pods -n junior-devops \
  -l cnpg.io/cluster=todo-postgres \
  -L role
Then:
1. Confirm which instance is the current primary.
2. Confirm whether the other instances are healthy standbys.
3. Run replication checks against the confirmed primary.
4. Investigate any replication issue before attempting failover.
5. Verify application and database health.
6. Plan a controlled failover test only after the cluster is confirmed
   healthy.
7. Safety reminders
- Preserve the existing Minikube profile, workloads, PostgreSQL
  cluster, PVCs, and application data.
- Do not delete or restart PostgreSQL pods just to force failover
  before diagnosing the zero-row replication result.
- Keep backups/cnpg-todo-db-backup.sql.
- All three PostgreSQL instances are running within a single-node
  Minikube environment. This is useful for practicing database
  replication and failover, but it does not protect against failure of
  the Minikube node itself.
- A successful dump command and structural checks are evidence that a
  backup was created, but a restore test is still needed to prove
  recoverability.
Session status: Application database identified, four records
confirmed, correct CNPG database dump created and checked, backend
configuration confirmed, replication investigation pending.

DevOps Project Progress -- 14 December 2026
Today's Summary
Today we restored the GitHub Actions self-hosted runner, reran the
previously cancelled workflow, and verified that the complete CI/CD
pipeline succeeded.
1. PostgreSQL / CNPG Work
- Took a manual SQL backup before rebuilding the problematic
  PostgreSQL replica.
- Backup file: backups/pre-rebuild-todo-db.sql
- Rebuilt the affected CNPG replica and checked that the
  three-instance PostgreSQL cluster returned to a healthy state.
- Performed a controlled PostgreSQL primary promotion using
  CloudNativePG.
- Verified that the other database instances were streaming from the
  new primary.
- Checked that the application could connect to the database through
  its health endpoint.
- Verified that the existing Todo records were still present after the
  database operation.
Important: The promotion performed was controlled. It should not be
described as proof of an unplanned automatic failover test unless that
separate failure scenario is tested and documented.
2. GitHub Actions Self-Hosted Runner
The GitHub Actions workflow had previously been cancelled because no
self-hosted runner was available for 24 hours. This was a runner
availability issue, not a failure in the application or pipeline steps.

We located the runner in:
~/junior-devops-ha-app/actions-runner
Started it manually:
cd ~/junior-devops-ha-app/actions-runner
./run.sh
The terminal confirmed that the runner connected to GitHub and began
listening for jobs:
√ Connected to GitHub
Current runner version: '2.338.2'
Listening for Jobs
The runner terminal was kept open while the workflow ran.

Note: The runner was started manually in the foreground. Keep that
terminal open while GitHub Actions needs this runner. Closing it will
disconnect the runner.
3. GitHub Actions Workflow -- Run #8
We reran the previously cancelled workflow:
- Workflow: Junior DevOps CI/CD Pipeline
- Run: #8
- Commit: 79b53f (short SHA shown in GitHub Actions)
- Branch: main
- Workflow run title: Add PostgreSQL Automatic Failover Test
  documentation
- Final status: Success
- Duration shown: 5 minutes 49 seconds
All four jobs completed successfully:

  Job                                Result
  Run Backend Tests                  Passed
Build and Push Docker Images       Passed
Verify WSL Runner and Kubernetes   Passed
Deploy Application to Kubernetes   Passed
What the successful run confirms
- The backend test stage completed successfully.
- Docker images were built and pushed to the configured container
  registry.
- The self-hosted runner could access the required local tools and
  Kubernetes environment.
- The Helm deployment command completed successfully.
- The workflow's deployment rollout verification steps completed
  successfully.
4. CI/CD Execution Flow
The project currently uses the following arrangement:
1. Source code is hosted in GitHub.
2. GitHub Actions runs the workflow using the self-hosted runner in
   WSL.
3. The workflow runs backend tests.
4. Docker builds the backend and frontend images.
5. Images are pushed to GitLab Container Registry.
6. The workflow uses Helm to deploy/update the application in the
   junior-devops Kubernetes namespace.
7. The workflow checks the backend and frontend deployment rollouts.
Platform clarification: The CI/CD pipeline runs in GitHub
Actions. GitLab is being used as the container image registry; the use
of GitLab Container Registry does not mean the pipeline runs on GitLab
CI.
5. Useful Project Details
  Item                                    Value
  Repository directory in WSL             ~/junior-devops-ha-app
Kubernetes context / Minikube profile   devops-fresh
Application namespace                   junior-devops
CNPG operator namespace                 cnpg-system
Helm release                            junior-devops
Helm chart path                         helm/junior-devops-ha-app
GitHub workflow file                    .github/workflows/ci-cd.yml
Manual database backup                  backups/pre-rebuild-todo-db.sql
6. Remaining Work
The following tasks are planned for the next work session:
1. README.md documentation -- document the project, architecture,
   setup, deployment, configuration and validation steps.
2. Architecture diagram -- prepare a diagram of the three-tier
   application, Kubernetes resources, CNPG database cluster, CI/CD flow
   and monitoring components.
3. Final validation -- review the application, database
   replication, HPA, monitoring and deployment status.
4. Evidence collection -- collect relevant screenshots, command
   outputs and test results for the assignment submission.
7. Accuracy Notes / Current Limitations
- The successful GitHub Actions run confirms that the four workflow
  jobs passed. It does not, by itself, prove every assignment failure
  scenario has been tested.
- The PostgreSQL promotion performed today was controlled.
- The three CNPG database instances are running within the same
  Minikube environment/node. This does not demonstrate protection
  against a Minikube node failure.
- The self-hosted GitHub Actions runner was started manually and may
  need to be started again after its terminal or WSL session stops.
- Do not claim that continuous database backups, automated alerting,
  or an Ingress resource are configured unless they are separately
  implemented and verified.
End-of-day status: GitHub Actions Run #8 completed successfully,
with all four jobs green. The next session will focus on documentation,
architecture, final validation and submission evidence.


# DevOps Assignment – Daily Progress Notes

**Date:** December 18, 2026  
**Project:** Highly Available Three-Tier Application on Kubernetes

## 1. Today's Objectives

Today, we focused on addressing code review feedback and improving Kubernetes application configuration.

Completed the following:
1. Configured backend readiness and liveness probes.
2. Fixed database initialization script tracking in Git.
3. Updated README with database setup instructions.
4. Integrated Kubernetes ConfigMap with the backend Deployment.

---

## 2. Issue 1 – Readiness and Liveness Probes

### Objective
Configure Kubernetes health checks to monitor backend application health.

### Changes implemented

Updated:

`helm/junior-devops-ha-app/templates/backend-deployment.yaml`

**Readiness Probe:**
- Uses HTTP GET.
- Endpoint: `/health`
- Port: `5001`
- Checks whether the backend can receive traffic.
- The endpoint also verifies database connectivity.

**Liveness Probe:**
- Uses TCP socket.
- Port: `5001`
- Checks whether the backend process is responding.

### Verification

Executed:

```bash
helm lint helm/junior-devops-ha-app
```

Result: Successful.

Deployed the updated Helm chart and verified:

```bash
kubectl describe deployment junior-devops-backend -n junior-devops
```

Both probes were configured correctly.

Also verified:

```bash
kubectl get pods -n junior-devops
```

Backend pods were running successfully.

**Status: COMPLETED**

---

## 3. Issue 2 – Database Initialization Script and Git Ignore

### Objective
Ensure the database initialization script is included in the Git repository.

### Problem identified

The `.gitignore` file contained:

```gitignore
*.sql
```

This rule was ignoring the database initialization script:

`database/init.sql`

### Solution

Updated `.gitignore`:

```gitignore
# Include database initialization schema
!database/init.sql
```

This allows the initialization script to be tracked while keeping other SQL backup files ignored.

### Database initialization script

The file `database/init.sql` contains:

```sql
CREATE TABLE IF NOT EXISTS todos (
    id BIGSERIAL PRIMARY KEY,
    task TEXT NOT NULL,
    completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### Git commit

```text
30c4e58 Add database initialization script
```

**Status: COMPLETED**

---

## 4. Issue 3 – README Database Documentation

### Objective
Improve project documentation so that someone cloning the repository can understand the database configuration and setup process.

### Changes implemented

Updated the database section in `README.md`.

Added documentation for:

1. CNPG database configuration.
2. Kubernetes namespace creation.
3. Database Secret creation.
4. Database environment variables.
5. Database initialization using `database/init.sql`.
6. Database connectivity verification.
7. PostgreSQL primary and replica information.

### Kubernetes Secret creation command documented

```bash
kubectl create secret generic todo-user-password \
  --namespace junior-devops \
  --from-literal=password='<YOUR_DATABASE_PASSWORD>'
```

The password must match the password configured for the PostgreSQL database role.

### Git commit

```text
8bde0bb Document database secret and initialization setup
```

**Status: COMPLETED**

---

## 5. Issue 4 – Kubernetes ConfigMap Integration

### Objective

Separate non-sensitive database configuration from sensitive credentials.

Previously, database configuration variables were individually defined inside the backend Deployment.

We changed this approach by introducing a Kubernetes ConfigMap.

### Step 1 – Created ConfigMap template

Created:

`helm/junior-devops-ha-app/templates/backend-configmap.yaml`

Configuration:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: junior-devops-backend-config
  namespace: {{ .Values.namespace }}
data:
  DB_HOST: {{ .Values.backend.database.host | quote }}
  DB_PORT: {{ .Values.backend.database.port | quote }}
  DB_NAME: {{ .Values.backend.database.name | quote }}
  DB_USER: {{ .Values.backend.database.user | quote }}
```

### Step 2 – Updated Backend Deployment

Updated:

`helm/junior-devops-ha-app/templates/backend-deployment.yaml`

Added:

```yaml
envFrom:
  - configMapRef:
      name: junior-devops-backend-config
```

This loads the non-sensitive database configuration from the ConfigMap.

The database password continues to come from the Kubernetes Secret:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: {{ .Values.backend.database.existingSecret }}
        key: {{ .Values.backend.database.secretKey }}
```

### Configuration separation

| Variable | Storage |
|---|---|
| DB_HOST | ConfigMap |
| DB_PORT | ConfigMap |
| DB_NAME | ConfigMap |
| DB_USER | ConfigMap |
| DB_PASSWORD | Kubernetes Secret |

### Step 3 – Helm validation

Executed:

```bash
helm lint helm/junior-devops-ha-app
```

Result: Successful.

Rendered the Helm templates:

```bash
helm template junior-devops helm/junior-devops-ha-app \
  -n junior-devops \
  --set backend.image.tag=7c95b3f \
  --set frontend.image.tag=7c95b3f
```

Verified:
- ConfigMap values were rendered correctly.
- Backend Deployment referenced the ConfigMap.
- Database password remained in the Secret.
- Readiness and liveness probes were preserved.
- Existing image tags were retained.

### Step 4 – Deployed using Helm

Executed:

```bash
helm upgrade junior-devops helm/junior-devops-ha-app \
  -n junior-devops \
  --reuse-values \
  --set backend.image.tag=7c95b3f \
  --set frontend.image.tag=7c95b3f \
  --wait \
  --timeout 5m
```

Result:

```text
Release "junior-devops" has been upgraded.
STATUS: deployed
REVISION: 8
DESCRIPTION: Upgrade complete
```

### Step 5 – Verified ConfigMap

Executed:

```bash
kubectl describe configmap junior-devops-backend-config -n junior-devops
```

Verified values:

```text
DB_HOST: todo-postgres-rw
DB_NAME: todo_db
DB_PORT: 5432
DB_USER: todo_user
```

### Step 6 – Verified Backend Rollout

Executed:

```bash
kubectl rollout status deployment/junior-devops-backend -n junior-devops
```

Result:

```text
deployment "junior-devops-backend" successfully rolled out
```

### Step 7 – Verified Kubernetes Pods

Executed:

```bash
kubectl get pods -n junior-devops
```

Verified:
- Two backend pods running.
- Two frontend pods running.
- Three PostgreSQL pods running.

### Step 8 – Verified ConfigMap Environment Variables

Executed:

```bash
kubectl exec -n junior-devops junior-devops-backend-79c5bb747f-wcp22 -- printenv | grep -E '^DB_(HOST|PORT|NAME|USER)='
```

Output:

```text
DB_HOST=todo-postgres-rw
DB_NAME=todo_db
DB_PORT=5432
DB_USER=todo_user
```

The password was not printed for security reasons.

### Step 9 – Verified Database Connectivity

Started port forwarding:

```bash
kubectl port-forward -n junior-devops service/junior-devops-backend 5001:5001
```

Executed in another terminal:

```bash
curl http://localhost:5001/health
```

Response:

```json
{
  "database": "connected",
  "status": "healthy"
}
```

**Result: ConfigMap integration successfully deployed and verified.**

**Status: COMPLETED**

---

## 6. Git Progress

Two local commits were created today:

| Commit | Description |
|---|---|
| `30c4e58` | Add database initialization script |
| `8bde0bb` | Document database secret and initialization setup |

These commits have not yet been pushed to GitHub.

Other existing local changes and untracked files were preserved.

---

## 7. Updated Code Review Progress

| No. | Review Recommendation | Status |
|---|---|---|
| 1 | Readiness and liveness probes | COMPLETED |
| 2 | Database initialization script and Git ignore | COMPLETED |
| 3 | README database and Secret documentation | COMPLETED |
| 4 | ConfigMap integration | COMPLETED |
| 5 | Database connection pooling | PENDING |
| 6 | Gunicorn instead of Flask development server | PENDING |
| 7 | Non-root Docker containers | PENDING |
| 8 | Pod Disruption Budget (PDB) | PENDING |
| 9 | CloudNativePG backups | PENDING |
| 10 | Repository cleanup | PENDING |

---

## 8. Next Session – Planned Activities

### Issue 5 – Database Connection Pooling

**Technology:** Psycopg 3 Connection Pool (`psycopg_pool`)

Planned activities:

1. Inspect `backend/app.py`.
2. Inspect `requirements.txt`.
3. Install `psycopg_pool`.
4. Implement reusable database connections.
5. Update CRUD API functions to use the connection pool.
6. Update the health-check endpoint.
7. Test the backend locally.
8. Deploy and verify in Kubernetes.
9. Monitor PostgreSQL connections.

Initial proposed connection pool configuration:

| Setting | Value |
|---|---:|
| Minimum connections per backend | 1 |
| Maximum connections per backend | 5 |
| Maximum backend replicas | 4 |
| Maximum application connections | 20 |

The connection limit will be reviewed against PostgreSQL capacity before deployment.

### Subsequent activities

- Configure Gunicorn.
- Update Dockerfiles to use non-root users.
- Implement Pod Disruption Budget.
- Configure CNPG backups.
- Clean up outdated Kubernetes manifests.
- Perform final application and failure testing.

---

## 9. Today's Final Outcome

Successfully completed four code review recommendations.

The application is running successfully in Kubernetes.

The backend now:
- Uses readiness and liveness probes.
- Loads non-sensitive database settings from a ConfigMap.
- Loads the database password from a Kubernetes Secret.
- Successfully connects to the CloudNativePG PostgreSQL cluster.

**Today's overall status: 4 review items completed successfully.**

**Next starting point:** Database connection pooling using `psycopg_pool`.
