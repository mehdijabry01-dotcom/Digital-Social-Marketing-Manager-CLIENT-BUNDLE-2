# 📁 Dossier Context — Mode d'emploi

Ce dossier est la **source de vérité** de ta marque pour cet agent.
À chaque génération de contenu, Claude lit d'abord ces fichiers — donc plus ils sont précis et concrets, plus la sortie sera juste.

---

## Les 5 fichiers à remplir

### 1. `entreprise.md` — Qui es-tu ?

Renseigne :
- **Nom de l'entreprise** : exact, casse incluse (ex. en minuscules serif · all caps · etc.)
- **Secteur d'activité** : 1 phrase + 3 mots-clés
- **Mission / valeurs** : 1-3 phrases
- **Cible client** : qui exactement ? (âge, étape de vie, contexte, frein principal)
- **Concurrents principaux** : 3-5 noms + 1 phrase de différenciation pour chacun
- **Ce qui te différencie** : 3 points de positionnement uniques (rule of three)
- **Marché géographique** : pays · langue d'usage public · réglementations clés (ex. RGPD, ASA, FTC, etc.)

📌 **Format attendu** : voir le fichier-modèle `entreprise.md` (sections pré-structurées).

---

### 2. `produits-services.md` — Que vends-tu ?

Pour **chaque** produit / service / offre :
- **Nom** + **prix** (ou *« sur devis »*)
- **Description courte** (1-2 phrases)
- **Bénéfices principaux** (3-5 bullets, mum-to-mum / customer-to-customer, pas corporate)
- **URL** de la page produit
- **Public cible spécifique** (si différent du cible globale)

Si tu as plusieurs gammes ou catégories : groupe-les par section H2.

📌 **Format attendu** : voir le fichier-modèle `produits-services.md`.

---

### 3. `charte-visuelle.md` — Comment tu te montres ?

Renseigne :
- **Palette de couleurs** (codes HEX) avec leur **rôle** :
  - Couleur primaire / fond / texte / accent / CTA
  - Indique pour chaque couleur : où l'utiliser ET où NE PAS l'utiliser
- **Police(s)** :
  - Titre / corps / accent — nom + lien Google Fonts ou fichier
  - Si custom : joins le fichier `.otf`/`.ttf` dans ce dossier
- **Logo** :
  - Variantes officielles (full color, monochrome, icon-only)
  - Marges minimales · taille minimum
  - **JAMAIS de logo généré IA** — toujours overlay PNG transparent
- **Style photo / illustration** :
  - Tonalité (chaleureuse / clinique / éditoriale / brut / minimal)
  - Cadrage type
  - Ce qu'il NE faut JAMAIS faire (ex. *« jamais de stock photo »*, *« jamais de smile à la caméra »*)
- **Templates / grilles** : si tu as des templates Canva/Figma, liste-les ici

📌 **Format attendu** : voir le fichier-modèle `charte-visuelle.md`.

---

### 4. `ton-de-voix.md` — Comment tu parles ?

Renseigne :
- **Ton général** : 3 adjectifs (ex. *chaleureux · direct · clinique*)
- **Persona** : qui parle ? (founder en first person ? brand voice neutre ? expert ?)
- **Phrases types** : 5-10 ouvertures / closings / transitions que tu utilises
- **Mots à BANNIR** : liste explicite (ex. *« game-changer », « must-have », « cocooning »*)
- **Mots à PRIVILÉGIER** : lexique signature
- **Règles rythmiques** :
  - Em dash ? rule of three ? phrases courtes ? négation comme positionnement ?
  - Capitalisation rhétorique (un mot ALL CAPS par phrase) ?
- **Emojis autorisés** : liste exhaustive (souvent 1-3 max)
- **Exemples concrets** : 5 captions courtes que tu admires (tiennes ou de marques modèles)

📌 **Format attendu** : voir le fichier-modèle `ton-de-voix.md`.

⚠️ **C'est le fichier le plus important du dossier.** Plus il contient d'exemples concrets, plus la voix de marque sera fidèle.

