# 📱 Domaine Mobile — Anti-Patterns & Red Flags IA

> [← Retour au portail `anti-paterm-ai`](../../README.md) · [Standards d'architecture](../../ARCHITECTURE.md)

- **Axe** : `domains/mobile`
- **Préfixe d'identifiants** : `MOB-RF-*`
- **Statut** : 🔜 **Planifié**

## Périmètre prévu
- Violations des *Human Interface Guidelines* (iOS) et *Material Design 3* (Android) typiques des apps générées par IA.
- Interfaces web déguisées en mobile (zones sûres `SafeArea` ignorées, navigation non-native, cibles tactiles < 44pt/48dp, clavier qui masque les champs).
- Anti-patterns d'UX mobile : onboarding 3 slides générique, demande de permissions brutale au lancement, absence d'état hors-ligne, listes non virtualisées, animations saccadées.
- Suivra l'anatomie standard : `catalog/`, `rulesets/`, `sources/{articles,transcripts,discussions,github-rules}`.
