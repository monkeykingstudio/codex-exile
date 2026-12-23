# Le Codex de l’Exilé

Compagnon de build pour **Path of Exile 2**, sous Windows. Tu choisis ta classe, tu compares des builds ou tu importes ton guide, puis tu suis une liste à cocher : prochain point passif, gemmes, équipement, remboursements. Le Compagnon, un petit panneau posé sur le jeu, te montre la prochaine action à faire. Survole une gemme : son infobulle donne son niveau à chaque étape, son coût, ses prérequis et ses effets (en anglais).

Le Codex est livré avec un build : Mage de sang (Sorcière), autour du bâton Attrape-cris (Screamcatcher), relevé à la main sur poe.ninja. Sa carte est en tête de la Sorcière dès le premier lancement, même hors ligne. Sa fiche se prépare au premier « Suivre ce build », avec une connexion.

> Outil indépendant et non officiel. *This product isn't affiliated with or endorsed by Grinding Gear Games in any way.*
> Ce produit n’est ni affilié à Grinding Gear Games, ni approuvé par lui.

Ce dépôt contient seulement les **versions publiées** du Codex : l’installateur, dans un fichier `.zip`, et les notes de chaque version. Le code source n’y est pas. Les archives « Source code » que GitHub ajoute à chaque version ne contiennent que cette page.

## Télécharger

Ouvre **[Releases](https://github.com/monkeykingstudio/codex-exile/releases)**. Dans « Assets », prends le fichier `Le-Codex-de-l-Exile-x.y.z.zip` de la dernière version, et non « Source code ».

## Installer

1. Décompresse le `.zip` : clic droit, puis « Extraire tout… ».
2. Lance `CodexExile-Setup-x.y.z.exe`.
3. L’installateur n’est pas signé : Windows peut afficher « Windows a protégé votre ordinateur ». Clique sur « Informations complémentaires », puis sur « Exécuter quand même ».
4. Lis `LISEZ-MOI.txt`, dans le `.zip`, pour les premiers pas.

Le jeu doit être en mode fenêtré ou plein écran fenêtré. `Alt+Maj+O` affiche ou masque le Compagnon.

## Mettre à jour

Quand sa fenêtre s’ouvre, une fois par jour au plus, le Codex regarde ici s’il existe une version plus récente. Son onglet « Mises à jour » montre alors le numéro et les nouveautés, et son bouton « Ouvrir la page de téléchargement » ouvre la page de la version.

1. Télécharge le fichier `Le-Codex-de-l-Exile-x.y.z.zip` de la nouvelle version, puis décompresse-le.
2. Ferme le Codex : clic droit sur son icône, près de l’horloge, puis « Quitter ».
3. Lance le nouvel installateur. Windows peut afficher le même avertissement qu’à l’installation. Tes personnages et tes réglages sont gardés.

La vérification envoie une seule requête à l’API de GitHub (`api.github.com`), sans aucune donnée personnelle. Comme pour toute page web, GitHub voit ton adresse IP. Tu peux couper cette vérification dans l’onglet « Mises à jour ».

Le Codex cherche ses versions à l’adresse exacte de ce dépôt. Ce dépôt ne doit donc jamais être renommé, transféré ni rendu privé : sinon, les Codex déjà installés ne trouveraient plus les versions.

## Ce qui passe par Internet

Tes personnages, tes réglages et ta progression restent sur ton PC. Le Codex ne contacte que ces adresses :

- `www.poe-vault.com` : catalogue, guides et planificateur, quand tu découvres ou importes des guides ;
- `www.pathofexile.com` : sujets publics de builds du forum officiel, quand tu découvres ou importes des guides ;
- `raw.githubusercontent.com` et `api.github.com` : arbre passif officiel, publié par Grinding Gear Games sur GitHub, et ses images ;
- `static.icy-veins.com` : fichiers publics du planificateur de PoE Vault (ses données de jeu quand tu découvres ou importes des guides, et les données de gemmes) ;
- `repoe-fork.github.io` : images du jeu et données publiques d’objets (RePoE) ;
- `api.anthropic.com` : Claude, seulement si tu ajoutes ta propre clé Anthropic (facultatif) ;
- `api.github.com` : vérification des mises à jour.

Les images du jeu se téléchargent quand tu découvres ou importes des guides, ou quand tu cliques sur « Télécharger les images du jeu ». Les données de gemmes arrivent avec une fiche, ou à la première ouverture de l’onglet « Gemmes » si leurs détails manquent. Rien n’est envoyé sur tes personnages ni sur ton jeu.

## Ce que le Codex ne fait pas

Il ne lit rien du jeu : ni sa mémoire, ni son réseau, ni ses fichiers, ni ses journaux. Il ne simule aucune touche ni aucun clic, ne fait aucune capture d’écran et ne surveille pas ton presse-papiers. Il ne se connecte pas à ton compte.

Une seule option regarde autre chose que le Codex : « Masquer hors du jeu ». Elle est désactivée par défaut. Activée, elle lit seulement le titre de la fenêtre au premier plan, par Windows, pour cacher le Compagnon quand le jeu n’est pas devant.

## Mentions

- Outil indépendant et non officiel. *This product isn't affiliated with or endorsed by Grinding Gear Games in any way.* Ce produit n’est ni affilié à Grinding Gear Games, ni approuvé par lui.
- Le Codex est gratuit et fourni tel quel, sans garantie d’aucune sorte. Il suit les règles publiées par Grinding Gear Games pour les outils tiers, mais ne peut offrir aucune garantie quant aux décisions de Grinding Gear Games.
- Les images du jeu (objets, gemmes, talents) appartiennent à Grinding Gear Games : elles ne sont pas dans l’installateur. Le Codex les télécharge sur ton PC. En attendant, les dessins du Codex les remplacent.
- Les descriptions et les effets des gemmes, en anglais, sont des textes du jeu : ils ne sont pas dans l’installateur. Le build livré, lui, contient des textes du jeu : noms, affixes d’objets et effets de talents, en anglais, avec leur version française relevée sur PoE2DB.
- Licences : polices Cinzel, Alegreya et Alegreya Sans (SIL Open Font License 1.1), bibliothèques libres et Electron. La liste des bibliothèques et le texte de leurs licences, avec le code d’autres projets qu’elles reprennent, sont dans `LICENCES-TIERS.txt`, dans le `.zip` et dans le dossier d’installation. Ceux d’Electron et de Chromium sont dans `LICENSE.electron.txt` et `LICENSES.chromium.html`, dans le dossier d’installation. `LICENCES.md` donne l’origine des visuels et des données.
