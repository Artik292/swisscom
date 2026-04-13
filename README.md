# Automated Zabbix Monitoring Lab

This repository implements the PDF assessment "Deployment automation of the Zabbix monitoring tool" as an Infrastructure-as-Code lab.

The solution deploys a containerized Zabbix stack on a local Kubernetes cluster and configures monitored entities and alerting through Ansible.

## What is included

- Official Zabbix containers running on Kubernetes:
  - `zabbix/zabbix-server-pgsql`
  - `zabbix/zabbix-web-nginx-pgsql`
  - `zabbix/zabbix-agent2`
- PostgreSQL as the Zabbix backend database
- Two simulated monitored endpoints (`lab-agent-1`, `lab-agent-2`) running as `zabbix-agent2` deployments
- Automated Zabbix configuration:
  - host group creation
  - host registration
  - resource items
  - trigger-based alerts
- Step-by-step operational instructions

## Architecture

1. A local Kubernetes cluster hosts PostgreSQL, Zabbix server, Zabbix web, and two monitored agent pods.
2. Zabbix server polls the monitored agent services over port `10050`.
3. Zabbix web is exposed through a fixed NodePort (`30080`) for local access.
4. Ansible renders manifests, applies them with `kubectl`, waits for readiness, and configures Zabbix through the API.

This lab intentionally monitors container-level resource metrics rather than host-level metrics. That keeps the setup simple and reproducible on a local cluster without privileged containers.

## Repository layout

- `inventory/group_vars/all.yml`: main configuration, credentials, image tags, thresholds
- `playbooks/deploy-k8s.yml`: renders manifests and deploys the stack
- `playbooks/configure-zabbix.yml`: configures hosts, items, and triggers through the Zabbix API
- `playbooks/site.yml`: end-to-end playbook
- `playbooks/destroy.yml`: teardown
- `templates/`: Kubernetes manifest templates
- `collections/requirements.yml`: required Ansible collections

## Prerequisites

- `kubectl`
- `minikube`
- `ansible-core` 2.16+
- Python 3.9+

Install the Ansible collection used by the project:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

## Step-by-step runbook

1. Start a local cluster.

```bash
minikube start --cpus=4 --memory=8192
kubectl config use-context minikube
```

2. Review the defaults in `inventory/group_vars/all.yml`.

Important defaults:

- UI login: `Admin / zabbix`
- Namespace: `zabbix`
- Web access: NodePort `30080`
- Alert thresholds:
  - CPU load average for 5 minutes greater than `1`
  - Memory utilization for 5 minutes greater than `70%`
  - Root filesystem usage greater than `80%`

3. Deploy the full solution.

```bash
ansible-playbook playbooks/site.yml
```

4. Open the Zabbix UI.

```bash
minikube service zabbix-web --url -n zabbix
```

Log in with:

- Username: `Admin`
- Password: `zabbix`

5. Verify the result in Zabbix.

- Open `Monitoring -> Hosts` and confirm `lab-agent-1` and `lab-agent-2`
- Open `Monitoring -> Latest data` and confirm CPU, memory, and filesystem metrics
- Open `Monitoring -> Problems` to observe active alerts

## Manual alert simulation

To force the CPU alert on `lab-agent-1`:

```bash
kubectl exec -n zabbix "$(kubectl get pod -n zabbix -l app.kubernetes.io/name=lab-agent-1 -o jsonpath='{.items[0].metadata.name}')" -- sh -lc 'nohup sh -c "while :; do :; done" >/tmp/cpu-burn.log 2>&1 &'
```

To force the filesystem alert on `lab-agent-1`:

```bash
kubectl exec -n zabbix "$(kubectl get pod -n zabbix -l app.kubernetes.io/name=lab-agent-1 -o jsonpath='{.items[0].metadata.name}')" -- sh -lc 'dd if=/dev/zero of=/tmp/fill.img bs=1M count=256 status=none'
```

To reset the test pod after simulation:

```bash
kubectl rollout restart deployment/lab-agent-1 -n zabbix
```

## What the automation actually does

`playbooks/site.yml` performs the following sequence:

1. Render Kubernetes manifests into `build/`
2. Apply PostgreSQL, Zabbix server, Zabbix web, and agent deployments
3. Wait for every deployment to become ready
4. Resolve the Zabbix API endpoint using `minikube ip` unless `zabbix_api_host` is set explicitly
5. Create the host group `Simulated network endpoints`
6. Register `lab-agent-1` and `lab-agent-2`
7. Create resource items for CPU, memory, and root filesystem usage
8. Create trigger-based alerts with custom thresholds

## Teardown

```bash
ansible-playbook playbooks/destroy.yml
```

## Notes

- The project is targeted at `minikube` by default. If you use another local Kubernetes distribution, set `zabbix_api_host` in `inventory/group_vars/all.yml` to a reachable host/IP for the Zabbix web NodePort.
- The `build/` directory is generated during deployment and can be ignored in Git.
