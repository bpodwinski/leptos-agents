# Contexte architecture Leptos

- **CSR**: rendu côté client, simple à déployer, SEO limité.
- **SSR**: rendu initial côté serveur, meilleur TTFB/SEO, complexité runtime plus élevée.
- **Hydration**: reprise côté client d’un HTML SSR; exiger markup stable entre serveur et client.
- **Islands/partial hydration**: réduire JavaScript envoyé quand possible.

## Décisions rapides
- Préférer CSR pour outil interne simple.
- Préférer SSR pour pages publiques orientées SEO.
- Isoler la logique métier hors composants UI.
- Définir les frontières client/serveur tôt (server functions).
