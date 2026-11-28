# Helm-Chart: fail (randomfail-golang)

Dieses Helm-Chart installiert den Go-Service randomfail in einem Kubernetes-Cluster. Es rendert ein Deployment mit Startup-, Liveness- und Readiness-Probes, einen ClusterIP-Service, ein Istio-Gateway mit VirtualService und optional ein cert-manager-Certificate für TLS am Gateway.

## Wichtige Werte (`values.yaml`)

| Key | Beschreibung | Default |
|---|---|---|
| `image.repository` / `image.tag` | Container-Image | `wlanboy/fail` / `latest` |
| `replicaCount` | Anzahl Replicas | `1` |
| `deploymentName` | Name des Deployments und Label `app` | `fail` |
| `terminationGracePeriodSeconds` | Grace Period des Pods, sollte mindestens `chaos.sigtermDelay` plus einige Sekunden betragen | `35` |
| `resources` | Requests und Limits, an den Limits greifen OOM_KILL und CPU_BURN | Requests `100m`/`64Mi`, Limits `200m`/`256Mi` |
| `service.name` / `service.port` | Name und Port des Service | `fail-svc` / `8080` |
| `chaos.enabled` | Automatischen Chaos-Zyklus aktivieren, bei `false` nur die manuellen `/chaos/*`-Endpunkte | `true` |
| `chaos.interval` | Sekunden zwischen zwei Chaos-Zyklen | `300` |
| `chaos.cpuBurnThreads` / `chaos.cpuBurnDuration` | Parallele CPU-Threads und Dauer in Sekunden für CPU_BURN | `2` / `120` |
| `chaos.slowResponseDelay` | Künstliche Verzögerung pro Request in Sekunden (SLOW_RESPONSE) | `5` |
| `chaos.sigtermDelay` | Sekunden bis zum Shutdown nach SIGTERM | `30` |
| `chaos.readinessFlapInterval` | Sekunden zwischen zwei Readiness-Wechseln (READINESS_FLAP) | `20` |
| `istio.gatewayName` / `istio.gatewayNamespace` | Name des Gateways und Namespace des TLS-Secrets | `failgo-gw` / `istio-ingress` |
| `istio.hosts` | Hostnamen für Gateway und VirtualService | `fail.tp.lan`, `fail.gmk.lan`, `fail.localhost` |
| `istio.terminationDrainDuration` | Wie lange der Envoy-Sidecar nach SIGTERM weiter routet | `35s` |
| `istio.tls.enabled` | HTTPS-Server (Port 443) am Gateway aktivieren | `true` |
| `istio.tls.secretName` | Name des TLS-Secrets für Certificate und Gateway | `fail-tls` |
| `certManager.enabled` | cert-manager-Certificate für das TLS-Secret erzeugen, nur bei `istio.tls.enabled: true` | `true` |
| `certManager.issuerRef` | Issuer für das Certificate | `ClusterIssuer` `local-ca-issuer` |

Die `chaos.*`-Werte setzt das Deployment als Umgebungsvariablen (`CHAOS_ENABLED`, `CHAOS_INTERVAL` usw.). Ihre Bedeutung beschreibt der Abschnitt „Konfiguration“ der [Haupt-README](../readme.md#konfiguration).

## Installation

```bash
helm install randomfail . -n randomfail --create-namespace
```

Ohne cert-manager im Cluster (z. B. lokales kind) das Certificate abschalten. Ohne eigenes TLS-Secret auch HTTPS am Gateway abschalten:

```bash
helm install randomfail . -n randomfail --create-namespace --set certManager.enabled=false --set istio.tls.enabled=false
```

```bash
kubectl get gateway,virtualservice -n randomfail
```

```bash
helm upgrade randomfail . -n randomfail 
```

```bash
helm uninstall randomfail -n randomfail
```
