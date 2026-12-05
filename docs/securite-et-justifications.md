# Mesures de sécurité et justifications techniques

## 1. Introduction

La sécurisation des conteneurs Kubernetes consiste à réduire les privilèges accordés aux applications, à limiter leur consommation de ressources et à contrôler les possibilités d'interaction avec le système hôte et l'API Kubernetes.

Dans ce laboratoire, plusieurs paramètres de sécurité ont été appliqués au Deployment NGINX et à son Pod de test.

Les choix effectués reposent principalement sur le principe du moindre privilège : un conteneur ne devrait disposer que des permissions nécessaires à son fonctionnement.

Ce document présente les mesures configurées, leur rôle et les limites à prendre en compte.

## 2. Exécution avec un utilisateur non privilégié

### Configuration

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 101
  runAsGroup: 101
  fsGroup: 101
```

### Justification

L'utilisateur root possède des privilèges importants dans l'environnement Linux. Exécuter une application avec cet utilisateur augmente les conséquences potentielles d'une compromission du processus.

Le paramètre `runAsNonRoot: true` demande à Kubernetes de ne pas exécuter le conteneur avec l'utilisateur root.

`runAsUser: 101` définit l'identifiant utilisateur utilisé par le processus. `runAsGroup: 101` définit son groupe principal.

`fsGroup: 101` permet de définir le groupe associé à l'accès aux volumes pris en charge par ce mécanisme.

Dans l'environnement du laboratoire, l'identifiant 101 correspond à l'utilisateur NGINX utilisé par l'image.

### Bénéfice

Cette configuration réduit les privilèges disponibles dans le conteneur et limite les conséquences potentielles d'une compromission de l'application.

Elle ne constitue toutefois pas une isolation complète du système hôte.

## 3. Désactivation de l'élévation de privilèges

### Configuration

```yaml
allowPrivilegeEscalation: false
```

### Justification

L'élévation de privilèges peut permettre à un processus d'obtenir des permissions supplémentaires par certains mécanismes Linux.

Le paramètre `allowPrivilegeEscalation: false` interdit cette possibilité pour le processus du conteneur dans le cadre prévu par Kubernetes et le runtime.

### Bénéfice

Cette mesure réduit les possibilités d'augmentation des privilèges à l'intérieur du conteneur.

Elle complète l'exécution avec un utilisateur non privilégié.

## 4. Réduction des capacités Linux

### Configuration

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

### Justification

Linux utilise des capacités pour répartir certaines opérations privilégiées entre différents droits.

Au lieu d'accorder l'ensemble des capacités disponibles, la configuration supprime d'abord toutes les capacités avec `drop: ALL`, puis ajoute une liste restreinte.

Les capacités retenues sont :

- `CHOWN` : autorise certaines modifications de propriétaire de fichiers ;
- `NET_BIND_SERVICE` : autorise la liaison à des ports privilégiés ;
- `SETGID` : autorise certains changements d'identifiant de groupe ;
- `SETUID` : autorise certains changements d'identifiant utilisateur.

### Bénéfice

Cette approche applique le principe du moindre privilège et réduit les opérations privilégiées accessibles au processus.

La liste des capacités doit néanmoins être vérifiée par rapport aux besoins réels de l'application. Une capacité qui n'est pas nécessaire devrait être retirée après validation du fonctionnement.

## 5. Utilisation du profil Seccomp

### Configuration

```yaml
seccompProfile:
  type: RuntimeDefault
```

### Justification

Seccomp est un mécanisme de sécurité du noyau Linux qui permet de filtrer les appels système accessibles à un processus.

Le profil `RuntimeDefault` demande l'application du profil Seccomp fourni par défaut par l'environnement d'exécution des conteneurs.

### Bénéfice

La réduction des appels système disponibles limite certaines possibilités d'interaction avec le noyau.

Le profil utilisé dépend toutefois du runtime et de sa configuration. Il ne faut pas supposer que tous les environnements appliquent exactement le même ensemble de règles.

## 6. Limitation des ressources CPU et mémoire

### Configuration

```yaml
resources:
  requests:
    cpu: 25m
    memory: 32Mi
  limits:
    cpu: 250m
    memory: 128Mi
```

### Justification

Les ressources CPU et mémoire d'un nœud Kubernetes sont partagées entre les Pods qui y sont exécutés.

Sans limites adaptées, un conteneur peut consommer une quantité excessive de ressources et affecter les autres applications.

Les requests indiquent les ressources demandées pour la planification du Pod. Les limits définissent les plafonds de consommation.

Dans cette configuration :

- le conteneur demande 25 milliCPU ;
- il demande 32 Mio de mémoire ;
- sa consommation CPU est limitée à 250 milliCPU ;
- sa consommation mémoire est limitée à 128 Mio.

### Bénéfice

Ces paramètres encadrent la consommation du conteneur et aident Kubernetes à planifier les charges de travail.

Une limite CPU peut entraîner une limitation de la fréquence d'exécution du processus (*throttling*). Une limite mémoire dépassée peut provoquer l'arrêt du conteneur par le mécanisme OOM.

Les valeurs doivent être adaptées aux besoins réels de l'application et validées par des tests.

## 7. Désactivation du montage automatique du jeton de compte de service

### Configuration

```yaml
automountServiceAccountToken: false
```

### Justification

Un Pod peut recevoir automatiquement un jeton associé à son compte de service. Ce jeton peut servir à s'authentifier auprès de l'API Kubernetes.

L'application NGINX du laboratoire n'a pas besoin de communiquer avec l'API Kubernetes pour servir des pages Web.

Désactiver le montage automatique évite donc de fournir inutilement ce jeton au conteneur.

### Bénéfice

Cette mesure réduit la présence d'informations d'authentification dans le Pod et limite les possibilités d'utilisation du compte de service en cas de compromission du conteneur.

## 8. Gestion des répertoires accessibles en écriture

### Configuration

```yaml
volumes:
  - name: nginx-cache
    emptyDir: {}
  - name: nginx-run
    emptyDir: {}
