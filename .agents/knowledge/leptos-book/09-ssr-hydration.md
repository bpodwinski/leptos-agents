# 09 — SSR & hydration

## Objectif
Garantir un rendu initial stable puis une reprise client correcte.

## Points clés
- SSR fournit HTML initial, hydration connecte l’interactivité.
- Le markup initial doit être déterministe des deux côtés.
- Éviter dépendances à l’heure locale, random non seedé, ou APIs navigateur côté SSR.
- Surveiller les mismatchs de nœuds lors de la reprise.

## Bonnes pratiques
- Encapsuler le code browser-only.
- Tester en conditions réelles serveur + client.
- Diagnostiquer les diffs de rendu avant d’ajouter des contournements.
