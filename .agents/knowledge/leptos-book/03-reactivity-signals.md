# 03 — Reactivity & signals

## Objectif
Gérer l’état réactif sans complexité excessive.

## Points clés
- Les `signal` stockent l’état mutable réactif.
- Les `memo` calculent des dérivés mis en cache.
- Les effets doivent rester légers et ciblés.
- Comprendre la propagation des dépendances réactives.

## Bonnes pratiques
- Localiser l’état au plus proche de son usage.
- Préférer un flux de données unidirectionnel.
- Éviter les effets avec logique métier lourde.
