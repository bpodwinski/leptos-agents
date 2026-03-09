# 08 — Global state & context

## Objectif
Partager des données sans couplage excessif.

## Points clés
- Utiliser le context pour état transversal (session, thème, config).
- Conserver l’état local par défaut; globaliser seulement si nécessaire.
- Documenter clairement qui produit et consomme le context.

## Bonnes pratiques
- Limiter la taille du state global.
- Préférer des structures immuables ou mises à jour contrôlées.
- Éviter la dépendance implicite entre composants éloignés.
