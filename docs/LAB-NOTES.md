# Journal du projet — Orchestration des conteneurs avec Kubernetes

**Cours :** CR380 — Virtualisation
**Projet :** Orchestration des conteneurs avec Kubernetes
**Environnement :** Windows 11, WSL2, Ubuntu, Docker Desktop et Kind
**Cluster :** `orchestration-demo`
**Application déployée :** NGINX
**Nombre de nœuds :** 3 (1 control-plane et 2 workers)

---

## 1. Objectif du laboratoire

Ce laboratoire a pour objectif de mettre en place un environnement local d'orchestration de conteneurs à l'aide de Kubernetes. Il vise à comprendre comment un cluster Kubernetes est constitué, comment les applications sont déployées sur plusieurs nœuds et comment les ressources Kubernetes assurent la gestion du cycle de vie des conteneurs.

Le projet repose sur le déploiement d'une application NGINX dans un cluster local créé avec Kind (*Kubernetes in Docker*). Le cluster comporte trois nœuds : un nœud de contrôle (*control-plane*) et deux nœuds de travail (*workers*).

Le laboratoire comprend également une dimension sécurité. La configuration des conteneurs est renforcée par l'utilisation d'un utilisateur non privilégié, la suppression des capacités Linux non nécessaires, la limitation des ressources CPU et mémoire, l'application du profil Seccomp par défaut et la désactivation du montage automatique du jeton du compte de service Kubernetes.

Enfin, l'image NGINX est analysée avec Trivy afin d'identifier les vulnérabilités connues présentes dans l'image utilisée.

Les principales étapes sont les suivantes :

1. Préparer l'environnement de travail.
2. Vérifier les outils nécessaires.
3. Définir la configuration du cluster Kind.
4. Créer le cluster Kubernetes à trois nœuds.
5. Vérifier l'état des nœuds.
6. Déployer l'application NGINX.
7. Configurer le nombre de réplicas et la version de l'image.
8. Créer un Service Kubernetes pour exposer l'application.
9. Tester l'accès à NGINX.
10. Renforcer la configuration de sécurité des Pods.
11. Vérifier l'exécution avec un utilisateur non privilégié.
12. Analyser l'image avec Trivy.
13. Effectuer les vérifications finales.

---

## 2. Préparation de l'environnement

### 2.1 Environnement utilisé

Le laboratoire a été réalisé sur un ordinateur Windows 11. L'environnement Linux nécessaire à l'exécution des commandes Kubernetes est fourni par WSL2 (*Windows Subsystem for Linux*), avec Ubuntu comme distribution.

Docker Desktop assure l'exécution des conteneurs. Kind utilise ensuite Docker pour créer les nœuds du cluster Kubernetes sous forme de conteneurs.

L'environnement comprend les composants suivants :

| Composant | Utilisation |
|---|---|
| Windows 11 | Système d'exploitation hôte |
| WSL2 | Environnement Linux intégré à Windows |
| Ubuntu 26.04.1 LTS | Environnement de travail |
| Docker Desktop | Exécution des conteneurs |
| Docker CLI 29.8.2 | Gestion des conteneurs Docker |
| Kind 0.30.0 | Création du cluster Kubernetes local |
| Kubernetes v1.34.0 | Orchestration des conteneurs |
| kubectl | Administration du cluster |
| NGINX 1.28 | Application utilisée pour les tests |
| Trivy | Analyse des vulnérabilités des images |

L'ensemble du laboratoire est exécuté localement. Aucun cluster Kubernetes hébergé dans un service cloud n'est nécessaire.

### 2.2 Vérification de l'environnement

Avant de créer le cluster, il faut vérifier que les outils sont accessibles depuis le terminal Ubuntu.

Les commandes suivantes permettent de contrôler les versions :

```bash
docker --version
docker compose version
kind version
kubectl version --client
```

**Explication :**

- `docker --version` affiche la version du client Docker.
- `docker compose version` vérifie la disponibilité de Docker Compose.
- `kind version` affiche la version de Kind.
- `kubectl version --client` affiche la version du client Kubernetes.

Il faut également vérifier que Docker fonctionne correctement :

```bash
docker ps
```

Cette commande affiche les conteneurs actuellement exécutés. Elle permet de confirmer que le client Docker peut communiquer avec le moteur Docker.

