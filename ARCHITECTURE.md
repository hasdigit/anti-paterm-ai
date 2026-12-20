# 🏛️ Architecture & Standards d'Harmonisation (`anti-paterm-ai`)

Ce document définit le **contrat structurel unique** que doit respecter chaque nouveau module ajouté au dépôt, qu'il s'agisse d'un **domaine** (`domains/`), d'un **langage** (`languages/`) ou d'un **framework** (`frameworks/`).

---

## 1. Taxonomie racine (3 axes orthogonaux)

Afin d'éviter tout mélange entre les niveaux d'abstraction, chaque librairie appartient à exactement **un** des trois axes suivants :

| Axe | Chemin | Rôle | Exemples |
| :--- | :--- | :--- | :--- |
| **Domaines** | `domains/<domaine>/` | Problématiques transversales d'un métier ou d'une plateforme | `web`, `mobile`, `software`, `design`, `data-ml`, `devops` |
| **Langages** | `languages/<langage>/` | Idiomes cassés, tics de syntaxe, APIs hallucinées et anti-patterns propres à un langage | `typescript`, `python`, `rust`, `go`, `php`, `swift`, `kotlin` |
| **Frameworks** | `frameworks/<framework>/` | Défauts de templates, mauvais usages d'architecture et pièges propres à un framework | `nextjs`, `react`, `tailwind-shadcn`, `flutter`, `laravel`, `fastapi` |

> **Règle de séparation** : Ne jamais placer une librairie de domaine directement à la racine du dépôt. La racine est réservée exclusivement au portail (`README.md`), aux standards (`ARCHITECTURE.md`) et aux schémas partagés (`schemas/`).

---

## 2. Anatomie obligatoire d'un module

Chaque module (ex. `domains/web/`, `domains/mobile/`, `languages/python/`, `frameworks/nextjs/`) suit **strictement** cette structure interne :

```text
<axe>/<nom-du-module>/
├── README.md                          # Présentation du module, stats vérifiées et guide d'usage
├── catalog/                           # Connaissance synthétisée pour humains
│   ├── 01-BANQUE-COMPLETE-DES-RED-FLAGS.md
│   ├── 02-BONNES-PRATIQUES-ET-ARTISANAT.md   (ou titre adapté au domaine)
│   └── 03-INDEX-DES-SOURCES.md        # Inventaire vérifié de toutes les sources archivées
├── rulesets/                          # Artefacts directement consommables par des agents IA
│   ├── AGENT-SYSTEM-PROMPT-*.md       # Règles prêtes à copier-coller dans AGENTS.md / CLAUDE.md
│   └── RED-FLAGS-MACHINE-READABLE.json # Base structurée conforme à schemas/red-flags.schema.json
└── sources/                           # Preuves primaires archivées (traçabilité totale)
    ├── articles/                      # Articles de blog, études empiriques, papers (Markdown)
    ├── transcripts/                   # Transcriptions / sous-titres de vidéos YouTube (Markdown)
    ├── discussions/                   # Commentaires Reddit, Hacker News, forums (Markdown)
    └── github-rules/                  # Skills, linters et référentiels open-source tiers
```

---

## 3. Conventions de nommage & d'identifiants

### Fichiers et dossiers
- Dossiers : `kebab-case` en anglais simple (`domains/web`, `languages/typescript`, `frameworks/react-native`).
- Fichiers sources archivés : `kebab-case` ASCII sans accents ni caractères spéciaux (ex. `yt-11-pourquoi-tous-les-sites.md`, `hn-47864393-scoring-show-hn.md`).
- Fichiers de synthèse (`catalog/` et `rulesets/`) : préfixés par un numéro d'ordre (`01-`, `02-`, `03-`) en `MAJUSCULES-SEPARES-PAR-TIRETS.md` pour ressortir immédiatement à la lecture.

### Identifiants des Red Flags
Pour permettre la fusion multi-modules dans un même agent ou une même base RAG sans collision d'ID :
- **Domaines** : `WEB-RF-001` (alias local `RF-001`), `MOB-RF-001`, `SOFT-RF-001`, `DES-RF-001`.
- **Langages** : `LANG-PY-001`, `LANG-TS-001`, `LANG-RS-001`, `LANG-GO-001`.
- **Frameworks** : `FW-NEXT-001`, `FW-FLUTTER-001`, `FW-LARAVEL-001`.

### Échelle de sévérité harmonisée (commune à tous les modules)

| Niveau | Signification universelle |
| :---: | :--- |
| **`P0`** | **Critique / Immédiatement visible** : trahit instantanément une génération IA non relue ou casse la crédibilité dès la première seconde. |
| **`P1`** | **Majeur / Reconnu par un pair** : clichés de 2e génération, anti-patterns structurels, faux contenus ou mauvaise ingénierie repérée par un dev/designer. |
| **`P2`** | **Finition / Artisanat** : manque de nuance, sensation mécanique, dette mineure ou absence de polissage humain. |
| **`A11Y`** | **Accessibilité / Ergonomie inhumaine** : bloque ou pénalise directement un véritable utilisateur humain. |
| **`SEC`** | **Sécurité** *(pour `software`, `languages`, `frameworks`)* : faille classique du code généré par IA (auth bancale, injection, secrets, permissions laxistes). |
| **`PERF`** | **Performance** *(pour `mobile`, `software`, `frameworks`)* : anti-pattern IA qui dégrade la fluidité, la mémoire ou le réseau. |

---

## 4. Contrat JSON partagé

Chaque fichier `rulesets/RED-FLAGS-MACHINE-READABLE.json` doit référencer et respecter le schéma officiel :
- `"$schema": "../../../schemas/red-flags.schema.json"` *(depuis `domains/<x>/rulesets/`)* ou `"../../schemas/red-flags.schema.json"` selon la profondeur.
- Champs obligatoires par entrée : `id`, `category`, `severity`, `order`, `name_fr`, `name_en`, `detection_signals`, `why_ai`, `human_alternative`.
