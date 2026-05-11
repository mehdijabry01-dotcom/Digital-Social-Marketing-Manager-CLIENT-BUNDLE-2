# Charte visuelle — [NOM_ENTREPRISE]

> Identité visuelle complète : couleurs, polices, logos, photographie, layouts.
> Toute production visuelle (post, carrousel, Reel, email) doit respecter cette charte.

---

## 1. Palette de couleurs

### Couleurs primaires

| Nom | Code HEX | RGB | Rôle | Où l'utiliser | À NE JAMAIS faire |
|---|---|---|---|---|---|
| [Primaire 1] | `#XXXXXX` | `R, G, B` | [ex. texte principal] | [ex. titres + body] | [ex. jamais sur fond clair] |
| [Primaire 2] | `#XXXXXX` | `R, G, B` | [ex. accent CTA] | [ex. boutons + bandeaux] | [ex. jamais comme couleur de texte] |
| [Primaire 3] | `#XXXXXX` | `R, G, B` | [ex. fond] | [ex. backgrounds editorial] | [ex. jamais en aplat plein] |

### Couleurs secondaires (accents éditoriaux)

| Nom | Code HEX | RGB | Rôle |
|---|---|---|---|
| [Secondaire 1] | `#XXXXXX` | `R, G, B` | [usage ponctuel] |
| [Secondaire 2] | `#XXXXXX` | `R, G, B` | [usage ponctuel] |

### Règles d'usage strictes

- [Ex. *Jamais texte clair sur fond clair · contraste WCAG AA minimum*]
- [Ex. *La couleur accent ne sert QUE pour CTA + closing slides*]
- [Ex. *Jamais de gradient*]

---

## 2. Typographies

### Hiérarchie

| Niveau | Police | Variante | Taille | Usage |
|---|---|---|---|---|
| H1 / Wordmark | [NOM_POLICE] | [Regular / Italic] | [px / pt] | [titres principaux] |
| H2 | [NOM_POLICE] | [...] | [...] | [sections] |
| H3 | [NOM_POLICE] | [...] | [...] | [sous-sections] |
| Body | [NOM_POLICE] | [...] | [...] | [corps de texte] |
| Accent / quote | [NOM_POLICE] | [...] | [...] | [citations · highlights] |
| Caption | [NOM_POLICE] | [...] | [...] | [légendes images] |

### Sources des polices

- [NOM_POLICE 1] : [Google Fonts · Adobe Fonts · fichier custom dans `/fonts/`]
- [NOM_POLICE 2] : [...]

### Règles typographiques

- [Ex. *Wordmark de marque toujours en bas de casse, italic serif*]
- [Ex. *ALL CAPS = rhétorique, pas décoratif · 1 mot par phrase max*]
- [Ex. *Em dash `—` plutôt que tiret `-` ou parenthèses*]
- [Ex. *Italique pour les dédicaces et asides personnels*]

---

## 3. Logo

### Variantes officielles

| Variante | Fichier | Usage |
|---|---|---|
| Logo principal | `assets/logo-full-color.png` | Backgrounds clairs |
| Logo monochrome dark | `assets/logo-mono-dark.png` | Sur fonds clairs uniquement |
| Logo monochrome light | `assets/logo-mono-light.png` | Sur fonds foncés |
| Icon-mark | `assets/logo-icon.png` | Avatar · favicon · watermark coin |

### Spécifications techniques

- **Format obligatoire** : PNG **RGBA transparent** (alpha 0 sur le bg)
- **Taille minimum d'affichage** : [ex. 80px de large · sinon utiliser l'icon-mark]
- **Marges minimales (clearspace)** : [ex. 1× la hauteur du logo tout autour]
- **Fond opaque interdit** : si le source est JPG ou PNG opaque → convertir en RGBA avec auto-bg-removal AVANT placement

### Règle absolue

