# Règles de développement et de maintenance M92

## 1. Avant toute intervention

- Lire `REGISTRE_TECHNIQUE_M92.md` et le registre du projet concerné.
- Examiner les fichiers réellement utilisés et identifier la version de référence.
- Comprendre les dépendances, les points d'entrée et les interactions avec WordPress, les iframes et les autres extensions.
- Reformuler le périmètre : ce qui doit changer et ce qui doit rester strictement inchangé.
- Ne pas supposer qu'un ancien correctif est présent : vérifier le code.

## 2. Pendant le développement

- Faire des changements ciblés et limités au besoin.
- Préserver les comportements existants hors périmètre.
- Éviter les réécritures globales lorsqu'une correction locale suffit.
- Tenir compte de la compatibilité mobile, de la sécurité, des performances, du cache et de la charge serveur.
- Versionner les ressources (CSS/JS) lorsque nécessaire pour maîtriser le cache.
- Ne jamais inclure de secrets ou d'identifiants sensibles dans Git.

## 3. Après chaque intervention

Mettre à jour le registre du projet et le registre général si la décision concerne plusieurs projets. Consigner :
- les fichiers et fonctions touchés ;
- la raison et la nature de la modification ;
- les erreurs rencontrées et leurs causes établies ;
- les précautions pour ne pas réintroduire ces erreurs ;
- les contrôles syntaxiques et tests réellement effectués ;
- les tests restant à effectuer.

## 4. États à distinguer

- **Hypothèse** : explication possible, non démontrée.
- **Corrigé dans le code** : modification effectuée, résultat pas nécessairement testé.
- **Testé** : test exécuté, résultat consigné.
- **Validé fonctionnellement** : tests pertinents réussis dans l'environnement concerné.
- **Non vérifié** : impossible de tester ou preuve insuffisante.

Un contrôle de syntaxe, une archive ZIP valide ou une inspection statique ne constituent pas un test fonctionnel.

## 5. Git et livraisons

- Git conserve les étapes et permet de comparer les changements.
- Un commit est un point d'enregistrement, pas une preuve de fonctionnement.
- L'utilisateur effectue les tests dans son environnement réel et confirme la validation fonctionnelle.
- Ne pas écraser une version de référence validée sans conserver un moyen clair de la retrouver.
- Les messages de commit doivent décrire exactement l'état réel.

## 6. Registres

Chaque projet important possède un registre dédié conservé avec ses fichiers. Le registre général documente les règles communes, l'architecture et les dépendances transversales. Les deux doivent rester cohérents.
