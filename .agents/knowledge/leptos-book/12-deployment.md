# 12 — Deployment

## Objectif
Livrer une application Leptos stable en environnement cible.

## Points clés
- Séparer build client et build serveur selon mode choisi.
- Gérer les variables d’environnement proprement.
- Surveiller taille des assets et temps de réponse.
- Préparer stratégies rollback et logs d’exploitation.

## Bonnes pratiques
- Vérifier `cargo check`/`cargo test` en CI avant release.
- Activer un minimum de métriques et tracing.
- Documenter les commandes de déploiement reproductibles.
