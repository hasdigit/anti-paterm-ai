# ✨ Comment concevoir un site « WOW », mémorable et profondément HUMAIN (avec l'IA)

> **Principe fondamental** : Interdire les clichés ne suffit pas. Si vous dites simplement à une IA *« Pas de violet, pas d'Inter »*, elle va remplacer le cliché n°1 par le cliché n°2 (crème + terracotta + serif italique). Pour obtenir un site **extraordinaire** qui respire le travail d'un vrai studio humain, il faut **remplacer les défauts statistiques par des décisions intentionnelles**.

---

## 1. Le Secret n°1 : La règle de la combinaison sur 5+ axes

Le « style IA » n'est pas un défaut unique : c'est un **centre de gravité multidimensionnel** (typographie + couleur + mise en page + copywriting + composants + motion).
- Si vous changez uniquement les couleurs → on voit *« un site IA avec d'autres couleurs »*.
- Si vous changez uniquement la police → on voit *« un site IA avec une jolie police »*.
- **La bascule « WOW humain » se produit quand vous prenez des décisions intentionnelles sur au moins 6 à 10 axes en même temps**, toutes alignées sur une **seule direction artistique cohérente**.

---

## 2. Partir du monde réel du sujet (jamais d'un menu de styles)

Avant d'écrire la moindre ligne de code, l'agent doit répondre à 4 questions concrètes :
1. **Quelle est la scène physique ?** Qui regarde ce site, sur quel appareil, à quelle heure, dans quelle humeur ? *(Un chirurgien ou un comptable en plein jour ≠ un musicien à minuit ≠ un acheteur d'artisanat sur mobile).* Cela dicte **clair vs sombre**, densité et rythme.
2. **De quoi est fait l'univers réel du produit ?** Ses matériaux (papier, métal brossé, bois, béton, textile, encre, écran d'instrument), sa signalétique, ses documents historiques, ses artefacts métier.
3. **Quelle est la UNE chose mémorable (« Signature Move ») ?** Un seul élément fort qui rend la page impossible à confondre avec un concurrent :
   - Pour un outil de facturation : le Hero **est** une vraie facture interactive en retard de paiement avec tampon.
   - Pour un outil audio : une vraie forme d'onde réactive dès le premier écran.
   - Pour un restaurant / artisan : une photographie plein cadre brute et tactile + menu typographique digne d'une carte imprimée.
   - Pour un outil technique : un vrai comparatif live ou un terminal fonctionnel avec de vraies données.
4. **Quel est le vrai point de vue (Opinion Density) ?** Ce que le produit **refuse** de faire ou pour qui il n'est **pas** fait. Les humains ont des opinions ; les IA essaient de plaire à tout le monde.

---

## 3. Verrouiller un contrat `DESIGN.md` AVANT le code

La cause n°1 du slop et de la dérive entre pages (*Design-System Drift*) est de laisser l'IA improviser le design dans le flux du code.
Toujours exiger un contrat compact avant de coder :
- **Palette à rôles stricts (4 à 6 tokens en OKLCH ou HSL)** : Surface de base, Surface élevée, Encre principale (contraste ≥ 7:1 idéalement, ≥ 4.5:1 min), Encre secondaire (≥ 4.5:1), Bordure hairline, 1 Accent principal avec un **rôle précis** (action) + éventuellement 1 teinte sémantique. Jamais `#000000` ni `#FFFFFF` purs.
- **Système typographique (max 2 familles + mono si données)** :
  - 1 Police *Display* expressive pour les titres (`tracking: -0.02em à -0.04em`).
  - 1 Police de lecture irréprochable pour le corps (`16px–18px`, `line-height: 1.55–1.65`, `max-width: 65ch–75ch`).
  - `font-variant-numeric: tabular-nums` sur tous les nombres alignés (prix, stats, dates).
  - Échelle modulaire franche (ratio ≥ 1.25 entre chaque niveau) + usage réel de 4 à 5 graisses (variable font).
- **Système géométrique** :
  - Grille spatiale stricte en multiples de `4px` / `8px`.
  - **Loi des rayons concentriques** : `radius_interne = max(0, radius_externe - padding)`.
  - Variation volontaire des largeurs de conteneurs (alterner sections *full-bleed*, grilles asymétriques et colonnes étroites).
- **Une primitive de mise en page dominante** : au lieu d'empiler 7 styles de cartes différents, choisir une grammaire architecturale forte (ex. filets fins + grilles asymétriques, ou grands blocs photographiques + typographie monumentale) et la tenir avec rigueur.

