---
title: "TaskBoard : conteneuriser et orchestrer une application web"
---

<section class="cover">
<p class="cover-module">Module Docker et Kubernetes · Projet de groupe</p>
<h1 class="cover-title">TaskBoard</h1>
<p class="cover-sub">Conteneuriser et orchestrer une application web<br>avec Docker et Kubernetes</p>
<table class="cover-team">
<tr><td>Mesdi IDI AMZATI</td><td>Image Docker, déploiement Kubernetes de l'application, sécurité de l'image, intégration et recette</td></tr>
<tr><td>Haroun</td><td>Application Node.js/Express, Docker Compose, HPA, version 1.1.0</td></tr>
<tr><td>Gab</td><td>Base de données PostgreSQL : StatefulSet, stockage, configuration, documentation de la base</td></tr>
</table>
<p class="cover-meta">Dépôt : github.com/Idi18/Projet-Taskboard- · Tags <code>v1.0.0</code> et <code>v1.1.0</code><br>Rendu le 15 décembre 2026</p>
</section>

# 1. Introduction

TaskBoard est une application web de gestion de tâches : on peut créer, lister, terminer et supprimer des tâches, qui sont enregistrées dans une base PostgreSQL. L'objectif du projet n'était pas l'application elle-même, mais son **industrialisation** : la conteneuriser avec Docker, puis la déployer sur Kubernetes de façon **résiliente**, **reproductible** et **sécurisée**.

Concrètement, trois propriétés devaient être démontrées en direct :

- l'application est accessible depuis le navigateur du poste, alors que la base ne l'est pas ;
- on peut supprimer n'importe quel Pod : tout revient seul, sans perte de données ;
- aucun mot de passe n'apparaît en clair dans le code, dans le dépôt ou dans les images.

Toutes les exigences obligatoires sont couvertes, ainsi que quatre bonus (nom du Pod affiché, analyse Trivy, sonde `pg_isready` sur la base, HPA). Les neuf scénarios de recette T1 à T9 ont été réalisés avec l'application finale ; les captures sont présentées en section 7 et rassemblées dans `docs/captures/`.

# 2. Architecture

<figure class="wide">
<img src="../architecture.png" alt="Architecture">
<figcaption>Figure 1 : architecture déployée dans le namespace <code>taskboard</code>. Les flèches pleines sont les flux réseau, les pointillés les dépendances de configuration.</figcaption>
</figure>

L'architecture comporte deux tiers, séparés par le label `tier` :

- **Le tier web** : un Deployment `web` de deux réplicas sans état, exposé hors du cluster par le Service `web` de type NodePort (port 30080). Un HorizontalPodAutoscaler peut porter le nombre de réplicas jusqu'à cinq.
- **Le tier base de données** : un StatefulSet `db` d'un réplica (`db-0`), dont les données sont sur un PersistentVolumeClaim de 1 Gi. Il n'est joignable qu'à l'intérieur du cluster, par le Service `db` de type ClusterIP.

L'application trouve la base par son **nom DNS** `db`, jamais par une adresse IP, qui changerait à chaque recréation du Pod. La configuration ordinaire est dans la ConfigMap `web-config`, le mot de passe dans le Secret `db-credentials`, et le script SQL d'initialisation dans la ConfigMap `db-init`. Tous les objets sont dans le namespace `taskboard` et se déploient en une commande : `kubectl apply -f k8s/`.

Pour le développement local, un fichier `compose.yaml` lance la même application et la même base sans cluster.

# 3. L'application

L'application est écrite en **Node.js 26 avec Express**, et utilise le pilote `pg` pour PostgreSQL. Une tâche possède un `id`, un `titre`, un booléen `terminee` et une `date_creation`.

| Route | Rôle |
|---|---|
| `GET/POST /api/tasks`, `GET/PUT/PATCH/DELETE /api/tasks/:id` | CRUD complet, en JSON |
| `GET /healthz` | Sonde de vie : répond 200 **sans interroger la base** |
| `GET /readyz` | Sonde de disponibilité : 200 si la base répond, 503 sinon |
| `GET /` et `/api/info` | Page web, avec le nom du Pod et la version affichés (bonus APP-6) |

Plusieurs choix rendent l'application adaptée à Kubernetes :