```

Montages associés :

```yaml
volumeMounts:
  - name: nginx-cache
    mountPath: /var/cache/nginx
  - name: nginx-run
    mountPath: /run
```

### Justification

Une application exécutée avec un utilisateur non privilégié ne doit pas nécessairement disposer d'un accès en écriture à l'ensemble du système de fichiers.

NGINX peut avoir besoin d'écrire dans certains répertoires, notamment pour son cache et ses fichiers d'exécution.

Les volumes `emptyDir` fournissent des espaces temporaires associés au cycle de vie du Pod.

### Bénéfice

Cette configuration permet de fournir à l'application les répertoires dont elle a besoin sans lui accorder un accès général en écriture au système de fichiers de l'image.

Les données de ces volumes sont temporaires et disparaissent lorsque le Pod est supprimé.

## 9. Synthèse des mesures configurées

| Mesure | Paramètre | Objectif |
|---|---|---|
| Utilisateur non privilégié | `runAsNonRoot: true` | Éviter l'exécution en root |
| Identité utilisateur | `runAsUser: 101` | Utiliser l'utilisateur NGINX |
| Groupe principal | `runAsGroup: 101` | Définir le groupe du processus |
| Groupe des volumes | `fsGroup: 101` | Gérer l'accès aux volumes compatibles |
| Pas d'élévation | `allowPrivilegeEscalation: false` | Limiter l'augmentation des privilèges |
| Capacités Linux | `drop: ALL` puis ajout ciblé | Réduire les permissions |
| Seccomp | `RuntimeDefault` | Filtrer les appels système |
| Ressources | requests et limits | Encadrer CPU et mémoire |
| Jeton de service | `automountServiceAccountToken: false` | Éviter un jeton inutile |
| Volumes temporaires | `emptyDir` | Fournir des espaces d'écriture ciblés |

## 10. Mesures complémentaires non mises en œuvre

Les mesures précédentes renforcent la configuration du conteneur, mais elles ne couvrent pas toutes les dimensions de la sécurité Kubernetes.

Plusieurs mécanismes complémentaires pourraient être ajoutés dans un environnement plus avancé.

### 10.1 NetworkPolicy

Les NetworkPolicies permettent de contrôler les communications réseau entre les Pods et certains points d'accès du cluster.

Aucune NetworkPolicy n'a été appliquée dans ce laboratoire. Il ne faut donc pas considérer que les communications entre les Pods sont filtrées par des règles de ce type.

### 10.2 Contrôle d'accès RBAC

RBAC (*Role-Based Access Control*) permet de contrôler les actions autorisées aux utilisateurs et aux comptes de service sur les ressources Kubernetes.

Une configuration RBAC adaptée permettrait de limiter les droits d'administration aux seules opérations nécessaires.

### 10.3 Gestion des secrets

Les mots de passe, clés et autres informations sensibles ne devraient pas être intégrés directement dans les images ou les fichiers de configuration versionnés.

Une gestion dédiée des secrets permettrait de mieux contrôler leur stockage et leur distribution.

### 10.4 Analyse continue des images

L'analyse Trivy du laboratoire constitue une vérification ponctuelle de l'image NGINX.

Une démarche plus avancée consisterait à intégrer l'analyse des images au processus de construction et de déploiement afin de détecter les nouvelles vulnérabilités avant leur mise en production.

## 11. Limites des mesures

Aucune mesure prise isolément ne garantit la sécurité complète d'un conteneur.

L'exécution non privilégiée ne corrige pas les vulnérabilités de l'image. Seccomp ne remplace pas les contrôles réseau. Les limites de ressources ne protègent pas contre toutes les attaques. La désactivation du jeton de service ne remplace pas une configuration RBAC appropriée.

La sécurité doit être envisagée comme un ensemble de contrôles complémentaires, appliqués au niveau de l'image, du conteneur, du Pod, du cluster et de l'infrastructure.

## 12. Conclusion

Les paramètres appliqués au Deployment NGINX réduisent les privilèges accordés au conteneur et encadrent son fonctionnement.

L'utilisation d'un utilisateur non privilégié, la suppression des capacités Linux par défaut, la désactivation de l'élévation de privilèges, le profil Seccomp et les limites de ressources contribuent à réduire la surface d'attaque.

Ces mesures doivent être complétées par une gestion rigoureuse des images, des accès, des secrets et des communications réseau pour obtenir une posture de sécurité plus complète.
