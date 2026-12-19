# Video Lab

Application de montage vidéo assistée par IA, pour Windows. Les vidéos sont traitées en local :
pas de service en ligne, pas de clé d'API, rien n'est envoyé.

> Ce dépôt présente le projet. Le code source est privé.

![Accueil de Video Lab](images/accueil.png)

## Undercover : les indices au moment où ils sont dits

Pour les vidéos de parties d'Undercover : le mot de chaque joueur s'affiche au-dessus de sa tête,
et chaque indice apparaît à l'instant où le joueur le prononce.

- La parole est transcrite en local (faster-whisper), puis les indices attendus sont retrouvés
  dans la transcription, tous ensemble et dans l'ordre. Un indice mal entendu ne fait pas perdre
  les suivants.
- Si l'IA se trompe, un appui sur Espace pendant la lecture suffit : l'indice est recalé sur le
  mot entendu près de l'appui.
- L'aperçu dans l'éditeur est dessiné par le même moteur de sous-titres que le rendu final
  (libass), et les tests le comparent au rendu image par image.

**Mesure :** mots placés à 48 ms en moyenne de leur début, sur 298 mots dits par une voix de synthèse.
De vraies voix sont plus difficiles, et la mesure reste à faire sur de vraies parties.

Ce mode est la suite de [Undercover Video Maker](https://github.com/PierreBoudraa/undercoverEditing),
réalisé pendant un hackathon.

## Sous-titres automatiques stylés

Tout ce qui est dit devient des sous-titres prêts pour TikTok, Reels et Shorts, avec le mot
prononcé mis en valeur.

- Texte en typographie française, découpé en blocs d'une ou deux lignes sur la ponctuation et
  les pauses, jamais après un petit mot comme « de » ou « la ».
- Chaque ligne est mesurée avec la vraie police pour tenir dans la zone de sécurité de la
  plateforme.
- 14 modèles de style. Mots forts colorés et emojis 3D choisis automatiquement d'après le sens
  des mots, jamais sur les mots de remplissage de l'oral.
- Chaque mot reste corrigeable : texte, couleur, emoji, coupure de bloc.

## Anonymisation des visages

Un visage choisi est caché sur toute la vidéo, sous un emoji, une image, une vidéo en boucle, un
flou ou des pixels.

- Les visages sont détectés (YuNet) puis suivis d'une image à l'autre. Un clic dit lequel
  cacher : le visage est détecté, jamais reconnu.
- En cas de doute, le masque couvre plus large. Quand un visage disparaît un moment, le masque
  couvre à la fois l'endroit où il était et celui où il revient.
- Les passages incertains sont listés pour vérification et se corrigent à la main.
- Le rendu est refusé si un masque a perdu son visage : un visage n'est jamais montré par
  surprise.

**Mesure :** sur 4 vidéos de parties, 99,87 % des 65 755 visages sont entièrement couverts par
leur masque. La référence est le même détecteur, passé sur chaque image : un visage qu'il ne voit
pas du tout n'est donc pas compté.

## Technologies

Python · FastAPI · faster-whisper · YuNet (ONNX Runtime) · FFmpeg · libass · React · TypeScript

---

© 2026 Pierre BOUDRAA. Tous droits réservés.