**Résultat attendu :** les commandes doivent s'exécuter sans erreur et afficher les versions ou les informations correspondantes.

---

## 3. Création de la configuration du cluster

### 3.1 Préparation du projet

Le projet a été organisé autour de plusieurs dossiers afin de séparer les fichiers de configuration, les manifestes Kubernetes, les éléments de sécurité, l'architecture et la documentation.

Le fichier `cluster/cluster-3-noeuds.yaml` contient la configuration utilisée par Kind pour créer le cluster.

### 3.2 Contenu du fichier de configuration

Le fichier `cluster/cluster-3-noeuds.yaml` contient :

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: orchestration-demo
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

**Explication des paramètres :**

- `kind: Cluster` indique que le fichier définit un cluster Kind.
- `apiVersion` précise la version du format de configuration Kind.
- `name` définit le nom du cluster : `orchestration-demo`.
- Le premier nœud possède le rôle `control-plane`.
- Les deux autres nœuds possèdent le rôle `worker`.

Le control-plane assure la gestion du cluster et la coordination des opérations Kubernetes. Les workers hébergent les applications sous forme de Pods.

Cette configuration permet de simuler une architecture Kubernetes à plusieurs nœuds sur une seule machine.

### 3.3 Création du cluster

La commande utilisée pour créer le cluster est :

```bash
kind create cluster --config cluster-3-noeuds.yaml --wait 120s
```

**Explication :**

- `kind create cluster` demande à Kind de créer un nouveau cluster.
- `--config cluster-3-noeuds.yaml` indique le fichier de configuration à utiliser.
- `--wait 120s` autorise jusqu'à 120 secondes pour attendre que le cluster soit prêt.

Kind crée les trois nœuds sous forme de conteneurs Docker. Il configure ensuite les composants Kubernetes nécessaires au fonctionnement du cluster.

La création du cluster constitue une étape importante : les ressources Kubernetes ne peuvent être déployées qu'une fois le plan de contrôle disponible et le cluster opérationnel.

---

## 4. Vérification du cluster Kubernetes

Après la création, plusieurs commandes permettent de vérifier que le cluster fonctionne correctement.

### 4.1 Vérification des informations du cluster

```bash
kubectl cluster-info
```

Cette commande affiche les informations relatives au cluster et les adresses des principaux services du plan de contrôle.

Elle permet de vérifier que `kubectl` communique avec le cluster Kubernetes.

### 4.2 Vérification des nœuds

```bash
kubectl get nodes -o wide
```

Cette commande affiche les nœuds du cluster ainsi que des informations supplémentaires, comme leur adresse IP, leur système d'exploitation et leur version de Kubernetes.

Le cluster créé comporte les trois nœuds suivants :

- `orchestration-demo-control-plane`
- `orchestration-demo-worker`
- `orchestration-demo-worker2`

Les trois nœuds utilisent Kubernetes v1.34.0.

Le statut `Ready` indique qu'un nœud est disponible pour participer au fonctionnement du cluster. Il est nécessaire de vérifier cet état avant de poursuivre le déploiement de l'application.

### 4.3 Compréhension de l'architecture

Le control-plane est responsable de la gestion de l'état du cluster. Il reçoit les demandes de déploiement, organise les ressources et coordonne les opérations.

Les workers exécutent les Pods qui contiennent les conteneurs applicatifs. Dans ce laboratoire, les réplicas NGINX sont distribués entre les deux workers.

La répartition exacte des Pods dépend du planificateur Kubernetes (*scheduler*). La configuration du cluster ne garantit pas à elle seule une répartition strictement égale entre les workers.

---

## 5. Premier déploiement de NGINX

### 5.1 Création du Deployment initial

Une fois le cluster disponible, un premier déploiement NGINX a été créé avec la commande suivante :

```bash
kubectl create deployment nginx-demo --image=nginx:stable --replicas=3
```

Cette commande crée un objet Kubernetes de type `Deployment`.

**Explication des paramètres :**

- `kubectl create deployment` demande la création d'un Deployment.
- `nginx-demo` est le nom du Deployment.
- `--image=nginx:stable` indique l'image de conteneur initialement utilisée.
- `--replicas=3` demande l'exécution de trois réplicas de l'application.

