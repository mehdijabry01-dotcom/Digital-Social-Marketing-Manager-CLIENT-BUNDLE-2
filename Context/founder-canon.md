# Founder canon — expériences validées

> **Fichier optionnel.** À remplir UNIQUEMENT si ta marque utilise :
> - Un **founder voice** (anecdotes personnelles signées par toi-même ou un.e fondateur.rice)
> - Des **témoignages clients** ou interviews que tu cites dans tes contenus
> - Des **citations d'experts** que tu réutilises régulièrement
>
> Si ta marque n'utilise jamais d'expérience vécue (contenu purement éditorial / data / produits), tu peux **laisser ce fichier vide** — le skill `fact-checker` ne demandera rien sur ce front.
>
> ⚠️ Une entrée validée ici **ne dispense PAS** de re-validation pour chaque nouvelle production. Le canon documente ce qui PEUT être réutilisé. L'autorisation reste **per-livrable**.

---

## Comment fonctionne ce fichier

À chaque fois que tu valides une expérience comme « réutilisable », tu créés une entrée `FC-XXX` ici. Le `fact-checker` la consulte avant chaque livraison :

- Si une expérience dans le contenu **matche** une entrée `validated` → te demande de re-confirmer (verdict `NEEDS_VALIDATION`)
- Si match avec une entrée `rejected` → bloque (verdict `REJECTED`)
- Si pas de match → flag comme non-validée (verdict `NEEDS_VALIDATION` par défaut)

**Tu n'as PAS à pré-remplir tout le canon avant de commencer.** Tu enrichis le fichier au fur et à mesure que tu valides des nouvelles expériences. Le canon grandit organiquement.

---

## Format type d'une entrée

```markdown
## FC-XXX — [Titre court de l'anecdote]

- **Statut** : validated | rejected | pending
- **Personne** : Founder · Customer · Expert · Partner · etc.
- **Type** : anecdote · chiffre · lieu · date · partenariat · témoignage
- **Détails canoniques** :
  > [Citation exacte ou résumé fidèle de l'expérience]
- **Source de vérification** : [conversation Slack du DD/MM · email du JJ · interview enregistrée · etc.]
- **Date de validation** : YYYY-MM-DD
- **Notes** : [contexte d'utilisation · réutilisation autorisée jusqu'à... · restrictions]
```

---

## Exemples d'entrées (à supprimer une fois que tu commences à remplir le tien)

### FC-001 — [Exemple] Le pivot du business model

- **Statut** : validated
- **Personne** : Founder ([nom])
- **Type** : anecdote
- **Détails canoniques** :
  > En janvier [année], après [N] mois de recherche utilisateur, j'ai pivoté de [ancien modèle] vers [nouveau modèle] suite à une conversation avec [contexte] qui m'a fait réaliser que [insight clé].
- **Source de vérification** : Conversation interne du [DD/MM] · enregistrée dans Notion
- **Date de validation** : YYYY-MM-DD
- **Notes** : Réutilisation OK pour articles « our story », posts LinkedIn founder voice, et interviews. Ne pas réutiliser dans contexte vente directe (peut sonner self-serving).

---

### FC-002 — [Exemple] Le client qui a changé notre roadmap

- **Statut** : validated
- **Personne** : Customer (anonymisé : « Jane, founder d'une SaaS B2B »)
- **Type** : témoignage anonymisé
- **Détails canoniques** :
  > Une cliente nous a partagé que notre [feature X] lui a permis d'économiser [N heures/semaine] sur sa prod de contenu. C'est ce feedback qui nous a poussés à doubler les efforts sur [feature suivante].
- **Source de vérification** : Email client du [DD/MM] · permission donnée d'utiliser de manière anonymisée
- **Date de validation** : YYYY-MM-DD
- **Notes** : Toujours anonymiser (« Jane »). Ne JAMAIS révéler le nom réel de l'entreprise sans re-demander.

---

### FC-003 — [Exemple] La statistique de l'industry report

- **Statut** : rejected
- **Personne** : Expert (cabinet d'études)
- **Type** : chiffre
- **Détails canoniques** :
  > 73% des marketeurs utilisent l'IA quotidiennement (selon [Cabinet X], 2026)
- **Source de vérification** : —
- **Date de validation** : —
- **Notes** : ❌ Rejeté car la source originale a été retirée du rapport public. Ne plus citer ce chiffre. Trouver une source alternative ou reformuler en termes qualitatifs.

---

## Règles de gestion du canon

### Quand ajouter une entrée

À chaque fois que tu valides une expérience comme **réutilisable** dans ta production. Au minimum :
- Anecdotes founder qui résonnent et que tu vas répéter
- Témoignages clients dont tu as **autorisation explicite** d'usage
- Citations d'experts vérifiées et sourcées

### Quand changer le statut d'une entrée

- `validated` → `rejected` : si tu apprends que les détails sont inexacts, ou si la personne retire son consentement
- `pending` → `validated` : après vérification finale (date, montant, lieu)
- `rejected` : ne jamais supprimer — garder l'historique pour ne pas re-utiliser par erreur

### Versioning

Quand tu modifies une entrée existante :
- Ajoute un changelog en bas de l'entrée
- Format : `**Modifié le YYYY-MM-DD** : [description du changement]`

Exemple :
```markdown
## FC-005 — [Anecdote prix d'un produit]
- **Statut** : validated
- **Détails canoniques** :
  > J'ai investi £600 dans [produit X] avant de réaliser que [insight].
- **Modifié le 2026-06-15** : montant corrigé de £500 à £600 (vérification facture).
```

---

## Ton canon (commence ici)

<!-- Supprime les exemples FC-001/FC-002/FC-003 ci-dessus avant de commencer -->
<!-- Ajoute tes entrées validées en suivant le format type -->

---

## Bonnes pratiques

- ✅ Une entrée = une expérience **précise** (pas un thème global)
- ✅ Citation **exacte ou très fidèle** (pas de paraphrase libre)
- ✅ Source de vérification **traçable** (date + lieu de la trace)
- ✅ Statut **explicite** (validated / rejected / pending)
- ❌ Ne JAMAIS inventer une entrée pour « justifier » un contenu déjà rédigé
- ❌ Ne JAMAIS marquer `validated` sans avoir effectivement validé avec la personne concernée
- ❌ Ne JAMAIS supprimer une entrée — la passer en `rejected` à la place

---

## Liens avec le skill `fact-checker`

Le skill `fact-checker` (chargé dynamiquement depuis le serveur) consulte ce fichier à chaque vérification de livrable. Voir `fact-checker.md` §9 pour le détail du fonctionnement.

⚠️ Ce fichier reste **100 % local** sur ta machine. Il n'est jamais envoyé au serveur de licences. Tes données restent privées.