---

## 4. Les 5 Tests Impitoyables de Qualité Humaine

Avant de livrer n'importe quelle page, l'agent (ou l'humain) passe ces 5 tests :

### 1. Le Test de la Silhouette
Réduisez mentalement (ou via capture) la page à une miniature noir et blanc de 200px de large (des blocs gris pour les sections, des traits pour le texte). Mettez-la à côté de 5 concurrents. **Peut-on reconnaître votre page instantanément rien qu'à sa silhouette ?** Si non → la structure est un template IA.

### 2. Le Test du Logo Caché
Cachez le logo et le nom de marque. **Le texte et le design pourraient-ils appartenir à 50 autres sites de la même catégorie ?** Si oui → réécrire le copywriting avec des faits spécifiques et renforcer la signature visuelle.

### 3. Le Test du Sous-titre (Creatif Work)
Supprimez chaque phrase placée juste sous un titre H1/H2.
- Si la page reste parfaitement claire → ces sous-titres étaient du remplissage IA. Supprimez-les.
- Si la section ne veut plus rien dire → le titre était trop vague. Réécrivez le titre pour qu'il soit concret.

### 4. Le Test du « Plissement d'yeux » (Squint Test à 25%)
Reculez ou zoomez à 25% :
- Est-ce que toutes les sections ont exactement la même densité et le même poids visuel ? Si oui → la page manque de rythme. Créez des contrastes de respiration (zones denses vs zones monumentales).
- Y a-t-il **1 seul point focal clair** par écran (Règle du 1-pour-3 : 1 action primaire, max 3 actions secondaires) ?

### 5. Le Test de la Main sur les Icônes
Cachez chaque icône de la page : perdez-vous une information utile ou un repère d'action ? Si non → c'est de la tapisserie visuelle, retirez-la.

---

## 5. L'Artisanat qui fait dire « WOW » (sans faire IA)

Ce qui crée l'effet « WOW » d'un vrai site primé (Awwwards / studio indépendant / produit d'exception) n'est **pas** le bruit visuel (néons, météores, globes 3D), c'est la **précision tactile et l'intentionnalité** :

- **Typographie de niveau éditorial** : vrai duo de polices, ligatures OpenType (`liga`, `calt`), guillemets suspendus (*hanging punctuation*) sur les citations, contrastes d'échelle audacieux (H1 monumental vs métadonnées ciselées), asymétrie maîtrisée.
- **Micro-interactions physiques (Matrice d'Emil Kowalski)** :
  - Actions utilisées 100+ fois/jour (raccourcis, recherche, sélection de ligne) : **0ms** (instantané, jamais lent).
  - Menus, tooltips, popovers : **120–180ms**, `ease-out` nerveux (`cubic-bezier(0.23, 1, 0.32, 1)`), ouverts depuis leur point d'ancrage (`transform-origin`).
  - Feedback tactile au clic : `button:active { transform: scale(0.97); }` en 60–80ms.
  - **8 états complets** sur chaque bouton/champ (Default, Hover, Focus-visible, Active, Disabled, Loading, Error, Success).
- **Contenu vivant et authentique** :
  - De vraies captures d'écran nettes (à plat, recadrées sur le détail qui prouve la valeur) ou de vrais composants interactifs utilisables dès la landing page.
  - Un copywriting incarné : chiffres précis non arrondis, délais réels, cas concrets, ton humain assumé, zéro buzzword creux.
  - Des détails de finition qu'aucune IA paresseuse ne fait : une page 404 soignée, des états vides intelligents, des états de chargement squelettes fluides, un favicon pensé pour 16px, un responsive mobile pensé comme une vraie expérience (pas juste des blocs empilés).

---

## 6. Les 4 Erreurs à ne pas commettre en voulant « dé-slopifier »

1. **Échanger un cliché contre un autre** : remplacer Violet+Inter par Crème+Terracotta+Instrument Serif ne vous rend pas original.
2. **Sur-designer (Maximalisme gratuit)** : rajouter du parallax, des curseurs personnalisés qui laggent, de la 3D WebGL lourde ou des animations partout rend le site prétentieux et pénible à utiliser. **La retenue maîtrisée bat toujours le bruit.**
3. **Oublier l'accessibilité et la performance** : un site « créatif » illisible, sans focus clavier, ou qui pèse 12 Mo est un mauvais site.
4. **Régénérer chaque page sans relire `DESIGN.md`** : si la page `/pricing` ou `/about` diverge de `/`, l'illusion humaine s'effondre instantanément.