- **Configuration par variables d'environnement uniquement** (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `APP_PORT`). Si l'une manque, l'application refuse de démarrer avec un message explicite. La même image fonctionne ainsi en local, dans Compose et dans Kubernetes.
- **Pas de plantage si la base est absente.** Les erreurs de connexion sont interceptées, `/readyz` répond alors 503 avec un délai maximal, et le processus continue de tourner. C'est indispensable pour le test T6.
- **Arrêt propre sur `SIGTERM`**, signal envoyé par Kubernetes avant d'arrêter un Pod : les requêtes en cours se terminent avant la fermeture. Cela évite des erreurs pendant les tests T5 et T9.
- **Sécurité du code** : requêtes SQL paramétrées contre l'injection, validation des entrées (titre non vide, 255 caractères au plus), taille des requêtes limitée et en-têtes de sécurité HTTP.

La **version 1.1.0**, préparée pour le test de mise à jour, change la couleur de l'en-tête (verte) et ajoute un compteur de tâches restantes : le changement est visible immédiatement pendant la démonstration.

# 4. Conteneurisation et sécurité de l'image

## 4.1 Le Dockerfile

L'image `taskboard-web` est construite par un **build multi-étapes** sur `node:26-alpine`, une image officielle légère :

1. La première étape copie `package.json` et `package-lock.json`, puis lance `npm ci --omit=dev` : seules les dépendances de production sont installées, dans des versions figées par le fichier de verrouillage.
2. La seconde étape repart d'une image propre, ne copie que les `node_modules` produits et le code, puis bascule sur l'utilisateur **`USER 1000`**.

Nous avons utilisé l'identifiant numérique `1000` plutôt que le nom `node` : Kubernetes ne peut pas vérifier qu'un nom d'utilisateur n'est pas root, alors qu'il le peut avec un UID, ce qui est nécessaire pour `runAsNonRoot: true`.

Le fichier **`.dockerignore`** exclut `node_modules`, `.git` et surtout les fichiers `.env`, qui pourraient contenir des mots de passe. Le contexte envoyé à Docker ne pèse que quelques dizaines de kilo-octets.

L'image n'utilise jamais le tag `latest` : elle est versionnée `taskboard-web:1.0.0` et `taskboard-web:1.1.0`. Les mêmes versions sont marquées dans Git par les tags `v1.0.0` et `v1.1.0`, ce qui permet de reconstruire exactement chaque image.

## 4.2 Analyse de vulnérabilités avec Trivy (bonus DOC-7)

Nous avons analysé l'image avec **Trivy** à deux moments du projet, et chaque analyse a conduit à une correction.

**Première analyse (16 novembre).** Le système Alpine et les dépendances de l'application ne présentaient aucune faille. En revanche, Trivy relevait **6 failles de niveau HIGH**, toutes situées dans **npm**, l'outil d'installation livré avec l'image Node : deux dans `brace-expansion` et quatre dans `undici` (dénis de service, contournement de la validation de certificat TLS). Or npm ne sert qu'au moment du build. Nous l'avons donc **supprimé de l'image finale** (`rm -rf` de npm et npx dans la seconde étape).

**Seconde analyse (2 décembre).** Entre-temps, de nouvelles failles avaient été publiées, cette fois dans **BusyBox**, un composant du système Alpine (notamment `CVE-2026-140044` sur `ssl_client`, corrigée dans la version `1.37.0-r32`). Nous avons ajouté `apk upgrade --no-cache` au build, ce qui installe les correctifs disponibles.

<div class="pair">
<figure><img src="../captures/DOC7-trivy-nouvelles-failles-busybox.png"><figcaption>Figure 2 : seconde analyse, failles BusyBox.</figcaption></figure>
<figure><img src="../captures/T8-DOC7-trivy-0-faille.png"><figcaption>Figure 3 : après correction, aucune faille HIGH ou CRITICAL.</figcaption></figure>
</div>

Après correction, l'image ne présente **plus aucune faille HIGH ni CRITICAL**. Cette expérience montre qu'une image n'est jamais « sûre une fois pour toutes » : de nouvelles failles sont découvertes chaque semaine, ce qui justifie d'analyser les images régulièrement, idéalement à chaque build (voir section 8).

## 4.3 Aucun secret dans l'image

`docker history --no-trunc` montre chaque instruction du build : aucune ne contient de mot de passe. `docker inspect` ne liste que les variables `PATH`, `NODE_VERSION` et `NODE_ENV`. L'analyse des secrets de Trivy n'a rien trouvé non plus. Le mot de passe n'est fourni qu'à l'exécution, par le Secret Kubernetes ou par le fichier `.env` local, qui n'est pas versionné.

