# CLAUDE.md — Épisodes de soins

Proposition d'ergonomie pour le module **« Episodes et suivis en cours »** d'un logiciel de dossier médical français (XMED, IHM DevExpress WinForms). Ce dépôt contient des documents de conception, pas de code applicatif.

## Objectif

> **Voir d'emblée ce qui doit être priorisé et important.**

La solution retenue est l'**épingle** : une épingle par ligne, les épisodes épinglés toujours en tête, une case « Épinglés seulement ».

## La règle qui prime sur toutes les autres

**Coller aux standards XMED existants.** L'épingle a été retenue parce que la fenêtre de sélection des modèles d'examens fait déjà exactement cela — même glyphe, mêmes éléments marqués en tête, même case de filtre, même tri au clic sur l'entête. Les quatre solutions écartées étaient plus fines mais inventaient un vocabulaire visuel que le logiciel n'a pas.

Avant de proposer quoi que ce soit, chercher si XMED le fait déjà ailleurs. La cohérence avec l'existant l'emporte sur la finesse du signal.

## Contraintes du produit — non négociables

- **Rien n'est attribué par la machine.** Aucune épingle posée sans décision du praticien. Ni déduction depuis le CIM10 / CISP / ALD / « À suivre », ni proposition pré-remplie à valider, **même si une règle paraît logique sur le moment**. Point tranché explicitement après avoir été rediscuté : ne pas le rouvrir sans demande.
- **Le logiciel n'utilise pas le clic droit.** Aucune solution ne peut reposer sur un menu contextuel.
- **Le rouge du libellé appartient à l'ALD** (`#C00000`), et le rouge des notes aux notes existantes. Ne pas s'en servir pour autre chose.
- **L'épinglage est conservé dans l'historique** du dossier : daté, signé, retrait compris.

## Vocabulaire — « épinglé », jamais « favori »

Le contrôle vient de la fenêtre des modèles d'examens, mais **l'étiquette ne suit pas**. « Favori » dit une préférence ; appliqué à la liste des maladies de quelqu'un, il tombe mal — et en médecine générale l'écran est régulièrement tourné vers le patient. Objection soulevée par Cedric Pradalet, et retenue.

Donc : **« Favoris » reste le nom dans la fenêtre des modèles d'examens, « Épinglé » est le nom dans un dossier patient.** Ne pas uniformiser les deux.

**Le glyphe suit le mot.** L'étoile a d'abord été conservée, puis abandonnée dans le dossier patient au profit d'une **épingle dessinée** : une étoile dit « j'aime », une épingle dit « j'y reviens ». Garder l'étoile en disant « épinglé » laissait à l'écran le décalage même que l'objection pointait. L'étoile reste intacte dans la fenêtre des modèles d'examens, et les maquettes de la section 03 d'`index.html` doivent continuer à la montrer telle quelle — c'est la capture d'XMED tel qu'il est. Ce qu'on réutilise d'XMED est donc le geste, l'emplacement et le comportement, pas le mot ni le dessin.

Partout : « Épingler », « Épinglés seulement », « L'épinglage est conservé dans l'historique ».

## Sémantique — la distinction à ne pas perdre

L'épingle n'est **pas** la case « À suivre », et ce n'est pas une redondance :

- `À suivre` est une **affirmation clinique sur l'épisode** — cette pathologie appelle une surveillance.
- L'épingle est une **décision de navigation du praticien** — celui-là, je veux le voir en premier.

Les deux ne coïncident pas toujours. C'est ce qui justifie un champ distinct, et c'est le point le plus facile à aplatir en résumant.

## Rendu

Colonne d'épingle de 30 px en tête de grille, dans le cadre compact comme dans la vue détaillée. Épingle pleine `#d4951a`, creuse `#b7bbc0` — mêmes tons que l'étoile qu'elle remplace, l'arbitrage des couleurs ne change pas. Le glyphe est un SVG unique, `<symbol id="ico-epingle">` posé en tête de `<body>` et appelé par `<use>` ; plein = `fill`, creux = `stroke` sur le même tracé, donc une seule géométrie à maintenir. Clic gauche : bascule, et la ligne rejoint ou quitte le bloc de tête immédiatement — le mouvement est le retour d'information, pas de confirmation.

Emplacements arrêtés d'après les captures d'XMED : la colonne d'épingle s'intercale entre la **gouttière d'indicateur** (le ▶ de la ligne courante) et la première colonne de données ; la case **« Épinglés seulement »** se pose à droite du bandeau de regroupement, avant la loupe ; une case **« Épinglé »** figure dans le panneau de détail du bas, sur la rangée `Immunodépression / Chirurgical / AT / MP`, en vis-à-vis de `Facteur de risque`.

Fidélité des maquettes, à conserver : cadre compact avec **bandeau bleu plein** (`#5e8fc3` → `#3f6fa3`, texte blanc) et icônes d'outils à droite, ligne sélectionnée en **bleu foncé `#2d5f93` texte blanc**, zone vide sous les lignes en `#dce9f5`. Vue détaillée avec chrome de fenêtre Windows, bandeau de regroupement, colonnes `Acteur · Libellé · Début · Dernier contact · Notes · ALD · Début ALD · Fin ALD · … · CIM10`, zone vide grise, barre de défilement horizontale, colonne de boutons à droite (`Ajouter · Supprimer · Ok · Appliquer · Imprimer · Aide · Annuler · Clore épisode` + encart des traitements) et panneau de détail du bas. Sur un épisode en ALD, le rouge touche l'acteur, le libellé, les deux dates, la note et le code CIM10.

Tri : **épinglés en tête toujours**, clé primaire permanente ; le tri choisi sur les autres colonnes s'applique à l'intérieur de chaque bloc. L'entête de la colonne d'épingle n'est pas une cible de tri (arbitrage ouvert, cf. plus bas).

