# 🛠 Installation — Digital & Social Marketing Manager

Guide d'installation pas-à-pas pour configurer cet écosystème pour ta marque.

---

## Prérequis

| Outil | Version min | Lien |
|---|---|---|
| **Claude Code CLI** | dernière | https://claude.com/claude-code |
| **Claude Desktop** | dernière (pour les MCPs) | https://claude.ai/download |
| **Python** | 3.10+ | https://python.org |
| **Node.js** | 18+ (pour certains MCPs) | https://nodejs.org |
| **Compte HubSpot** | Marketing Hub Starter ou + | https://hubspot.com |
| **Compte Cloudinary** | gratuit suffit pour démarrer | https://cloudinary.com |
| **Compte Google AI Studio** | gratuit | https://aistudio.google.com (clé Gemini pour Nanobanana) |
| **Compte Kling AI** | payant (vidéo) | https://klingai.com |
| **Compte Canva** | Pro recommandé | https://canva.com |

---

## Étape 1 — Cloner ce template

Place le dossier `Digital & Social Marketing Manager/` à l'emplacement de travail de ton choix (par exemple `~/Documents/marketing-<ma-marque>/`).

```bash
# Exemple :
cp -R "Digital & Social Marketing Manager" ~/Documents/marketing-mybrand
cd ~/Documents/marketing-mybrand
```

---

## Étape 2 — Configurer les credentials

```bash
cp .env.example .env
```

Ouvre `.env` dans ton éditeur et renseigne **toutes** les variables. ⚠️ La **toute première et obligatoire** est `LICENSE_KEY` — sans elle, l'agent refuse de produire :

```bash
# 🔐 LICENCE (obligatoire — sans ça l'agent ne fait rien)
# Tu reçois cette clé par email après l'achat sur Lemon Squeezy.
LICENSE_KEY=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
REPLIT_API_URL=https://ds-ai-manager.com

# Gemini (Nanobanana — génération + édition images)
GEMINI_API_KEY=...

# Kling AI (génération vidéo Reel 9:16)
KLING_ACCESS_KEY=...
KLING_SECRET_KEY=...

# Cloudinary (hosting media)
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...

# HubSpot (publication CSV bulk + email/landing templates)
HUBSPOT_ACCESS_TOKEN=...

# Canva (overlay logo + design)
CANVA_API_KEY=...

# Perplexity (recherche temps réel — optionnel)
PERPLEXITY_API_KEY=...
```

⚠️ **Ne commit JAMAIS** le fichier `.env` dans un repo public. Vérifie ton `.gitignore`.

---

## Étape 3 — Installer les MCPs

### Option A — Via Claude Desktop (recommandé)

1. Copie `claude_desktop_config.example.json` vers le bon emplacement selon ton OS :

   - **macOS** : `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows** : `%APPDATA%\Claude\claude_desktop_config.json`
   - **Linux** : `~/.config/Claude/claude_desktop_config.json`

2. Édite le fichier copié et remplace les `<...>` par tes vraies clés API.

3. Redémarre Claude Desktop.

4. Vérifie dans Claude Desktop que les MCPs `nano-banana`, `kling-ai`, `canva` sont bien listés (icône en bas à gauche du chat).

### Option B — Via Claude Code CLI

```bash
# Nanobanana (Gemini)
claude mcp add nano-banana -- npx -y @nano-banana/mcp-server

# Kling AI
claude mcp add kling-ai -- npx -y @kling/mcp-server

# Canva
claude mcp add canva -- npx -y @canva/mcp-server

# Perplexity (optionnel)
claude mcp add perplexity -- npx -y @perplexity/mcp-server
```

---

## Étape 4 — Onboarder ta marque

Cette étape est **obligatoire** avant la première génération de contenu.

1. Ouvre `Context/INSTRUCTIONS.md` et suis le guide.
2. Remplis les 5 fichiers Context :
   - `Context/entreprise.md`
   - `Context/produits-services.md`
   - `Context/charte-visuelle.md`
   - `Context/ton-de-voix.md`
   - `Context/credentials.md` (pointeurs uniquement — les vraies clés sont dans `.env`)
3. Dépose dans `Context/` les optionnels utiles :
   - Logo(s) en PNG transparent (RGBA)
   - Photos de produits / d'ambiance
   - Exemples de posts admirés / concurrents
   - Liste de hashtags

---

## Étape 5 — Lancer Claude Code dans ce dossier

```bash
cd ~/Documents/marketing-mybrand
claude
```

Au premier lancement, Claude :
1. **Vérifie ta licence** (appelle le serveur avec ta `LICENSE_KEY`)
2. **Charge dynamiquement** les compétences métier (skills + références techniques) depuis le serveur
3. Lit `CLAUDE.md` + `Context/` automatiquement

**Premier message recommandé** :

> *« J'ai déposé mes documents dans Context, initialise l'écosystème »*

Claude :
1. Lit chaque fichier `Context/*.md`
2. Confirme la compréhension de la marque (synthèse en 5 lignes)
3. Pointe les éventuels manquements
4. Te propose un premier livrable de test

⚠️ **Si la licence est invalide ou expirée**, Claude refusera de continuer et te dirigera vers la page d'achat. Vérifie ton `.env` (`LICENSE_KEY` correctement collée, sans espaces) et ta connexion internet.

---

## Étape 6 — Vérification finale

Avant de produire en volume, fais un test rapide :

```bash
# Dans Claude Code :
> Crée un post Instagram de test sur le sujet "<un sujet pertinent pour ta marque>"
```

Vérifie que :
- ✅ Le post respecte ta voix (lis le caption à voix haute — ça sonne juste ?)
- ✅ Le visuel respecte ta charte (couleurs, polices)
- ✅ Le dossier livré suit la structure `Reseaux/YYYY-MM-DD_<slug>_IG/`
- ✅ Les 4 artefacts sont présents : `brief.md`, `caption.txt`, `post-*.png`, `instagram-mockup.html`

Si l'un de ces points cloche, **affine le `Context/`** plutôt que de corriger le post au cas par cas.

---

## Dépannage

| Problème | Solution |
|---|---|
| MCP introuvable dans Claude Desktop | Redémarre Claude Desktop · vérifie le JSON |
| Erreur Nanobanana 401 | Régénère ta clé Gemini sur AI Studio |
| Erreur Kling « insufficient balance » | Recharge ton compte Kling |
| Cloudinary 401 | Vérifie `CLOUDINARY_API_SECRET` dans `.env` |
| HubSpot CSV refusé | Le skill `hubspot-guide` (chargé depuis le serveur) liste les colonnes obligatoires |
| Le ton ne sonne pas juste | Affine `Context/ton-de-voix.md` avec 3-5 exemples concrets de captions admirées |
| ❌ Licence invalide / expirée | Vérifie `LICENSE_KEY` dans `.env` · vérifie tes spams pour l'email d'achat · contacte le support |
| ⏳ Timeout sur le chargement des skills | Le serveur Replit peut être en cold start (10-20s sur le 1er appel) · réessaye |
| `REPLIT_API_URL` absent | Vérifie ton `.env` — l'URL est `https://ds-ai-manager.com` (ou celle communiquée dans l'email d'achat) |

---

## Mises à jour du template

Ce template est versionné. Quand une nouvelle version sort :

1. Backup ton `Context/` et ton `.env`
2. Récupère la nouvelle version du template
3. Restaure ton `Context/` et `.env`
4. Lis le `CHANGELOG.md` (s'il existe) pour les nouveautés à activer
