# Tests et résultats du laboratoire

## 1. Objectif

Ce document présente les principales vérifications réalisées pendant le laboratoire CR380. Il décrit les objectifs des tests, les commandes utilisées et les résultats observés.

Les tests portent sur le fonctionnement du cluster, le déploiement de NGINX, la disponibilité des réplicas, l'accès à l'application par un Service Kubernetes et l'application de mesures de sécurité.

Les résultats rapportés correspondent aux observations consignées pendant le laboratoire. Ils ne doivent pas être interprétés comme une garantie de fonctionnement dans toutes les conditions.

## 2. Test de disponibilité du cluster

### Objectif

Vérifier que Kind a correctement créé les trois nœuds et que Kubernetes peut les utiliser.

### Commandes

```bash
kubectl cluster-info
kubectl get nodes -o wide
```

### Résultat observé

Le cluster `orchestration-demo` comporte trois nœuds :

- `orchestration-demo-control-plane`
- `orchestration-demo-worker`
- `orchestration-demo-worker2`

Les nœuds utilisent Kubernetes v1.34.0.

### Interprétation

La présence des trois nœuds confirme que la configuration Kind a été prise en compte. Leur état `Ready`, lorsqu'il est affiché, indique qu'ils sont disponibles pour participer au fonctionnement du cluster.

## 3. Test du Deployment NGINX

### Objectif

Vérifier que le Deployment `nginx-demo` est créé et que Kubernetes maintient le nombre de réplicas demandé.

### Commandes

```bash
kubectl get deployments
kubectl describe deployment nginx-demo
```

### Résultat observé

La configuration finale du Deployment prévoit six réplicas de NGINX utilisant l'image `nginx:1.28`.

La vérification finale a indiqué :

- 6 réplicas souhaités ;
- 6 réplicas à jour ;
- 6 réplicas disponibles ;
- 0 réplicas indisponible.

### Interprétation

Le Deployment a atteint l'état souhaité. Kubernetes a réussi à maintenir les six instances disponibles au moment de la vérification.

## 4. Test de l'état des Pods

### Objectif

Vérifier que les Pods NGINX sont créés, démarrés et prêts.

### Commande

```bash
kubectl get pods -o wide
```

### Résultat observé

Les six Pods associés au Deployment NGINX ont été observés à l'état `Running` et `Ready` (`1/1`).

Un Pod de test supplémentaire, nommé `nginx-nonroot-test`, a également été observé à l'état `Running` et `Ready`.

Les Pods étaient distribués sur les deux nœuds workers.

### Interprétation

L'état `Running` indique que les conteneurs du Pod sont en cours d'exécution. L'indication `1/1` signifie que le conteneur attendu dans le Pod est prêt.

La répartition des Pods sur les workers montre que Kubernetes peut planifier des charges de travail sur plusieurs nœuds.

La distribution exacte dépend toutefois du planificateur et des contraintes de placement. Elle n'est pas nécessairement équilibrée à chaque déploiement.

## 5. Test du Service Kubernetes

### Objectif

Vérifier que le Service `nginx-service` existe et sélectionne les Pods NGINX.

### Commandes

```bash
kubectl get services
kubectl describe service nginx-service
```

### Résultat observé

Le Service `nginx-service` est configuré avec le type `ClusterIP`.

Il utilise le port TCP 80 et sélectionne les Pods portant le label `app: nginx-demo`.

### Interprétation

Le Service fournit une adresse logique stable pour accéder aux Pods correspondant au sélecteur.

Contrairement à une adresse IP individuelle de Pod, le Service n'est pas directement lié à une seule instance NGINX.

## 6. Test d'accès depuis la machine locale

### Objectif

Vérifier qu'il est possible d'accéder à l'application NGINX depuis le navigateur de la machine hôte.

### Commande

```bash
kubectl port-forward service/nginx-service 8080:80
```

### Procédure

1. Exécuter la commande dans un terminal.
2. Laisser le processus actif.
3. Ouvrir un navigateur Web.
4. Accéder à `http://localhost:8080`.

### Résultat observé

La page d'accueil NGINX (*Welcome to nginx!*) a été affichée dans le navigateur.

Un essai distinct avec `curl` a également été réalisé, mais une réponse HTTP 404 a été observée à cette occasion. Il ne faut donc pas présenter cet essai comme une validation HTTP 200.

### Interprétation

L'affichage de la page d'accueil dans le navigateur confirme que le chemin d'accès testé par `port-forward` a permis de joindre l'application.

