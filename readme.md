# Kubernetes Chaos Simulator: randomfail (Go)

randomfail ist ein absichtlich instabiler Golang‑Service zur Simulation realer Ausfallszenarien in Kubernetes‑Clustern. Der Dienst erzeugt automatisch oder manuell verschiedene Fehlerzustände, an denen sich Probes, Self‑Healing, Autoscaling und Graceful Shutdown beobachten lassen.

Eine Variante in Python mit FastAPI liegt im Repo [randomfail](https://github.com/wlanboy/randomfail).

Im Einzelnen lassen sich damit gezielt testen:

- Liveness‑ und Readiness‑Probes
- Self‑Healing‑Mechanismen
- HPA‑Reaktionen unter Last
- Graceful‑Shutdown‑Verhalten

Der integrierte Chaos‑Zyklus wechselt in frei konfigurierbaren Intervallen automatisch zwischen verschiedenen Fehlerszenarien.
Zusätzlich lassen sich alle Szenarien jederzeit manuell über HTTP‑Endpoints auslösen — ideal für reproduzierbare Tests, Demos oder Chaos‑Engineering‑Workshops.

---

## Simulierte Fehlerzustände

### OOM_KILL – Speichererschöpfung
Der Service füllt schrittweise den Arbeitsspeicher (1 MB pro Sekunde). Sobald das Memory-Limit des Containers erreicht ist, beendet der Linux-Kernel den Prozess mit einem OOMKill-Signal.

**Kubernetes-Reaktion:**
- Pod-Status wechselt zu `OOMKilled`
- Kubelet startet den Container automatisch neu
- Bei wiederholten OOMKills: Status `CrashLoopBackOff`
- Sichtbar in: `kubectl describe pod`, Prometheus-Metrik `container_oom_events_total`

---

### CPU_BURN – CPU-Erschöpfung
Mehrere Threads führen Endlosberechnungen durch und sättigen die zugewiesenen CPU-Kerne vollständig für eine konfigurierbare Dauer.

**Kubernetes-Reaktion:**
- Container wird auf das CPU-Limit gedrosselt (CPU Throttling)
- Sichtbar in Metrik `container_cpu_cfs_throttled_seconds_total`
- Horizontal Pod Autoscaler (HPA) kann weitere Replikas hochskalieren
- Probe-Timeouts möglich, wenn der Event-Loop durch Throttling verzögert wird

---

### SLOW_DEATH – Liveness Probe Failure
Der Service setzt seinen internen Health-Status auf `unhealthy`. Der `/healthz`-Endpoint antwortet ab diesem Moment mit HTTP 500.

**Kubernetes-Reaktion:**
- Liveness Probe schlägt nach `failureThreshold` Versuchen fehl
- Kubelet führt einen Container-Neustart durch (kein Pod-Neustart)
- Während der Neustart-Wartezeit bleibt der Pod im Status `Running`, nimmt aber keinen Traffic mehr an
- Sichtbar in: `kubectl describe pod` → Events: `Liveness probe failed`

---

### CRASH – Harter Prozessabsturz
Der Prozess beendet sich sofort mit `os.Exit(1)` ohne jegliches Cleanup. Simuliert einen Segfault oder eine unkontrollierte Ausnahme.

**Kubernetes-Reaktion:**
- Pod-Status wechselt zu `Error` (Exit Code 1)
- Kubelet startet den Container sofort neu
- Bei wiederholten Abstürzen: exponentielles Backoff → `CrashLoopBackOff`
- Sichtbar in: `kubectl get pods`, `kubectl logs --previous`

---

### SLOW_RESPONSE – Antwort-Verzögerung
Jeder HTTP-Request wird künstlich um eine konfigurierbare Anzahl von Sekunden verzögert. Dies betrifft auch die Probe-Endpunkte.

**Kubernetes-Reaktion:**
- Liveness- und Readiness-Probe überschreiten `timeoutSeconds` → Probe gilt als fehlgeschlagen
- Nach `failureThreshold` Timeouts: Container-Neustart (Liveness) bzw. Traffic-Ausschluss (Readiness)
- Simuliert langsame Datenbankabfragen, überlastete Downstream-Services oder GC-Pausen
- Sichtbar in: `kubectl describe pod` → Events: `Liveness probe failed: context deadline exceeded`

---

### SIGTERM_DELAY – Verzögerter Graceful Shutdown
Beim Empfang des SIGTERM-Signals (ausgelöst durch `kubectl delete pod`, Rolling Update oder Scale-Down) wartet der Service für eine konfigurierbare Zeit, bevor er sich beendet. Danach fährt er den HTTP-Server per `srv.Shutdown` geordnet herunter: noch laufende Requests dürfen bis zu 10 s fertig werden, erst dann werden verbleibende Verbindungen geschlossen.

**Kubernetes-Reaktion:**
- Kubernetes wartet maximal `terminationGracePeriodSeconds` auf den Prozess
- Nach Ablauf der Frist: SIGKILL (harter Abbruch)
- Testet, ob `terminationGracePeriodSeconds` ausreichend dimensioniert ist
- Während der Wartezeit werden Health-Probes auf `unhealthy` gesetzt, um Traffic-Routing zu stoppen. Weder der Chaos-Zyklus noch `/chaos/reset` können sie in dieser Phase wieder auf grün setzen. Die übrigen `/chaos/*`-Endpunkte antworten in dieser Phase mit HTTP 409, und ein `/chaos/crash` macht aus dem Exit 0 keinen Exit 1
- Sichtbar in: `kubectl describe pod` → `Terminating` Status

**Istio-Sidecar:** Der Envoy-Proxy bekommt beim Pod-Shutdown ebenfalls SIGTERM und routet nach Istios Default-Drain (5 s) nicht mehr – lange vor dem Ende von `SIGTERM_DELAY`. Das Chart setzt deshalb `proxy.istio.io/config: '{"terminationDrainDuration":"35s"}'` (Wert: `istio.terminationDrainDuration`). Mit `--set istio.terminationDrainDuration=` entfällt die Annotation, um genau dieses Fehlverhalten bewusst zu testen.

---

### READINESS_FLAP – Intermittierende Readiness
Der Pod wechselt in konfigurierbarem Takt zwischen `Ready` und `NotReady`, ohne sich zu stabilisieren. Simuliert instabile Datenbankverbindungen, Race Conditions beim Startup oder kurze Überlastzustände. Die Liveness-Probe bleibt dabei unberührt – der Pod wird nicht neu gestartet.

**Wichtig:** `READINESS_FLAP_INTERVAL` muss größer sein als `periodSeconds × failureThreshold` der Readiness-Probe (im Chart 5 s × 3 = 15 s). Bei kürzerem Takt schlagen nie genug Proben hintereinander fehl, und der Pod bleibt dauerhaft `Ready`.

**Kubernetes-Reaktion:**
- Pod wird wiederholt aus den Service-Endpoints entfernt und wieder hinzugefügt
- Clients erhalten intermittierend HTTP 503, obwohl der Pod läuft
- Löst Alerting-Regeln aus (`KubePodNotReady`, `KubeDeploymentReplicasMismatch`)
- HPA kann nicht stabil skalieren
- Sichtbar in: `kubectl get endpoints -w`, `kubectl describe pod` → Events: `Readiness probe failed`

---

### STABLE – Kein Chaos
Der Service läuft ohne Fehler. Dient als Ruhephase zwischen den Chaos-Zyklen.

---

## HTTP-Endpunkte

### Kubernetes Probes

| Endpunkt | Probe-Typ | Beschreibung |
|---|---|---|
| `GET /healthz` | Liveness + Startup | Gibt HTTP 200 zurück wenn der Service gesund ist, sonst HTTP 500 |
| `GET /readyz` | Readiness | Gibt HTTP 200 zurück wenn der Service bereit ist, sonst HTTP 503 |

### Anwendung

| Endpunkt | Beschreibung |
|---|---|
| `GET /` | HTML-Seite mit aktueller Uhrzeit und aktivem Szenario. Jede dritte Anfrage gibt HTTP 500 zurück (nur bei `CHAOS_ENABLED=true`). |
| `GET /status` | JSON-Statusübersicht: aktives Szenario, Speicherverbrauch, FD-Anzahl, Konfiguration |

### Chaos-Kontrolle

| Endpunkt | Szenario | Beschreibung |
|---|---|---|
| `POST /chaos/reset` | – | Setzt alle Chaos-Zustände zurück |
| `POST /chaos/oom` | OOM_KILL | Fügt sofort 100 MB Speicherdruck hinzu |
| `POST /chaos/cpu` | CPU_BURN | Startet CPU-Burn-Threads für konfigurierte Dauer |
| `POST /chaos/crash` | CRASH | Beendet den Prozess sofort mit Exit Code 1 |
| `POST /chaos/unhealthy` | SLOW_DEATH | Schaltet zwischen SLOW_DEATH und STABLE um (Toggle) |
| `POST /chaos/slow` | SLOW_RESPONSE | Aktiviert künstliche Request-Verzögerung |
| `POST /chaos/flap` | READINESS_FLAP | Startet das intermittierende Readiness-Toggling |

Es ist immer genau ein Szenario aktiv. Jeder Endpunkt setzt wie der Chaos-Zyklus zuerst alle laufenden Szenarien zurück, z. B. beendet `/chaos/flap` eine vorher aktivierte Verzögerung aus `/chaos/slow`. `/chaos/unhealthy` schaltet zwischen SLOW_DEATH und einem sauberen STABLE um.

---

## Konfiguration

Alle Parameter werden über Umgebungsvariablen gesetzt (Helm-Values in `fail-chart/values.yaml`):

| Variable | Default | Beschreibung |
|---|---|---|
| `CHAOS_ENABLED` | `true` | Automatischen Chaos-Zyklus aktivieren. Bei `false` startet der Service in einem reinen Init-Modus: `/healthz` und `/readyz` bleiben dauerhaft grün, `GET /` liefert immer HTTP 200, kein Szenario wird automatisch ausgelöst. Manuelle `/chaos/*`-Endpunkte funktionieren unabhängig davon weiter. |
| `CHAOS_INTERVAL` | `300` | Sekunden zwischen automatischen Chaos-Zyklen |
| `CHAOS_STARTUP_DELAY` | `10` | Sekunden Wartezeit nach dem Start vor dem ersten Zyklus |
| `MEMORY_CHUNK_SIZE` | `1000000` | Bytes pro Speicher-Chunk im OOM-Szenario (1 MB) |
| `CPU_BURN_THREADS` | `2` | Anzahl paralleler Threads im CPU_BURN-Szenario |
| `CPU_BURN_DURATION` | `120` | Sekunden Dauer des CPU-Burns (empfohlen: max. CHAOS_INTERVAL / 2). Danach fällt das Szenario auf `STABLE` zurück |
| `SLOW_RESPONSE_DELAY` | `5` | Sekunden künstliche Verzögerung pro Request im SLOW_RESPONSE-Szenario |
| `SIGTERM_DELAY` | `30` | Sekunden Wartezeit nach SIGTERM vor dem Prozess-Exit |
| `READINESS_FLAP_INTERVAL` | `20` | Sekunden zwischen Readiness-Toggles im READINESS_FLAP-Szenario (muss > `periodSeconds × failureThreshold` der Readiness-Probe sein) |

Zeitwerte sind ganze Sekunden ohne Einheit (`300`, nicht `5m`). Ungültige Werte werden mit einer Warnung im Log ignoriert, dann gilt der Default. `CHAOS_INTERVAL`, `READINESS_FLAP_INTERVAL`, `CPU_BURN_DURATION`, `CPU_BURN_THREADS` und `MEMORY_CHUNK_SIZE` müssen > 0 sein; die übrigen Werte dürfen `0`, aber nicht negativ sein.

---

## Lokaler Betrieb

### Setup und Start

```bash
# Abhängigkeiten auflösen
go mod tidy

# Direkt starten (ohne Binary zu erzeugen)
go run .

# Alternativ: Binary bauen und ausführen
go build -o randomfail-golang .
./randomfail-golang
```

Optional lassen sich Umgebungsvariablen aus der [Konfiguration](#konfiguration) beim Start setzen:

```bash
CHAOS_INTERVAL=60 SLOW_RESPONSE_DELAY=3 go run .
```

Erreichbar unter: http://localhost:8080

### Docker

```bash
docker build -t fail .
docker run -p 8080:8080 \
  -e CHAOS_INTERVAL=60 \
  -e SLOW_RESPONSE_DELAY=3 \
  fail
```

Init-Modus (kein automatisches Chaos beim Start, z. B. für Smoke-Tests oder manuell gesteuerte Demos):

```bash
docker run -p 8080:8080 \
  -e CHAOS_ENABLED=false \
  fail
```

---

## Deployment in Kubernetes (Helm)

```bash
helm install fail ./fail-chart
```

Das Chart enthält:
- `Deployment` mit konfigurierten Liveness-, Readiness- und Startup-Probes
- `Service` (ClusterIP)
- Optionales Istio-Gateway mit VirtualService und TLS via cert-manager

### Chaos-Szenarien manuell auslösen

```bash
# Status abfragen
curl -k https://fail.gmk.lan/status

# OOM-Druck erzeugen
curl -k -X POST https://fail.gmk.lan/chaos/oom

# Harten Absturz auslösen
curl -k -X POST https://fail.gmk.lan/chaos/crash

# CPU-Last starten
curl -k -X POST https://fail.gmk.lan/chaos/cpu

# Health-Status auf unhealthy setzen (Liveness Probe Test)
curl -k -X POST https://fail.gmk.lan/chaos/unhealthy

# Langsame Antworten aktivieren (Probe Timeout Test)
curl -k -X POST https://fail.gmk.lan/chaos/slow

# Readiness Flapping starten (intermittierender NotReady-Status)
curl -k -X POST https://fail.gmk.lan/chaos/flap

# Alle Chaos-Zustände zurücksetzen
curl -k -X POST https://fail.gmk.lan/chaos/reset
```