Un Deployment ne crée pas directement une seule instance permanente du conteneur. Il définit l'état souhaité de l'application. Kubernetes cherche ensuite à maintenir le nombre de Pods demandé.

Si un Pod est supprimé ou devient indisponible, le contrôleur du Deployment peut demander la création d'un nouveau Pod afin de retrouver le nombre de réplicas souhaité.

### 5.2 Vérification du Deployment

La commande suivante permet de vérifier le déploiement :

```bash
kubectl get deployments
```

Pour obtenir davantage de détails :

```bash
kubectl describe deployment nginx-demo
```

La commande `describe` affiche notamment :

- le nombre de réplicas souhaités ;
- le nombre de réplicas à jour ;
- le nombre de Pods disponibles ;
- la stratégie de mise à jour ;
- les événements associés au Deployment.

Les Pods peuvent être consultés avec :

```bash
kubectl get pods -o wide
```

L'option `-o wide` ajoute des informations comme le nœud sur lequel chaque Pod est exécuté et son adresse IP.

---

## 6. Évolution du déploiement : image NGINX 1.28 et six réplicas

Après le premier déploiement, la configuration a évolué afin d'utiliser l'image `nginx:1.28` et de faire fonctionner six réplicas.

L'objectif est d'observer la gestion de plusieurs instances d'une même application par Kubernetes.

L'état souhaité du Deployment est alors :

- Nom : `nginx-demo`
- Image : `nginx:1.28`
- Nombre de réplicas : 6
- Stratégie de mise à jour : `RollingUpdate`

Le manifeste correspondant est conservé dans :

`manifests/nginx-deployment.yaml`

La configuration déclarative du Deployment permet de décrire précisément l'état souhaité. Elle constitue une référence reproductible pour déployer ou mettre à jour l'application.

### 6.1 Stratégie RollingUpdate

La stratégie `RollingUpdate` permet de mettre à jour progressivement les Pods d'un Deployment.

Dans la configuration utilisée, les paramètres sont :

```yaml
strategy:
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
  type: RollingUpdate
```

- `maxSurge: 25%` autorise la création temporaire de Pods supplémentaires pendant la mise à jour.
- `maxUnavailable: 25%` définit la proportion maximale de réplicas pouvant être indisponibles pendant cette opération.

Cette stratégie évite de remplacer tous les Pods simultanément et contribue à maintenir la disponibilité de l'application pendant les mises à jour.

### 6.2 Vérification du nombre de réplicas

```bash
kubectl get deployments
kubectl get pods -o wide
```

Pour suivre la progression d'une mise à jour :

```bash
kubectl rollout status deployment/nginx-demo
```

Le résultat final observé a confirmé :

- 6 réplicas souhaités ;
- 6 réplicas à jour ;
- 6 réplicas disponibles ;
- 0 réplicas indisponible.

Les six Pods NGINX étaient à l'état `Running` et `Ready`.

Les Pods étaient répartis sur les deux workers du cluster.

---

## 7. Création du Service Kubernetes

### 7.1 Pourquoi utiliser un Service ?

Chaque Pod Kubernetes possède sa propre adresse IP, mais cette adresse peut changer lorsqu'un Pod est remplacé.

Un Service fournit une adresse stable pour accéder à un ensemble de Pods correspondant à des critères de sélection.

Dans ce laboratoire, le Service `nginx-service` est utilisé pour accéder aux réplicas NGINX.

Le fichier correspondant est :

`manifests/nginx-service.yaml`

### 7.2 Configuration du Service

Le manifeste utilisé décrit un Service de type `ClusterIP` :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  labels:
    app: nginx-demo
spec:
  type: ClusterIP
  selector:
    app: nginx-demo
  ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 80