# 5. Base de données

PostgreSQL 16 (`postgres:16-alpine`, version fixée) est déployé par un **StatefulSet** plutôt que par un Deployment. Une base a un état : il lui faut une identité stable (`db-0`) et, surtout, d'être toujours rattachée au **même volume**, même après une recréation. C'est ce que garantit le `volumeClaimTemplate` du StatefulSet, qui crée le PVC `db-data-db-0` de 1 Gi.

Deux points techniques ont demandé une attention particulière :

- **`PGDATA` dans un sous-dossier** (`/var/lib/postgresql/data/pgdata`). La racine d'un volume fraîchement créé peut contenir un dossier `lost+found`, et PostgreSQL refuse alors d'initialiser son répertoire de données.
- **Script d'initialisation.** `db/init.sql` crée la table `tasks` et trois tâches d'exemple. Il est fourni par la ConfigMap `db-init`, montée dans `/docker-entrypoint-initdb.d`. L'image officielle ne l'exécute qu'au premier démarrage, quand le volume est vide : c'est ce qui évite d'écraser les données à chaque redémarrage, mais il faut supprimer le PVC pour rejouer un script modifié.

Le nom de la base et l'utilisateur viennent de la ConfigMap `web-config`, partagée avec l'application ; le mot de passe vient du Secret `db-credentials`. Le Service `db` est de type **ClusterIP** : la base n'est jamais exposée hors du cluster.

Enfin, une **sonde de disponibilité `pg_isready`** (bonus DB-7) déclare la base prête seulement lorsqu'elle accepte réellement les connexions. Tant que ce n'est pas le cas, le Service `db` ne lui envoie aucun trafic.

# 6. Déploiement Kubernetes de l'application

Le Deployment `web` lance **deux réplicas**. L'application étant sans état, les deux Pods sont interchangeables : si l'un tombe, l'autre continue de répondre pendant que Kubernetes le remplace.

**Configuration.** Les variables ordinaires sont injectées depuis la ConfigMap avec `envFrom`, et le mot de passe depuis le Secret avec `secretKeyRef`.

**Sondes de santé.** C'est le réglage le plus important du déploiement :

| Sonde | Route | Effet en cas d'échec |
|---|---|---|
| `livenessProbe` (délai 10 s, période 10 s) | `/healthz` | Kubernetes **redémarre** le conteneur |
| `readinessProbe` (délai 5 s, période 5 s) | `/readyz` | Le Pod est **retiré du trafic**, sans redémarrage |

La sonde de vie ne dépend volontairement **pas** de la base. Si elle en dépendait, une panne de PostgreSQL ferait redémarrer les Pods web en boucle, alors qu'ils ne sont pas en cause. Avec ce découpage, une panne de la base rend les Pods « non prêts », puis ils redeviennent prêts tout seuls quand elle revient (test T6).

**Ressources.** Chaque conteneur déclare des `requests`, qui réservent des ressources pour planifier le Pod, et des `limits`, qui l'empêchent de consommer toute la machine : 100m de CPU et 128 Mi de mémoire demandés pour le web (500m et 256 Mi au plus), 100m et 256 Mi pour la base (500m et 512 Mi au plus).

**Sécurité.** Le `securityContext` du conteneur web impose `runAsNonRoot: true`, `runAsUser: 1000` et `allowPrivilegeEscalation: false`.

**Mise à jour sans coupure.** La stratégie `RollingUpdate` utilise `maxUnavailable: 0` et `maxSurge: 1` : Kubernetes démarre d'abord un Pod de la nouvelle version, attend qu'il soit prêt, puis seulement arrête un ancien Pod. Il y a donc toujours au moins deux Pods prêts. `kubectl rollout undo` permet de revenir à la version précédente de la même façon.

**Exposition et mise à l'échelle.** Le Service `web` est de type NodePort (30080). Le HPA (bonus) ajuste le nombre de réplicas entre 2 et 5 pour viser 70 % d'utilisation du CPU ; il s'appuie sur `metrics-server`, activé comme module de minikube.

# 7. Recette : scénarios T1 à T9

Les neuf scénarios ont été exécutés le 2 décembre 2026 sur minikube, avec l'application finale.

