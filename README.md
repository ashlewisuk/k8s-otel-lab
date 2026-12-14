# Kubernetes and OpenTelemetry Collector Lab

A hands-on lab where I deployed an app to Kubernetes, tested self-healing, and collected the app's logs with the OpenTelemetry Collector, enriched with Kubernetes metadata.

## What I built

- A 3-replica **nginx Deployment** behind a **Service** on a two-node Kubernetes cluster
- A **self-healing test**: deleting a pod and watching Kubernetes replace it
- The **OpenTelemetry Collector**, installed with **Helm** as a **DaemonSet** (one agent per node)
- **Log collection** with the filelog receiver, with each log tagged with its pod, deployment, namespace and node

## Architecture

```mermaid
flowchart LR
    user[Test requests] --> svc[Service: hello]
    svc --> p1[nginx pod]
    svc --> p2[nginx pod]
    svc --> p3[nginx pod]
    p1 -- container logs --> agent[OTel Collector agent on each node]
    p2 -- container logs --> agent
    p3 -- container logs --> agent
    agent -- adds Kubernetes metadata --> out[Debug exporter, standing in for a backend such as Coralogix, Datadog or Grafana]
```

## Environment

- Killercoda Kubernetes playground (kubeadm, 2 nodes)
- kubectl and Helm v4.3
- OpenTelemetry Collector, Kubernetes distribution (v0.166.0)

## Files

| File                       | Purpose                                                                               |
| -------------------------- | ------------------------------------------------------------------------------------- |
| `manifests/hello-app.yaml` | nginx Deployment (3 replicas, resource limits) and Service                            |
| `helm/otel-values.yaml`    | Collector settings: DaemonSet mode, log collection, Kubernetes metadata, debug output |
| `collector-log-sample.txt` | A real log record captured by the collector                                           |
| `screenshots/`             | Results from each stage                                                               |

## How to run it

```bash
kubectl apply -f manifests/hello-app.yaml
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
helm install otel open-telemetry/opentelemetry-collector -f helm/otel-values.yaml
kubectl port-forward svc/hello 8080:80 > /dev/null 2>&1 &
for i in 1 2 3 4 5; do curl -s localhost:8080 > /dev/null; done
kubectl logs daemonset/otel-opentelemetry-collector-agent --tail=80
```

## Results

**1. Three nginx pods running across both nodes**

![Pods running](screenshots/01-pods.png)

**2. Self-healing: I deleted a pod and the Deployment replaced it within seconds (still 3/3 ready)**

![Self-healing](screenshots/02-self-healing.png)

**3. The collector running as a DaemonSet, one agent per node**

![Collector pods](screenshots/03-collector-pods.png)

**4. An nginx log captured by the collector, tagged with its pod, deployment, namespace and node**

![Collector log record](screenshots/04-collector-logs.png)

The full record is in [`collector-log-sample.txt`](collector-log-sample.txt).

## Lessons learned

- Kubernetes works on desired state. I asked for 3 replicas, deleted one, and it was replaced within seconds.
- Pods get new names and IPs when they're replaced, so the Service is what gives the app a stable address.
- `kubectl port-forward` to a Service actually connects to one pod. When I deleted that pod during the self-healing test, my test requests silently stopped. I only spotted it because nginx had no new log lines. Restarting the port-forward fixed it.
- Each collector agent only sees logs from its own node, so I had to check the agent on the node where the request was served.
- The raw nginx log line doesn't tell you much on its own. With the pod, deployment, namespace and node added by the collector, you can see exactly where it came from.
- The collector also prints its own metrics every 10 seconds, which buried the app logs. I had to filter the output with grep to find them.

## Next steps

- Add **traces** using an instrumented sample app
- Send data to a **real backend** instead of the debug exporter
- Repeat the lab on **Azure Kubernetes Service (AKS)**