```

**Explication :**

- `kind: Service` indique le type de ressource Kubernetes.
- `name: nginx-service` définit le nom du Service.
- `type: ClusterIP` rend le Service accessible à l'intérieur du cluster.
- `selector` permet de sélectionner les Pods portant le label `app: nginx-demo`.
- `port: 80` définit le port exposé par le Service.
- `targetPort: 80` correspond au port utilisé par les conteneurs NGINX.
- `protocol: TCP` indique le protocole réseau utilisé.

Le Service dirige le trafic vers les Pods correspondant à son sélecteur.

### 7.3 Vérification du Service

```bash
kubectl get services
```

Pour obtenir davantage de détails :

```bash
kubectl describe service nginx-service
```

Ces commandes permettent de vérifier le type de Service, le port configuré, le sélecteur et les points de terminaison associés aux Pods.

---

## 8. Test d'accès à l'application NGINX

### 8.1 Mise en place du port-forward

Le Service étant de type `ClusterIP`, il n'est pas directement accessible depuis le réseau externe.

Pour effectuer un test depuis la machine locale, la commande suivante a été utilisée :

```bash
kubectl port-forward service/nginx-service 8080:80
```

Cette commande établit une redirection entre :

- le port `8080` de la machine locale ;
- le port `80` du Service Kubernetes.

L'application peut alors être consultée dans un navigateur à l'adresse :

```text
http://localhost:8080
```

### 8.2 Résultat du test

La page d'accueil NGINX (*Welcome to nginx!*) a été affichée dans le navigateur.

Ce résultat confirme que le trafic envoyé au port local 8080 peut atteindre le Service Kubernetes et l'application NGINX.

Le test valide donc le fonctionnement du chemin d'accès utilisé dans le laboratoire.

Il ne constitue toutefois pas, à lui seul, une validation complète de la sécurité réseau ou de la disponibilité de l'application dans toutes les situations.

---

## 9. Renforcement de la sécurité des conteneurs

### 9.1 Objectif

Après avoir validé le fonctionnement de l'application, une configuration de sécurité a été ajoutée au Deployment.

L'objectif est de réduire les privilèges accordés aux conteneurs et de limiter les ressources qu'ils peuvent utiliser.

La configuration est conservée dans :

- `manifests/nginx-deployment.yaml`
- `security/securisation-nginx.md`

### 9.2 Exécution avec un utilisateur non privilégié

La configuration utilise :

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 101
  runAsGroup: 101
  fsGroup: 101
```

**Explication :**

- `runAsNonRoot: true` indique que le conteneur doit s'exécuter avec un utilisateur autre que root.
- `runAsUser: 101` définit l'identifiant de l'utilisateur.
- `runAsGroup: 101` définit son groupe principal.
- `fsGroup: 101` définit le groupe utilisé pour l'accès aux volumes compatibles avec ce mécanisme.

L'identifiant 101 correspond à l'utilisateur et au groupe NGINX utilisés dans l'image retenue pour ce laboratoire.

L'exécution avec un utilisateur non privilégié limite les conséquences potentielles d'une compromission du processus applicatif.

### 9.3 Désactivation de l'élévation de privilèges

La configuration du conteneur comprend :

```yaml
allowPrivilegeEscalation: false
```

Ce paramètre interdit au processus du conteneur d'obtenir des privilèges supplémentaires par les mécanismes d'élévation prévus par Linux.

Il contribue à réduire les possibilités d'escalade de privilèges à l'intérieur du conteneur.

### 9.4 Gestion des capacités Linux

La configuration utilise :

```yaml
capabilities:
  drop:
    - ALL
  add:
    - CHOWN
    - NET_BIND_SERVICE
    - SETGID
    - SETUID
```

Le principe consiste à supprimer toutes les capacités Linux par défaut, puis à réintroduire uniquement celles qui ont été retenues pour le fonctionnement de l'application.

- `drop: ALL` retire toutes les capacités initialement accordées.
- `CHOWN` autorise les changements de propriétaire de fichiers.
- `NET_BIND_SERVICE` autorise la liaison à certains ports privilégiés.
- `SETGID` autorise certains changements d'identifiant de groupe.
- `SETUID` autorise certains changements d'identifiant utilisateur.

Cette approche applique le principe du moindre privilège. Elle réduit les permissions disponibles pour le processus NGINX.

### 9.5 Application du profil Seccomp

La configuration du Pod comprend :

```yaml
seccompProfile:
  type: RuntimeDefault
```

Seccomp est un mécanisme de sécurité du noyau Linux qui permet de contrôler les appels système accessibles aux processus.

Le profil `RuntimeDefault` demande l'utilisation du profil Seccomp par défaut fourni par l'environnement d'exécution des conteneurs.

Il contribue à limiter les appels système disponibles pour les processus du conteneur.

