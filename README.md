# Documentation technique M92

Ce dépôt centralise la documentation, les décisions techniques et les historiques de développement du site M92.

## Organisation

- `00-DOCUMENTATION/` : registre général et règles de développement.
- `01-EXTENSIONS/` : code et documentation des extensions pédagogiques.
- `02-WORDPRESS/` : personnalisations WordPress, snippets PHP, CSS et JavaScript.
- `03-SCRIPTS/` : scripts et outils indépendants.
- `04-ARCHIVES/` : archives de référence explicitement conservées.

## Règles essentielles

1. Consulter le registre général et le registre du projet avant toute modification.
2. Identifier la version de référence et préserver les fonctions hors périmètre.
3. Distinguer hypothèse, correction réalisée et correction validée par test.
4. Mettre à jour la documentation après chaque intervention.
5. Ne jamais intégrer de mots de passe, clés API, jetons ou données personnelles.
6. Un commit Git décrit un état enregistré ; il ne signifie pas automatiquement que le code est fonctionnellement validé.

## Validation

Une modification est considérée comme fonctionnellement validée uniquement après les tests prévus et leur réussite. Les commits doivent décrire honnêtement l'état : travail en cours, correction à tester ou version validée.
