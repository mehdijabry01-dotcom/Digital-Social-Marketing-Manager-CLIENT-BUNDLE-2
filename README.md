# Digital & Social Marketing Manager

> Écosystème Claude Code universel pour le marketing digital + social media d'une marque.
> S'adapte à n'importe quelle entreprise via le dossier `Context/`.

---

## TL;DR — démarrage en 4 minutes

1. **Copie ce dossier** à l'emplacement de ton choix (ex. `~/Documents/marketing-mybrand/`).
2. **Configure les credentials** : `cp .env.example .env`, colle ta `LICENSE_KEY` (reçue par email après achat) + remplis les autres clés API.
3. **Onboard ta marque** : remplis les 5 fichiers dans `Context/` (voir `Context/INSTRUCTIONS.md`).
4. **Lance Claude Code** dans le dossier : `claude`.
5. **Premier message** : *« J'ai déposé mes documents dans Context, initialise l'écosystème »*.

Au démarrage, Claude vérifie ta licence puis charge dynamiquement ses compétences métier depuis le serveur. Si tu n'as pas encore de licence : https://social-ai-manager.lemonsqueezy.com.

Pour une installation complète : voir [`INSTALL.md`](./INSTALL.md).

---

## Ce que fait cet écosystème

Une fois configuré, cet agent peut :

| Capacité | Skill | Sortie |
|---|---|---|
| Recherche marketing (sizing, benchmarks, personas) | `marketing-research` | Markdown structuré + sources datées |
| Captions + carrousels + scripts Reels/TikTok | `content-creation` | Markdown + assets |
| Pipeline complet IG/FB/Reel + CSV HubSpot | `social-media-manager` | Dossier daté + CSV bulk |
| Email templates HubSpot HTML+HubL | (skill optionnel) | `.html` prêt à publier |
| Landing pages HubSpot CMS | (skill optionnel) | `.html` + brief discovery |

---

## Architecture

```
Digital & Social Marketing Manager/
├── CLAUDE.md                  ← Règles + license check + fetch des skills (lu en 1er par Claude)
├── INSTALL.md                 ← Guide d'installation pas-à-pas
├── README.md                  ← Ce fichier
├── .env.example               ← Template des credentials (avec LICENSE_KEY)
├── Context/                   ← ⚠️ Source de vérité de la marque
├── Reseaux/                   ← Livrables sociaux (un sous-dossier daté par post)
└── claude_desktop_config.example.json
```

⚠️ **Pas de dossier `skills/` ni `references/` côté client.** Les compétences métier (recherche marketing, création de contenu, pipeline social media, formats HubSpot, Cloudinary, Reels) sont chargées dynamiquement depuis le serveur de licences au démarrage de chaque session — après vérification de ta `LICENSE_KEY`.

---

## Outils utilisés (MCPs)

- **Nanobanana** (Gemini) — génération + édition d'images
- **Kling AI** — génération vidéo (Reels 9:16)
- **Cloudinary** — hosting media (images + vidéos)
- **Canva** — overlay logo + design final
- **HubSpot** — publication (CSV bulk Social Composer + email/landing templates)
- **Perplexity** (optionnel) — recherche temps réel des tendances

Configuration complète : skill `mcp-config` (chargé dynamiquement depuis le serveur de licences au démarrage de chaque session).

---

## Convention permanente : un post = un dossier daté

Tout post produit pour cette marque est livré dans :

```
Reseaux/YYYY-MM-DD_<sujet-slug>_<plateforme>/
├── brief.md
├── caption.txt
├── post-<format>.png
└── instagram-mockup.html
```

Détails complets dans [`CLAUDE.md`](./CLAUDE.md) §3.

---

## Calendriers de publication

≥ 2 posts planifiés = wrapper unique :

```
Reseaux/calendrier-YYYY-MM-DD_HH-MM/
├── README.md
├── calendar.md
├── posts-detail.md
├── hubspot-bulk.csv
└── posts/
    ├── YYYY-MM-DD_<slug>_IG/
    └── ...
```

Détails dans [`CLAUDE.md`](./CLAUDE.md) §4.

---

## Licence & versioning

Template universel `Digital & Social Marketing Manager` v1.0.
Modifie librement pour ta marque — la base reste neutre.