### 9.6 Limitation des ressources

Le Deployment définit les ressources suivantes :

```yaml
resources:
  requests:
    cpu: 25m
    memory: 32Mi
  limits:
    cpu: 250m
    memory: 128Mi
```

Les valeurs ont les significations suivantes :

- `requests.cpu: 25m` : demande minimale de 25 milliCPU pour la planification du Pod.
- `requests.memory: 32Mi` : demande de 32 Mio de mémoire.
- `limits.cpu: 250m` : limite de consommation CPU fixée à 250 milliCPU.
- `limits.memory: 128Mi` : limite mémoire fixée à 128 Mio.

Les requests servent notamment au planificateur pour déterminer si un nœud dispose des ressources nécessaires.

Les limits encadrent la consommation du conteneur. Une limite mémoire dépassée peut entraîner l'arrêt du conteneur par le mécanisme OOM du système.

### 9.7 Désactivation du montage automatique du jeton de compte de service

La configuration du Pod contient :

```yaml
automountServiceAccountToken: false
```

Par défaut, Kubernetes peut monter automatiquement dans un Pod un jeton associé à son compte de service.

Ce jeton peut être utilisé pour communiquer avec l'API Kubernetes, selon les autorisations accordées.

Dans ce laboratoire, l'application NGINX n'a pas besoin d'interroger l'API Kubernetes. La désactivation du montage automatique permet donc de réduire les informations d'authentification disponibles dans le conteneur.

### 9.8 Gestion des répertoires temporaires

La configuration utilise deux volumes `emptyDir` :

```yaml
volumes:
  - name: nginx-cache
    emptyDir: {}
  - name: nginx-run
    emptyDir: {}
```

Ils sont montés dans les répertoires suivants :

```yaml
volumeMounts:
  - name: nginx-cache
    mountPath: /var/cache/nginx
  - name: nginx-run
    mountPath: /run
```

Ces volumes fournissent des espaces temporaires accessibles en écriture à l'application.

Leur utilisation évite de dépendre directement de répertoires de l'image qui peuvent être en lecture seule ou ne pas être accessibles à l'utilisateur non privilégié.

Les données stockées dans un volume `emptyDir` sont temporaires et sont supprimées lorsque le Pod est supprimé.

---

## 10. Vérification de l'exécution non privilégiée

Une fois la configuration de sécurité appliquée, il est nécessaire de vérifier que les conteneurs fonctionnent réellement avec l'identité prévue.

La commande de vérification utilisée est :

```bash
kubectl exec <nom-du-pod> -- id
```

Il faut remplacer `<nom-du-pod>` par le nom réel d'un Pod NGINX.

La commande `kubectl exec` exécute une commande à l'intérieur du conteneur ciblé.

La commande `id` affiche l'identifiant de l'utilisateur et les groupes auxquels il appartient.

Le résultat observé pendant le test était :

```text
uid=101(nginx) gid=101(nginx) groups=101(nginx)
```

Ce résultat confirme que le processus exécuté dans le conteneur utilise l'utilisateur NGINX avec l'identifiant 101 et non l'utilisateur root.

Un Pod de test indépendant, nommé `nginx-nonroot-test`, a également été utilisé pour vérifier cette configuration.

Son manifeste est conservé dans :

`manifests/nginx-nonroot-test.yaml`

Le Pod de test a été observé à l'état `Running` et `Ready`.

Cette vérification confirme le fonctionnement de la configuration non privilégiée dans l'environnement testé. Elle ne remplace pas une analyse complète des permissions et des comportements de l'application.

---

## 11. Analyse des vulnérabilités avec Trivy

### 11.1 Objectif de l'analyse

La configuration sécurisée d'un conteneur ne suffit pas à garantir que l'image utilisée ne contient aucune vulnérabilité.

Une image peut intégrer des bibliothèques, des paquets système ou des dépendances présentant des failles connues.

Trivy est un outil d'analyse de sécurité qui permet d'identifier les vulnérabilités connues dans les images de conteneurs.

L'analyse réalisée dans ce laboratoire porte sur l'image :

```text
nginx:1.28
```

L'image analysée est basée sur Debian 13.4.

### 11.2 Exécution d'une analyse

Pour reproduire une analyse de l'image, la commande suivante peut être utilisée :

