# Boum Buddy : tout pour tenir une séance

Site des bénévoles Miracle of Mind France, sans compte : https://mom-france.github.io/boum-buddy/

- Accueil : où en est ma séance
- Parcours guidé : `#seance`
- Animer sans guide : `#sans-guide`, avec `#inviter`, `#preparer`, `#animer`, `#conclure`
- Aide : `#depannage`. Textes à dire : `#textes`. Réponses pour le chat : `#repondre`
- Lecteur (ordinateur) : `#lecteur`
- Souffleur (téléphone ou ordinateur) : `#souffleur`

Tout tient dans `index.html`. GitHub Pages publie la branche `main` : une modification fusionnée est en ligne en une à deux minutes. Ne rien publier un jour de séance avant la fin de la séance.

## Page d'invitation

`invitation/` donne la photo (`photo.jpg`) que WhatsApp affiche avec le message d'invitation. Le code de la réunion, le jour et l'heure sont après le `#` du lien (`#abc-defg-hij-20261231-1930`) : ils ne sont jamais écrits dans le site. Pour changer la photo, remplace `photo.jpg` par une image de moins de 600 Ko.

## Confidentialité de l'extension

`confidentialite/` est la page que le Chrome Web Store demande pour l'extension « Boum Buddy pour Google Meet ». Si l'extension ou les relais changent, mets cette page à jour avant de publier.

## Couleurs

- Écran sombre : la vidéo passe, rien à faire. Écran clair : le bénévole parle ou agit.
- Bouton rouge : ouvrir, afficher la vidéo, continuer. Bouton bleu : lancer ou relancer la vidéo, rien d'autre.
- Le fil de séance est à l'échelle de la vidéo : si les pauses (`STOPS`) ou la durée (`DUREE`) changent, il suit.