---

### 5. `credentials.md` — Pointeurs (pas de clés en clair)

Ce fichier liste **où** sont stockés les credentials, **pas les clés elles-mêmes**.
Les vraies clés API vont dans le fichier `.env` à la racine du dossier (voir `.env.example`).

Renseigne :
- Quels MCPs tu as activés
- Quels comptes (HubSpot, Cloudinary, etc.) sont connectés
- Qui d'autre a accès à ces comptes (utile pour la sécurité opérationnelle)

📌 **Format attendu** : voir le fichier-modèle `credentials.md`.

---

### 6. `inspiration/` — Exemples de posts à analyser (FORTEMENT recommandé)

Dossier où tu déposes des **exemples concrets de posts** que tu admires ou que tu publies déjà. Claude lit ce dossier **avant chaque génération** pour comprendre ton style réel et le reproduire.

⚠️ **C'est l'effort le plus rentable de tout l'onboarding.** Les exemples concrets battent toujours les règles abstraites. 5 posts bien décrits = 10× plus efficace qu'une charte parfaite mais sans exemples.

Structure type (créée automatiquement dans le ZIP) :

```
inspiration/
├── README.md                       ← guide d'utilisation détaillé
├── instagram/                      ← tes posts IG ou ceux que tu admires
├── tiktok/                         ← idem TikTok / Reels
├── facebook/
├── x/                              ← Twitter / X
├── linkedin/
├── pinterest/
└── competitors/                    ← posts de concurrents à étudier
    ├── instagram/
    └── tiktok/
```

📌 Pour chaque post, crée un fichier `.md` avec :
- Caption complet (texte brut tel que publié)
- Hashtags utilisés
- Performance (likes, comments, saves si disponible)
- Analyse de pourquoi ça marche (hook, structure, voix, CTA)
- À reproduire / à ne pas reproduire

📌 Optionnel mais puissant : ajoute le **screenshot du post** (`.png` ou `.jpg`) à côté du fichier `.md`.

📌 **Format détaillé** : voir `Context/inspiration/README.md` (template + exemples complets pour Instagram, TikTok, et posts concurrents).

### 7. `founder-canon.md` — OPTIONNEL (uniquement si tu utilises des expériences vécues)

Ce fichier documente **les expériences vécues authentiques** que ta marque peut utiliser dans ses contenus :
- Anecdotes founder (si tu écris en first person au nom du fondateur)
- Témoignages clients que tu cites (avec leur permission)
- Citations d'experts validées

⚠️ **Ce fichier est OPTIONNEL**. Si ta marque n'utilise jamais d'expérience vécue (contenu purement éditorial / data / produits), tu peux **laisser ce fichier vide** — le `fact-checker` ne demandera rien sur ce front.

⚠️ **Si tu utilises ce fichier** : chaque entrée doit avoir un statut explicite (`validated` / `rejected` / `pending`). Le `fact-checker` consulte ce fichier avant chaque livraison et bloque toute production qui contient une expérience non validée.

📌 **Format attendu** : voir le fichier-modèle `founder-canon.md` (avec exemples).

---

## Le skill `fact-checker` — last rampart automatique

À chaque livrable produit (post social, article, email), le skill `fact-checker` (chargé dynamiquement depuis le serveur de licences) vérifie **automatiquement** :

- ✓ Aucune expérience attribuée à une personne sans validation explicite (cf. §6 ci-dessus)
- ✓ Aucun mot banni (cf. `ton-de-voix.md`)
- ✓ Charte visuelle respectée (couleurs HEX `charte-visuelle.md`)
- ✓ Langue cible cohérente (UK/US English, FR, etc. selon `entreprise.md`)
- ✓ Réglementations applicables respectées (RGPD, ASA, FTC, etc.)
- ✓ Sources citées datées et vérifiables
- ✓ Aucune contradiction avec contenu déjà publié dans `Reseaux/`

