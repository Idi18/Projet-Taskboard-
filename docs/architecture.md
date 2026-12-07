# Architecture de TaskBoard

![Schéma d'architecture](architecture.png)

Source du schéma (rendu automatiquement par GitHub). Flèches pleines : flux réseau ; pointillés : configuration et mise à l'échelle.

```mermaid
flowchart TB
    U["Navigateur du poste hôte"]

    subgraph K8S["Cluster Kubernetes (minikube) - namespace taskboard"]
        WEB_SVC["Service web<br/>NodePort 30080"]
        HPA["HPA web<br/>2 à 5 réplicas (CPU 70 %)"]
        WEB["Deployment web<br/>2 réplicas - port 3000<br/>image taskboard-web:1.0.0"]
        DB_SVC["Service db<br/>ClusterIP 5432"]
        DB["StatefulSet db<br/>postgres:16-alpine - db-0"]
        PVC[("PVC db-data-db-0<br/>1 Gi - ReadWriteOnce")]

        CM["ConfigMap web-config"]
        SEC["Secret db-credentials"]
        INIT["ConfigMap db-init<br/>script SQL"]

        WEB_SVC --> WEB
        HPA -.-> WEB
        WEB -->|"DB_HOST=db - TCP 5432"| DB_SVC
        DB_SVC --> DB
        DB --> PVC

        CM -.-> WEB
        CM -.-> DB
        SEC -.-> WEB
        SEC -.-> DB
        INIT -.-> DB
    end

    U -->|"HTTP 30080"| WEB_SVC
```