| Test | Ce qui a été fait | Résultat |
|---|---|---|
| T1 | `kubectl apply -f k8s/` | Tous les Pods `1/1 Running` ✅ |
| T2 | `minikube service web -n taskboard` | Page TaskBoard affichée avec le nom du Pod ✅ |
| T3 | Création de trois tâches, puis actualisation | Six tâches présentes ✅ |
| T4 | Suppression de `db-0` | Recréé en 14 s, toutes les tâches conservées ✅ |
| T5 | Suppression d'un Pod web | Remplacé automatiquement, l'autre Pod a continué de répondre ✅ |
| T6 | Base arrêtée (`scale --replicas=0`) | Pods web `0/1`, **0 redémarrage**, retour à `1/1` quand la base revient ✅ |
| T7 | `kubectl get svc` | `db` en ClusterIP, seul `web` exposé ✅ |
| T8 | `docker history`, `docker inspect`, Trivy | Aucun secret, aucune faille HIGH/CRITICAL ✅ |
| T9 | Passage en 1.1.0, puis `rollout undo` | Mise à jour et retour arrière sans coupure ✅ |

<div class="pair">
<figure><img src="../captures/T1-T7-pods-et-services.png"><figcaption>Figure 4 : T1 et T7, tous les objets du namespace. La base est en ClusterIP.</figcaption></figure>
<figure><img src="../captures/T2-page-taskboard.png"><figcaption>Figure 5 : T2, la page servie par le Pod web.</figcaption></figure>
</div>

<div class="pair">
<figure><img src="../captures/T4-db-0-recree.png"><figcaption>Figure 6 : T4, <code>db-0</code> supprimé puis recréé par le StatefulSet.</figcaption></figure>
<figure><img src="../captures/T4-taches-conservees.png"><figcaption>Figure 7 : T4, les six tâches sont toujours là.</figcaption></figure>
</div>

<div class="pair">
<figure><img src="../captures/T6-base-coupee-pods-non-prets.png"><figcaption>Figure 8 : T6, base coupée. Pods web non prêts, aucun redémarrage.</figcaption></figure>
<figure><img src="../captures/T6-base-revenue-pods-prets.png"><figcaption>Figure 9 : T6, la base revient et les Pods redeviennent prêts seuls.</figcaption></figure>
</div>

<div class="pair">
<figure><img src="../captures/T9-rollout-1.1.0.png"><figcaption>Figure 10 : T9, mise à jour progressive vers la 1.1.0.</figcaption></figure>
<figure><img src="../captures/T9-page-version-1.1.0.png"><figcaption>Figure 11 : T9, la version 1.1.0 en ligne, données intactes.</figcaption></figure>
</div>

Les autres captures (T3, T5, T8, retour arrière de T9) sont dans le dossier `docs/captures/` du dépôt.

Une remarque honnête sur T1 : au tout premier déploiement, `db-0` a mis environ trois minutes et demie à être prêt, car minikube devait télécharger l'image PostgreSQL. Une fois l'image présente, le déploiement complet prend moins d'une minute. Le README fait donc télécharger cette image à l'avance.

# 8. Adaptation pour le cloud et la production

Le projet tourne sur un minikube à un nœud. Pour un usage réel, nous ferions évoluer les points suivants.

**Cluster et réseau.** Utiliser un Kubernetes managé (GKE, EKS ou AKS) sur plusieurs nœuds, avec des règles d'anti-affinité pour placer les réplicas web sur des nœuds différents, et un `PodDisruptionBudget` pour qu'une maintenance n'arrête jamais tous les Pods à la fois. Remplacer le NodePort par un **Ingress** avec HTTPS (certificats automatiques avec cert-manager), et ajouter des **NetworkPolicy** pour que seuls les Pods `tier: web` puissent joindre la base.

**Images.** Publier les images dans un registre privé (GitHub Container Registry, Artifact Registry ou ECR), avec des tags immuables et, idéalement, une signature. Intégrer **Trivy dans une chaîne CI/CD** qui bloque toute image présentant une faille HIGH ou CRITICAL : notre propre projet a montré que de nouvelles failles apparaissent en quelques semaines.

**Secrets.** Un Secret Kubernetes n'est qu'encodé en base64, pas chiffré. En production, il faudrait activer le **chiffrement d'etcd au repos**, restreindre l'accès aux Secrets par **RBAC**, et stocker les mots de passe dans un coffre externe (HashiCorp Vault, AWS Secrets Manager, Google Secret Manager) synchronisé avec External Secrets, ou chiffrés dans Git avec Sealed Secrets.

