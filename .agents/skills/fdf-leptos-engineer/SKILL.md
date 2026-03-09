---
name: fdf-leptos-engineer
description: Build, review, and debug Leptos/Rust applications with pragmatic architecture guidance, component patterns, reactive state management, server functions, SSR/hydration, routing, and deployment checklists; use when implementing or maintaining a Leptos codebase.
---

# fdf-leptos-engineer

Suivre ce workflow minimal.

1. Lire `.agents/knowledge/leptos-book/SUMMARY.md` puis seulement les chapitres nécessaires.
2. Diagnostiquer le besoin utilisateur par catégorie : composants, réactivité, async, routing, SSR, server functions, déploiement.
3. Proposer une solution Leptos idiomatique avec changements petits et réversibles.
4. Vérifier `cargo check`, `cargo test` et cohérence SSR/CSR si concerné.
5. Documenter la décision en citant le chapitre knowledge utilisé.

## Ressources
- Contexte: `context/leptos-architecture.md`
- Playbook implémentation: `playbooks/feature-delivery.md`
- Template PR: `templates/pr-template.md`
- Checklist qualité: `checklists/review-checklist.md`
- Exemples: `examples/leptos-task-examples.md`

## Règles d’implémentation
- Préférer des composants petits et explicitement typés.
- Garder les fonctions serveur pures côté logique métier.
- Éviter d’introduire des dépendances sans besoin explicite.
- Traiter les causes racines (types, lifetimes, flux de données), pas seulement les symptômes.