⚠️ **Ne JAMAIS générer le logo via un modèle IA** (Kling · Nanobanana · Imagen · DALL·E · Pillow text). La typo est systématiquement hallucinée. Le logo s'ajoute **uniquement en post-prod via Canva** (overlay PNG transparent sur la frame finale).

### Snippet de conversion JPG/PNG opaque → PNG transparent

```python
from PIL import Image
img = Image.open("logo-source.jpg").convert("RGBA")
# ... auto-bg-removal (rembg, etc.) ...
img.save("logo-rgba.png", "PNG")
```

---

## 4. Photographie & illustration

### Style général

- **Tonalité** : [chaleureuse · clinique · éditoriale · brut · minimal · etc.]
- **Saturation** : [naturelle · désaturée · teintée]
- **Cadrage** : [serré · large · centré · décentré rule-of-thirds]
- **Lumière** : [naturelle douce · contre-jour · studio neutre · etc.]

### Sujets autorisés

- [Liste des types de scènes typiques de la marque]

### Sujets interdits

- [Ex. *jamais de stock photo*]
- [Ex. *jamais de smile à la caméra*]
- [Ex. *jamais de visage identifiable d'enfant mineur*]
- [Ex. *jamais de mise en scène sponsorisée non disclosée*]

### Règles humains dans les visuels (si applicable)

- [Ex. *toujours de dos ou full profile sans visage visible*]
- [Ex. *hand-only ou body sans tête acceptés*]
- [Ex. *negative prompt obligatoire pour générations IA : `face visible, eyes visible, mouth visible, smiling, looking at camera`*]

---

## 5. Layouts & formats

### Formats canoniques par plateforme

| Plateforme | Format principal | Dimensions | Safe area |
|---|---|---|---|
| Instagram feed | 4:5 portrait | 1080 × 1350 | Marges 80px |
| Instagram carrousel | 4:5 portrait | 1080 × 1350 (par slide) | Marges 80px · pagination dots |
| Instagram Reels / Stories / TikTok | 9:16 vertical | 1080 × 1920 | Bottom 20% libre (UI) |
| Facebook feed | 1.91:1 ou 1:1 | 1200 × 628 / 1080 × 1080 | — |
| Pinterest pin | 2:3 vertical | 1000 × 1500 | — |
| LinkedIn post | 1.91:1 | 1200 × 628 | — |
| Email header | — | 600 × 200 | — |

### Grilles éditoriales

- [Ex. *Carrousel IG = 6 slides type : cover → hook → empathie → promesses → coming soon → CTA*]
- [Ex. *Reel = 5 frames type : hook visuel → problème → résolution → tease produit → CTA*]

### Templates Canva / Figma

- [Lien template Canva 1 — usage]
- [Lien template Canva 2 — usage]
- [Lien Figma file — usage]

---

## 6. Iconographie

- **Bibliothèque autorisée** : [ex. *icônes filaires Lucide · Heroicons · jamais Flaticon stock*]
- **Style** : [filaire · plein · duotone]
- **Couleur des icônes** : [hérite de la palette · jamais de couleur hors palette]

---

## 7. Animation & motion (Reels / vidéos)

- **Tempo** : [ex. *coupes à 1.5s max · jamais de plan > 3s*]
- **Transitions** : [ex. *cuts simples · pas de fancy effects*]
- **Texte à l'écran** : [police · couleur · position · taille]
- **Musique** : [type · plateforme licence · libre de droits]

---

## 8. Anti-patterns visuels

Liste explicite de ce qu'on **ne fait JAMAIS** dans les visuels de la marque :

- [Ex. *Jamais de gradient violet-rose corporate*]
- [Ex. *Jamais d'emoji sur le visuel (emoji autorisés uniquement dans les captions)*]
- [Ex. *Jamais de texte > 6 mots sur le visuel*]
- [Ex. *Jamais de stock photo*]
- [Ex. *Jamais de mise en avant prix barré*]
