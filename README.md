# 🛡️ Anti-Patterns IA (`anti-paterm-ai`)

> **Méta-librairie multi-domaines des erreurs, clichés (« AI slop »), signaux d'alerte (*red flags*) et anti-patterns générés par l'intelligence artificielle — et règles actionnables pour forcer les agents IA à produire un travail d'artisanat humain.**

Ce dépôt centralise, de manière **strictement organisée, cohérente et harmonisée**, des banques d'erreurs à éviter classées par **domaine**, **langage de programmation** et **framework**, accompagnées de leurs **sources primaires vérifiées** (articles, études empiriques, transcriptions vidéo, commentaires communautaires) et de **règles système prêtes à l'emploi** pour vos agents IA.

---

## 🗺️ Carte de la Librairie

### 1. Domaines d'application (`domains/`)

| Domaine | Dossier | Préfixe ID | Statut | Contenu principal |
| :--- | :--- | :---: | :---: | :--- |
| **Développement Web** | [`domains/web/`](domains/web/) | `WEB-RF-*` | ✅ **Complet** | 97 red flags (1er & 2e ordre, copywriting, UI, UX, code), guide Design WOW humain, System Prompt agent, JSON, 38 articles, 13 vidéos (8 transcriptions EN/FR), 327 commentaires HN, dataset 3,2M posts Reddit, 61 règles GitHub. |
| **Développement Mobile** | [`domains/mobile/`](domains/mobile/) | `MOB-RF-*` | 🔜 Planifié | Clichés UI iOS/Android, anti-patterns HIG/Material, gestes, performances, états hors-ligne, permissions. |
| **Développement Logiciel** | [`domains/software/`](domains/software/) | `SOFT-RF-*` | 🔜 Planifié | Slop d'architecture, sur-abstraction, erreurs silencieuses, tests factices, sécurité, commentaires narratifs IA. |
| **Design & Contenu** | [`domains/design/`](domains/design/) | `DES-RF-*` | 🔜 Planifié | Direction artistique, logos, illustrations, images/vidéos IA, présentations, branding & microcopy transversal. |

### 2. Langages de programmation (`languages/`)

| Catégorie | Dossier | Préfixe ID | Statut | Cibles prévues |
| :--- | :--- | :---: | :---: | :--- |
| **Langages** | [`languages/`](languages/) | `LANG-<CODE>-*` | 🔜 Planifié | TypeScript, Python, JavaScript, Go, Rust, PHP, Java, Swift, Kotlin, Dart, C#… |

### 3. Frameworks & Écosystèmes (`frameworks/`)

| Catégorie | Dossier | Préfixe ID | Statut | Cibles prévues |
| :--- | :--- | :---: | :---: | :--- |
| **Frameworks** | [`frameworks/`](frameworks/) | `FW-<CODE>-*` | 🔜 Planifié | Next.js, React, Tailwind/shadcn, Vue/Nuxt, Flutter, React Native, Laravel, Django, FastAPI… |

---

## 🏛️ Arborescence Standardisée

Tous les modules du dépôt respectent **exactement la même anatomie** (détaillée dans [`ARCHITECTURE.md`](ARCHITECTURE.md)) :

```text
anti-paterm-ai/
├── README.md                          # Portail maître du dépôt
├── ARCHITECTURE.md                    # Standard strict de structure, nommage et gouvernance
├── schemas/
│   └── red-flags.schema.json          # Schéma JSON universel partagé par tous les modules
├── domains/                           # Anti-patterns par grand domaine
│   ├── web/                           # ✅ Librairie Web complète
│   │   ├── README.md
│   │   ├── catalog/                   # Synthèses structurées (Red Flags, Guide WOW, Index sources)
│   │   ├── rulesets/                  # System Prompts prêts à l'emploi + base JSON
│   │   └── sources/                   # Preuves primaires archivées (articles, transcripts, discussions, github-rules)
│   ├── mobile/                        # 🔜 Développement Mobile
│   ├── software/                      # 🔜 Développement Logiciel & Backend
│   └── design/                        # 🔜 Design, Branding & Contenu
├── languages/                         # Anti-patterns par langage de programmation
└── frameworks/                        # Anti-patterns par framework / bibliothèque
```

---

## 🚀 Utilisation rapide avec un agent IA

Pour éviter qu'un agent IA (Claude Code, Cursor, Antigravity, Codex, Copilot, Lovable, v0, Bolt…) ne reproduise les clichés d'un domaine :

1. **Règles Web (prêt à copier-coller)** : chargez [`domains/web/rulesets/AGENT-SYSTEM-PROMPT-ANTI-IA-SLOP.md`](domains/web/rulesets/AGENT-SYSTEM-PROMPT-ANTI-IA-SLOP.md) dans votre `AGENTS.md`, `CLAUDE.md`, `.cursorrules` ou *System Prompt*.
2. **Consommation programmatique (RAG / Linter / CI)** : ingérez [`domains/web/rulesets/RED-FLAGS-MACHINE-READABLE.json`](domains/web/rulesets/RED-FLAGS-MACHINE-READABLE.json), validé contre [`schemas/red-flags.schema.json`](schemas/red-flags.schema.json).
3. **Ajouter un nouveau domaine, langage ou framework** : suivez le protocole défini dans [`ARCHITECTURE.md`](ARCHITECTURE.md) pour conserver une harmonie parfaite sur l'ensemble du dépôt.