```bash
trivy image nginx:1.28
```

Cette commande demande à Trivy d'analyser l'image et de rechercher les vulnérabilités répertoriées dans ses bases de données.

Les résultats peuvent varier selon la date de l'analyse, la version de Trivy et les mises à jour de ses bases de données.

Pour conserver une trace des résultats, il est recommandé d'enregistrer la sortie dans un fichier :

```bash
trivy image nginx:1.28 --format table
```

Pour produire un rapport JSON exploitable :

```bash
trivy image nginx:1.28 --format json --output trivy-nginx-report.json
```

Ces commandes constituent des commandes de reproduction et de conservation des résultats. Les rapports doivent être générés dans l'environnement où Trivy est installé.

### 11.3 Interprétation des résultats

Les résultats présentés dans le support de présentation du laboratoire indiquent :

- 232 vulnérabilités détectées ;
- 164 vulnérabilités de niveau HIGH ou CRITICAL avec un correctif disponible.

Une analyse antérieure, effectuée le 23 octobre 2026, avait produit des résultats différents : 82 vulnérabilités UNKNOWN, 247 LOW, 310 MEDIUM, 190 HIGH et 10 CRITICAL.

Ces résultats ne doivent pas être additionnés ni présentés comme un seul scan. Ils correspondent à des analyses différentes et peuvent varier en fonction des versions de l'image et des bases de vulnérabilités utilisées.

La présence de vulnérabilités dans une image ne signifie pas automatiquement qu'elles sont exploitables dans le contexte du laboratoire. Il faut examiner chaque vulnérabilité, sa sévérité, les versions corrigées et les conditions d'exploitation.

### 11.4 Mesures à envisager

À la suite d'une analyse Trivy, plusieurs actions peuvent être envisagées :

- vérifier si une version corrigée des paquets concernés est disponible ;
- mettre à jour l'image de base ;
- reconstruire l'image lorsque cela est nécessaire ;
- utiliser une image maintenue et provenant d'une source fiable ;
- refaire une analyse après les mises à jour ;
- conserver les rapports pour suivre l'évolution des vulnérabilités.

L'analyse démontre que la sécurité d'un conteneur dépend à la fois de sa configuration d'exécution et de la qualité de l'image utilisée.

---

## 12. Vérifications finales du laboratoire

Une série de commandes permet de vérifier l'état final des ressources Kubernetes.

### 12.1 Vérification des nœuds

```bash
kubectl get nodes -o wide
```

Cette commande permet de vérifier que les trois nœuds sont présents et disponibles.

### 12.2 Vérification du Deployment

```bash
kubectl get deployments
kubectl describe deployment nginx-demo
```

Ces commandes permettent de confirmer que le Deployment existe et que le nombre de réplicas disponibles correspond au nombre souhaité.

### 12.3 Vérification des Pods

```bash
kubectl get pods -o wide
```

Le résultat final observé a montré les six Pods NGINX à l'état `Running` et prêts à recevoir du trafic.

Un Pod supplémentaire, `nginx-nonroot-test`, était également à l'état `Running`.

Les diagnostics ont également montré des redémarrages antérieurs des nœuds. Les événements Kubernetes indiquaient des redémarrages des nœuds et des recréations de l'environnement d'exécution des Pods (*SandboxChanged*). Les compteurs de redémarrage observés ne signifiaient donc pas nécessairement que les Pods étaient en panne au moment de la vérification.

### 12.4 Vérification du Service

```bash
kubectl get services
kubectl describe service nginx-service
```

Ces commandes permettent de vérifier la présence du Service et ses paramètres réseau.

### 12.5 Vérification des événements

```bash
kubectl get events --sort-by=.lastTimestamp
```

Cette commande affiche les événements Kubernetes classés selon leur date.

Elle est utile pour comprendre les problèmes de planification, les redémarrages, les changements de sandbox et les opérations de création ou de démarrage des conteneurs.

---

## 13. Difficultés rencontrées et observations

### 13.1 Différence entre un conteneur Docker et un nœud Kubernetes Kind

Dans ce laboratoire, les nœuds Kind sont eux-mêmes des conteneurs Docker.

Cela signifie que les conteneurs Docker visibles avec `docker ps` ne représentent pas nécessairement les applications NGINX. Certains correspondent aux nœuds du cluster Kubernetes.

