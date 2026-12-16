# 💌 Invitation numérique — Yasmine & Oussama

Invitation web animée : ouverture par sceau, pétales, musique romantique, compte à rebours,
carte Google Maps de la **Salle des fêtes Boudache (Bordj Bou Arreridj)** et ajout à l'agenda.

## Mise en ligne sur GitHub Pages
1. Créez un dépôt sur github.com (ex. `invitation-mariage`), en **Public**.
2. Cliquez **Add file → Upload files** et glissez tout le contenu de ce dossier
   (`index.html`, `assets/`, `.nojekyll`), puis **Commit changes**.
3. **Settings → Pages → Build and deployment** : Source = *Deploy from a branch*,
   Branch = `main` / `(root)` → **Save**.
4. Après ~1 minute, le lien est : `https://VOTRE-NOM.github.io/invitation-mariage/`

## Personnaliser
Tout se règle en haut du `<script>` dans `index.html` (bloc `CFG`) : noms, date, **heure**,
salle, lien Maps, numéro WhatsApp (format `213555123456`).

- **Invitation nominative** : ajoutez `?invite=Prénom` au lien → « Cher(e) Prénom ».
  Exemple : `https://VOTRE-NOM.github.io/invitation-mariage/?invite=Karima`
- **Musique** : sans fichier, un piano romantique (Canon en Ré) est généré dans le navigateur.
  Pour votre propre morceau, ajoutez `assets/music.mp3`.
- **Aperçu WhatsApp/Facebook** : dans `index.html`, remplacez
  `content="assets/apercu.jpg"` par l'adresse complète
  `https://VOTRE-NOM.github.io/invitation-mariage/assets/apercu.jpg`.

La musique démarre au toucher du sceau (les navigateurs interdisent le son automatique).
