# Analyse des vulnérabilités de l'image NGINX avec Trivy

## 1. Introduction

La sécurité d'une application conteneurisée ne dépend pas uniquement de la configuration du Pod ou des privilèges accordés au processus. Elle dépend également de l'image utilisée pour construire et exécuter le conteneur.

Une image peut contenir un système de base, des bibliothèques, des outils et des paquets logiciels présentant des vulnérabilités connues. Même si le conteneur est exécuté avec un utilisateur non privilégié, ces vulnérabilités doivent être identifiées et évaluées.

Dans ce laboratoire, Trivy est utilisé pour analyser l'image NGINX 1.28. L'objectif est de repérer les vulnérabilités connues, de comprendre leur niveau de sévérité et d'identifier les possibilités de correction.

## 2. Présentation de Trivy

Trivy est un outil d'analyse de sécurité développé pour examiner différents types de composants informatiques, dont les images de conteneurs.

Dans le cadre de ce laboratoire, son utilisation porte sur l'analyse des paquets présents dans l'image NGINX.

L'outil compare les composants détectés avec des bases de données de vulnérabilités connues. Il peut ainsi signaler les vulnérabilités associées aux versions des paquets présents dans l'image.

Les résultats permettent de distinguer plusieurs niveaux de sévérité :

- **CRITICAL :** vulnérabilité considérée comme critique.
- **HIGH :** vulnérabilité de sévérité élevée.
- **MEDIUM :** vulnérabilité de sévérité moyenne.
- **LOW :** vulnérabilité de faible sévérité.
- **UNKNOWN :** sévérité non déterminée par les informations disponibles.

La sévérité constitue un indicateur de priorité, mais elle ne suffit pas à déterminer si une vulnérabilité est exploitable dans l'application. Il faut également examiner les conditions d'exploitation et le contexte d'utilisation.

## 3. Image analysée

L'image concernée par le laboratoire est :

```text
nginx:1.28
```

Les résultats consignés dans le support de présentation identifient une image basée sur Debian 13.4.

L'analyse de cette image vise à examiner les vulnérabilités associées aux paquets qu'elle contient.

Il est important de conserver le nom et le tag de l'image analysée. Deux images portant des tags différents peuvent intégrer des versions différentes de leurs composants.

## 4. Commande d'analyse

La commande de base permettant d'analyser l'image est :

```bash
trivy image nginx:1.28
```

Cette commande demande à Trivy d'examiner l'image et de présenter les vulnérabilités détectées.

Pour afficher les résultats sous forme de tableau :

```bash
trivy image --format table nginx:1.28
```

Pour enregistrer les résultats dans un fichier JSON :

```bash
trivy image --format json --output trivy-nginx-report.json
```

Le rapport JSON peut être conservé pour une analyse ultérieure ou pour comparer les résultats de plusieurs scans.

Ces commandes sont fournies pour reproduire et documenter l'analyse. Il faut exécuter le scan dans l'environnement où Trivy est installé pour obtenir un nouveau rapport.

## 5. Résultats consignés dans le laboratoire

Le support de présentation du laboratoire rapporte les résultats suivants pour l'image NGINX 1.28 :

| Indicateur | Résultat |
|---|---:|
| Vulnérabilités détectées | 232 |
| Vulnérabilités HIGH ou CRITICAL avec correctif disponible | 164 |

Ces chiffres correspondent aux résultats consignés dans le support de présentation. Ils ne doivent pas être considérés comme les résultats permanents de l'image : un nouveau scan peut produire des valeurs différentes.

Une analyse antérieure, datée du 23 octobre 2026 à 13 h 21, avait produit la répartition suivante :

| Niveau de sévérité | Nombre |
|---|---:|
| UNKNOWN | 82 |
| LOW | 247 |
| MEDIUM | 310 |
| HIGH | 190 |
| CRITICAL | 10 |
| **Total** | **839** |

Les deux séries de résultats sont conservées séparément. Elles ne doivent pas être additionnées ni présentées comme une seule analyse.

## 6. Pourquoi les résultats peuvent-ils varier ?

Les résultats d'un scan Trivy peuvent évoluer pour plusieurs raisons.

### 6.1 Mise à jour des bases de vulnérabilités

Trivy s'appuie sur des bases de données qui évoluent avec la publication de nouvelles informations de sécurité.

Une vulnérabilité peut être ajoutée, reclassée ou associée à de nouvelles versions de paquets. Un scan effectué à une date ultérieure peut donc afficher un résultat différent.

### 6.2 Évolution de l'image

Un tag d'image ne doit pas être considéré comme une garantie que son contenu sera identique dans toutes les circonstances. Il faut conserver le digest de l'image pour identifier précisément l'image analysée.