**Base de données.** Un seul réplica PostgreSQL reste un point de défaillance unique. Nous utiliserions plutôt une base managée (Cloud SQL, RDS, Azure Database), ou un opérateur comme CloudNativePG, qui gère la réplication, la bascule automatique et les **sauvegardes** planifiées et testées.

**Observabilité.** Centraliser les journaux, collecter des métriques (Prometheus et Grafana) et définir des alertes, par exemple sur les Pods non prêts ou sur les redémarrages.

# 9. Difficultés rencontrées

- **L'environnement Windows.** Docker Desktop n'était pas démarré au début de plusieurs séances, ce qui faisait échouer `docker` et `minikube` avec des messages peu clairs. Sous Windows avec le pilote Docker, `minikube service` doit aussi rester ouvert dans un terminal : en réutilisant ce terminal pour d'autres commandes, on coupait le tunnel, et la page affichait « Failed to fetch ».
- **L'édition des fichiers.** Le Bloc-notes ajoutait parfois un caractère invisible (BOM) en tête de fichier, mettait en forme les fichiers Markdown en échappant les caractères `#` et `-`, ou laissait des fichiers non enregistrés. Nous avons appris à vérifier chaque fichier avec `type` avant de l'utiliser.
- **Les images dans minikube.** Reconstruire une image avec le même tag ne suffit pas : il faut la recharger avec `minikube image load`, puis relancer les Pods avec `kubectl rollout restart`.
- **La sécurité de l'image dans la durée.** Une image propre le 16 novembre ne l'était plus le 2 décembre (section 4.2).
- **La coordination.** Les parties dépendaient les unes des autres : le Deployment avait besoin de l'image, l'image du code, le code de la base. Pour ne pas attendre, nous avons fixé dès le départ des noms communs (`docs/conventions.md`), utilisé une application provisoire pour mettre au point le Dockerfile et les manifestes, et testé la base avec l'image officielle de PostgreSQL. L'application finale est arrivée le 23 novembre ; l'intégration et la recette complète ont eu lieu le 2 décembre.
- **Git.** Le travail par branches et pull requests était nouveau pour une partie de l'équipe. Nous avons fusionné 14 pull requests, sans aucun conflit, parce que chaque membre travaillait sur ses propres fichiers.

# 10. Répartition du travail

| Membre | Contributions principales |
|---|---|
| **Mesdi IDI AMZATI** | Dockerfile multi-étapes, `.dockerignore`, image versionnée ; namespace et conventions d'équipe ; Deployment web (sondes, ressources, securityContext, mise à jour progressive) et Service NodePort ; deux analyses Trivy et leurs corrections ; sonde `pg_isready` ; intégration (fusions, tags `v1.0.0` et `v1.1.0`) ; recette T1 à T9 et captures ; README et assemblage du rapport |
| **Haroun** | Application Express : API CRUD, `/healthz` et `/readyz`, sécurité du code, arrêt propre ; page web ; `compose.yaml` et `.env.example` ; HPA ; version 1.1.0 |
| **Gab** | Script SQL ; ConfigMap, modèle de Secret, ConfigMap d'initialisation ; StatefulSet PostgreSQL, PVC et Service `db` ; Compose de test de la base ; validation de la persistance ; schéma d'architecture |

L'historique Git reflète cette répartition : 14 pull requests fusionnées, organisées par branche thématique (`docker/…`, `k8s/…`, `db/…`, `app/…`), avec des commits de chaque membre sur ses propres fichiers.

# 11. Conclusion

TaskBoard tourne aujourd'hui sur Kubernetes en remplissant les trois objectifs fixés : l'application est accessible alors que la base reste isolée, chaque composant se répare seul sans perte de données, et aucun mot de passe n'est exposé. Les neuf scénarios de recette passent avec l'application finale, et quatre bonus ont été réalisés.

Au-delà des outils, le projet nous a fait comprendre plusieurs principes : séparer ce qui a un état de ce qui n'en a pas, distinguer « vivant » et « prêt » dans les sondes de santé, ne jamais intégrer un secret dans une image, et considérer la sécurité comme un travail continu plutôt qu'une vérification ponctuelle. Il nous a aussi appris à travailler à trois sur un même dépôt, en nous accordant tôt sur des conventions communes.
