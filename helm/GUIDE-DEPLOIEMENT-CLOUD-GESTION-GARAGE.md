# Guide Complet : Déploiement Cloud & CI/CD de Gestion Garage (Jenkins + Docker + Kubernetes + Helm)

Ce guide explique de bout en bout comment l'application **Gestion Garage** (Frontend Angular + Backend Node.js + PostgreSQL) est automatisée avec **Jenkins**, conteneurisée avec **Docker**, packagée avec **Helm** et exécutée dans ton cluster **Kubernetes (Colima / k3s)** — ainsi que comment transposer ce même pipeline sur un Cloud public (AWS EKS, Azure AKS, GCP GKE).

---

## 1. Vue d'ensemble : chaîne CI/CD complète et trajet d'une requête

```text
  Développeur / Git  ──►  JENKINS LTS (http://localhost:8080)
                          Job : gestion-garage-deploy (6 stages)
                             │
                             ├─ 1. Vérification Colima / K8s / Docker / Helm
                             ├─ 2. Build Frontend Angular (npm run build)
                             ├─ 3. Build Images Docker (backend + frontend)
                             ├─ 4. Validation Helm (helm lint)
                             ├─ 5. Déploiement Helm + rollout restart
                             └─ 6. Smoke tests HTTP (:30080, /api/stats, :30300)
                                       │
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ CLUSTER KUBERNETES (VM Colima / k3s)                                         │
│                                                                              │
│  Navigateur (http://localhost:30080)                                         │
│         │                                                                    │
│  ┌─ Namespace : gestion-garage ───────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  [Service Frontend] NodePort 80:30080                                  │  │
│  │           │                                                            │  │
│  │           ▼                                                            │  │
│  │  [Deployment Frontend] ──► [Pod Frontend : Nginx + Angular dist/]      │  │
│  │           ▲                     │                                      │  │
│  │           │ monte               │ si URL = /       → sert index.html   │  │
│  │  [ConfigMap nginx]              │ si URL = /api/*  → proxy_pass        │  │
│  │  (default.conf)                 ▼                                      │  │
│  │                   http://gestion-garage-backend:3000/api/*             │  │
│  │                                 │ (résolu par CoreDNS interne)         │  │
│  │                                 ▼                                      │  │
│  │  [Service Backend] NodePort 3000:30300                                 │  │
│  │                                 │                                      │  │
│  │                                 ▼                                      │  │
│  │  [Deployment Backend] ──► [Pod Backend : Node.js / Express]            │  │
│  │       ▲        ▲                │                                      │  │
│  │       │ env    │ env            │ hostAliases:                         │  │
│  │  [ConfigMap] [Secret]           │ host.docker.internal → 192.168.5.2   │  │
│  │  (DB_HOST…)  (DB_PASS, JWT)     ▼                                      │  │
│  └─────────────────────────────────┼──────────────────────────────────────┘  │
└────────────────────────────────────┼─────────────────────────────────────────┘
                                     ▼
                       PostgreSQL (port 5432)
                       Base : visite_technique
```

---

## 2. Rappel des briques Cloud & CI/CD : qui fait quoi ?

