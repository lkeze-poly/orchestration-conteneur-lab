# CR380 – Orchestration de conteneurs avec Kubernetes

## Présentation du projet

Ce dépôt contient les fichiers et la documentation du laboratoire réalisé dans le cadre du cours **CR380 – Virtualisation**, portant sur l'orchestration de conteneurs avec Kubernetes.

Le laboratoire consiste à déployer une application NGINX dans un cluster Kubernetes local créé avec Kind. Il permet d'étudier le fonctionnement d'un cluster à plusieurs nœuds, le déploiement de plusieurs réplicas, l'exposition d'un service et l'application de mesures de sécurité au niveau des conteneurs.

## Objectifs

- Créer un cluster Kubernetes local composé de trois nœuds.
- Comprendre les rôles du nœud de contrôle et des nœuds workers.
- Déployer NGINX avec six réplicas.
- Exposer les Pods à l'aide d'un service Kubernetes de type `ClusterIP`.
- Accéder à l'application avec un transfert de port.
- Appliquer des mesures de sécurité au niveau des Pods et des conteneurs.
- Vérifier l'exécution de NGINX avec un utilisateur non privilégié.
- Analyser les vulnérabilités de l'image de conteneur avec Trivy.

## Environnement technique

| Composant | Technologie |
|---|---|
| Système hôte | Windows 11 |
| Environnement Linux | WSL2 – Ubuntu |
| Conteneurisation | Docker |
| Orchestration | Kubernetes |
| Création du cluster | Kind |
| Application déployée | NGINX 1.28 |
| Analyse de vulnérabilités | Trivy |

Les versions détaillées et les informations de l'environnement sont présentées dans `docs/environnement.md`.

## Architecture

Le laboratoire utilise une architecture locale :

1. Windows 11 héberge l'environnement WSL2.
2. Ubuntu sous WSL2 fournit l'environnement de travail Linux.
3. Docker exécute les conteneurs nécessaires au cluster Kind.
4. Kind crée un cluster Kubernetes composé d'un nœud `control-plane` et de deux nœuds `worker`.
5. Kubernetes orchestre six réplicas NGINX répartis sur les nœuds workers.
6. Un service `ClusterIP` fournit un point d'accès interne aux Pods.
7. Un transfert de port permet d'accéder à NGINX depuis le navigateur local.

Le schéma d'architecture est disponible dans `architecture/architecture-kubernetes.png`. Le fichier source modifiable est `architecture/architecture-kubernetes.drawio`.

## Structure du dépôt

```text
orchestration-conteneur-lab/
├── README.md
├── .gitignore
├── cluster/
│   └── cluster-3-noeuds.yaml
├── manifests/
│   ├── nginx-deployment.yaml
│   ├── nginx-service.yaml
│   └── nginx-nonroot-test.yaml
├── security/
│   └── securisation-nginx.md
├── architecture/
│   ├── architecture-kubernetes.drawio
│   └── architecture-kubernetes.png
├── docs/
│   ├── LAB-NOTES.md
│   ├── environnement.md
│   ├── commandes-kubernetes.md
│   ├── tests-et-resultats.md
│   ├── analyse-trivy.md
│   └── securite-et-justifications.md
├── presentation/
│   └── presentation-cr380.pdf
└── video/
    └── README.md
```

## Déploiement du laboratoire

Les commandes suivantes servent à reproduire le déploiement depuis la racine du dépôt. Elles supposent que Docker, Kind et kubectl sont déjà installés et fonctionnels.

### 1. Créer le cluster

```bash
kind create cluster --config cluster/cluster-3-noeuds.yaml --wait 120s
```

### 2. Vérifier les nœuds

```bash
kubectl get nodes -o wide
```

Le cluster doit présenter un nœud de contrôle et deux workers.

### 3. Déployer NGINX

```bash
kubectl apply -f manifests/nginx-deployment.yaml
```

### 4. Créer le service

```bash
kubectl apply -f manifests/nginx-service.yaml
```

### 5. Vérifier les ressources

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

### 6. Accéder à NGINX

```bash
kubectl port-forward service/nginx-service 8080:80
```

Ouvrir ensuite l'adresse suivante dans un navigateur :

`http://localhost:8080`

### 7. Déployer le Pod de test non-root

```bash
kubectl apply -f manifests/nginx-nonroot-test.yaml
```

Vérifier son état et son identité :

```bash
kubectl get pod nginx-nonroot-test
kubectl exec nginx-nonroot-test -- id
```

## Sécurité

Le déploiement applique plusieurs mesures :

- Exécution du conteneur avec l'UID 101.
- Interdiction de l'escalade de privilèges.
- Suppression des capacités Linux par défaut et ajout d'un ensemble restreint.
- Utilisation du profil seccomp `RuntimeDefault`.
- Définition de demandes et de limites CPU/mémoire.
- Désactivation du montage automatique du jeton du compte de service.
- Utilisation de volumes temporaires pour les répertoires nécessaires à NGINX.

Les choix et leurs justifications sont détaillés dans `security/securisation-nginx.md` et `docs/securite-et-justifications.md`.

## Analyse des vulnérabilités

L'image NGINX a fait l'objet d'une analyse avec Trivy. Les résultats et leur interprétation sont documentés dans `docs/analyse-trivy.md`.

Une configuration Kubernetes restrictive ne remplace pas l'analyse et la mise à jour régulières des images.

## Documentation complémentaire

- `docs/LAB-NOTES.md` : notes et déroulement du laboratoire.
- `docs/environnement.md` : environnement technique.
- `docs/commandes-kubernetes.md` : commandes utilisées.
- `docs/tests-et-resultats.md` : tests et observations.
- `docs/analyse-trivy.md` : analyse des vulnérabilités.
- `docs/securite-et-justifications.md` : mesures de sécurité et justifications.
- `security/securisation-nginx.md` : description détaillée de la configuration de sécurité.

## Présentation

Le fichier `presentation/presentation-cr380.pdf` contient le support de présentation du laboratoire.

Les consignes et le plan de démonstration vidéo sont disponibles dans `video/README.md`.

## Limites du laboratoire

Ce laboratoire est réalisé dans un environnement local avec Kind. Il ne représente pas une infrastructure Kubernetes de production.

En particulier, aucune politique `NetworkPolicy` n'a été configurée dans ce laboratoire. Les résultats observés sont liés à l'environnement local et aux versions des outils utilisées.

## Auteurs

Groupe 19 – CR380 – Automne 2026

- Moxebo Manuela
- Tassadit Ayouaz
- Henry Messan-Klo
- Levi Keze Ewangue
