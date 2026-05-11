# Credentials — pointeurs (PAS de clés en clair)

> Ce fichier liste **où** sont stockés les credentials et **qui** y a accès.
> Les vraies clés API sont dans `.env` à la racine du dossier (voir `.env.example`).

⚠️ **Ne JAMAIS coller une clé API en clair dans ce fichier.** Si tu en colles une par erreur, régénère-la immédiatement depuis le dashboard du fournisseur.

---

## 1. Stockage des credentials

| Outil | Où sont stockées les clés | Qui a accès |
|---|---|---|
| **Gemini (Nanobanana)** | `.env` racine — variable `GEMINI_API_KEY` | [Liste des personnes] |
| **Kling AI** | `.env` racine — `KLING_ACCESS_KEY` + `KLING_SECRET_KEY` | [...] |
| **Cloudinary** | `.env` racine — `CLOUDINARY_CLOUD_NAME/API_KEY/API_SECRET` | [...] |
| **HubSpot** | `.env` racine — `HUBSPOT_ACCESS_TOKEN` | [...] |
| **Canva** | `.env` racine — `CANVA_API_KEY` | [...] |
| **Perplexity** | `.env` racine — `PERPLEXITY_API_KEY` (optionnel) | [...] |
| **n8n webhook** | `.env` racine — `N8N_HUBSPOT_WEBHOOK_URL` (optionnel) | [...] |

---

## 2. Comptes connectés

### HubSpot

- **Portal ID** : [PORTAL_ID]
- **Plan** : [Free · Starter · Professional · Enterprise]
- **Hubs activés** : [Marketing · Content · Sales · Service]
- **Private app name** : [`Digital & Social Marketing Manager`]
- **Scopes attribués** : `content`, `social`, `files`, `automation`, `crm.objects.contacts.read`
- **Date de création de la private app** : [YYYY-MM-DD]
- **Date de dernière rotation du token** : [YYYY-MM-DD]

### Cloudinary

- **Cloud name** : [cloud_name]
- **Plan** : [Free · Plus · Advanced]
- **Limite stockage actuelle** : [X / Y GB]
- **Folder structure** : [ex. `/<brand-slug>/social/<YYYY-MM>/`]

### Kling AI

- **Plan** : [Free · Starter · Pro · Premium]
- **Crédits restants** : [X crédits — date du check]
- **Recharge automatique** : [activée / désactivée]

### Canva

- **Plan** : [Free · Pro · Teams]
- **Templates de marque** : [lien vers Brand Kit Canva]

### Perplexity (optionnel)

- **Plan** : [Free · Pro]
- **Modèle utilisé par défaut** : [`sonar-medium-online` · `sonar-pro` · etc.]

---

## 3. Accès opérationnels

### Qui peut déclencher des publications

- **Auto-mode (lecture seule + génération)** : [liste des opérateurs]
- **Mode publication directe via webhook n8n** : [liste restreinte des opérateurs autorisés]
- **Approbation manuelle finale obligatoire** : [oui · non]

### Politique de rotation des clés

- **Rotation HubSpot** : tous les [90 / 180 / 365] jours
- **Rotation autres clés** : [politique]
- **Rotation immédiate si** : fuite suspectée · départ d'un membre de l'équipe · compromission

---

## 4. Procédure en cas de fuite

1. **Régénérer immédiatement** la clé compromise depuis le dashboard du fournisseur
2. **Mettre à jour** `.env` localement
3. **Notifier** les personnes ayant accès au repo
4. **Auditer** les logs du fournisseur pour détecter une utilisation non autorisée
5. **Documenter l'incident** dans `Context/incidents.md` (créer si nécessaire)

---

## 5. Backup des credentials

- **Gestionnaire de mots de passe utilisé** : [1Password · Bitwarden · LastPass · etc.]
- **Vault partagé** : [oui / non · nom du vault]
- **Backup chiffré offline** : [emplacement · responsable]

---

## 6. Conformité RGPD / réglementations

- **DPO contact** : [email · si applicable]
- **Data processing agreements signés avec** :
  - HubSpot : [oui · date]
  - Cloudinary : [oui · date]
  - Google (Gemini) : [oui · date · attention : usage commercial des données générées]
  - Kling AI : [oui · date]
- **Politique de rétention des prompts/outputs** : [durée · justification]
