# 📚 Dossier `inspiration/` — Exemples de posts à analyser

> **À quoi sert ce dossier ?**
> Tu déposes ici des **exemples concrets de posts** (les tiens déjà publiés OU des posts de concurrents/marques que tu admires). Claude lit ce dossier **avant chaque génération** pour comprendre **ton style réel** et le reproduire.
>
> Plus tu déposes d'exemples concrets, plus la voix produite ressemble à la tienne (et moins à du contenu IA générique).

---

## Comment ça marche

À chaque fois que tu demandes à Claude de produire un post (caption, carrousel, Reel, etc.), il commence par :

1. Lire `Context/ton-de-voix.md` (règles abstraites)
2. **Lire `Context/inspiration/`** (exemples concrets ← le plus puissant)
3. Lire les autres fichiers Context selon la demande
4. Croiser tous ces signaux pour produire du contenu qui te ressemble

Les exemples concrets battent toujours les règles abstraites. Si ta charte dit *« ton chaleureux »* mais que tes 10 posts modèles utilisent un ton *« direct et un peu ironique »*, Claude suivra **les exemples**, pas la règle abstraite.

---

## Structure du dossier (libre — adapte selon tes plateformes)

```
inspiration/
├── README.md                       ← ce fichier
├── instagram/
│   ├── post-01.md                  ← description du post #1
│   ├── post-01.png                 ← capture / image du post (optionnel)
│   ├── post-02.md
│   └── ...
├── tiktok/
│   ├── reel-01.md                  ← script + analyse
│   ├── reel-01.mp4                 ← vidéo (optionnel, lourd)
│   └── ...
├── facebook/
├── x/                              (Twitter / X)
├── linkedin/
├── pinterest/
└── competitors/                    ← posts de concurrents à étudier
    ├── instagram/
    │   ├── brand-X_post-01.md
    │   └── ...
    └── tiktok/
        └── ...
```

⚠️ **Tu n'es pas obligé de créer toutes les sous-dossiers.** Crée seulement ceux dont tu as besoin. Tu peux aussi tout mettre à plat sans sous-dossiers, Claude scanne récursivement.

---

## Format d'un fichier exemple (template)

Crée un fichier `.md` par post, avec ce format (les sections sont guides, pas obligatoires) :

```markdown
# Post 01 — [Sujet court]

**Source** : Mon compte @[handle] / Concurrent @[handle] / Marque inspirante @[handle]
**URL** : https://[lien-vers-le-post]
**Date publication** : 2026-MM-DD
**Performance** (optionnel) : 1 200 likes · 45 comments · 87 saves
**Pourquoi je l'aime** : [1-3 phrases]

## Caption complète

[Colle ici le texte du caption EXACTEMENT comme publié,
ligne par ligne, avec les espaces et les emojis tels qu'ils sont]

## Hashtags

#tag1 #tag2 #tag3 ...

## Format

- [ ] Post unique (image)
- [ ] Carrousel (X slides)
- [ ] Reel / Vidéo verticale
- [ ] Story
- [ ] Live
- [ ] Autre : [préciser]

## Visuel

- Description : [photo / illustration / typographie / split-screen / etc.]
- Couleurs dominantes : [si pertinent]
- Texte sur l'image : "[si présent, le citer]"

## Pourquoi ça marche (analyse à reproduire)

- **Hook** : [ce qui accroche dans les 3 premières secondes]
- **Structure narrative** : [problème → solution / avant-après / liste / etc.]
- **Émojis** : [usage et placement]
- **CTA** : [appel à action, soft/hard, en début/milieu/fin]
- **Voix** : [ton, persona, tu/vous, niveau de langage]
- **Spécificité** : [chiffres concrets, anecdotes, noms de lieux/produits, etc.]
- **Patterns rhétoriques** : [questions rhétoriques, rule of three, em dash, négation, etc.]

## À reproduire / à NE PAS reproduire

✓ À reproduire : [aspect précis à imiter dans les futurs posts]
✗ À NE PAS reproduire : [aspect à éviter même si présent dans cet exemple]
```

---

## Exemples concrets (à supprimer une fois que tu commences)

### Exemple Instagram (post unique)

Fichier : `instagram/post-01.md`

```markdown
# Post 01 — Lancement nouvelle gamme

**Source** : Mon compte @mabrand
**URL** : https://instagram.com/p/abc123
**Date** : 2026-04-15
**Performance** : 2 340 likes · 67 comments · 142 saves
**Pourquoi je l'aime** : structure courte, hook chiffre choc,
closing chaleureux.

## Caption complète

47 versions de ce produit testées en 6 mois.

Une seule a passé notre test final.

Voici pourquoi 🤍

[le reste de la caption...]

## Hashtags
#lancement #produit #nouvellegamme #fait-main

## Format
- [x] Carrousel (4 slides)

## Visuel
Photographies produit sur fond beige neutre.
Texte typographique slide 1 : "47 tested · 1 chosen"

## Pourquoi ça marche
- **Hook** : chiffre choc spécifique (47) en première ligne
- **Structure** : 3 lignes courtes, espaces blancs, build-up
- **Émojis** : 1 seul cœur blanc en clôture
- **CTA** : aucun explicite — invite implicite à swipe
- **Voix** : first person plural "nous", direct, factuel
- **Pattern** : rule of three avec 47 / 6 / 1

## À reproduire
✓ Hook chiffré dans la 1ère ligne
✓ 1 idée par ligne, espaces verticaux
✗ Ne pas dépasser 4 slides (engagement chute après)
```