## Les solutions écartées — ne pas les supprimer

Quatre pistes sont archivées en section 05 de `index.html` avec leur maquette et leur verdict : trois petits carrés (la plus aboutie, à garder en réserve), barre verticale segmentée, feu tricolore remplaçant « À suivre », rang manuel. Elles portent l'historique de l'arbitrage.

Tombent avec elles, et ne doivent pas revenir sans demande : la proposition de niveau pré-remplie à valider, le menu contextuel, le signalement de péremption d'un niveau, et le vocabulaire « Importance / haute / moyenne / basse » (qui n'a plus d'objet depuis que l'échelle a disparu).

## Fichiers

| Fichier | Rôle |
|---------|------|
| `index.html` | La maquette publiée, servie par GitHub Pages à la racine. La démo manipulable est en section 01, en tête de page. **Ne pas renommer** : l'URL Pages et celle de l'artifact Claude sont liées à ce chemin. |
| `Proposition-epingles.md` | La même proposition en texte, lisible en diff. |
| `README.md` | Porte d'entrée du dépôt. |

Les trois se tiennent : une décision changée doit l'être dans les trois.

## Identité visuelle de `index.html`

Reprise **exacte** du design de la maquette Prévention (`matthieuanex-lagoon.github.io/maquette-prevention/`), pour que les deux documents forment une série :

- Tokens : `--paper #f6f4f0`, `--ink #22201d`, `--ink-soft #5c5751`, `--rule #ddd8d0`, `--card #ffffff`, `--accent #9c3d2a`, `--accent-soft #f3e7e3`.
- Georgia pour les titres, sans-serif système pour le texte. Page mono-thème, sans mode sombre : choix de série, pas oubli.
- Structure : `header.top` collant, `.hero` + `.phases` + `.version`, sections numérotées `.sec-num` / `h2`, `blockquote` pour la thèse, `.shots` / `.shot` / `figcaption` pour les maquettes, `.essayez` pour l'interactif, `.hint` en italique, `table.decisions` pour les tableaux.
- Les maquettes d'IHM utilisent le vocabulaire `.wf`, calqué sur XMED : bandeau bleu `.cadre-tt` du cadre compact, `.ghead` / `.grow`, `.barre-filtre` avec champ de recherche et case « Épinglés seulement ».

Ne pas y réintroduire de mode sombre ni d'autre famille typographique.

## La grille de la section 01 est manipulable

Un composant en fin de fichier la pilote. Contrat DOM à respecter si l'on touche au balisage :

- conteneur `.grille` ; lignes `.grow` portant `data-fav` (`0|1`), `data-lib`, `data-deb` (ISO) ;
- cellule `.k-fav` — **contenu rendu par le script**, ne rien y écrire en dur ;
- `.statut` et les entêtes triables `.ghead [data-col="act|lib|deb|dc|cim"]` dans la même `<figure>` ; la case du filtre est `#lbl-filtre` / `#box-filtre` ;
- le filtre masque les lignes avec l'attribut `hidden`, qui ne suffit pas seul : `.wf .grow` est en `display:flex` et l'emporte sur la règle `[hidden]` du navigateur. La règle `.wf .grow[hidden] { display: none; }` est indispensable — la retirer rend le filtre inopérant **sans rien casser de visible** (le compteur continue d'annoncer « filtre actif »).

Comportements implémentés, qui sont autant d'assertions de la proposition : bascule au clic avec déplacement immédiat de la ligne, **tri au clic sur l'entête de colonne avec flèche ▲ / ▼ et inversion au second clic** (jamais de contrôle de tri ajouté à côté de la grille — c'est le standard XMED), épinglés en tête quel que soit le tri, filtre « Épinglés seulement », compteur vivant, panneau de détail lié à la ligne sélectionnée, réinitialisation par le lien de la barre de navigation.

## Données d'exemple — le dépôt est public

Dépôt `matthieuanex-lagoon/episodes_de_soins`, **public**, avec Pages actif. Le dossier d'exemple est dérivé d'un cas réel : libellés cliniques et codes CIM10 conservés parce qu'ils font la valeur de la démonstration ; **jours et mois des dates de début décalés, notes libres généralisées**.

Avant tout commit, vérifier qu'aucune donnée patient verbatim n'a été réintroduite — l'historique git ne se purge pas.

## Publication

- **GitHub Pages** : https://matthieuanex-lagoon.github.io/episodes_de_soins/ (branche `main`, dossier racine). `.nojekyll` est présent : la page est servie telle quelle.
- L'artifact Claude se met à jour en republiant le même chemin de fichier.
- Pas de `gh` CLI sur cette machine ; le credential manager Windows porte les accès GitHub. Commits rédigés en français.
- **Déploiements Pages en échec le 26/08/2026** (`startup_failure` sur le workflow dynamique, après un passage dans les réglages Pages). Si cela se reproduit : vérifier que les Actions sont autorisées pour le dépôt, relancer le run, ou ré-enregistrer la source Pages.

## État des arbitrages

| Sujet | État |
|-------|------|
| Épingle binaire, glyphe d'épingle, épinglés en tête, filtre, tri au clic sur l'entête | Arrêtés |
| **Épingle partagée au dossier ou propre à chaque praticien** | **Ouvert — point principal.** Recommandation : partagée et signée de son auteur. |
| Coexistence avec « À suivre » | **Résolue sur le principe**, à valider à l'usage |
| Entête de la colonne d'épingle triable ou non | **Ouvert** |
| Retour éventuel d'une gradation à trois niveaux | **En réserve** — la piste des trois carrés est documentée |
