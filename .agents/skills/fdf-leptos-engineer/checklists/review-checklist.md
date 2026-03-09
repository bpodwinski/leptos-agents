# Checklist revue Leptos/Rust

- [ ] Les composants sont petits, nommés clairement et typés.
- [ ] Les props sont minimales et sans duplication d’état.
- [ ] Les signaux/réactivités évitent les recalculs inutiles.
- [ ] Les resources async gèrent loading/error/success.
- [ ] Les server functions valident entrées et erreurs.
- [ ] Les chemins de routing et liens sont cohérents.
- [ ] SSR/hydration ne dépendent pas de comportements non déterministes.
- [ ] `cargo check` passe.
- [ ] `cargo test` passe.
