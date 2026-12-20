# 🌐 Domaine Web — Librairie Anti-AI-Slop & Red Flags

> [← Retour au portail `anti-paterm-ai`](../../README.md) · [Standards d'architecture](../../ARCHITECTURE.md)

Ce module rassemble **tout ce qui permet à un humain de repérer instantanément un site web généré par IA** (« AI slop » / « vibe-coded look ») ou de le percevoir comme **froid, mécanique et inhumain** — ainsi que les règles concrètes pour piloter un agent IA afin qu'il produise des sites **WOW, originaux, accessibles et profondément humains**.

- **Axe** : `domains/web`
- **Préfixe d'identifiants** : `WEB-RF-*` (alias local `RF-*`)
- **Statut** : ✅ **Complet**

---

## 📂 Architecture du module

| Dossier / Fichier | Rôle |
| :--- | :--- |
| **[`catalog/01-BANQUE-COMPLETE-DES-RED-FLAGS.md`](catalog/01-BANQUE-COMPLETE-DES-RED-FLAGS.md)** | **Le cœur du module** : 97 red flags classés en 11 catégories (`P0`, `P1`, `P2`, `A11Y`), incluant les clichés de **1er ordre** (violet, Inter, 3 cartes, `border-l-4`, emojis) ET les **pièges de 2e ordre** (crème+terracotta `#D97757`, noir+vert acide, 1 mot en italique serif, `01/02/03`), les petits tics cachés (`—`, `→`, sous-titres perroquets, noms *Sarah Chen / Marcus*) et les empreintes code. |
| **[`catalog/02-COMMENT-FAIRE-UN-DESIGN-WOW-ET-HUMAIN.md`](catalog/02-COMMENT-FAIRE-UN-DESIGN-WOW-ET-HUMAIN.md)** | La méthode positive : comment concevoir un site **extraordinaire mais humain** (contrat `DESIGN.md`, règle des 6–10 axes combinés, les 5 tests impitoyables dont le *Test de la Silhouette* et le *Test du Sous-titre*, loi des rayons concentriques, matrice d'animation d'Emil Kowalski). |
| **[`catalog/03-INDEX-DES-SOURCES.md`](catalog/03-INDEX-DES-SOURCES.md)** | Index vérifié de toutes les sources primaires archivées dans `sources/`. |
| **[`rulesets/AGENT-SYSTEM-PROMPT-ANTI-IA-SLOP.md`](rulesets/AGENT-SYSTEM-PROMPT-ANTI-IA-SLOP.md)** | **Prêt à copier-coller** dans `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules` ou un *System Prompt* pour forcer n'importe quel agent IA à éviter 100% des red flags et exécuter une *Delivery Gate* avant de livrer. |
| **[`rulesets/RED-FLAGS-MACHINE-READABLE.json`](rulesets/RED-FLAGS-MACHINE-READABLE.json)** | Base structurée JSON (conforme à [`schemas/red-flags.schema.json`](../../schemas/red-flags.schema.json)) pour alimenter un agent, un RAG ou un linter automatisé. |
| **`sources/articles/`** | **38 articles, blogs et études empiriques archivés** (EN & FR) : audit de 1 590 sites Show HN (Adrian Krebs), Sailop (73 patterns), Anthropic *frontend-design*, Wikipédia *Signs of AI writing* (141k car.), Maxiality, Fountain Institute, Creatif Work, PolyDraft (`sameness-lint`), arXiv *The Ghost Couple*, Agence WebGenius, Noqode, DanielCraft, Webncie, etc. |
| **`sources/transcripts/`** | **13 fiches vidéos YouTube dont 8 transcriptions / sous-titres intégraux nettoyés** (FR & EN), incluant *Faiz Dev* (27,8k car. FR), *Artisan du Numérique* (34,7k car. FR), *Northwoods* (10,3k car. EN), *The Taste Gap*, *Rich Does Tech*, *Unyson+*, *WikkiStudio*, *Griffin Wooldridge*. |
| **`sources/discussions/`** | **Commentaires critiques réels de développeurs et designers** : 327 commentaires Hacker News + analyse statistique de **3,2 millions de posts Reddit** (47 subreddits) et banque de citations verbatim issues de 3 033 commentaires. |
| **`sources/github-rules/`** | **61 fichiers** de référentiels, skills et scanners open-source archivés : `pbakaus/impeccable`, `funboy322/avoid-ai-design` (+ scanner JS `detect.mjs`), `febbhav/signs-of-ai-design`, `wwewtech/anti-slop-design`, `miqdadbadjuber/anti-slop`, `nutlope/hallmark` (+ **51 thèmes** & **22 architectures de pages**), `anthropics/frontend-design`. |

---

## 🚀 Utilisation rapide

1. **Piloter un agent web** : injectez [`rulesets/AGENT-SYSTEM-PROMPT-ANTI-IA-SLOP.md`](rulesets/AGENT-SYSTEM-PROMPT-ANTI-IA-SLOP.md) dans les instructions de votre agent.
2. **Automatiser la détection** : utilisez [`rulesets/RED-FLAGS-MACHINE-READABLE.json`](rulesets/RED-FLAGS-MACHINE-READABLE.json) et [`sources/github-rules/funboy322-detect-scanner.mjs`](sources/github-rules/funboy322-detect-scanner.mjs).
