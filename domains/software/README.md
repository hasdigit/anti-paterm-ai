# 💻 Domaine Logiciel — Anti-Patterns & Red Flags IA

> [← Retour au portail `anti-paterm-ai`](../../README.md) · [Standards d'architecture](../../ARCHITECTURE.md)

- **Axe** : `domains/software`
- **Préfixe d'identifiants** : `SOFT-RF-*`
- **Statut** : 🔜 **Planifié**

## Périmètre prévu
- « AI Code Slop » : sur-abstraction inutile, code mort, duplication silencieuse, commentaires narratifs évidents, noms de variables génériques.
- Fiabilité & sécurité : `try/catch` vides qui avalent les erreurs, APIs ou flags hallucinés, tests unitaires tautologiques qui mockent ce qu'ils prétendent tester, failles de sécurité récurrentes (auth, validation, injections, secrets).
- Architecture & maintenabilité : dérive architecturale entre sessions, dépendances inutiles, absence de gestion des cas limites.
- Suivra l'anatomie standard : `catalog/`, `rulesets/`, `sources/{articles,transcripts,discussions,github-rules}`.
