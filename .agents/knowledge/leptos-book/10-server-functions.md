# 10 — Server functions

## Objectif
Relier UI Leptos et logique serveur de façon typée.

## Points clés
- Définir des fonctions serveur claires (entrées/sorties explicites).
- Valider les entrées côté serveur systématiquement.
- Remonter des erreurs structurées exploitables côté UI.
- Garder la logique métier découplée du transport.

## Bonnes pratiques
- Ne pas exposer de détails internes en erreur brute.
- Prévoir observabilité minimale (logs, corrélation).
- Tester les cas nominaux et erreurs métier.