Les applications NGINX sont gérées par Kubernetes et exécutées à l'intérieur des nœuds Kind.

### 13.2 État des Pods pendant les redémarrages

Lors de certaines vérifications, les événements ont indiqué que les nœuds avaient redémarré.

Les Pods ont alors connu des changements de sandbox et certains conteneurs ont été redémarrés.

Il est donc important de ne pas interpréter une seule sortie de `kubectl get pods` comme un état permanent. Il faut également consulter le Deployment, les événements et les vérifications effectuées après stabilisation du cluster.

La vérification finale a confirmé que les six réplicas NGINX étaient disponibles.

### 13.3 Limites de l'exposition réseau

Le Service utilisé est de type `ClusterIP`. Il est donc destiné à être accessible à l'intérieur du cluster.

Le test depuis le poste local a été réalisé au moyen de `kubectl port-forward`.

Ce mécanisme est adapté à un laboratoire et à des tests ponctuels. Il ne constitue pas une configuration complète d'exposition d'une application en production.

### 13.4 Limites de la configuration de sécurité

Les mesures appliquées réduisent certains risques liés aux privilèges du conteneur et à sa consommation de ressources.

Cependant, elles ne couvrent pas tous les aspects de la sécurité Kubernetes.

Par exemple, aucune NetworkPolicy n'a été appliquée dans ce laboratoire. Il ne faut donc pas considérer que les communications réseau entre les Pods sont filtrées par des règles NetworkPolicy.

D'autres mesures pourraient être étudiées dans un environnement plus avancé : gestion des secrets, politiques réseau, contrôle d'accès RBAC, admission control, analyse continue des images et surveillance des événements.

---

## 14. Bilan du laboratoire

Ce laboratoire a permis de mettre en place un cluster Kubernetes local composé d'un control-plane et de deux workers à l'aide de Kind.

L'application NGINX a été déployée au moyen d'un Deployment comportant six réplicas. Un Service de type ClusterIP a été configuré afin de fournir un point d'accès stable aux Pods. L'accès à l'application depuis la machine locale a été vérifié avec `kubectl port-forward`.

La configuration des Pods a ensuite été renforcée par plusieurs mesures : exécution avec un utilisateur non privilégié, désactivation de l'élévation de privilèges, suppression des capacités Linux par défaut, utilisation de Seccomp, limitation des ressources et désactivation du montage automatique du jeton de compte de service.

Les vérifications ont confirmé l'exécution de NGINX avec l'identifiant utilisateur 101 et la disponibilité des six réplicas. L'analyse Trivy a enfin mis en évidence la nécessité de contrôler les vulnérabilités présentes dans les images utilisées.

Le laboratoire montre ainsi que Kubernetes ne se limite pas au lancement de conteneurs. Il assure également leur orchestration, leur supervision et le maintien de l'état souhaité. La sécurité doit toutefois être prise en compte à plusieurs niveaux : configuration des Pods, privilèges Linux, ressources, réseau et qualité des images.

---

## 15. Commandes principales utilisées ou à conserver pour reproduire le laboratoire

Cette section regroupe les commandes utiles pour reprendre les principales opérations. Certaines sont des commandes de vérification ou de reproduction, et ne constituent pas nécessairement une transcription exacte de toutes les commandes historiques.

### Vérification des outils

```bash
docker --version
docker compose version
kind version
kubectl version --client
docker ps
```

### Création et vérification du cluster

```bash
kind create cluster --config cluster-3-noeuds.yaml --wait 120s
kubectl cluster-info
kubectl get nodes -o wide
```

### Déploiement et vérification de NGINX

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl describe deployment nginx-demo
kubectl rollout status deployment/nginx-demo
```

### Vérification du Service et accès à NGINX

```bash
kubectl get services
kubectl describe service nginx-service
kubectl port-forward service/nginx-service 8080:80
```

### Vérification de la sécurité

```bash
kubectl exec <nom-du-pod> -- id
kubectl get pods -o wide
kubectl describe deployment nginx-demo
```

### Vérification des événements

```bash
kubectl get events --sort-by=.lastTimestamp
```

### Analyse de l'image

```bash
trivy image nginx:1.28
```

---

**Fin du journal du projet.**
