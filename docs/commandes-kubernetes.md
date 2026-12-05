# Référence des commandes Kubernetes du laboratoire

## 1. Introduction

Ce document regroupe les principales commandes utilisées pour administrer et vérifier le cluster Kubernetes du laboratoire CR380.

Les commandes sont organisées selon les différentes étapes du projet : vérification de l'environnement, création du cluster, déploiement de NGINX, gestion des réplicas, configuration du Service, vérification de la sécurité et consultation des événements.

Les commandes de cette documentation servent également de référence pour reproduire les opérations. Certaines sont des commandes de vérification ou de reproduction et ne constituent pas nécessairement une transcription exacte de toutes les commandes historiques exécutées.

## 2. Vérification des outils

### Vérifier Docker

```bash
docker --version
```

Affiche la version du client Docker installé.

```bash
docker ps
```

Affiche les conteneurs actifs. Cette commande permet notamment d'observer les conteneurs utilisés comme nœuds Kind.

### Vérifier Kind

```bash
kind version
```

Affiche la version de Kind disponible.

### Vérifier kubectl

```bash
kubectl version --client
```

Affiche la version du client kubectl.

## 3. Gestion du cluster

### Créer le cluster

```bash
kind create cluster --config cluster-3-noeuds.yaml --wait 120s
```

Crée le cluster Kind à partir du fichier de configuration. Le fichier indique le nom du cluster et les trois rôles de nœuds.

### Afficher les informations du cluster

```bash
kubectl cluster-info
```

Affiche les informations relatives au plan de contrôle et aux principaux services Kubernetes.

### Afficher les nœuds

```bash
kubectl get nodes
```

Affiche la liste des nœuds du cluster.

```bash
kubectl get nodes -o wide
```

Affiche des informations supplémentaires, notamment les adresses IP et la version de Kubernetes.

## 4. Gestion des Deployments

### Afficher les Deployments

```bash
kubectl get deployments
```

Affiche les Deployments présents dans l'espace de noms courant.

### Obtenir les détails d'un Deployment

```bash
kubectl describe deployment nginx-demo
```

Affiche les paramètres du Deployment `nginx-demo`, son nombre de réplicas, sa stratégie de mise à jour et les événements associés.

### Afficher la configuration complète

```bash
kubectl get deployment nginx-demo -o yaml
```

Affiche la définition YAML de la ressource telle qu'elle est enregistrée dans le cluster.

Cette sortie contient également des champs générés par Kubernetes. Elle ne doit donc pas être copiée directement dans un manifeste destiné au dépôt sans retirer les métadonnées et les champs d'état générés.

### Suivre une mise à jour

```bash
kubectl rollout status deployment/nginx-demo
```

Affiche la progression de la mise à jour du Deployment.

Cette commande permet de vérifier si les réplicas ont été actualisés et si le déploiement est terminé.

## 5. Gestion des Pods

### Afficher les Pods

```bash
kubectl get pods
```

Affiche les Pods présents dans l'espace de noms courant.

### Afficher les Pods avec leurs nœuds

```bash
kubectl get pods -o wide
```

Ajoute des informations telles que l'adresse IP de chaque Pod et le nœud sur lequel il est exécuté.

### Obtenir les détails d'un Pod

```bash
kubectl describe pod <nom-du-pod>
```

Affiche les informations détaillées d'un Pod : conteneurs, images, état, conditions, volumes, événements et nœud associé.

Remplacer `<nom-du-pod>` par le nom réel du Pod.

### Exécuter une commande dans un conteneur

```bash
kubectl exec <nom-du-pod> -- id
```

Exécute la commande Linux `id` dans le conteneur du Pod. Elle permet de vérifier l'identifiant utilisateur et les groupes du processus.

### Afficher les journaux

```bash
kubectl logs <nom-du-pod>
```

Affiche les journaux du conteneur principal du Pod.

Cette commande est utile pour examiner les erreurs de démarrage ou les messages produits par l'application.

## 6. Gestion des Services

### Afficher les Services

```bash
kubectl get services
```

Affiche les Services présents dans l'espace de noms courant.

### Examiner le Service NGINX

```bash
kubectl describe service nginx-service
```

Affiche les paramètres du Service, son type, ses ports, son sélecteur et ses points de terminaison.

### Accéder au Service depuis la machine locale

```bash
kubectl port-forward service/nginx-service 8080:80
```

Crée une redirection entre le port 8080 de la machine locale et le port 80 du Service Kubernetes.

L'application peut ensuite être consultée dans un navigateur à l'adresse :

`http://localhost:8080`

Le processus de port-forward reste actif dans le terminal. Il faut le laisser ouvert pendant le test.

## 7. Consultation des événements Kubernetes

```bash
kubectl get events
```

Affiche les événements enregistrés dans l'espace de noms courant.

```bash
kubectl get events --sort-by=.lastTimestamp
```

Trie les événements selon leur dernière date d'enregistrement.

Ces commandes permettent de comprendre les opérations réalisées par Kubernetes : création de Pods, démarrage de conteneurs, redémarrages, problèmes de planification et changements de sandbox.

## 8. Vérification des ressources configurées

Pour consulter les ressources demandées et les limites du Deployment :

```bash
kubectl get deployment nginx-demo -o yaml
```

Il faut examiner la section `resources` du conteneur.

Les valeurs utilisées dans le laboratoire sont :

```yaml
resources:
  requests:
    cpu: 25m
    memory: 32Mi
  limits:
    cpu: 250m
    memory: 128Mi
```

Les requests indiquent les ressources demandées pour la planification. Les limits définissent les plafonds de consommation.

## 9. Commandes de diagnostic utiles

Lorsqu'un Pod ne démarre pas correctement, plusieurs commandes peuvent être utilisées :

```bash
kubectl get pods -o wide
kubectl describe pod <nom-du-pod>
kubectl logs <nom-du-pod>
kubectl get events --sort-by=.lastTimestamp
```

Il est préférable de commencer par `kubectl get pods`, puis d'utiliser `describe` et `logs` pour comprendre la situation.

Un Pod en état `Pending` peut rencontrer un problème de planification ou de ressources. Un Pod en état `CrashLoopBackOff` redémarre de manière répétée. Un Pod `Running` n'est pas nécessairement prêt à recevoir du trafic : il faut également vérifier son état `Ready`.

## 10. Conclusion

Les commandes présentées constituent les opérations essentielles pour administrer le cluster du laboratoire. Elles permettent de contrôler les ressources, d'observer le comportement des Pods, de vérifier les Services et de diagnostiquer les problèmes.

La maîtrise de ces commandes est importante pour comprendre le fonctionnement de Kubernetes et pour intervenir sur une application conteneurisée sans dépendre uniquement d'une interface graphique.
