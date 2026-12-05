# Sécurisation du déploiement NGINX

## 1. Objectif

L'objectif est de réduire les privilèges accordés aux conteneurs NGINX et de limiter les ressources qu'ils peuvent consommer dans le cluster Kubernetes.

La configuration repose sur plusieurs mécanismes Kubernetes : exécution avec un utilisateur non privilégié, restriction de l'escalade de privilèges, gestion des capacités Linux, profil seccomp et contrôle des ressources.

## 2. Exécution avec un utilisateur non privilégié

Les paramètres suivants sont définis dans le contexte de sécurité du Pod :

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 101
  runAsGroup: 101
  fsGroup: 101
```

`runAsNonRoot: true` demande à Kubernetes de refuser le démarrage du conteneur si celui-ci doit fonctionner avec l'utilisateur root.

`runAsUser: 101` et `runAsGroup: 101` définissent respectivement l'identifiant de l'utilisateur et celui du groupe utilisés par le processus.

Dans l'image NGINX employée pour le laboratoire, l'identifiant 101 correspond à l'utilisateur nginx. La commande `kubectl exec <nom-du-pod> -- id` a permis de vérifier l'identité effective du processus dans le conteneur.

`fsGroup: 101` définit le groupe supplémentaire associé aux volumes compatibles montés dans le Pod. Cela aide à gérer les permissions d'accès aux répertoires partagés.

## 3. Restriction de l'escalade de privilèges

Le paramètre suivant est appliqué au conteneur :

```yaml
allowPrivilegeEscalation: false
```

Il empêche le processus de gagner des privilèges supplémentaires par les mécanismes d'escalade prévus par le système Linux.

Cette restriction réduit les possibilités d'exploitation d'une vulnérabilité dans l'application.

## 4. Gestion des capacités Linux

La configuration retire d'abord toutes les capacités Linux par défaut, puis ajoute uniquement celles qui ont été retenues pour le fonctionnement du conteneur :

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

Les capacités ajoutées correspondent à des opérations précises :

- `CHOWN` : modifier le propriétaire d'un fichier ou d'un répertoire.
- `NET_BIND_SERVICE` : autoriser l'association à un port réseau privilégié.
- `SETGID` : modifier l'identifiant de groupe du processus.
- `SETUID` : modifier l'identifiant utilisateur du processus.

La suppression initiale de toutes les capacités évite de conserver inutilement les privilèges Linux qui ne sont pas explicitement retenus.

## 5. Profil seccomp

Le profil suivant est appliqué au Pod :

```yaml
seccompProfile:
  type: RuntimeDefault
```

Seccomp permet de filtrer les appels système accessibles aux processus. Avec `RuntimeDefault`, Kubernetes demande au runtime de conteneurs d'utiliser son profil seccomp par défaut.

Ce mécanisme réduit la surface d'attaque en limitant certains appels système, sans constituer à lui seul une garantie contre toutes les attaques.

## 6. Limitation des ressources

Le conteneur utilise les valeurs suivantes :

```yaml
resources:
  requests:
    cpu: 25m
    memory: 32Mi
  limits:
    cpu: 250m
    memory: 128Mi
```

Les `requests` indiquent les ressources demandées par le conteneur et servent notamment au placement des Pods par l'ordonnanceur Kubernetes.

Les `limits` définissent les plafonds de consommation. La limite CPU restreint le temps processeur disponible, tandis qu'un dépassement de la limite mémoire peut entraîner l'arrêt du conteneur par le système.

Ces paramètres contribuent à éviter qu'un conteneur consomme une part excessive des ressources disponibles sur un nœud.

## 7. Désactivation du montage automatique du jeton de service

Le manifeste contient :

```yaml
automountServiceAccountToken: false
```

Ce paramètre désactive le montage automatique du jeton du compte de service dans le Pod. Si l'application n'a pas besoin de communiquer avec l'API Kubernetes, elle n'a pas à recevoir automatiquement ce moyen d'authentification.

Cela réduit les informations d'identification disponibles à l'intérieur du conteneur.

## 8. Volumes temporaires

Deux volumes `emptyDir` sont utilisés :

```yaml
volumes:
  - name: nginx-cache
    emptyDir: {}
  - name: nginx-run
    emptyDir: {}
```

Ils sont montés respectivement dans `/var/cache/nginx` et `/run`.

Ces répertoires fournissent des espaces temporaires inscriptibles nécessaires au fonctionnement de NGINX avec les permissions configurées. Leur contenu est lié au cycle de vie du Pod et n'est pas destiné à conserver des données de manière permanente.

## 9. Vérifications réalisées

Les commandes suivantes permettent de contrôler l'état du déploiement et les paramètres appliqués :

```bash
kubectl get pods -o wide
kubectl describe deployment nginx-demo
kubectl get deployment nginx-demo -o yaml
kubectl exec <nom-du-pod> -- id
kubectl get pod nginx-nonroot-test
```

Les observations du laboratoire ont montré six réplicas NGINX disponibles et un Pod de test `nginx-nonroot-test` en état `Running` et `Ready`. La vérification de l'identité dans le conteneur a retourné l'utilisateur `nginx` avec l'UID 101.

## 10. Limites et améliorations possibles

La configuration renforce l'isolation des conteneurs, mais elle ne garantit pas à elle seule la sécurité de l'application ou du cluster.

Le laboratoire n'a pas mis en place de `NetworkPolicy`. Il ne faut donc pas considérer que les communications réseau entre les Pods sont filtrées par des règles de politique réseau.

L'analyse de l'image avec Trivy constitue une autre étape de sécurité : une configuration Kubernetes restrictive ne corrige pas les vulnérabilités présentes dans l'image utilisée. Il faut analyser les images, examiner les vulnérabilités détectées et mettre à jour les composants lorsque des versions corrigées sont disponibles.

D'autres améliorations peuvent être envisagées : définir des probes de disponibilité et de vivacité, utiliser une image minimale et maintenue, appliquer des politiques réseau compatibles avec le plugin réseau du cluster et intégrer l'analyse des images au processus de livraison.

## Conclusion

Le déploiement NGINX du laboratoire applique plusieurs contrôles complémentaires : exécution non-root, limitation des privilèges, filtrage seccomp, contrôle des ressources et désactivation du montage automatique du jeton de service. Ces mesures réduisent les risques liés à l'exécution des conteneurs, mais doivent être complétées par la gestion des vulnérabilités et la sécurisation du réseau.
