# TaskBoard : Docker et Kubernetes

Application web de gestion de tâches (créer, lister, terminer, supprimer), conteneurisée avec Docker et déployée sur Kubernetes avec sa base PostgreSQL.

Projet de groupe du module Docker et Kubernetes :

| Membre | Rôle |
|---|---|
| Mesdi IDI AMZATI | Image Docker, déploiement Kubernetes de l'application web, sécurité de l'image |
| Haroun | Application Node.js/Express, Docker Compose, HPA, version 1.1.0 |
| Gab | Base de données PostgreSQL (StatefulSet, PVC, ConfigMap, Secret), documentation de la base |

Le rapport complet se trouve dans [`docs/rapport.pdf`](docs/rapport.pdf).

---

## Sommaire

1. [Architecture](#1-architecture)
2. [Prérequis et versions](#2-prérequis-et-versions)
3. [Déploiement pas à pas sur Kubernetes](#3-déploiement-pas-à-pas-sur-kubernetes)
4. [Scénarios de recette T1 à T9](#4-scénarios-de-recette-t1-à-t9)
5. [Lancement en local avec Docker Compose](#5-lancement-en-local-avec-docker-compose)
6. [Nettoyage](#6-nettoyage)
7. [Structure du dépôt](#7-structure-du-dépôt)
8. [Correspondance avec les exigences](#8-correspondance-avec-les-exigences)
9. [Dépannage](#9-dépannage)

---

## 1. Architecture

![Architecture](docs/architecture.png)

| Composant | Objet Kubernetes | Détail |
|---|---|---|
| Application web | Deployment `web` (2 réplicas) + Service `web` (NodePort 30080) | Node.js 26 / Express, image `taskboard-web:1.0.0` |
| Base de données | StatefulSet `db` (1 réplica) + Service `db` (ClusterIP 5432) | `postgres:16-alpine`, données sur un PVC de 1 Gi |
| Configuration | ConfigMap `web-config` | Hôte, port, nom de la base, utilisateur, port de l'app |
| Mot de passe | Secret `db-credentials` | Créé à la main, jamais versionné |
| Initialisation | ConfigMap `db-init` | Script SQL monté dans `/docker-entrypoint-initdb.d` |
| Mise à l'échelle | HorizontalPodAutoscaler `web` | 2 à 5 réplicas selon le CPU (bonus) |

Tout est créé dans le namespace `taskboard`. Chaque objet porte les labels `app: taskboard` et `tier: web` ou `tier: db`.

L'application expose :

| Route | Rôle |
|---|---|
| `GET /` | Page web TaskBoard |
| `GET /api/tasks` | Liste des tâches |
| `GET /api/tasks/:id` | Une tâche |
| `POST /api/tasks` | Créer une tâche (`{"titre": "..."}`) |
| `PUT` ou `PATCH /api/tasks/:id` | Modifier une tâche (`titre` et/ou `terminee`) |
| `DELETE /api/tasks/:id` | Supprimer une tâche |
| `GET /healthz` | Sonde de vie : 200 sans interroger la base |
| `GET /readyz` | Sonde de disponibilité : 200 si la base répond, 503 sinon |
| `GET /api/info` | Nom du Pod et version (affichés sur la page) |

---

## 2. Prérequis et versions

| Outil | Version testée |
|---|---|
| Docker Desktop | 4.97.0 (Docker Engine 29.9.2) |
| minikube | v1.39.0, pilote `docker` |
| Kubernetes (dans minikube) | v1.37.0 |
| kubectl | v1.36.1 (une version mineure d'écart au plus avec le cluster) |
| Git | toute version récente |

Testé sous Windows 11 avec l'Invite de commandes. Les commandes sont identiques sous Linux et macOS.

Le détail des versions est dans [`docs/versions.md`](docs/versions.md).

Avant de commencer, **lancez Docker Desktop** et attendez « Engine running ».

---

## 3. Déploiement pas à pas sur Kubernetes

### 3.1 Récupérer le projet

```
git clone https://github.com/Idi18/Projet-Taskboard-.git
cd Projet-Taskboard-
```

### 3.2 Démarrer le cluster

```
minikube start
minikube addons enable metrics-server
```

`metrics-server` sert au HPA (mise à l'échelle automatique).

### 3.3 Construire les deux versions de l'image

Les versions sont marquées par des tags Git : `v1.0.0` pour la version déployée, `v1.1.0` pour le test de mise à jour T9.

```
git checkout v1.0.0
docker build -t taskboard-web:1.0.0 app
git checkout v1.1.0
docker build -t taskboard-web:1.1.0 app
git checkout main
```

Chargez-les dans minikube :

```
minikube image load taskboard-web:1.0.0
minikube image load taskboard-web:1.1.0
```

Téléchargez aussi l'image de la base à l'avance. Sans cela, le premier déploiement attend son téléchargement (plusieurs minutes) :

```
minikube image pull postgres:16-alpine
```

Vérification : `minikube image ls` doit lister `taskboard-web:1.0.0`, `taskboard-web:1.1.0` et `postgres:16-alpine`.

### 3.4 Créer le namespace et le Secret

Le mot de passe de la base n'est **jamais** dans le dépôt (exigence SEC-1). On crée le Secret à la main, après le namespace. Remplacez `MotDePasseLocal` par le mot de passe de votre choix :

```
kubectl apply -f k8s/00-namespace.yaml
kubectl create secret generic db-credentials -n taskboard --from-literal=DB_PASSWORD=MotDePasseLocal
```

Un modèle du Secret est fourni dans [`k8s/examples/secret.example.yaml`](k8s/examples/secret.example.yaml). Il est volontairement rangé dans un sous-dossier : `kubectl apply -f k8s/` ne lit pas les sous-dossiers, donc ce faux mot de passe ne peut pas écraser le vrai par erreur.

### 3.5 Tout déployer en une commande

```
kubectl apply -f k8s/
```

Attendez environ une minute (le premier lancement télécharge l'image PostgreSQL), puis :

```
kubectl get pods -n taskboard
```

Résultat attendu : `db-0` et deux Pods `web-...`, tous en `1/1 Running`.

### 3.6 Ouvrir l'application

```
minikube service web -n taskboard
```

Le navigateur s'ouvre sur TaskBoard. **Sous Windows, laissez ce terminal ouvert** : il maintient le tunnel vers l'application. Pour les autres commandes, ouvrez un second terminal.

---

## 4. Scénarios de recette T1 à T9

Toutes les captures de ces tests sont dans [`docs/captures/`](docs/captures/).

### T1 : déploiement complet

```
kubectl apply -f k8s/
kubectl get all -n taskboard
```
Attendu : tous les Pods en `1/1 Running` en moins de 2 minutes.

### T2 : accès externe

```
minikube service web -n taskboard
```
Attendu : la page TaskBoard s'affiche, avec le nom du Pod et la version en en-tête.

### T3 : écriture et lecture

Dans la page, ajouter trois tâches, puis actualiser avec F5.
Attendu : les tâches sont toujours là.

En ligne de commande, une fois le tunnel ouvert (remplacez le port par celui affiché) :
```
curl http://127.0.0.1:PORT/api/tasks
```

### T4 : persistance de la base

```
kubectl delete pod db-0 -n taskboard
kubectl get pods -n taskboard -w
```
Attendre que `db-0` revienne en `1/1 Running` (Ctrl+C pour quitter), puis actualiser la page.
Attendu : les tâches créées en T3 sont toujours présentes.

### T5 : auto-réparation de l'application

```
kubectl get pods -n taskboard
kubectl delete pod NOM_D_UN_POD_WEB -n taskboard
kubectl get pods -n taskboard
```
Attendu : un nouveau Pod web le remplace automatiquement. L'autre réplica continue de répondre pendant ce temps.

### T6 : comportement sans base de données

```
kubectl scale statefulset db --replicas=0 -n taskboard
kubectl get pods -n taskboard
```
Attendu : les Pods web passent en `0/1` (non prêts) **sans redémarrer** (colonne RESTARTS à 0). `/readyz` répond 503, `/healthz` répond toujours 200.

Remise en route :
```
kubectl scale statefulset db --replicas=1 -n taskboard
kubectl get pods -n taskboard
```
Attendu : tout revient en `1/1`.

### T7 : isolation de la base

```
kubectl get svc -n taskboard
```
Attendu : `db` est de type `ClusterIP` (port 5432 uniquement, aucun NodePort). Seul `web` est exposé, en NodePort 30080.

### T8 : aucun secret en clair

Dans le dépôt :
```
git ls-files | findstr /i "env secret"
```
Attendu : seulement `.env.example` et `k8s/examples/secret.example.yaml`, qui ne contiennent aucun vrai mot de passe. Sous Linux ou macOS, remplacer `findstr /i` par `grep -i -E`.

Dans l'image :
```
docker history --no-trunc taskboard-web:1.0.0
docker inspect taskboard-web:1.0.0 --format "{{json .Config.Env}}"
```
Attendu : aucun mot de passe. Seules `PATH`, `NODE_VERSION` et `NODE_ENV` apparaissent.

Analyse de vulnérabilités (bonus DOC-7) :
```
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image --severity HIGH,CRITICAL taskboard-web:1.0.0
```

### T9 : mise à jour sans coupure et retour arrière

```
kubectl set image deployment/web web=taskboard-web:1.1.0 -n taskboard
kubectl rollout status deployment/web -n taskboard
```
Attendu : `successfully rolled out`. Actualiser la page : en-tête vert, « version 1.1.0 » et compteur de tâches.

Retour arrière :
```
kubectl rollout undo deployment/web -n taskboard
kubectl rollout status deployment/web -n taskboard
```
Attendu : la page redevient bleue, en version 1.0.0. Le Deployment utilise `maxUnavailable: 0` et `maxSurge: 1` : un nouveau Pod est prêt avant qu'un ancien soit arrêté, donc il n'y a aucune coupure.

Pour remettre ensuite le Deployment exactement dans l'état des fichiers :
```
kubectl apply -f k8s/
```

---

## 5. Lancement en local avec Docker Compose

Pour développer sans cluster :

```
copy .env.example .env
```
(`cp .env.example .env` sous Linux ou macOS), puis remplacer la valeur de `DB_PASSWORD` dans `.env`.

```
docker compose up --build
```

L'application est sur http://localhost:3000. La base n'est pas exposée. Le fichier `.env` n'est pas versionné. Compose utilise le tag `taskboard-web:dev`, pour ne pas écraser les images utilisées par Kubernetes.

Arrêt : `docker compose down` (les données sont conservées) ou `docker compose down -v` (les données sont supprimées).

---

## 6. Nettoyage

```
kubectl delete namespace taskboard
```
Supprime tous les objets du projet, y compris le volume de la base.

Pour arrêter ou supprimer le cluster :
```
minikube stop
minikube delete
```

---

## 7. Structure du dépôt

```
.
├── app/                     Application Node.js/Express
│   ├── Dockerfile           Build multi-étapes, utilisateur non-root
│   ├── .dockerignore
│   ├── server.js            API, /healthz, /readyz, arrêt propre sur SIGTERM
│   └── public/              Page web
├── db/
│   └── init.sql             Création de la table tasks et données d'exemple
├── k8s/                     Manifestes Kubernetes (kubectl apply -f k8s/)
│   ├── 00-namespace.yaml
│   ├── 10-configmap.yaml
│   ├── 12-db-init-configmap.yaml
│   ├── 20-db-statefulset.yaml
│   ├── 21-db-service.yaml
│   ├── 30-web-deployment.yaml
│   ├── 31-web-service.yaml
│   ├── 32-web-hpa.yaml
│   └── examples/
│       └── secret.example.yaml   Modèle du Secret, non déployé
├── compose.yaml             Lancement local (app + base)
├── .env.example             Modèle de configuration locale
└── docs/
    ├── rapport.pdf          Rapport du projet
    ├── architecture.png     Schéma d'architecture
    ├── captures/            Captures des tests T1 à T9
    ├── conventions.md       Noms communs de l'équipe
    ├── database-validation.md
    ├── trivy-rapport.txt
    └── versions.md
```

---

## 8. Correspondance avec les exigences

| Exigence | Où |
|---|---|
| APP-1 à APP-5 | `app/server.js` |
| APP-6 (bonus) nom du Pod | `app/server.js` (`/api/info`), affiché sur la page |
| DOC-1 à DOC-4 | `app/Dockerfile`, `app/.dockerignore` |
| DOC-5 | Images `taskboard-web:1.0.0` et `1.1.0`, tags Git `v1.0.0` et `v1.1.0` |
| DOC-6 | `compose.yaml`, `.env.example` |
| DOC-7 (bonus) Trivy | `docs/trivy-rapport.txt`, section sécurité du rapport |
| DB-1, DB-2, DB-4 | `k8s/20-db-statefulset.yaml` |
| DB-3 | `k8s/10-configmap.yaml` + Secret `db-credentials` |
| DB-5 | `db/init.sql`, `k8s/12-db-init-configmap.yaml` |
| DB-6 | `k8s/21-db-service.yaml` |
| DB-7 (bonus) sonde `pg_isready` | `k8s/20-db-statefulset.yaml` |
| K8S-1 | `k8s/00-namespace.yaml`, labels sur tous les objets |
| K8S-2 à K8S-5 | `k8s/30-web-deployment.yaml` |
| K8S-6 | `k8s/31-web-service.yaml` |
| K8S-7 | `kubectl apply -f k8s/` |
| K8S-9 (bonus) HPA | `k8s/32-web-hpa.yaml` |
| SEC-1 | `k8s/examples/secret.example.yaml`, `.gitignore` (`.env`) |
| SEC-2 | `securityContext` dans `k8s/30-web-deployment.yaml` |

---

## 9. Dépannage

| Symptôme | Cause et solution |
|---|---|
| `minikube start` : « failed to connect to the docker API » | Docker Desktop n'est pas lancé. Le démarrer et attendre « Engine running ». |
| Pods web en `CreateContainerConfigError` | Le Secret `db-credentials` n'existe pas. Le créer (section 3.4). |
| Pods web en `ErrImagePull` ou `ImagePullBackOff` | L'image n'est pas chargée dans minikube. Relancer `minikube image load taskboard-web:1.0.0`. |
| Page « Failed to fetch » | Le tunnel `minikube service` a été fermé. Le relancer et utiliser le nouvel onglet ouvert. |
| La table `tasks` n'est pas recréée après une modification de `init.sql` | Le script ne s'exécute que si le volume est vide. Supprimer le PVC : `kubectl delete pvc db-data-db-0 -n taskboard` (les données sont perdues). |
| HPA affiche `<unknown>` | `metrics-server` n'est pas activé : `minikube addons enable metrics-server`. |
