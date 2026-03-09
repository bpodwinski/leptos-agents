# Exemples de tâches

## Exemple 1: composant formulaire
- **Demande**: créer un formulaire login avec validation basique.
- **Attendu**: composant Leptos, signaux pour champs/erreurs, appel server function, état loading.

## Exemple 2: liste paginée async
- **Demande**: afficher des items paginés avec recherche.
- **Attendu**: `Resource` pour fetch, UI loading/error/empty, séparation composant vue et logique data.

## Exemple 3: bug hydration
- **Demande**: corriger un mismatch SSR/client.
- **Attendu**: supprimer source non déterministe côté rendu initial, préserver markup stable.
