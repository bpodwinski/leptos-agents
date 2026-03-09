# Playbook: livraison d’une fonctionnalité Leptos

1. **Cadrer**
   - Définir résultat utilisateur et contraintes (SSR/CSR, perf, SEO).
2. **Concevoir**
   - Identifier composants, signaux, ressources async et fonctions serveur.
3. **Implémenter**
   - Ajouter le minimum de code nécessaire.
   - Garder le code Rust typé et lisible.
4. **Valider**
   - `cargo check`
   - `cargo test`
   - Vérifier états de chargement/erreur pour l’async.
5. **Documenter**
   - Expliquer les choix et compromis.
   - Mentionner impacts SSR/hydration si présents.