Le `fact-checker` a **pouvoir de veto** : il peut bloquer une livraison qui contient des incohérences ou des expériences non-validées. Tu n'as **rien à activer** — il est invoqué automatiquement avant chaque écriture finale par les skills `content-creation`, `social-media-manager`, `seo-article-writer`, `email-marketing`.

**Verdicts possibles** :
- `APPROVED` → livraison autorisée
- `NEEDS_VALIDATION` → bloqué, tu dois confirmer chaque bloc flaggé (par bloc : `1: OK` / `2: edit X→Y` / `3: replace with neutral` / `4: reject`)
- `REJECTED` → bloqué, le skill amont doit corriger les erreurs avant de re-soumettre

Plus tes fichiers `Context/*` sont précis (mots bannis, couleurs HEX, exemples concrets, founder-canon documenté), moins le fact-checker bloquera tes productions.

---

## Optionnels — à déposer librement dans ce dossier

Tout ce qui aide Claude à mieux comprendre ta marque :

- 📷 **Logos** : `logo-full-color.png`, `logo-monochrome.png`, `logo-icon.png` (RGBA transparent)
- 📷 **Photos** de produits, d'ambiance, de l'équipe (libres de droits)
- 📝 **Exemples de posts** que tu admires : `inspiration-posts/post-01.png` + `post-01-caption.txt`
- 📝 **Posts de concurrents** à benchmarker : `concurrents/marque-X_post-01.png`
- 📝 **Hashtags** : `hashtags.md` (par plateforme + par catégorie)
- 📊 **Analytics passées** : `analytics/<période>.csv` (pour calibrer les recommandations)
- 📚 **Documents stratégiques** : business plan, deck investisseurs, brand book PDF

Plus tu déposes de matière concrète, plus l'agent te ressemble.

---

## Workflow d'onboarding

### Étape 1 — Remplir les 5 fichiers `Context/*.md`

Ouvre chacun et complète les sections. Si tu manques d'info sur un point, écris **« À DÉFINIR »** plutôt que d'inventer — Claude te le rappellera.

### Étape 2 — Configurer `.env` à la racine

```bash
cd "Digital & Social Marketing Manager"
cp .env.example .env
# Édite .env avec tes vraies clés
```

### Étape 3 — Démarrer Claude Code

```bash
claude
```

### Étape 4 — Premier message

> *« J'ai déposé mes documents dans Context, initialise l'écosystème »*

Claude :
1. Lit chaque fichier `Context/*.md`
2. Te restitue une **synthèse de la marque en 5 lignes** (pour valider sa compréhension)
3. Pointe les éventuels **trous** (sections « À DÉFINIR » ou ambiguïtés)
4. Te propose un **premier livrable de test** pour calibrer

### Étape 5 — Itérer

Après chaque livrable produit, si quelque chose cloche (ton, couleur, rythme), affine le `Context/` correspondant **plutôt que** de corriger le post au cas par cas. Le `Context/` est ta télécommande.

---

## Anti-patterns à éviter

| ❌ Anti-pattern | ✅ Bon réflexe |
|---|---|
| Mettre les clés API dans `credentials.md` | Les mettre dans `.env`, garder `credentials.md` pour les pointeurs |
| Écrire « ton chaleureux et expert » sans exemple | Coller 5 captions concrètes qui incarnent ce ton |
| Dire « notre couleur est le rouge » | Donner le HEX exact + son rôle (`#E63946` pour CTA uniquement) |
| Lister des concurrents sans différenciation | Pour chacun : 1 phrase sur ce qui te distingue de lui |
| Oublier de renseigner les mots à bannir | C'est souvent la liste qui sauve la voix de marque |

---

## Maintenance

- **Update fréquent** : `produits-services.md`, `entreprise.md` (cible, concurrents)
- **Update rare** : `charte-visuelle.md`, `ton-de-voix.md` (changements identitaires)
- **Versionner** : commits réguliers de ce dossier dans un repo privé pour traçabilité
- **Snapshot annuel** : à chaque année, archive l'état du Context dans `archive/<année>/`
