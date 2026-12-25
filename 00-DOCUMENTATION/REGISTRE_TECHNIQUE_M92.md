# Registre technique général — M92

- **Statut :** registre initial, à compléter progressivement.
- **Dépôt local prévu :** `C:\Users\Feng\Documents\GitHub\m92`
- **Dépôt GitHub :** `faon-92/m92`, branche observée : `main`.
- **Dernière mise à jour :** 25 décembre 2026.
- **Attention :** l'existence d'un dépôt Git ne constitue pas une sauvegarde distante tant que les commits ne sont pas poussés vers une origine distante.

## 1. Objet

Centraliser les décisions techniques, les précautions, les incidents et les dépendances des développements du site M92. Chaque extension ou composant important doit également conserver son propre registre détaillé dans son dossier.

## 2. Environnement connu

Informations issues des échanges avec l'utilisatrice ; à vérifier avant toute intervention :
- Site WordPress : `m92.fr`.
- Hébergement : Infomaniak.
- Thème WordPress : Twenty Twenty-Five.
- Utilisation de WPCode pour les personnalisations/snippets.
- Cache, optimisation et PWA présents sur le site ; vérifier les extensions et réglages réellement actifs avant intervention.
- Développement sur Windows 11.
- NAS Synology DS218play disponible pour les sauvegardes.
- GitHub Desktop installé et dépôt `faon-92/m92` ouvert localement.

Ne pas placer dans ce dépôt de secrets, mots de passe, clés API, jetons, exports contenant des données personnelles ou fichiers de configuration sensibles.

## 3. Règles communes impératives

Voir `REGLES_DE_DEVELOPPEMENT.md`.

Principes particulièrement importants :
- Consulter les registres et le code avant toute modification.
- Préserver les fonctionnalités hors périmètre.
- Distinguer hypothèses, corrections réalisées et validations réelles.
- Documenter les erreurs déjà rencontrées pour éviter leur réintroduction.
- Ne pas annoncer une correction comme validée sans test correspondant.
- Prévoir les effets du cache, la compatibilité mobile, la sécurité et les performances.
- Après chaque intervention, mettre à jour le registre du projet et ce registre si nécessaire.

## 4. Projets connus

État documentaire initial, non exhaustif. Les détails doivent être confirmés dans les fichiers sources avant modification.

### 4.1 M92 Matching

- Page : `m92.fr/matching/`, usage élève et intégration dans des iframes.
- Référence fonctionnelle retenue par l'utilisatrice : archive originale **v1.5.0**.
- Les versions 1.5.1 à 1.5.8 ne sont pas considérées comme références fonctionnelles fiables.
- La synchronisation mixte est considérée comme résolue après suppression d'un ancien bloc et création d'un nouveau. Ne pas la remettre en cause sans preuve nouvelle.
- L'utilisatrice demande de ne pas modifier l'affichage écran lors des corrections d'impression.
- Impression à corriger : conserver des cases de dimensions fixes et identiques ; rétablir les points bleus uniquement à l'impression, à leur position d'origine (20 px à l'extérieur) ; centrer le texte horizontalement et verticalement ; réduire individuellement la police uniquement si nécessaire, en recherchant la plus grande taille qui fait tenir tout le contenu ; retours à la ligne naturels ; ne pas couper artificiellement les mots de pinyin ; aucun texte tronqué ou débordant.
- Iframe élève : hauteur excessive/non corrigée. Le code d'intégration transmis utilise une hauteur initiale de 500 px et `overflow:hidden`. Le code Matching comporte un mécanisme `postMessage` de type `shouxie:resize` et un `ResizeObserver`. Le parent doit également écouter ce message et ajuster la hauteur.
- Iframe Miro : glisser-déposer non corrigé. Symptôme confirmé par l'utilisatrice : la case suit le pointeur mais ne se dépose pas correctement (cas C).
- Analyse antérieure du code v1.5.2 : référence à `lane` dans une portée où cette variable n'était pas définie, susceptible de provoquer une erreur dans le glisser-déposer. Cette observation doit être revalidée dans la version source avant correction.
- Aucune correction des trois problèmes (impression, hauteur iframe, dépôt Miro) n'est actuellement déclarée validée.
- Dernier code d'intégration communiqué :
  `<iframe src="https://m92.fr/matching/?view=student&source_page_id=8922&host_page_id=8922&block_id=matching-my0clli0-xamtv&m92_init=…" width="100%" height="500" style="border:0;display:block;overflow:hidden" loading="lazy" allowfullscreen></iframe>`
  Le jeton complet `m92_init` n'est pas reproduit dans ce registre.

### 4.2 M92 Cloze

- Extension pédagogique avec zone d'édition, zone d'exercice et stockage/synchronisation.
- Format d'édition connu : phrase française, tabulation, phrase chinoise avec mots manquants entre parenthèses.
- Préserver le comportement de synchronisation existant lors des évolutions.

### 4.3 M92 Scramble

- Extension pédagogique avec édition et exercice élève.
- Des évolutions antérieures ont concerné l'interface mobile, les boutons, le glisser-déposer et la synchronisation.
- Consulter le code et son registre dédié avant toute modification ; ne pas extrapoler les solutions de Scramble à Matching.

### 4.4 Pinyin

- Page pédagogique avec tableaux de 声母 et 韵母 et lecture audio.
- Structure audio à préserver : `/audio/` contient `shengmu/`, `yunmu/`, `syllables/` et `faux.wav`.
- Les fichiers de syllabes (ex. `ba1.mp3`) restent dans `/audio/syllables/`.
- Attention au cache PWA et au versionnement des ressources.

### 4.5 Shouxie

- Page de reconnaissance d'écriture chinoise.
- Des intégrations iframe et une API de reconnaissance ont été évoquées.
- Vérifier les quotas, l'authentification par domaine et la limitation des appels avant toute évolution.

### 4.6 Personnalisations WordPress

- Les snippets PHP, CSS et JavaScript peuvent avoir des effets transversaux sur plusieurs pages.
- Avant une modification globale, rechercher les sélecteurs, hooks, shortcodes et scripts concernés et vérifier leurs usages.

## 5. Historique des décisions transversales

- Préférence de l'utilisatrice : pas de thème enfant ; WPCode est privilégié pour les personnalisations WordPress.
- Préserver les fonctionnalités existantes et éviter les régressions.
- Versionner les ressources pour limiter les problèmes de cache.
- Vérifier les changements avant déploiement.
- Conserver les codes complets et les versions de référence.
- Pour chaque projet, tenir un registre technique dédié.

## 6. Journal des interventions

| Date | Projet | Intervention | État |
|---|---|---|---|
| 2026-12-25 | Organisation M92 | Création de la structure initiale du dépôt Git local et définition de la documentation centrale | En cours de mise en place |
| 2026-12-25 | Matching | Consolidation des exigences et de l'historique disponible ; analyse du mécanisme iframe | Diagnostic incomplet, aucune correction validée |

## 7. Informations à compléter

- Inventaire exact des extensions WordPress et de leurs versions.
- Liste des snippets WPCode actifs, leurs identifiants et leurs emplacements.
- Architecture réelle des iframes et script parent responsable du redimensionnement.
- Registres détaillés de Cloze, Scramble, Pinyin et Shouxie.
- Stratégie de sauvegarde et de publication du dépôt GitHub.
