# Part 2: Persistent Storage and Monitoring

Part 1 ran a web app and a private AI model (Ollama + TinyLlama) on Kubernetes. Part 2 fixes two things a real platform needs:

1. **Persistent storage**, so the AI model survives pod restarts
2. **Monitoring**, so I can see how much CPU and memory each workload uses

---

## Tech Stack
| Tool | Purpose |
|---|---|
| PersistentVolumeClaim (PVC) | Storage that outlives a pod |
| Helm v4 | Package manager for Kubernetes |
| kube-prometheus-stack | Prometheus, Grafana, and Alertmanager in one install |
| Prometheus | Collects CPU and memory metrics from every pod |
| Grafana | Dashboards for those metrics |

## Files
```
part2/
├── pvc.yaml                  # 5Gi storage claim for the model
└── ollama-persistent.yaml    # Ollama Deployment using the PVC instead of emptyDir
```

---

## Step 1: Install Helm
```bash
brew install helm
helm version
```
<img width="1149" height="157" alt="Screenshot 2026-12-17 at 16 50 15" src="https://github.com/user-attachments/assets/21b0e241-bfdd-494d-8c0a-1b39c9f28bb8" />

## Step 2: The problem with emptyDir
In Part 1, the model was stored in an `emptyDir` volume, which is deleted along with the pod. After I pulled TinyLlama and deleted the pod, Kubernetes replaced the pod and the model storage started over empty. (The `ollama list` command in this screenshot ran before the new container was ready.)

<img width="889" height="272" alt="Screenshot 2026-12-17 at 16 51 39" src="https://github.com/user-attachments/assets/24314108-3faa-42ba-ac91-3810b4d18af0" />

## Step 3: Add persistent storage
I created a PersistentVolumeClaim that asks the cluster for 5Gi of storage:

<img width="856" height="321" alt="Screenshot 2026-12-17 at 17 27 44" src="https://github.com/user-attachments/assets/ba3eff7e-af27-4db6-9a19-8f6455406c78" />

Then I changed Ollama's volume from `emptyDir` to the claim:
```yaml
volumes: [{ name: models, persistentVolumeClaim: { claimName: ollama-models } }]
```
<img width="1045" height="481" alt="Screenshot 2026-12-17 at 17 28 36" src="https://github.com/user-attachments/assets/a45a2ead-b856-4194-85b2-edf4080c0c0a" />

## Step 4: Prove the model survives a restart
```bash
kubectl apply -f pvc.yaml
kubectl apply -f ollama-persistent.yaml
kubectl get pvc -n ai-lab                       # STATUS: Bound
kubectl exec -n ai-lab deploy/ollama -- ollama pull tinyllama
kubectl delete pod -n ai-lab -l app=ollama
kubectl exec -n ai-lab deploy/ollama -- ollama list
```
- The PVC shows **Bound**, so the cluster gave it real storage (storage class `standard`).
- I deleted the Ollama pod. Kubernetes created a new one (`ollama-6cfb585c-gwrtw`).
- `ollama list` in the new pod still shows **tinyllama:latest**. The model was kept.

<img width="915" height="426" alt="Screenshot 2026-12-17 at 17 08 12" src="https://github.com/user-attachments/assets/e625c1b0-9921-4b84-b0d4-b18f9e31759d" />

## Step 5: Install monitoring with Helm
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```
<img width="1151" height="468" alt="Screenshot 2026-12-17 at 17 19 25" src="https://github.com/user-attachments/assets/043cf859-0d37-458a-bc86-4c1ab68fbd9d" />

All the monitoring components came up as `Running`: Prometheus, Grafana, Alertmanager, kube-state-metrics, node-exporter, and the operator.

<img width="1024" height="299" alt="Screenshot 2026-12-17 at 17 21 11" src="https://github.com/user-attachments/assets/9f93c8f4-9ac5-4f89-bffd-b4ea0ca7f5d4" />

## Step 6: Open Grafana
I read the admin password from the Kubernetes secret (redacted here) and opened a tunnel to Grafana:
```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```
<img width="1078" height="180" alt="Screenshot 2026-12-17 at 17 21 49" src="https://github.com/user-attachments/assets/51603ef9-4a0f-4c8f-9fc5-cf9572e5ecad" />

<img width="693" height="535" alt="Screenshot 2026-12-17 at 17 22 30" src="https://github.com/user-attachments/assets/70ed9b6b-20c1-49f4-b4bf-7f75ec1e5d1f" />

## Step 7: Watch the ai-lab workloads
The dashboard **Kubernetes / Compute Resources / Namespace (Pods)**, filtered to `ai-lab`, shows live CPU and memory for the Ollama pod and all 3 web pods.

<img width="693" height="535" alt="Screenshot 2026-12-17 at 17 22 30" src="https://github.com/user-attachments/assets/ae7b18d5-c379-422f-b8f2-ebbdd48d857b" />

The **CPU Quota** table compares each pod's real usage with what it requested and its limit:

<img width="1113" height="487" alt="Screenshot 2026-12-17 at 17 25 46" src="https://github.com/user-attachments/assets/31c24c4b-a49b-4633-96db-1983ec22881e" />

**Finding:** while idle, Ollama requested **1 full CPU** but used about **0.06%** of it. The cluster reserves that CPU even when it isn't used, so in production I would right-size the request or scale the model to zero when idle. Monitoring is what makes this visible.

## Step 8: Send an AI request
```bash
kubectl run ai-client --rm -it --restart=Never -n ai-lab --image=curlimages/curl -- \
  curl -s http://ollama:11434/api/generate \
  -d '{"model":"tinyllama","prompt":"List three benefits of monitoring.","stream":false}'
```
<img width="1054" height="397" alt="Screenshot 2026-12-17 at 17 30 23" src="https://github.com/user-attachments/assets/5c22272e-9131-4a5e-a912-16dd2378ff48" />

- `load_duration` was about **95 seconds**. Because this was the first request after the pod restart, the model had to be loaded from the persistent volume into memory. Later requests are faster.
- TinyLlama talked about monitoring *customers* rather than systems, another reminder that small models need oversight.

## Cleanup
```bash
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring ai-lab
```

---

## What I Learned
- **emptyDir vs. PVC:** emptyDir lives and dies with the pod. A PVC belongs to the cluster, so a new pod can reattach it and keep the data.
- **Storage classes** are how a storage provider plugs into Kubernetes. Locally it was `standard`. In an enterprise it would be a vendor driver, such as Nutanix CSI.
- **Helm** installs a full stack with one command, which makes it repeatable.
- **Requests vs. usage:** monitoring showed Ollama reserving far more CPU than it used while idle. That's the data you need to right-size workloads and control cost.
- **Cold starts:** the first AI request after a restart is slow because the model loads from disk into memory.

## Next Steps
- Add an alert in Alertmanager when Ollama's memory nears its limit
- Add a HorizontalPodAutoscaler to the web app
- Compare a larger model's CPU and memory in Grafana
