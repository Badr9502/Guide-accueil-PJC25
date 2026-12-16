# Notes pour Claude — Guide d'accueil PL 67

Guide de triage pour les techniciens d'une pharmacie au Québec (projet de loi 67).
La personne qui demande les changements n'est pas développeuse : répondre en
**français simple**, sans jargon technique, et expliquer ce qui change à l'écran.

Site publié : https://badr9502.github.io/Guide-accueil-PJC25/
Dépôt : https://github.com/Badr9502/Guide-accueil-PJC25

## Organisation
- Tout le site est dans `index.html` (HTML + CSS + JavaScript, aucun outil de build).
- Données à modifier, en haut du script :
  - `CATEGORIES` : catégories et conditions `[nom, priorité, patient sur place, options]`.
    Options utiles : `si` (question d'exception), `inf` (infirmière), `exclusion`,
    `urgence`, `deuxFen`, `maj` / `empego` (formulations propres à une condition).
  - `NON_PRISES_EN_CHARGE` : liste rouge des conditions non prises en charge.
  - `MOTS_CLES` : mots du quotidien pour la recherche (`[partie du nom, "mots, séparés, par virgules"]`).
  - `ARBRES` : parcours sur mesure (ex. infection urinaire).
  - `PROLONGATION` : questionnaire de l'onglet Prolongation.
  - `FREQUENTES_DEPART` : conditions fréquentes affichées au départ.
  - `FORMULAIRE` / `CHAMP_ECRAN` : formulaire Google des suggestions (vide = bouton caché).
- `dictee.js` : dictée par téléphone (code QR, relais ntfy.sh chiffré), correcteur de noms de
  médicaments (`ENTENDUS`, `MOLECULES`, `MOTS_COURANTS`) et réorganiseur de notes. Utilisé par
  `index.html` (onglet Pharmacien) et par `telephone.html` (page ouverte par le code QR).
  `lib/qrcode-generator-2.0.4.js` : bibliothèque du code QR (MIT, ne pas modifier).
  Reprise du guide d'origine `Badr9502/guide-accueil-pharmacie` (garder les données propres à PJC25).
- `sw.js` : fonctionnement hors ligne (n'intercepte jamais les autres domaines, ex. le relais). Les clés `localStorage` et le cache sont
  préfixés `pjc25_` / `pjc25-`, car un autre guide existe sur le même domaine github.io.

## À chaque changement
1. Modifier `index.html`.
2. Tester avec Playwright (Chromium déjà installé) : chaque parcours touché, et
   vérifier que tous les arbres de `CATEGORIES` mènent à un résultat.
3. Mettre à jour `VERSION` (date du jour) et ajouter une ligne en haut de `NOUVEAUTES`
   (page « Quoi de neuf ? »), en mots simples pour les techniciens.
4. Commit et push sur `main` : GitHub Pages republie le site en 1 à 2 minutes.
   Vérifier la fin du déploiement avec
   `gh api repos/Badr9502/Guide-accueil-PJC25/actions/runs --jq '.workflow_runs[0].status'`.

## Habitudes
- Ne pas inventer de critères cliniques : si une règle manque, demander.
- Les annotations arrivent souvent en photos ou PDF : relire chaque note, dire ce
  qui a été compris, et signaler les interprétations.