La réponse 404 obtenue lors de l'autre essai doit être conservée comme observation distincte. Elle peut dépendre de la requête exacte envoyée ou du chemin demandé. Sans le détail de cette requête et de son contexte, il n'est pas possible d'en tirer une conclusion plus précise.

## 7. Test de l'identité utilisateur du conteneur

### Objectif

Vérifier que le conteneur NGINX ne fonctionne pas avec l'identité root.

### Commande

```bash
kubectl exec <nom-du-pod> -- id
```

### Résultat observé

Le résultat obtenu pendant le test était :

```text
uid=101(nginx) gid=101(nginx) groups=101(nginx)
```

### Interprétation

L'identifiant utilisateur affiché est 101 et correspond à l'utilisateur NGINX de l'image utilisée.

Ce résultat confirme que le conteneur testé fonctionne avec l'identité non privilégiée configurée dans le manifeste.

## 8. Test du Pod indépendant nginx-nonroot-test

### Objectif

Vérifier séparément le fonctionnement d'un Pod NGINX avec les paramètres de sécurité retenus.

### Ressource

`manifests/nginx-nonroot-test.yaml`

### Commandes de vérification

```bash
kubectl get pods -o wide
kubectl describe pod nginx-nonroot-test
```

### Résultat observé

Le Pod `nginx-nonroot-test` a été observé à l'état `Running` et `Ready`.

### Interprétation

Le test confirme que la configuration du Pod indépendant a permis le démarrage de NGINX dans l'environnement du laboratoire.

La vérification de l'identité doit être effectuée avec `kubectl exec ... -- id` pour confirmer l'utilisateur réellement utilisé.

## 9. Vérification des événements et redémarrages

### Objectif

Comprendre les redémarrages observés sur les Pods et vérifier si le cluster a connu des événements particuliers.

### Commande

```bash
kubectl get events --sort-by=.lastTimestamp
```

### Résultat observé

Les événements ont indiqué le redémarrage des trois nœuds du cluster. Des événements `Rebooted` et `SandboxChanged` ont été observés, suivis de nouvelles opérations de création et de démarrage des conteneurs.

Des compteurs de redémarrage ont également été visibles dans la liste des Pods après ces événements.

### Interprétation

Ces observations montrent qu'un redémarrage d'un nœud peut entraîner la recréation de l'environnement d'exécution des Pods et le redémarrage de leurs conteneurs.

Un compteur de redémarrage ne signifie pas nécessairement qu'un Pod est en panne au moment de la consultation. Il faut examiner son état actuel, sa disponibilité et les événements associés.

La vérification finale a confirmé six réplicas NGINX disponibles.

## 10. Synthèse des tests

| Test | Résultat observé | Conclusion |
|---|---|---|
| Création du cluster | Trois nœuds présents | Cluster créé |
| Vérification des nœuds | Nœuds disponibles lors de la vérification | Cluster opérationnel |
| Deployment NGINX | 6 réplicas disponibles | Déploiement réussi |
| Pods NGINX | 6 Pods Running et Ready | Application opérationnelle |
| Service | ClusterIP sur TCP/80 | Service configuré |
| Accès navigateur | Page NGINX affichée | Accès local validé |
| Identité du conteneur | UID/GID 101 | Exécution non-root confirmée pour le Pod testé |
| Pod de test | Running et Ready | Configuration de test démarrée |
| Événements | Redémarrages de nœuds et changements de sandbox | Événements diagnostiqués |

## 11. Limites des tests

Les vérifications réalisées valident le fonctionnement de l'application dans l'environnement local du laboratoire.

Elles ne constituent pas une campagne complète de tests de charge, de haute disponibilité ou de sécurité.

Aucune NetworkPolicy n'a été appliquée. Le filtrage des communications entre Pods par ce mécanisme n'a donc pas été testé.

Le test par `port-forward` ne représente pas non plus une configuration d'exposition destinée à la production.

Enfin, les résultats de Trivy sont traités séparément dans `analyse-trivy.md`, car ils dépendent de la version de l'image et des bases de données de vulnérabilités utilisées.

## 12. Conclusion

Les tests réalisés ont permis de vérifier les principales fonctions mises en œuvre dans le laboratoire : création du cluster, déploiement de plusieurs réplicas, distribution des Pods, exposition interne par Service et accès local à NGINX.

Les vérifications de sécurité ont également confirmé l'utilisation d'un utilisateur non privilégié dans le conteneur testé.

Les observations liées aux redémarrages ont montré l'intérêt de consulter les événements Kubernetes en complément de l'état courant des Pods. Cette démarche permet de distinguer un problème toujours actif d'un événement passé suivi d'un retour à un état opérationnel.