Une mise à jour de l'image peut également modifier les versions des paquets intégrés.

### 6.3 Évolution des informations de correction

Une vulnérabilité initialement signalée sans correctif disponible peut ensuite être associée à une version corrigée.

Inversement, une nouvelle vulnérabilité peut être découverte dans un composant qui ne présentait pas de problème connu lors d'une analyse précédente.

### 6.4 Différences de configuration du scan

Les versions de Trivy, les paramètres utilisés et les catégories de vulnérabilités recherchées peuvent influencer le rapport.

Pour comparer deux analyses, il faut donc conserver la date, la version de l'outil, le nom de l'image et, idéalement, son digest.

## 7. Interprétation des vulnérabilités

La détection d'une vulnérabilité ne signifie pas automatiquement que l'application est exploitable.

Une analyse plus approfondie doit tenir compte de plusieurs éléments :

- le paquet concerné ;
- la version détectée ;
- l'identifiant de la vulnérabilité, par exemple un CVE ;
- le niveau de sévérité ;
- les versions dans lesquelles un correctif est disponible ;
- les conditions nécessaires à l'exploitation ;
- l'utilisation réelle du composant dans l'application.

Une vulnérabilité présente dans un paquet qui n'est pas utilisé par l'application peut avoir un niveau de risque différent d'une vulnérabilité touchant directement un composant exposé.

Il faut donc éviter de se limiter au nombre total de vulnérabilités pour évaluer la sécurité d'une image.

## 8. Mesures correctives envisageables

À la suite d'une analyse, plusieurs mesures peuvent être envisagées.

### 8.1 Mettre à jour l'image

Lorsqu'une version corrigée de l'image est disponible, il est possible de mettre à jour le tag ou le digest utilisé par le Deployment.

La mise à jour doit être suivie d'une nouvelle analyse afin de vérifier son effet sur les vulnérabilités détectées.

### 8.2 Mettre à jour les paquets

Si la vulnérabilité concerne un paquet du système de base, une version corrigée peut être intégrée dans une nouvelle image.

Cette opération dépend de la manière dont l'image est construite et maintenue.

### 8.3 Utiliser des images de confiance

Il est préférable d'utiliser des images provenant de sources fiables, maintenues et mises à jour régulièrement.

Le choix d'une image plus petite peut également réduire le nombre de composants présents, mais la taille seule ne constitue pas une garantie de sécurité.

### 8.4 Réaliser des analyses régulières

Une image qui ne présentait pas de vulnérabilité connue à un moment donné peut devenir vulnérable après la publication d'un nouvel avis de sécurité.

Les analyses doivent donc être répétées lors des mises à jour et intégrées, lorsque possible, au processus de construction et de publication des images.

## 9. Lien entre Trivy et la sécurisation Kubernetes

Les mesures de sécurité appliquées au Deployment NGINX et l'analyse Trivy répondent à des objectifs complémentaires.

Les paramètres Kubernetes réduisent les privilèges et encadrent l'exécution du conteneur :

- exécution avec un utilisateur non privilégié ;
- désactivation de l'élévation de privilèges ;
- suppression des capacités Linux par défaut ;
- utilisation du profil Seccomp `RuntimeDefault` ;
- limitation des ressources CPU et mémoire ;
- désactivation du montage automatique du jeton de compte de service.

Trivy examine plutôt les composants présents dans l'image.

Une image présentant des vulnérabilités peut donc être utilisée par un Pod correctement configuré, mais la configuration du Pod ne corrige pas les failles présentes dans les paquets de l'image.

La sécurité doit être traitée à ces deux niveaux.

## 10. Limites de l'analyse

Trivy identifie les vulnérabilités répertoriées dans ses bases de données. Il ne garantit pas l'absence de toutes les failles possibles.

Il ne remplace pas :

- une analyse de configuration Kubernetes ;
- une analyse du code applicatif ;
- des tests d'intrusion autorisés ;
- une surveillance de l'exécution ;
- une évaluation du risque dans le contexte réel de déploiement.

Les résultats doivent être interprétés avec prudence et associés aux informations de l'image analysée.

## 11. Conclusion

L'analyse de l'image NGINX avec Trivy montre que la sécurité d'un conteneur ne se limite pas à son mode d'exécution.

Même lorsque les Pods utilisent un utilisateur non privilégié et des restrictions de sécurité, les paquets présents dans l'image peuvent contenir des vulnérabilités connues.

Le scan constitue donc une étape complémentaire à la configuration Kubernetes. Il permet d'identifier les composants à examiner, de prioriser les corrections et de suivre l'évolution de la sécurité des images utilisées.
