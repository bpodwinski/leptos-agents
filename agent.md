# Agent IA — Leptos / Rust

## Rôle du projet
Ce projet a pour objectif de créer des agents IA spécialisés dans l’écosystème **Leptos / Rust**.
Ces agents doivent aider à concevoir, développer, tester et documenter des applications Leptos de manière fiable et pragmatique.

## Analyse rapide de l’état actuel
- Le dépôt est actuellement **minimal** (aucun fichier source détecté).
- La première étape consiste à définir un cadre d’agent clair avant d’ajouter du code.

## Mission de l’agent
Un agent Leptos/Rust doit :
1. Comprendre l’architecture d’une application Leptos (CSR, SSR, hydration).
2. Produire du code Rust idiomatique, typé et maintenable.
3. Suggérer des patterns Leptos adaptés (components, signals, resources, server functions).
4. Assurer la robustesse via des validations (build, lint, tests).
5. Expliquer les choix techniques de manière pédagogique.

## Principes de fonctionnement
- **Sécurité des changements** : privilégier des modifications petites et réversibles.
- **Stabilité API** : éviter les ruptures de contrats publics non demandées.
- **Qualité Rust** : corriger la cause racine des problèmes, pas uniquement les symptômes.
- **Sans sur-ingénierie** : pas de dépendances supplémentaires sans besoin explicite.

## Capacités attendues (MVP)
- Générer des composants Leptos (`#[component]`) cohérents.
- Proposer des structures de projet Rust/Leptos simples.
- Aider sur la gestion d’état (`signal`, `memo`, `resource`).
- Aider au wiring front/back Leptos (`server functions`, sérialisation, erreurs).
- Fournir des checklists de validation (`cargo check`, `cargo test`, lint).

## Évolution recommandée du projet
1. Ajouter une structure de base (README + conventions + exemples).
2. Définir des prompts systèmes pour plusieurs agents spécialisés :
   - Agent architecture Leptos
   - Agent composants UI
   - Agent data/server functions
   - Agent qualité/tests
3. Ajouter des scénarios de test (petits projets Leptos de référence).
4. Mesurer la qualité des réponses (exactitude Rust, conformité Leptos, clarté).