| Brique | Rôle exact | Analogie |
|---|---|---|
| **Jenkins** | Orchestrateur CI/CD : automatise le build Angular, le build Docker, la validation Helm, le déploiement Kubernetes et les tests de vérification. | L'usine automatisée de livraison |
| **Colima** | Machine virtuelle Linux sur macOS exécutant Docker et Kubernetes (`k3s`). | Mini data-center Cloud local |
| **Image Docker** | Archive immuable contenant le runtime (Node ou Nginx) et le code compilé. | Le moule figé de l'application |
| **Conteneur** | Instance en cours d'exécution d'une image Docker. | Un processus isolé |
| **Namespace** | Cloison virtuelle isolant les ressources d'une application ou d'un environnement (`gestion-garage`, `dev-namespace`, `prod-namespace`). | Un appartement séparé dans l'immeuble |
| **Pod** | Plus petite unité déployable dans Kubernetes ; enveloppe le conteneur avec une IP interne éphémère (`10.42.0.x`). | La capsule d'exécution |
| **Deployment** | Garantit le nombre de Pods désirés (`replicas`), auto-répare en cas de crash et gère les mises à jour sans coupure (*Rolling Update*). | Le pilote automatique |
| **ConfigMap** | Stocke la configuration non sensible (variables d'environnement, `default.conf` Nginx, `.properties`). | Le tiroir à configuration |
| **Secret** | Stocke les informations sensibles (`DB_PASS`, `JWT_SECRET`) séparément de la config en clair. | Le coffre-fort |
| **Service** | Point d'entrée réseau stable (IP fixe + nom DNS interne + port) devant les Pods. | Le standard téléphonique |
| **Helm** | Gestionnaire de paquets Kubernetes : fusionne des templates YAML avec `values.yaml`, déploie et gère l'historique/rollback. | L'installateur intelligent |

---

## 3. Étape 1 — Conteneurisation avec Docker

La règle d'or Cloud Native est **« Build once, deploy anywhere »** : l'image Docker est identique dans tous les environnements, seule la configuration injectée par Kubernetes change.

### A. Image Backend (`gestion-garage-backend:latest`)
Fichier : `gestion-garage/backend-nodejs/Dockerfile`

```dockerfile
FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

- Un fichier `.dockerignore` exclut `node_modules` (binaires macOS incompatibles avec Linux) et les fichiers `.env`.
- Le code (`config/database.js`, `server.js`) ne contient aucun mot de passe en dur : il lit `PORT`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`, `JWT_SECRET` depuis les variables d'environnement fournies par Kubernetes.

### B. Image Frontend (`gestion-garage-frontend:latest`)
Fichier : `gestion-garage/frontend/Dockerfile`

```dockerfile
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY dist/frontend/browser /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

- Angular est compilé une fois avec `npm run build` dans `dist/frontend/browser`.
- Dans `api.service.ts` et `auth.service.ts`, le frontend utilise `/api` (URL relative) lorsqu'il tourne dans Kubernetes (et garde `http://localhost:3000/api` si on utilise `ng serve` sur le port `4200`). C'est Nginx qui relaie `/api/*` vers le backend en interne, ce qui évite tout problème de CORS.

---

## 4. Étape 2 — Packaging et paramétrage avec Helm

Structure du chart dans `gestion-garage/helm/gestion-garage/` :

```text
helm/gestion-garage/
├── Chart.yaml                       # Carte d'identité du chart (nom, version)
├── values.yaml                      # Tous les paramètres centralisés (images, ports, replicas, DB, secrets)
└── templates/
    ├── _helpers.tpl                 # Fonctions réutilisables de nommage et labels
    ├── configmap.yaml               # ConfigMap backend (DB_HOST…) + ConfigMap Nginx (default.conf)
    ├── secret.yaml                  # Secret Kubernetes (DB_PASS, JWT_SECRET)
    ├── backend-deployment.yaml      # Deployment du Pod Node.js + probes + ressources + hostAliases
    ├── backend-service.yaml         # Service DNS interne + NodePort 30300 -> 3000
    ├── frontend-deployment.yaml     # Deployment du Pod Nginx + montage du ConfigMap default.conf
    └── frontend-service.yaml        # Service NodePort 30080 -> 80
```

### Points clés des templates Kubernetes

1. **Injection de configuration dans le Backend (`backend-deployment.yaml`)** :
   - `envFrom` injecte automatiquement toutes les clés de `gestion-garage-config` (`ConfigMap`) et `gestion-garage-secret` (`Secret`) en variables d'environnement.
   - `hostAliases` mappe `host.docker.internal` vers `192.168.5.2` (l'hôte macOS depuis la VM Colima) pour joindre PostgreSQL.
   - `readinessProbe` et `livenessProbe` vérifient `GET /` sur le port `3000` : Kubernetes ne route le trafic que lorsque le backend est prêt et redémarre le conteneur s'il ne répond plus.
   - `resources` fixe les `requests` (garanties) et `limits` (plafonds) CPU et mémoire.

2. **Montage de la configuration Nginx dans le Frontend (`frontend-deployment.yaml`)** :
   - Le `ConfigMap` `gestion-garage-nginx` est monté comme fichier dans `/etc/nginx/conf.d/default.conf` via `volumeMounts` avec `subPath: default.conf`.
   - Nginx redirige `/api/` vers `http://gestion-garage-backend:3000/api/` et `/api-docs` vers Swagger.

3. **Services et DNS interne (`backend-service.yaml` & `frontend-service.yaml`)** :
   - `gestion-garage-frontend` expose le port `80` sur le `NodePort 30080` → `http://localhost:30080`.
   - `gestion-garage-backend` crée le nom DNS interne `gestion-garage-backend:3000` (utilisé par Nginx) et expose aussi le `NodePort 30300` → `http://localhost:30300`.

---

## 5. Étape 3 — Automatisation CI/CD avec Jenkins

### A. Installation et service Jenkins LTS sur macOS
- **URL Jenkins :** `http://localhost:8080`
- **URL directe du job :** `http://localhost:8080/job/gestion-garage-deploy/`
- **Fichier du job :** `~/.jenkins/jobs/gestion-garage-deploy/config.xml`
- **Pipeline versionné :** `gestion-garage/Jenkinsfile`

> **Point d'attention macOS (OpenJDK 17 vs Java 23) :**
> Le fichier LaunchAgent `~/Library/LaunchAgents/sh.brew.jenkins-lts.plist` doit utiliser **OpenJDK 17** (`/opt/homebrew/opt/openjdk@17/bin/java`). Si Homebrew régénère ce plist avec `openjdk@21` pointant vers Java 23, Jenkins LTS refuse de démarrer.
>
> Pour recharger Jenkins proprement après modification du plist :
> ```bash
> launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/sh.brew.jenkins-lts.plist 2>/dev/null || true
> launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/sh.brew.jenkins-lts.plist
> ```

### B. Variables d'environnement indispensables dans le `Jenkinsfile`
Comme Jenkins lancé via `launchd` possède un `PATH` minimal, le bloc `environment` déclare explicitement :
- `PATH = "/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:${env.PATH}"` → rend `node`, `npm`, `docker`, `kubectl` et `helm` accessibles.
- `DOCKER_HOST = 'unix:///Users/younessabach/.colima/default/docker.sock'` → connecte `docker build` au démon Docker de Colima.
- `KUBECONFIG = '/Users/younessabach/.kube/config'` → connecte `kubectl` et `helm` au cluster Kubernetes `colima`.

### C. Paramètres du job `gestion-garage-deploy`
| Paramètre | Valeur par défaut | Rôle |
|---|---|---|
| `NAMESPACE` | `gestion-garage` | Namespace Kubernetes cible (créé automatiquement si absent) |
| `IMAGE_TAG` | `latest` | Tag des images Docker construites et déployées |
| `FRONTEND_PORT` | `30080` | Port NodePort exposé pour le frontend Angular |
| `BACKEND_PORT` | `30300` | Port NodePort exposé pour l'API backend |
| `REBUILD_IMAGES` | `true` | Active/désactive le build Angular et `docker build` |

### D. Les 6 étapes (Stages) du `Jenkinsfile`
1. **1. Vérification Cloud (Colima & K8s)** : bascule sur le contexte `colima` (`kubectl config use-context colima`) et vérifie le nœud K8s, Docker et Helm.
2. **2. Build Frontend Angular** *(si `REBUILD_IMAGES=true`)* : exécute `npm run build` dans `frontend/`.
3. **3. Build Images Docker** *(si `REBUILD_IMAGES=true`)* : construit `gestion-garage-backend:${IMAGE_TAG}` et `gestion-garage-frontend:${IMAGE_TAG}`.
4. **4. Validation Helm (Lint)** : contrôle la syntaxe et la validité du chart (`helm lint ./helm/gestion-garage`).
5. **5. Déploiement Kubernetes (Helm)** : exécute `helm upgrade --install` avec `--wait`, puis `kubectl rollout restart` et `kubectl rollout status` pour garantir que les pods démarrent bien sur les nouvelles images.
6. **6. Vérification Post-Déploiement** : affiche `kubectl get pods,svc,cm,secret` et exécute des tests `curl -sf` sur le frontend (`HTTP 200`), `/api/stats` (réponse JSON PostgreSQL) et le backend direct.

### E. Procédure de lancement manuel dans Jenkins
1. Vérifier que **Colima** est démarré (via `colima start --kubernetes` ou le dashboard `http://localhost:7070`).
2. Ouvrir **http://localhost:8080/job/gestion-garage-deploy/** et se connecter.
3. Cliquer sur **Build with Parameters** → vérifier les paramètres → cliquer sur **Build**.
4. Suivre **Console Output** jusqu'à `Finished: SUCCESS` (`✅ Gestion Garage déployée avec succès !`).

---

## 6. Commandes utiles d'exploitation (CLI)

```bash
# Voir les releases Helm
helm list -A

# Voir tous les objets déployés dans le namespace
kubectl get pods,svc,cm,secret -n gestion-garage

# Lire les logs du backend ou du frontend en direct
kubectl logs -n gestion-garage deploy/gestion-garage-backend -f
kubectl logs -n gestion-garage deploy/gestion-garage-frontend -f

# Vérifier le fichier Nginx monté dans le pod frontend
kubectl exec -n gestion-garage deploy/gestion-garage-frontend -- cat /etc/nginx/conf.d/default.conf

# Redémarrer proprement après un changement de ConfigMap
kubectl rollout restart deploy/gestion-garage-backend -n gestion-garage

# Revenir à une version précédente en cas de souci
helm history gestion-garage -n gestion-garage
helm rollback gestion-garage 1 -n gestion-garage
```

### URLs locales après déploiement
- **Application Web :** `http://localhost:30080` (`admin` / `admin`)
- **Swagger API :** `http://localhost:30080/api-docs/`
- **API directe :** `http://localhost:30300`
- **Jenkins CI/CD :** `http://localhost:8080/job/gestion-garage-deploy/`
- **Dashboard Colima K8s :** `http://localhost:7070/#pods`

---

## 7. Trajet concret d'une connexion (`admin` / `admin`)

1. Le navigateur ouvre `http://localhost:30080` → le Service `NodePort 30080` envoie la requête au **Pod Frontend (Nginx)**, qui sert l'application Angular.
2. L'utilisateur clique sur *Connexion* → Angular envoie `POST /api/auth/login` vers `localhost:30080`.
3. **Nginx** intercepte `/api/` et relaie la requête en interne vers `http://gestion-garage-backend:3000/api/auth/login`.
4. **CoreDNS** (dans `kube-system`) résout le nom `gestion-garage-backend` vers l'IP du **Service Backend**, qui transmet au **Pod Backend (Node.js)**.
5. **Node.js** se connecte à PostgreSQL (`visite_technique`) grâce aux variables injectées (`ConfigMap` + `Secret`), vérifie le mot de passe haché (`bcryptjs`), signe le token JWT et renvoie la réponse.

---

## 8. Passer ce même pipeline sur un Cloud public (AWS EKS, Azure AKS, GCP GKE)

Le `Jenkinsfile` et le chart Helm restent quasi **identiques**. Seules 4 adaptations sont nécessaires :

1. **Checkout Git & Webhook** : remplacer le dossier local par `checkout scm` relié à GitHub, avec déclenchement automatique sur `git push`.
2. **Registre d'images** : ajouter une étape `docker push` vers Docker Hub / ECR / ACR / Artifact Registry (`backend.image.repository: abachyouness/gestion-garage-backend`, tag `1.0.${BUILD_NUMBER}`).
3. **Base de données managée** : remplacer `config.dbHost: host.docker.internal` par l'endpoint RDS / Cloud SQL / Azure Database / Neon, et mettre `hostAliasIp: ""`.
4. **Exposition HTTPS & Haute Disponibilité** : passer le service frontend en `ClusterIP` derrière un **Ingress** (ou `LoadBalancer`) avec certificat TLS, et passer `replicaCount: 2` pour la tolérance aux pannes.
