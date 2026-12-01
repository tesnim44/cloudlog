# CloudLog : Plateforme distribuée de surveillance de logs

> Mini-projet **Virtualisation et Cloud Computing** : *Proposition 2, Conteneurisation et orchestration locale vs cloud (Docker et Kubernetes)*
> ESSTHS, 3LI

CloudLog est une application **micro-services** qui collecte des logs applicatifs, les met en file d'attente, détecte les anomalies et les affiche dans un tableau de bord. Le projet est conteneurisé avec **Docker**, orchestré en local avec **Docker Compose**, puis déployé sur des clusters **Kubernetes locaux avec Minikube et Docker Desktop**.

> Minikube et Docker Desktop sont deux clusters indépendants. Les ressources Kubernetes, les Secrets et les volumes de données doivent être créés séparément dans chaque cluster.

```
generator  →  API (FastAPI)  →  Redis (file)  →  worker  →  PostgreSQL  →  dashboard (Streamlit)
```

---

## Table des matières

1. [Présentation du projet](#1-présentation-du-projet)
2. [Grille de notation et correspondance](#2-grille-de-notation-et-correspondance)
3. [Architecture applicative](#3-architecture-applicative)
4. [Stack technique et structure du dépôt](#4-stack-technique-et-structure-du-dépôt)
5. [Conteneurisation avec Docker](#5-conteneurisation-avec-docker)
6. [Orchestration locale avec Docker Compose](#6-orchestration-locale-avec-docker-compose)
7. [Déploiement Kubernetes : Minikube et Docker Desktop](#7-déploiement-kubernetes-minikube-et-docker-desktop)
8. [Volumes, données persistantes et réseau](#8-volumes-données-persistantes-et-réseau)
9. [Fonctionnement détaillé des composants](#9-fonctionnement-détaillé-des-composants)
10. [Tests et validation](#10-tests-et-validation)
11. [Reproductibilité](#11-reproductibilité)
12. [Sécurité et bonnes pratiques](#12-sécurité-et-bonnes-pratiques)
13. [Scénario de démonstration](#13-scénario-de-démonstration)
14. [Limites connues et pistes d'amélioration](#14-limites-connues-et-pistes-damélioration)
15. [Dépannage](#15-dépannage)
16. [Équipe](#16-équipe)
17. [Documentation complémentaire](#17-documentation-complémentaire)

---

## 1. Présentation du projet

### 1.1 Contexte

Le sujet demande de passer de la virtualisation lourde (machines virtuelles) à la **conteneurisation légère**, en conteneurisant une application micro-services (front web, API backend, base de données) puis en l'orchestrant, d'abord en local puis sur un orchestrateur.

### 1.2 Problème traité

Une application produit en continu des logs (requêtes, erreurs, temps de réponse). Les écrire directement en base ralentirait l'application et la rendrait dépendante de la base. CloudLog découple les étapes :

- l'**API** accepte et valide les logs très rapidement ;
- **Redis** sert de tampon (file d'attente) ;
- le **worker** consomme la file à son rythme, détecte les anomalies et stocke le résultat ;
- **PostgreSQL** conserve les données de façon permanente ;
- le **dashboard** les visualise.

Ce découplage est ce qui rend l'application adaptée à l'orchestration : chaque composant peut être démarré, arrêté ou dupliqué indépendamment (par exemple plusieurs workers pour absorber un pic de logs).

### 1.3 Objectifs techniques du mini-projet

| Objectif | Réalisation |
|---|---|
| Conteneuriser chaque composant | 4 Dockerfile (API, worker, dashboard, générateur) |
| Faire communiquer les conteneurs en local | `docker-compose.yml` (6 services, 1 réseau, 1 volume) |
| Migrer vers un orchestrateur | Manifests Kubernetes dans `k8s/` (Minikube et Docker Desktop) |
| Tester la scalabilité | Redimensionnement du nombre de réplicas (`kubectl scale`) |
| Gérer données persistantes et réseau | Volume nommé (Compose), PVC (Kubernetes), DNS interne |

---

## 2. Grille de notation et correspondance

Chaque critère du cahier des charges (Proposition 2) est relié à la section de ce document qui le traite.

| Critère de la grille | Points | Où le trouver |
|---|:---:|---|
| Qualité des Dockerfile (optimisation des images, multi-stage, légèreté) | 3 | [Section 5](#5-conteneurisation-avec-docker) |
| Composition et orchestration locale (`docker-compose.yml`) | 3 | [Section 6](#6-orchestration-locale-avec-docker-compose) |
| Déploiement sur orchestrateur (Kubernetes) | 5 | [Section 7](#7-déploiement-kubernetes-minikube-et-docker-desktop) |
| Gestion des volumes, données persistantes et réseau inter-conteneurs | 3 | [Section 8](#8-volumes-données-persistantes-et-réseau) |
| Rapport technique et reproductibilité | 3 | Ce document en entier, notamment les sections [9](#9-fonctionnement-détaillé-des-composants), [10](#10-tests-et-validation) et [11](#11-reproductibilité) |
| Démo live et réponses aux questions | 3 | [Section 13](#13-scénario-de-démonstration) et [Section 14](#14-limites-connues-et-pistes-damélioration) |
| **Total** | **20** | |

---

## 3. Architecture applicative

### 3.1 Vue d'ensemble

```mermaid
flowchart LR
    G["generator<br/>(Job / profil tools)"] -- "HTTP POST /logs" --> A["api<br/>FastAPI :8000"]
    A -- "LPUSH" --> R[("redis<br/>file cloudlog:incoming")]
    R -- "BRPOP" --> W["worker<br/>détection d'anomalies"]
    W -- "INSERT ... ON CONFLICT DO NOTHING" --> P[("postgres<br/>table logs")]
    P -- "SELECT" --> D["dashboard<br/>Streamlit :8501"]
    U(["Utilisateur"]) --> D
    U --> A
```

### 3.2 Rôle de chaque service

| Service | Rôle | Port interne | Exposé sur le poste (Compose) | Technologie |
|---|---|:---:|:---:|---|
| `generator` | Génère et envoie des logs de test | n/a | non | Python, httpx |
| `api` | Valide les logs et les place dans Redis | 8000 | 8000 | FastAPI, Pydantic, redis-py |
| `redis` | File d'attente des logs en attente de traitement | 6379 | non | Redis 7 (alpine) |
| `worker` | Lit la file, détecte les anomalies, écrit en base | n/a | non | Python, redis-py, psycopg2 |
| `postgres` | Stockage permanent des logs | 5432 | 5432 | PostgreSQL 16 (alpine) |
| `dashboard` | Visualisation (indicateurs, graphiques, alertes) | 8501 | 8501 | Streamlit, pandas, SQLAlchemy |

### 3.3 Cycle de vie d'un log

1. Le générateur construit un événement JSON (identifiant UUID, horodatage, application, niveau, message, temps de réponse, code HTTP).
2. L'API le **valide** (schéma Pydantic). Un événement invalide reçoit `422`.
3. L'API l'insère dans la liste Redis `cloudlog:incoming` (`LPUSH`) et répond `202 Accepted` **seulement après** acceptation par Redis. Si Redis est indisponible, elle répond `503`.
4. Le worker retire l'événement de la file (`BRPOP`, bloquant), calcule `is_anomaly` et l'insère dans PostgreSQL.
5. Le dashboard interroge PostgreSQL (cache de 10 secondes) et affiche les résultats.

---

## 4. Stack technique et structure du dépôt

### 4.1 Versions

| Composant | Version | Remarque |
|---|---|---|
| Python (images) | 3.12 (`python:3.12-slim`) | Tous les services applicatifs |
| PostgreSQL | 16 (`postgres:16-alpine`) | |
| Redis | 7 (`redis:7-alpine`) | |
| FastAPI / Uvicorn / Pydantic | non épinglées | Voir [limites](#14-limites-connues-et-pistes-damélioration) |
| Streamlit / pandas / SQLAlchemy | non épinglées | |
| Docker Desktop, Compose v2 | récent | `docker compose` (sans tiret) |
| Minikube et kubectl | récents | Cluster local à un nœud |

### 4.2 Arborescence

```
cloudlog/
├── api/                        API FastAPI
│   ├── Dockerfile              (multi-stage, non-root)
│   ├── main.py                 routes et logique de mise en file
│   ├── schemas.py              modèles et validation Pydantic
│   ├── config.py               configuration par variables d'environnement
│   ├── redis_client.py         création / fermeture de la connexion Redis
│   ├── tests/test_api.py       tests automatisés (Redis simulé)
│   ├── .env.example            modèle de configuration pour le lancement hors Docker
│   └── README.md               documentation détaillée de l'API
├── workers/                    Consommateur de la file
│   ├── Dockerfile              (multi-stage, non-root, contexte = racine du dépôt)
│   ├── redis_consumer.py       boucle principale : lecture Redis, écriture PostgreSQL
│   └── worker.py               règles de détection d'anomalies
├── dashbord/                   Tableau de bord Streamlit
│   ├── Dockerfile              (multi-stage, non-root)
│   ├── Dockerfile.slim         (version simple en une étape, pour comparaison)
│   └── app.py                  filtres, indicateurs, graphiques, alertes
├── generator/                  Données de test
│   ├── Dockerfile
│   ├── generator.py            envoie 1000 logs
│   └── performance_test.py     envoie 100 000 logs et mesure la durée
├── Database/
│   ├── init.sql                schéma de la table logs
│   ├── fakedata.sql            5000 lignes fictives pour développer le dashboard
│   ├── mainreq.sql             requêtes SQL du dashboard, avec résultats d'exemple
│   ├── log_format.json         exemple d'événement valide
│   └── READMEdashbord.md       journal de développement du dashboard
├── k8s/                        Manifests Kubernetes
│   ├── namespace.yaml
│   ├── postgres-pvc.yaml
│   ├── postgres-service.yaml
│   ├── postgres-statefulset.yaml
│   ├── redis-deployment.yaml
│   ├── redis-service.yaml
│   ├── api-deployment.yaml     (Deployment + Service)
│   ├── worker-deployment.yaml
│   ├── dashboard-deployment.yaml (Deployment + Service)
│   └── generator-job.yaml
├── docs/images/                Captures d'écran utilisées dans ce document
├── docker-compose.yml
├── .env                        variables lues par Compose (non destiné à être publié, voir section 12)
├── .dockerignore
└── README.md                   ce document
```

> Le dossier du dashboard s'appelle `dashbord` (sans « a ») dans le dépôt. Les commandes de ce document utilisent ce nom tel quel.

---

## 5. Conteneurisation avec Docker

Chaque composant applicatif possède son propre `Dockerfile`. Cette section couvre le critère **Qualité des Dockerfile**.

### 5.1 Vue d'ensemble des images

| Service | Fichier | Contexte de build | Base | Multi-stage | Utilisateur | Port | Commande de démarrage |
|---|---|---|---|:---:|---|:---:|---|
| API | `api/Dockerfile` | `./api` | `python:3.12-slim` | oui | `appuser` (UID 10001) | 8000 | `uvicorn main:app --host 0.0.0.0 --port ${API_PORT:-8000}` |
| Worker | `workers/Dockerfile` | `.` (racine) | `python:3.12-slim` | oui | `appuser` | n/a | `python -m workers.redis_consumer` |
| Dashboard | `dashbord/Dockerfile` | `./dashbord` | `python:3.12-slim` | oui | `appuser` | 8501 | `python -m streamlit run app.py` |
| Dashboard (variante) | `dashbord/Dockerfile.slim` | `./dashbord` | `python:3.12-slim` | non | root | 8501 | idem |
| Générateur | `generator/Dockerfile` | `./generator` | `python:3.12-slim` | oui | `appuser` | n/a | `python generator.py` |

Le worker se construit depuis la **racine** du dépôt, car il importe `workers.worker` en tant que module du paquet `workers/`.

### 5.2 Techniques d'optimisation appliquées

| Technique | Mise en œuvre | Bénéfice |
|---|---|---|
| Image de base allégée | `python:3.12-slim` au lieu de l'image Python complète | Réduction majeure de la taille (voir 5.3) |
| Build multi-stage | Étape `builder` : `pip install --prefix=/install`. Étape finale : copie de `/install` vers `/usr/local` | L'image finale ne contient ni cache de build ni artefacts d'installation |
| Pas de cache pip | `pip install --no-cache-dir` | Évite de stocker les archives téléchargées dans la couche |
| Cache de couches | `requirements.txt` copié et installé **avant** le code source | Une modification du code ne réinstalle pas les dépendances |
| Copie sélective | `COPY` explicite des fichiers nécessaires seulement (jamais `COPY . .`) | Pas de tests, d'environnement virtuel ni de fichiers `.env` dans l'image |
| `.dockerignore` | Exclut `.git`, `.venv`, `.env`, `__pycache__`, `tests` | Contexte de build plus léger, aucun secret embarqué |
| Utilisateur non-root | `useradd --uid 10001 appuser` puis `USER appuser` | Limite l'impact d'une compromission du conteneur |
| Variables Python | `PYTHONDONTWRITEBYTECODE=1`, `PYTHONUNBUFFERED=1` | Pas de `.pyc` inutiles, logs affichés immédiatement dans `docker logs` |

### 5.3 Comparaison mesurée des images du dashboard

Trois versions du dashboard ont été construites pour mesurer l'effet de chaque optimisation.

![Résultat de docker images pour les trois versions du dashboard](docs/images/dashboard-images-v0-v1-v2.png)

| Image | Description | Taille sur disque | Taille du contenu | Gain vs v0 |
|---|---|---:|---:|---:|
| `cloudlog-dashboard-v0` | Version de départ, non optimisée (image de base complète) | 2,29 Go | 568 Mo | n/a |
| `cloudlog-dashboard-v1` | Base `python:3.12-slim`, une seule étape (`Dockerfile.slim`) | 868 Mo | 200 Mo | environ −62 % |
| `cloudlog-dashboard-v2` | `python:3.12-slim`, multi-stage, utilisateur non-root (`Dockerfile`) | 855 Mo | 196 Mo | environ −63 % |

<!-- À VÉRIFIER avant le rendu : confirmer que v0 correspond bien à une image basée sur python:3.12 complète (non slim). Si ce n'est pas le cas, corriger la description de la ligne v0. -->

**Lecture des résultats :**

- Le gain décisif vient du **passage à une image de base `slim`** : on passe de 2,29 Go à 868 Mo.
- Le **multi-stage** n'apporte ici qu'environ 13 Mo supplémentaires. C'est cohérent : les dépendances du dashboard (Streamlit, pandas et leurs dépendances numériques) dominent la taille, et `psycopg2-binary` est fourni précompilé, donc l'étape de build n'embarque aucun compilateur à écarter.
- Le multi-stage reste justifié pour la propreté (aucun résidu de build dans l'image finale) et il est appliqué de manière homogène aux quatre services, avec en plus l'exécution en **non-root** (v2).
- « Taille sur disque » est l'espace occupé localement par l'image ; « taille du contenu » est la taille compressée des couches (ce qui est transféré vers un registre).

> 📸 **Capture à insérer** : `docker images` pour les images `cloudlog-api`, `cloudlog-worker` et `cloudlog-generator` (`docs/images/docker-images-services.png`).

### 5.4 Construire et tester une image isolément

```powershell
# API
docker build -t cloudlog-api:dev ./api

# Worker (contexte = racine du dépôt)
docker build -t cloudlog-worker:dev -f workers/Dockerfile .

# Dashboard : version multi-stage (retenue) et version simple (comparaison)
docker build -t cloudlog-dashboard:dev ./dashbord
docker build -t cloudlog-dashboard-v1 -f dashbord/Dockerfile.slim ./dashbord

# Générateur
docker build -t cloudlog-generator:dev ./generator

# Comparer les tailles
docker images
```

---

## 6. Orchestration locale avec Docker Compose

Cette section couvre le critère **Composition et orchestration locale**. Le fichier `docker-compose.yml` démarre l'ensemble de la chaîne avec une seule commande.

### 6.1 Contenu du fichier Compose

| Élément | Valeur |
|---|---|
| Services | `redis`, `postgres`, `api`, `worker`, `dashboard`, `generator` |
| Réseau | `cloudlog-network` (bridge) partagé par tous les services |
| Volume | `postgres-data` (volume nommé, données PostgreSQL) |
| Fichier de configuration | `.env` à la racine (variables `${...}` substituées par Compose) |

### 6.2 Fonctionnalités utilisées

| Fonctionnalité | Où | Intérêt |
|---|---|---|
| **Healthchecks** | `redis` (`redis-cli ping`), `postgres` (`pg_isready`), `api` (appel de `/ready`) | Un service n'est déclaré « healthy » que lorsqu'il répond réellement |
| **`depends_on` avec `condition: service_healthy`** | `api` attend `redis` ; `worker` attend `redis` et `postgres` ; `dashboard` attend `postgres` ; `generator` attend `api` | Ordre de démarrage fiable, sans erreurs de connexion au lancement |
| **Politique de redémarrage** | `restart: unless-stopped` (worker, dashboard) ; `restart: "no"` (générateur) | Les services de fond redémarrent après un incident, le générateur s'exécute une fois |
| **Profils** | `generator` dans le profil `tools` | Le générateur n'est lancé qu'à la demande, pas par `up` |
| **Initialisation de la base** | `./Database/init.sql` monté en lecture seule dans `/docker-entrypoint-initdb.d/` | La table `logs` est créée automatiquement au premier démarrage |
| **Résolution DNS interne** | Les services se joignent par leur nom (`redis`, `postgres`, `api`) | Aucune adresse IP codée en dur |

### 6.3 Variables d'environnement (`.env`)

| Variable | Rôle | Valeur dans Compose |
|---|---|---|
| `DB_HOST` | Hôte PostgreSQL | `postgres` (nom du service, jamais `localhost`) |
| `DB_PORT` | Port PostgreSQL | `5432` |
| `DB_NAME` | Nom de la base | `cloudlog` |
| `DB_USER` | Utilisateur | `clouduser` |
| `DB_PASSWORD` | Mot de passe de la base | **à définir** (aucune valeur par défaut côté worker) |
| `REDIS_HOST` | Hôte Redis | `redis` |
| `REDIS_PORT` | Port Redis | `6379` |
| `REDIS_QUEUE` | Nom de la file | `cloudlog:incoming` |
| `API_URL` | Adresse de l'API vue depuis le générateur | `http://api:8000` |
| `WORKER_LOG_EVERY` | Un bilan de progression toutes les N entrées traitées | `1000` par défaut |

### 6.4 Démarrage

Prérequis : Docker Desktop lancé, et aucun programme sur les ports **5432**, **8000** et **8501**.

```powershell
docker compose up --build -d
docker compose ps
```

Résultat attendu : tous les services sont `Up`, et `redis`, `postgres`, `api` sont `healthy`.

> 📸 **Capture à insérer** : sortie de `docker compose ps` (`docs/images/compose-ps.png`).

| Adresse | Contenu |
|---|---|
| http://localhost:8000/docs | Documentation interactive de l'API (Swagger) |
| http://localhost:8501 | Dashboard |

### 6.5 Envoyer des logs et vérifier la chaîne

```powershell
# Envoie 1000 logs, puis le conteneur s'arrête
docker compose --profile tools run --build --rm generator

# Bilan du worker (affiché environ 5 secondes après que la file est vide)
docker compose logs worker --tail 5

# Logs encore en attente dans Redis
docker compose exec redis redis-cli LLEN cloudlog:incoming

# Logs enregistrés en base
docker compose exec postgres psql -U clouduser -d cloudlog -c "SELECT COUNT(*) FROM logs;"
```

`COUNT(*)` doit augmenter du nombre de logs envoyés, moins les éventuels rejets et doublons (le bilan du worker les détaille).

> 📸 **Capture à insérer** : exécution du générateur, bilan du worker et `COUNT(*)` (`docs/images/compose-flux.png`).
> 📸 **Capture à insérer** : dashboard alimenté (`docs/images/dashboard.png`).

### 6.6 Arrêt

| Commande | Effet |
|---|---|
| `docker compose stop` | Arrête les conteneurs, conserve tout |
| `docker compose down` | Supprime conteneurs et réseau, **conserve les données** (volume) |
| `docker compose down -v` | Supprime aussi le volume : **les données sont perdues** |

`Database/init.sql` ne s'exécute qu'au premier démarrage, quand le volume est vide. Après une modification du schéma : `docker compose down -v`.

---

## 7. Déploiement Kubernetes : Minikube et Docker Desktop

CloudLog peut être exécuté sur un cluster Kubernetes local Minikube ou sur le cluster Kubernetes intégré à Docker Desktop. Les deux clusters sont indépendants : les ressources, les Secrets et les données PostgreSQL ne sont pas partagés automatiquement.

### 7.1 Architecture Kubernetes

Les manifests du dossier `k8s/` créent les ressources suivantes dans le namespace `cloudlog` :

| Ressource | Type Kubernetes | Nom | Rôle |
|---|---|---|---|
| Namespace | Namespace | `cloudlog` | Isoler les ressources CloudLog |
| PostgreSQL | StatefulSet | `postgres` | Stockage relationnel |
| Stockage PostgreSQL | PersistentVolumeClaim | `postgres-pvc` | Volume persistant de 2 Gi |
| PostgreSQL | Service ClusterIP | `postgres` | DNS interne sur le port 5432 |
| Redis | Deployment + Service | `redis` | File d'attente, port 6379 |
| API | Deployment + Service | `api` | API FastAPI, port 8000 |
| Worker | Deployment | `worker` | Consommation Redis et insertion SQL |
| Dashboard | Deployment + Service | `dashboard` | Streamlit, port 8501 |
| Generator | Job | `generator` | Envoi ponctuel d'un lot de logs |
| Identifiants DB | Secret | `postgres-secret` | Configuration PostgreSQL |

Architecture du flux :

```text
Generator Job
     |
     | HTTP POST
     v
API Service (api:8000)
     |
     | LPUSH
     v
Redis Service (redis:6379)
     |
     | BRPOP
     v
Worker Deployment
     |
     | INSERT
     v
PostgreSQL StatefulSet (postgres:5432)
     |
     | SELECT
     v
Dashboard Service (dashboard:8501)
```

### 7.2 Manifests Kubernetes

Le dossier `k8s/` contient les fichiers suivants :

```text
k8s/
├── namespace.yaml
├── postgres-pvc.yaml
├── postgres-service.yaml
├── postgres-statefulset.yaml
├── redis-deployment.yaml
├── redis-service.yaml
├── api-deployment.yaml
├── worker-deployment.yaml
├── dashboard-deployment.yaml
└── generator-job.yaml
```

- `namespace.yaml` : crée le namespace `cloudlog`.
- `postgres-pvc.yaml` : demande un volume de 2 Gi en mode `ReadWriteOnce`, avec la StorageClass `standard`.
- `postgres-statefulset.yaml` : démarre PostgreSQL 16, utilise le PVC et lit les identifiants depuis le Secret.
- `postgres-service.yaml` : fournit le nom DNS interne `postgres`.
- `redis-deployment.yaml` et `redis-service.yaml` : déploient Redis 7 et son accès interne.
- `api-deployment.yaml` : déploie l'API et son Service; les probes utilisent `/health` et `/ready`.
- `worker-deployment.yaml` : déploie le consommateur Redis et utilise les identifiants DB du Secret.
- `dashboard-deployment.yaml` : déploie Streamlit et son Service.
- `generator-job.yaml` : exécute le générateur une fois. Un Job en état `Completed` a terminé normalement.

Les images applicatives sont référencées localement avec le tag `:dev` et `imagePullPolicy: IfNotPresent` :

- `cloudlog-api:dev`
- `cloudlog-worker:dev`
- `cloudlog-dashboard:dev`
- `cloudlog-generator:dev`

Les images de dépendances sont `postgres:16-alpine` et `redis:7-alpine`.

### 7.3 Prérequis

- Docker Desktop installé et démarré.
- Kubernetes activé dans Docker Desktop **ou** Minikube installé.
- `kubectl` installé et disponible dans PowerShell.
- Les images CloudLog construites localement.
- Une StorageClass compatible nommée `standard` pour le PVC PostgreSQL (présente dans la configuration Docker Desktop utilisée pour ce projet).

Vérifier les outils :

```powershell
docker --version
kubectl version --client
kubectl config get-contexts
docker images
```

> Les commandes ci-dessous sont prévues pour Windows PowerShell et doivent être exécutées depuis la racine du dépôt. Les commandes `kubectl` peuvent être préfixées avec `--context=docker-desktop` ou `--context=minikube` pour cibler explicitement le cluster.

### 7.4 Construire les images applicatives

Depuis la racine du dépôt :

```powershell
docker build -t cloudlog-api:dev ./api
docker build -t cloudlog-worker:dev -f workers/Dockerfile .
docker build -t cloudlog-dashboard:dev ./dashbord
docker build -t cloudlog-generator:dev ./generator
```

Vérifier que les quatre images existent :

```powershell
docker images
```

Si une image Worker existe uniquement avec le tag `latest`, il est possible de créer le tag attendu par les manifests :

```powershell
docker tag cloudlog-worker:latest cloudlog-worker:dev
```

**Docker Desktop Kubernetes :** le runtime Kubernetes intégré peut utiliser les images locales Docker Desktop. Les manifests ont `imagePullPolicy: IfNotPresent`; vérifier que chaque image `:dev` apparaît bien dans `docker images`.

**Minikube :** charger les images dans le cluster Minikube :

```powershell
minikube image load cloudlog-api:dev
minikube image load cloudlog-worker:dev
minikube image load cloudlog-dashboard:dev
minikube image load cloudlog-generator:dev
```

### 7.5 Choisir le cluster Kubernetes

Pour Docker Desktop, activer Kubernetes depuis **Docker Desktop > Settings > Kubernetes** si ce n'est pas déjà fait. Vérifier le contexte :

```powershell
kubectl config get-contexts
kubectl config use-context docker-desktop
kubectl get nodes
```

Pour Minikube :

```powershell
minikube start --driver=docker
kubectl config use-context minikube
minikube status
kubectl get nodes
```

Vérifier systématiquement le contexte avant un déploiement :

```powershell
kubectl config current-context
```

> Docker Desktop et Minikube sont deux clusters distincts. Changer de contexte ne copie pas les ressources ou les données d'un cluster à l'autre.

### 7.6 Créer le namespace

```powershell
kubectl --context=docker-desktop apply -f .\k8s\namespace.yaml
kubectl --context=docker-desktop get namespaces
```

Toutes les ressources applicatives sont regroupées dans le namespace `cloudlog`.

### 7.7 Créer le Secret PostgreSQL

Les manifests attendent un Secret nommé `postgres-secret` avec exactement trois clés :

- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`

Créer le Secret dans le cluster sélectionné (exemple avec Docker Desktop) :

```powershell
kubectl --context=docker-desktop create secret generic postgres-secret -n cloudlog `
  --from-literal=POSTGRES_DB=cloudlog `
  --from-literal=POSTGRES_USER=cloudlog `
  --from-literal=POSTGRES_PASSWORD="REPLACE_WITH_YOUR_PASSWORD"
```

Remplacer `REPLACE_WITH_YOUR_PASSWORD` par un mot de passe local avant l'exécution. Ne pas publier ce mot de passe, ne pas committer un fichier Secret contenant les valeurs réelles et ne pas partager la sortie de commandes qui afficheraient les données du Secret.

Pour Minikube, utiliser la même commande en remplaçant le contexte par `minikube` (ou omettre `--context` après avoir sélectionné ce contexte).

Vérifier uniquement le nom et le nombre de clés, sans afficher les valeurs :

```powershell
kubectl --context=docker-desktop get secret postgres-secret -n cloudlog
```

Le Secret doit être créé dans chaque cluster utilisé : les Secrets ne sont pas synchronisés entre Docker Desktop et Minikube.

### 7.8 Déployer PostgreSQL et son stockage

Créer le PVC, le Service puis le StatefulSet :

```powershell
kubectl --context=docker-desktop apply -f .\k8s\postgres-pvc.yaml
kubectl --context=docker-desktop apply -f .\k8s\postgres-service.yaml
kubectl --context=docker-desktop apply -f .\k8s\postgres-statefulset.yaml
```

Attendre que le PVC soit lié et que PostgreSQL soit prêt :

```powershell
kubectl --context=docker-desktop get pvc -n cloudlog
kubectl --context=docker-desktop wait --for=condition=ready pod/postgres-0 -n cloudlog --timeout=180s
kubectl --context=docker-desktop get pods -n cloudlog
```

Le PVC attendu est `postgres-pvc`, d'une capacité de 2 Gi et en état `Bound`.

Pour Minikube, refaire ces commandes avec `--context=minikube`.

### 7.9 Initialiser le schéma PostgreSQL

**Important :** le StatefulSet Kubernetes ne monte pas automatiquement `Database/init.sql` dans `/docker-entrypoint-initdb.d`. Sur un volume PostgreSQL neuf, il faut donc créer la table avant de démarrer le traitement de logs.

Depuis PowerShell, à la racine du dépôt, appliquer le script SQL :

```powershell
Get-Content .\Database\init.sql | kubectl --context=docker-desktop exec -i -n cloudlog postgres-0 -- psql -U cloudlog -d cloudlog
```

Le résultat doit afficher des confirmations telles que `CREATE TABLE` et `CREATE INDEX`.

Vérifier le schéma en ouvrant le client PostgreSQL :

```powershell
kubectl --context=docker-desktop exec -it postgres-0 -n cloudlog -- psql -U cloudlog -d cloudlog
```

Dans l'invite PostgreSQL `cloudlog=#`, exécuter :

```sql
\dt
\d logs
\q
```

La commande `\dt` doit afficher la table `public.logs`. La commande `\q` quitte psql et ramène à PowerShell.

> Cette initialisation est à effectuer une seule fois par base neuve. Le script utilise `CREATE TABLE IF NOT EXISTS`, ce qui permet de le réappliquer sans recréer une table déjà existante.

### 7.10 Déployer Redis, l'API, le Worker et le Dashboard

Déployer Redis et son Service :

```powershell
kubectl --context=docker-desktop apply -f .\k8s\redis-deployment.yaml
kubectl --context=docker-desktop apply -f .\k8s\redis-service.yaml
```

Déployer l'API, le Worker et le Dashboard :

```powershell
kubectl --context=docker-desktop apply -f .\k8s\api-deployment.yaml
kubectl --context=docker-desktop apply -f .\k8s\worker-deployment.yaml
kubectl --context=docker-desktop apply -f .\k8s\dashboard-deployment.yaml
```

Attendre les Deployments :

```powershell
kubectl --context=docker-desktop rollout status deployment/redis -n cloudlog
kubectl --context=docker-desktop rollout status deployment/api -n cloudlog
kubectl --context=docker-desktop rollout status deployment/worker -n cloudlog
kubectl --context=docker-desktop rollout status deployment/dashboard -n cloudlog
```

Ces commandes utilisent le DNS Kubernetes des Services : `redis` sur le port 6379 et `postgres` sur le port 5432. Les identifiants PostgreSQL sont lus par les Pods depuis `postgres-secret`.

Pour déployer sur Minikube, remplacer le contexte `docker-desktop` par `minikube` dans les commandes, après avoir créé le Secret dans ce cluster.

### 7.11 Exécuter le Generator

Lorsque l'API et Redis sont prêts, lancer le Job :

```powershell
kubectl --context=docker-desktop apply -f .\k8s\generator-job.yaml
kubectl --context=docker-desktop get jobs -n cloudlog
kubectl --context=docker-desktop get pods -n cloudlog
```

Un Job terminé apparaît avec le statut `Completed`. C'est le résultat attendu pour le Generator, qui envoie un lot puis s'arrête.

Pour exécuter à nouveau le Job portant le même nom, supprimer l'ancien Job puis le recréer :

```powershell
kubectl --context=docker-desktop delete job generator -n cloudlog
kubectl --context=docker-desktop apply -f .\k8s\generator-job.yaml
```

### 7.12 Vérifier les ressources

```powershell
kubectl --context=docker-desktop get all -n cloudlog
kubectl --context=docker-desktop get pods -n cloudlog
kubectl --context=docker-desktop get services -n cloudlog
kubectl --context=docker-desktop get pvc -n cloudlog
kubectl --context=docker-desktop get jobs -n cloudlog
```

État attendu après le déploiement :

- API : Pod `Running`.
- Dashboard : Pod `Running`.
- PostgreSQL : Pod `postgres-0` `Running`, PVC `Bound`.
- Redis : Pod `Running`.
- Worker : Pod `Running`.
- Generator : Job et Pod `Completed` après son exécution.

Le compteur `RESTARTS` du Worker doit être surveillé. Pour afficher ses logs actuels :

```powershell
kubectl --context=docker-desktop logs deployment/worker -n cloudlog
```

Pour afficher les logs de l'exécution précédente d'un conteneur qui a redémarré :

```powershell
kubectl --context=docker-desktop logs deployment/worker -n cloudlog --previous
```

### 7.13 Accéder au Dashboard et à l'API

Le Service Dashboard est de type `ClusterIP`. Pour l'ouvrir depuis le poste local, lancer :

```powershell
kubectl --context=docker-desktop port-forward -n cloudlog svc/dashboard 8502:8501
```

Laisser cette fenêtre PowerShell ouverte, puis visiter :

- Dashboard : [http://localhost:8502](http://localhost:8502)
- API Swagger : [http://localhost:8000/docs](http://localhost:8000/docs), après avoir lancé dans une autre fenêtre :

```powershell
kubectl --context=docker-desktop port-forward -n cloudlog svc/api 8000:8000
```

Arrêter le port-forward avec `Ctrl+C`.

Pour Minikube, remplacer `--context=docker-desktop` par `--context=minikube`.

### 7.14 Vérifier les logs et les données

Logs de l'API :

```powershell
kubectl --context=docker-desktop logs deployment/api -n cloudlog
```

Logs du Worker :

```powershell
kubectl --context=docker-desktop logs deployment/worker -n cloudlog
```

Logs du Dashboard :

```powershell
kubectl --context=docker-desktop logs deployment/dashboard -n cloudlog
```

Logs PostgreSQL :

```powershell
kubectl --context=docker-desktop logs statefulset/postgres -n cloudlog
```

Compter les événements enregistrés dans PostgreSQL :

```powershell
kubectl --context=docker-desktop exec -it postgres-0 -n cloudlog -- psql -U cloudlog -d cloudlog -c "SELECT COUNT(*) FROM logs;"
```

Consulter le nombre d'éléments en attente dans Redis :

```powershell
kubectl --context=docker-desktop exec -it deployment/redis -n cloudlog -- redis-cli LLEN cloudlog:incoming
```

### 7.15 Mise à jour des images et redémarrage

Après reconstruction d'une image locale, le Deployment peut être redémarré pour recréer le Pod :

```powershell
docker build -t cloudlog-api:dev ./api
kubectl --context=docker-desktop rollout restart deployment/api -n cloudlog
kubectl --context=docker-desktop rollout status deployment/api -n cloudlog
```

Répéter en adaptant le nom du Deployment pour le Worker ou le Dashboard. Comme les manifests utilisent `IfNotPresent`, vérifier que l'image locale porte le tag utilisé par le manifeste.

### 7.16 Résilience et persistance

Kubernetes recrée les Pods gérés par les Deployments lorsqu'ils sont supprimés. Exemple de test sur l'API :

```powershell
kubectl --context=docker-desktop delete pod -n cloudlog -l app=api
kubectl --context=docker-desktop get pods -n cloudlog -w
```

Le Pod API doit être recréé par son Deployment.

PostgreSQL utilise le PVC `postgres-pvc`. La suppression du Pod `postgres-0` ne signifie pas la suppression du PVC. **Ne pas supprimer le PVC** lors d'un test de redémarrage si les données doivent être conservées.

### 7.17 Utiliser Docker Desktop et Minikube comme clusters distincts

Pour voir les ressources Docker Desktop dans Docker Desktop Kubernetes, sélectionner le namespace `cloudlog` dans l'interface Docker Desktop. Le namespace `default` ne contient pas les ressources de ce projet.

Lister les contextes :

```powershell
kubectl config get-contexts
```

Sélectionner Docker Desktop :

```powershell
kubectl config use-context docker-desktop
kubectl get pods -n cloudlog
```

Sélectionner Minikube :

```powershell
kubectl config use-context minikube
kubectl get pods -n cloudlog
```

Les deux clusters possèdent des namespaces, Secrets, Pods, Services et volumes indépendants. Le fait de copier un Secret ne transfère pas la base de données. Pour migrer les données PostgreSQL, effectuer séparément un export/import avec `pg_dump` et `pg_restore` (procédure de sauvegarde à prévoir avant toute migration).

### 7.18 Dépannage Kubernetes

| Symptôme | Cause probable | Vérification ou correction |
|---|---|---|
| Docker Desktop affiche `No pods` | L'interface affiche le namespace `default` | Sélectionner le namespace `cloudlog` |
| `ImagePullBackOff` ou `ErrImagePull` | Image locale absente ou tag incorrect | Vérifier `docker images` et le tag `:dev`; charger les images dans Minikube si nécessaire |
| Pod PostgreSQL bloqué | Secret absent, PVC non lié ou stockage indisponible | `kubectl describe pod postgres-0 -n cloudlog` et `kubectl get pvc -n cloudlog` |
| API/Worker ne se connecte pas à Redis | Service Redis absent ou mauvais nom DNS | Vérifier `kubectl get svc redis -n cloudlog` et appliquer `k8s/redis-service.yaml` |
| Dashboard affiche `relation "logs" does not exist` | Schéma SQL non initialisé dans la base Kubernetes | Appliquer `Database/init.sql` avec la commande de la section 7.9 |
| Worker redémarre avec `UndefinedTable` | Le Worker a démarré avant la création de la table | Initialiser le schéma puis redémarrer le Worker |
| Dashboard inaccessible depuis localhost | Port-forward non lancé ou terminé | Relancer `kubectl port-forward -n cloudlog svc/dashboard 8502:8501` |
| Generator est `Completed` | Le Job a terminé normalement | Ce n'est pas une erreur |
| Commande exécutée sur le mauvais cluster | Contexte kubectl incorrect | Vérifier `kubectl config current-context` et utiliser `--context` |

Pour diagnostiquer un Pod :

```powershell
kubectl --context=docker-desktop describe pod <pod-name> -n cloudlog
kubectl --context=docker-desktop get events -n cloudlog --sort-by=.lastTimestamp
kubectl --context=docker-desktop get pods -n cloudlog
```

### 7.19 Nettoyage des ressources

Pour supprimer les ressources applicatives du namespace sans supprimer le namespace lui-même :

```powershell
kubectl --context=docker-desktop delete -f .\k8s\generator-job.yaml
kubectl --context=docker-desktop delete -f .\k8s\dashboard-deployment.yaml
kubectl --context=docker-desktop delete -f .\k8s\worker-deployment.yaml
kubectl --context=docker-desktop delete -f .\k8s\api-deployment.yaml
kubectl --context=docker-desktop delete -f .\k8s\redis-service.yaml
kubectl --context=docker-desktop delete -f .\k8s\redis-deployment.yaml
kubectl --context=docker-desktop delete -f .\k8s\postgres-statefulset.yaml
kubectl --context=docker-desktop delete -f .\k8s\postgres-service.yaml
```

Le PVC et le Secret ne sont volontairement pas supprimés par ces commandes. Pour conserver les données PostgreSQL, garder le PVC. Ne supprimer le PVC qu'après sauvegarde et seulement si la perte de toutes les données est voulue.

---

## 8. Volumes, données persistantes et réseau

Cette section couvre le critère **Gestion des volumes, données persistantes et réseau inter-conteneurs**.

### 8.1 Persistance

| Donnée | Docker Compose | Kubernetes | Survit à la suppression du conteneur / pod |
|---|---|---|:---:|
| PostgreSQL | Volume nommé `postgres-data` monté dans `/var/lib/postgresql/data` | PVC `postgres-pvc` (2 Gi, `ReadWriteOnce`, classe `standard`) monté au même chemin | oui |
| Schéma SQL | `Database/init.sql` monté en lecture seule et exécuté à la première initialisation du volume vide | Appliqué manuellement dans Kubernetes (section [7.9](#79-initialiser-le-schéma-postgresql)) | n/a |
| File Redis | Aucun volume | Option `--appendonly yes`, **sans volume** | non (voir [limites](#14-limites-connues-et-pistes-damélioration)) |

Démonstration de la persistance avec Compose :

```powershell
docker compose down          # supprime les conteneurs
docker compose up -d         # relance
docker compose exec postgres psql -U clouduser -d cloudlog -c "SELECT COUNT(*) FROM logs;"   # inchangé
docker compose down -v       # supprime aussi le volume : la table repart vide
```

### 8.2 Réseau

| Aspect | Docker Compose | Kubernetes |
|---|---|---|
| Isolation | Réseau bridge dédié `cloudlog-network` | Namespace `cloudlog` |
| Résolution de noms | DNS Docker : `redis`, `postgres`, `api` | CoreDNS : Services `redis`, `postgres`, `api` (noms courts dans le namespace) |
| Exposition vers le poste | `ports:` (`8000`, `8501`, `5432`) | Aucune par défaut (ClusterIP) ; `kubectl port-forward` à la demande |
| Équilibrage | Aucun (une instance par service) | Le Service répartit le trafic entre les pods prêts |

Seuls l'API et le dashboard sont destinés à être accessibles depuis l'extérieur. Redis et le worker ne sont jamais publiés.

### 8.3 Configuration et secrets

| Élément | Compose | Kubernetes |
|---|---|---|
| Paramètres non sensibles (hôtes, ports, nom de file) | Fichier `.env` | Champs `env` des manifests |
| Identifiants de base de données | `.env` | **Secret** `postgres-secret` référencé par `secretKeyRef` (postgres, worker, dashboard) |

---

## 9. Fonctionnement détaillé des composants

### 9.1 API (FastAPI)

| Méthode | Chemin | Résultat |
|---|---|---|
| `GET` | `/` | Nom et version du service |
| `GET` | `/health` | Liveness : le processus répond |
| `GET` | `/ready` | Readiness : `200` si Redis répond au `PING`, sinon `503` |
| `POST` | `/logs` | Valide et met un événement en file ; `202` avec `event_id` |
| `POST` | `/logs/bulk` | Valide et met en file 1 à 1000 événements dans une **transaction** Redis ; `202` |
| `GET` | `/queue/status` | Nombre de logs en attente dans Redis |

Contrat d'un événement (voir `Database/log_format.json`) :

| Champ | Type | Contrainte |
|---|---|---|
| `event_id` | UUID | obligatoire, unique |
| `timestamp` | date ISO 8601 | **avec fuseau horaire**, converti en UTC |
| `application` | texte | 2 à 100 caractères, espaces superflus retirés |
| `level` | énumération | `INFO`, `WARNING` ou `ERROR` |
| `message` | texte | 1 à 2000 caractères, non vide |
| `response_time` | entier | 0 à 600 000 ms |
| `status_code` | entier | 100 à 599 |

Codes de réponse : `202` accepté, `422` payload invalide, `503` Redis indisponible (jamais de faux succès).

Documentation complémentaire : `api/README.md`.

### 9.2 Base de données (PostgreSQL)

```sql
CREATE TABLE IF NOT EXISTS logs (
    id            BIGSERIAL PRIMARY KEY,
    event_id      UUID NOT NULL UNIQUE,
    timestamp     TIMESTAMPTZ NOT NULL,
    application   VARCHAR(100) NOT NULL,
    level         VARCHAR(10) NOT NULL CHECK (level IN ('INFO','WARNING','ERROR')),
    message       TEXT NOT NULL,
    response_time INTEGER NOT NULL CHECK (response_time >= 0),
    status_code   INTEGER NOT NULL CHECK (status_code BETWEEN 100 AND 599),
    is_anomaly    BOOLEAN NOT NULL DEFAULT FALSE
);
CREATE INDEX IF NOT EXISTS idx_logs_timestamp ON logs (timestamp);
```

La contrainte `UNIQUE` sur `event_id` garantit l'**idempotence** : renvoyer deux fois le même événement ne crée pas de doublon.

### 9.3 Worker

Boucle principale (`workers/redis_consumer.py`) :

1. Se connecte à Redis, puis à PostgreSQL (jusqu'à 10 tentatives espacées de 3 s : tolère un démarrage dans le désordre).
2. `BRPOP` sur la file (attente de 5 s maximum).
3. Décode le JSON, calcule `is_anomaly`, puis insère avec `ON CONFLICT (event_id) DO NOTHING`.
4. Classe le résultat : `inserted`, `duplicate` ou `rejected`, et affiche un bilan (logs lus, enregistrés, doublons, rejetés, durée, débit).

**Règles de détection d'anomalies** (`workers/worker.py`) : un log est une anomalie si au moins une condition est vraie.

| Règle | Condition |
|---|---|
| Temps de réponse trop élevé | `response_time > 2000` ms |
| Erreur serveur | `status_code >= 500` |
| Niveau critique | `level == "ERROR"` |

**Gestion des pannes :**

| Situation | Comportement |
|---|---|
| JSON invalide ou champ manquant | Log ignoré, compté comme `rejected` |
| Donnée refusée par la base (contrainte) | Log ignoré, compté comme `rejected` |
| Base indisponible | Le log est **remis dans la file** (`RPUSH`), la connexion est recréée, pause de 2 s |

### 9.4 Dashboard (Streamlit)

| Zone | Contenu |
|---|---|
| Filtres (barre latérale) | Application, niveau, période (7 derniers jours par défaut), « anomalies seulement » |
| Indicateurs | Logs traités, erreurs, anomalies, temps de réponse moyen |
| Graphiques | Répartition par niveau, erreurs par application, erreurs par minute, répartition des codes HTTP |
| Alertes | 50 dernières anomalies, avec gravité `High` (code ≥ 500 ou temps > 2000 ms) ou `Medium` |

Les requêtes sont paramétrées (pas de concaténation de valeurs utilisateur) et mises en cache 10 secondes. Les requêtes de référence, avec leurs résultats d'exemple, sont dans `Database/mainreq.sql`.

> 📸 **Capture à insérer** : dashboard complet avec filtres et alertes (`docs/images/dashboard.png`).

### 9.5 Générateur

| Script | Rôle |
|---|---|
| `generator.py` | Envoie 1000 logs fictifs (applications `Banking`, `Ecommerce`, `CloudStorage`) à `API_URL/logs` |
| `performance_test.py` | Envoie 100 000 logs en série et affiche la durée totale (test de charge simple) |

### 9.6 Données fictives (développement du dashboard)

`Database/fakedata.sql` insère 5000 lignes réparties de façon réaliste (70 % `INFO`, 20 % `WARNING`, 10 % `ERROR`) pour développer le dashboard indépendamment du reste de la chaîne. Elles ne sont plus nécessaires depuis que le worker écrit en base ; le détail de cette démarche est dans `Database/READMEdashbord.md`.

---

## 10. Tests et validation

### 10.1 Tests automatisés de l'API

```powershell
pip install -r api/requirements.txt
python -m pytest api/tests -q
```

Les tests utilisent un client Redis simulé : aucun serveur Redis n'est requis. Résultat : **14 tests réussis**.

> 📸 **Capture à insérer** : sortie de `pytest` (`docs/images/pytest.png`).

### 10.2 Validation de bout en bout

| # | Vérification | Commande | Résultat attendu |
|---|---|---|---|
| 1 | Services démarrés | `docker compose ps` | Tous `Up`, 3 `healthy` |
| 2 | API prête | `curl http://localhost:8000/ready` | `{"status":"ready","redis":"connected"}` |
| 3 | Envoi de logs | `docker compose --profile tools run --rm generator` | 1000 envois réussis |
| 4 | File vidée | `docker compose exec redis redis-cli LLEN cloudlog:incoming` | `0` après quelques secondes |
| 5 | Données stockées | `SELECT COUNT(*) FROM logs;` | Augmente du nombre de logs envoyés |
| 6 | Idempotence | Renvoyer un événement avec le même `event_id` | Aucune ligne ajoutée (doublon compté) |
| 7 | Affichage | http://localhost:8501 | Indicateurs et graphiques non vides |
| 8 | Persistance | `down` puis `up` | Les données sont conservées |

### 10.3 Test de charge

```powershell
docker compose --profile tools run --rm generator python performance_test.py
```

Le script affiche le temps total d'envoi. Le bilan du worker (`docker compose logs worker`) indique le débit de traitement (logs par seconde).

---

## 11. Reproductibilité

### 11.1 Prérequis

| Outil | Usage |
|---|---|
| Docker Desktop (Compose v2 inclus) | Parties Docker et Compose |
| `kubectl` et Minikube (optionnel si Docker Desktop Kubernetes est utilisé) | Partie Kubernetes |
| Git | Récupération du dépôt |
| Python 3.12 (facultatif) | Uniquement pour lancer les tests ou l'API hors Docker |

### 11.2 Du dépôt à l'application, pas à pas

```powershell
# 1. Récupérer le projet
git clone <url-du-dépôt> cloudlog
cd cloudlog

# 2. Créer le fichier .env à la racine (voir section 6.3 pour les variables)
#    DB_NAME=cloudlog, DB_USER=clouduser, DB_PASSWORD=<choisir>, DB_HOST=postgres, DB_PORT=5432,
#    REDIS_HOST=redis, REDIS_PORT=6379, REDIS_QUEUE=cloudlog:incoming, API_URL=http://api:8000

# 3. Démarrer
docker compose up --build -d

# 4. Envoyer des logs
docker compose --profile tools run --build --rm generator

# 5. Ouvrir http://localhost:8501
```

Pour Kubernetes, suivre la [section 7](#7-déploiement-kubernetes-minikube-et-docker-desktop), en choisissant le cluster à la section 7.5.

### 11.3 Points d'attention

- Le mot de passe (`DB_PASSWORD`) doit être **identique** dans `.env` (Compose) ; pour Kubernetes il est fourni via le Secret.
- Après toute modification d'un Dockerfile ou du code d'un service, reconstruire l'image. Avec Docker Desktop Kubernetes, vérifier que le tag local correspond au manifest puis redémarrer le Deployment. Avec Minikube, charger aussi l'image dans le cluster avec `minikube image load`, puis redémarrer le Deployment.
- Les dépendances Python ne sont pas épinglées : deux builds à des dates différentes peuvent installer des versions différentes (voir limites).

---

## 12. Sécurité et bonnes pratiques

| Pratique | Mise en œuvre |
|---|---|
| Moindre privilège | Tous les conteneurs applicatifs s'exécutent avec l'utilisateur `appuser` (UID 10001), pas en root |
| Aucun secret dans les images | `.env` exclu des images par `.dockerignore` ; copie sélective des fichiers |
| Secrets Kubernetes | Identifiants PostgreSQL dans un `Secret`, référencés par `secretKeyRef` ; fichiers `k8s/*secret*.yaml` ignorés par Git |
| Mot de passe obligatoire | Le worker refuse de démarrer sans `DB_PASSWORD` (aucune valeur par défaut) |
| Validation des entrées | Schéma Pydantic strict côté API (types, bornes, fuseau horaire obligatoire) |
| Requêtes SQL paramétrées | Dashboard et worker n'interpolent jamais de valeur utilisateur dans le SQL |
| Surface d'exposition réduite | Redis et le worker ne sont pas publiés ; en Kubernetes, tous les Services sont internes |
| Pas de faux succès | L'API ne répond `202` qu'après acceptation par Redis |

**À faire avant toute publication du dépôt :** le fichier `.env` ne doit pas être versionné (ajouter `.env` à `.gitignore`) et le mot de passe qu'il contient doit être considéré comme exposé s'il a déjà été poussé.

---

## 13. Scénario de démonstration

Déroulé conseillé pour la démonstration (environ 10 minutes). Pour la partie Kubernetes, utiliser Docker Desktop Kubernetes ou Minikube ; les deux contextes sont indépendants.

| Étape | Action | Ce que l'on montre |
|---|---|---|
| 1 | `docker images` | Les images, la comparaison v0 / v1 / v2 et l'effet de l'optimisation |
| 2 | `docker compose up --build -d` puis `docker compose ps` | Les 5 services de fond et leurs états `healthy` |
| 3 | Ouvrir http://localhost:8000/docs | L'API et sa validation (envoyer un log invalide : `422`) |
| 4 | Lancer le générateur | La chaîne complète : API, Redis, worker, PostgreSQL |
| 5 | Ouvrir http://localhost:8501 | Le dashboard alimenté en direct, les filtres, les anomalies |
| 6 | `docker compose down` puis `up -d` | La persistance des données (volume) |
| 7 | Sélectionner le contexte `docker-desktop` (ou démarrer Minikube), puis `kubectl get all -n cloudlog` | Le même système sur Kubernetes |
| 8 | `kubectl scale deployment worker --replicas=3` puis lancer le Job | La scalabilité et la répartition de la charge entre workers |
| 9 | `kubectl delete pod postgres-0 -n cloudlog` | L'auto-réparation et la persistance via PVC |

---

## 14. Limites connues et pistes d'amélioration

Ces points sont connus et assumés ; ils indiquent la suite logique du projet.

| Limite | Conséquence | Piste d'amélioration |
|---|---|---|
| La file Redis n'a pas de volume | Les logs en attente sont perdus si Redis est recréé | Monter un volume (PVC) pour les données AOF |
| Le worker retire le log de la file avant l'insertion (`BRPOP`) | Un arrêt brutal entre les deux peut perdre un log (les pannes de base, elles, sont gérées) | Passer à Redis Streams avec accusé de réception (`XACK`), ou `BLMOVE` vers une file de traitement |
| Une seule instance de PostgreSQL | Pas de haute disponibilité de la base | Réplication, ou service de base managé |
| Dépendances Python non épinglées | Builds potentiellement différents dans le temps | Épingler les versions (`pip freeze`) ou utiliser un fichier de verrouillage |
| Pas de `resources.requests/limits` dans les manifests | Pas de garantie de ressources, pas d'autoscaling | Définir les ressources, puis ajouter un `HorizontalPodAutoscaler` |
| Pas de sondes sur worker, dashboard et Redis | Un blocage interne n'est pas détecté par Kubernetes | Ajouter des `livenessProbe` adaptées |
| Services Kubernetes en `ClusterIP` uniquement | Accès via `port-forward` seulement | Ajouter un `Ingress` |
| Schéma SQL appliqué à la main sur Kubernetes | Étape manuelle et oubliable | ConfigMap + Job d'initialisation ou conteneur `initContainer` |
| Port PostgreSQL (5432) publié par Compose | Utile pour le développement, superflu en production | Retirer la publication du port |
| Pas d'authentification sur l'API ni sur le dashboard | Prototype pédagogique | Clé d'API, reverse proxy avec authentification |

---

## 15. Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `port is already allocated` au démarrage | Un autre programme occupe 5432, 8000 ou 8501 | Arrêter l'autre programme ou conteneur (souvent un ancien `pg-test`) |
| `variable is not set` / mot de passe vide | `.env` absent ou incomplet | Créer `.env` à la racine (section 11.2) |
| Le dashboard affiche une erreur de connexion à la base | PostgreSQL pas encore prêt | `docker compose restart dashboard` |
| `COUNT(*)` n'augmente pas après le générateur | Worker non connecté | `docker compose logs worker` |
| `relation "logs" does not exist` | Schéma PostgreSQL absent | Compose : vérifier le volume et l'initialisation SQL. Kubernetes : appliquer `Database/init.sql` comme indiqué à la [section 7.9](#79-initialiser-le-schéma-postgresql), puis redémarrer le Worker et le Dashboard si nécessaire |
| Les logs envoyés sont toujours les mêmes qu'avant | Image du générateur non reconstruite | Utiliser `--build` |
| Pod en `ErrImagePull` ou `ImagePullBackOff` (Kubernetes) | Image ou tag introuvable dans le runtime du cluster | Vérifier `docker images`, le tag `:dev` et `imagePullPolicy`. Pour Minikube, exécuter `minikube image load <image>` ; pour Docker Desktop, vérifier la présence de l'image locale |
| Pod en `CreateContainerConfigError` | Secret `postgres-secret` absent ou clé manquante | Créer/vérifier le Secret selon la [section 7.7](#77-créer-le-secret-postgresql) dans le cluster sélectionné |
| Pod `postgres-0` en `Pending` | PVC non créé ou classe de stockage absente | `kubectl describe pvc postgres-pvc -n cloudlog` |
| `kubectl apply` du Job échoue : « field is immutable » | Le Job existe déjà | `kubectl --context=<contexte> delete job generator -n cloudlog` puis réappliquer le manifest |

---

## 16. Équipe

| Membre | Rôle | Responsabilité |
|---|---|---|
| Emna | Personne 3 | Développement du Dashboard Streamlit, préparation de la base de test et des données fictives, configuration de Docker Compose et Dockerfile du Dashboard. |
| Rahma | Personne 1 | Développement du backend FastAPI, endpoints, validation du format des logs, intégration Redis, gestion des erreurs et tests API. |
| Eya | Personne 2 | Générateur de logs fictifs et Workers Python, intégration Redis, détection des anomalies et tests fonctionnels/de performance. |
| Tesnim | Personne 4 | Déploiement sur Kubernetes avec Minikube et Docker Desktop, manifests YAML, Namespace, Deployments, StatefulSet, Services, PVC, Secret, Job et tests de résilience. |

---

## 17. Documentation complémentaire

| Document | Contenu |
|---|---|
| [`api/README.md`](api/README.md) | API : configuration, contrat d'événement, endpoints, exécution hors Docker |
| [`Database/READMEdashbord.md`](Database/READMEdashbord.md) | Journal de développement du dashboard et de la base de test (historique) |
| [`Database/mainreq.sql`](Database/mainreq.sql) | Requêtes SQL du dashboard avec résultats d'exemple |
| [`docker-compose.yml`](docker-compose.yml) | Définition complète de l'orchestration locale |
| [`k8s/`](k8s/) | Manifests Kubernetes |
