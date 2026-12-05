# Environnement technique du laboratoire

## 1. Présentation générale

Le laboratoire CR380 portant sur l'orchestration des conteneurs avec Kubernetes a été réalisé dans un environnement local basé sur Windows 11, WSL2, Ubuntu et Docker Desktop.

L'objectif de cette configuration est de disposer d'un environnement capable d'exécuter un cluster Kubernetes à plusieurs nœuds sans avoir recours à une infrastructure cloud. Pour cela, Kind (*Kubernetes in Docker*) est utilisé afin de créer les nœuds Kubernetes sous forme de conteneurs Docker.

L'application NGINX est ensuite déployée dans ce cluster pour étudier le fonctionnement des Deployments, des Pods, des Services et des mécanismes de sécurité applicables aux conteneurs.

## 2. Système d'exploitation hôte

Le système principal utilisé est Windows 11 Pro.

Windows constitue le système d'exploitation hôte sur lequel sont installés Docker Desktop et WSL2. Il assure également l'accès aux outils graphiques, au navigateur Web et aux fichiers du projet.

Les commandes Linux du laboratoire sont exécutées depuis un terminal Ubuntu ouvert dans WSL2.

## 3. Sous-système Linux : WSL2 et Ubuntu

WSL2 (*Windows Subsystem for Linux version 2*) permet d'exécuter un environnement Linux directement sous Windows.

La distribution utilisée est Ubuntu 26.04.1 LTS. Elle fournit un environnement de ligne de commande compatible avec les outils Docker, Kind et Kubernetes.

WSL2 repose sur une architecture de virtualisation légère. Le noyau Linux est exécuté dans un environnement virtualisé, ce qui permet d'utiliser les outils Linux sans installer une machine virtuelle traditionnelle complète.

Les opérations du laboratoire, telles que la création du cluster, le déploiement des applications et les vérifications Kubernetes, sont réalisées depuis cet environnement.

## 4. Docker Desktop

Docker Desktop est utilisé comme moteur d'exécution des conteneurs.

Il fournit les composants nécessaires pour télécharger les images, créer les conteneurs et gérer leur cycle de vie. Kind s'appuie sur Docker pour créer les nœuds du cluster Kubernetes.

Les versions relevées dans l'environnement de travail sont :

- Docker CLI : 29.8.2
- Docker Compose : 5.6.0

La commande suivante permet de vérifier la version de Docker :

```bash
docker --version
```

Pour vérifier que le moteur Docker répond :

```bash
docker ps
```

Cette dernière commande affiche les conteneurs actifs. Dans ce laboratoire, les conteneurs correspondant aux nœuds Kind sont également visibles depuis Docker.

Il faut distinguer les conteneurs qui représentent les nœuds Kubernetes des conteneurs applicatifs NGINX gérés par Kubernetes. Les nœuds Kind sont eux-mêmes des conteneurs Docker qui hébergent les composants du cluster et l'environnement d'exécution des Pods.

## 5. Kind : création du cluster local

Kind signifie *Kubernetes in Docker*. Cet outil permet de créer un cluster Kubernetes local en utilisant des conteneurs Docker comme nœuds.

Il est utilisé dans ce laboratoire pour reproduire une architecture Kubernetes à trois nœuds :

- un nœud `control-plane` ;
- deux nœuds `worker`.

La version utilisée est Kind 0.30.0.

Le nom du cluster est `orchestration-demo`.

La configuration est définie dans le fichier :

`cluster/cluster-3-noeuds.yaml`

Le fichier contient :

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: orchestration-demo
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

Cette configuration indique à Kind le nombre de nœuds à créer et le rôle de chacun.

Le control-plane assure la gestion du cluster, tandis que les workers hébergent les charges de travail applicatives.

## 6. Kubernetes et kubectl

La version de Kubernetes utilisée dans le cluster est v1.34.0.

Kubernetes est la plateforme d'orchestration chargée de gérer les applications conteneurisées. Il assure notamment la planification des Pods, le maintien du nombre de réplicas souhaité et la gestion des Services.

`kubectl` est l'outil en ligne de commande utilisé pour communiquer avec l'API Kubernetes.

Il permet de créer, consulter, modifier et supprimer les ressources du cluster.

Les commandes principales de vérification sont :

```bash
kubectl version --client
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -o wide
```

La commande `kubectl get nodes -o wide` permet de vérifier la présence des trois nœuds et leur état.

## 7. Application utilisée : NGINX

NGINX est le serveur Web utilisé pour les démonstrations.

L'image retenue pour la configuration finale du Deployment est :

`nginx:1.28`

L'application est déployée sous la forme d'un Deployment Kubernetes nommé `nginx-demo`.

Le nombre de réplicas demandé est de six. Kubernetes cherche à maintenir six Pods correspondant à ce Deployment.

Un Service nommé `nginx-service` de type `ClusterIP` fournit un point d'accès stable à ces Pods à l'intérieur du cluster.

## 8. Outil d'analyse de sécurité : Trivy

Trivy est utilisé pour rechercher les vulnérabilités connues présentes dans l'image NGINX.

L'analyse porte sur l'image `nginx:1.28`, basée sur Debian 13.4 selon les résultats consignés dans le support de présentation.

L'objectif est de compléter les mesures de sécurité appliquées au niveau des Pods par une analyse de la composition de l'image.

Les résultats dépendent de la version de Trivy et de la date de mise à jour de ses bases de données. Ils doivent donc toujours être associés à la date et aux conditions du scan.

## 9. Synthèse de l'environnement

| Élément | Version ou configuration |
|---|---|
| Système hôte | Windows 11 Pro |
| Environnement Linux | WSL2 |
| Distribution | Ubuntu 26.04.1 LTS |
| Docker CLI | 29.8.2 |
| Docker Compose | 5.6.0 |
| Kind | 0.30.0 |
| Kubernetes | v1.34.0 |
| Cluster | orchestration-demo |
| Nœuds | 1 control-plane et 2 workers |
| Image applicative | nginx:1.28 |
| Nombre de réplicas | 6 |
| Service | nginx-service, ClusterIP |
| Analyse de sécurité | Trivy |

## 10. Conclusion

L'environnement mis en place permet d'étudier les mécanismes fondamentaux de Kubernetes sur une seule machine. L'association de WSL2, Ubuntu, Docker Desktop et Kind fournit une plateforme locale dans laquelle les nœuds Kubernetes sont exécutés sous forme de conteneurs Docker.

Cette architecture est adaptée à un laboratoire pédagogique : elle permet de déployer plusieurs réplicas, d'observer leur répartition sur différents nœuds, de configurer un Service et de tester des mesures de sécurité sans disposer d'une infrastructure physique ou cloud dédiée.

Cet environnement reste toutefois une plateforme de laboratoire. Il ne reproduit pas toutes les caractéristiques d'un cluster de production, notamment en matière de haute disponibilité matérielle, de séparation des domaines de panne et de gestion centralisée de l'infrastructure.