### Exemple TikTok / Reel

Fichier : `tiktok/reel-01.md`

```markdown
# Reel 01 — Astuce rapide stockage

**Source** : Mon compte @mabrand
**URL** : https://tiktok.com/@mabrand/video/xyz
**Date** : 2026-05-02
**Performance** : 47K vues · 3 200 likes · 89 comments
**Pourquoi je l'aime** : pas d'humain visible, transition propre,
hook visuel immédiat.

## Script (frame par frame)

**Frame 1 (0-1s)** — Visuel : tiroir bordélique
Texte overlay : "Le piège quotidien"

**Frame 2 (1-3s)** — Visuel : main qui range
Texte overlay : "3 secondes suffisent"

**Frame 3 (3-6s)** — Visuel : tiroir nickel
Texte overlay : "Voilà"

## Caption (description sous le Reel)

3 secondes pour transformer ton chaos.
Sauve ce reel pour plus tard 🤍

## Hashtags
#astuce #organisation #tiktoktips

## Format
- [x] Reel 9:16 vertical
- Durée : 6 secondes
- Pas de voix, juste musique tendance

## Pourquoi ça marche
- **Hook visuel** : chaos immédiat dans les 0-1s
- **Texte overlay** : minimal, 3 mots max
- **Avant/après** : structure split-image classique
- **Pas de visage humain** : décision brand (cohérent avec charte)
- **Musique** : son tendance du moment (recherche freshness avant chaque publi)

## À reproduire
✓ Hook visuel dans 0-1s
✓ Texte overlay ≤ 5 mots
✓ Pas de visage identifiable (règle brand)
✗ Pas plus de 10 secondes pour ce type de format
```

### Exemple post concurrent (à analyser pour s'inspirer)

Fichier : `competitors/instagram/concurrent-X_post-01.md`

```markdown
# Concurrent X — Post 01

**Source** : @concurrent_x
**URL** : https://instagram.com/p/competitor
**Date** : 2026-04-22
**Performance estimée** : ~5 000 likes (compte ~100K followers)
**Pourquoi je l'analyse** : leur tone humoristique cartonne, mais
le mien doit rester plus chaleureux.

## Caption complète

[Texte complet du post concurrent]

## Pourquoi ça marche pour eux
- Humour décalé qui résonne avec leur cible jeune
- Auto-dérision du founder
- Émojis nombreux et variés

## Ce que je peux APPRENDRE (et adapter à ma voix)
✓ La self-deprecating humor (mais plus doux dans mon ton)
✓ Le storytelling avec chute drôle

## Ce que je NE veux PAS copier
✗ Les emojis surchargés (incompatible avec ma charte 1 emoji max)
✗ Le tutoiement systématique (je vouvoie certains segments)
```

---

## Conseils pour bien remplir ce dossier

1. **Quantité minimum** : 5 posts par plateforme principale. En dessous, l'effet est marginal.
2. **Qualité > quantité** : 10 posts bien analysés > 50 posts bruts collés.
3. **Mix sources** : tes posts qui marchent + posts admirés. Les deux nourrissent le modèle.
4. **Update régulier** : ajoute 2-3 nouveaux exemples par mois (ton style évolue, garde ton corpus frais).
5. **Indique la performance** quand tu peux : Claude apprend à distinguer ce qui marche vs ce qui ne marche pas dans ton corpus.

---

## Workflow recommandé

### Semaine 1 — Initialisation
- Choisis 5 posts admirés (tiens ou autres) par plateforme principale
- Crée les fichiers `.md` avec le format ci-dessus
- Ajoute des screenshots/PNG si possible

### Mois 1 et au-delà — Maintenance
- Après chaque post tien qui performe bien → ajoute-le à `inspiration/`
- Tous les 2-3 mois → revue : supprime les exemples qui ne te ressemblent plus

### Quand tu changes de stratégie / tonalité
- Marque les anciens exemples comme `archive-` (préfixe dans le filename)
- Crée de nouveaux exemples reflétant la nouvelle direction

---

## ⚠️ Points légaux

- **Tes propres posts** : aucun souci, ils t'appartiennent
- **Posts de concurrents** : pour analyse interne / inspiration seulement
- **Ne reproduis JAMAIS** un caption de concurrent à l'identique — Claude ne le fera pas par défaut, mais sois vigilant si tu copies-colles dans tes briefs
- Le contenu de `inspiration/` reste **100 % local** sur ta machine et n'est jamais envoyé au serveur de licences

---

## Lien avec le skill `content-creation`

À chaque demande de contenu, le skill `content-creation` (chargé dynamiquement) :

1. Lit `Context/ton-de-voix.md` pour les règles abstraites
2. **Scanne récursivement `Context/inspiration/`** pour les exemples concrets
3. Identifie les patterns récurrents (hooks, structures, émojis, CTA)
4. Génère du contenu qui **applique ces patterns** au sujet demandé

Plus ton dossier `inspiration/` est riche et bien tagué, plus la sortie est fidèle à ton style réel.

---

## Démarrer maintenant

1. Identifie **3-5 posts** par plateforme que tu publies régulièrement (TikTok, Instagram, etc.) ou que tu admires
2. Crée un fichier `.md` par post avec le template ci-dessus
3. **Optionnel mais puissant** : ajoute le screenshot du post (PNG/JPG)
4. Dans Claude Code, demande ton prochain post → tu verras la différence immédiate

Plus ce dossier est rempli, plus ton agent te ressemble. C'est l'effort le plus rentable de tout l'onboarding.
