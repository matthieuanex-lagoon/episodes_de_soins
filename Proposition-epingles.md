# Épisodes épinglés — proposition d'ergonomie

Module « Episodes et suivis en cours ». Maquette : `index.html` → https://matthieuanex-lagoon.github.io/episodes_de_soins/

> **Objectif : voir d'emblée ce qui doit être priorisé et important.**

Une épingle par ligne, les épisodes épinglés toujours en tête, une case « Épinglés seulement ». **Tout cela existe déjà dans XMED**, dans la fenêtre des modèles d'examens : la proposition ne fait que porter un standard maison là où il manque.

## Principes actés

- **Rien n'est attribué par la machine.** Aucune épingle n'est posée sans décision du praticien.
- **Le logiciel n'utilise pas le clic droit.** Un clic gauche sur la cellule, rien d'autre.
- **L'épinglage est conservé dans l'historique** du dossier : daté, signé, retrait compris.

## 1. Le problème

Le cadre n'est pas mal trié : il est trié sur des critères sans information clinique. Sur le dossier d'exemple, l'AVC ischémique est en troisième position parce qu'il commence par un A, et le vertige positionnel bénin ouvert ce matin passerait en tête d'un tri par date.

La case `À suivre` a déjà servi de contournement, et elle ne suffit pas — pour une raison qui n'est pas son caractère binaire : **elle répond à une autre question**. `À suivre` est une *affirmation clinique sur l'épisode* (cette pathologie appelle une surveillance). Ce que le praticien cherche en ouvrant le dossier est une *décision de navigation* (celui-là, je veux le voir en premier). Les deux ne coïncident pas toujours, d'où un champ distinct.

## 2. Le geste existe déjà dans XMED — l'argument central

La fenêtre de sélection des modèles d'examens utilise **déjà** une étoile par ligne, remonte les favoris en tête, et offre une case *Favoris seulement*. Le comportement proposé est exactement celui-là, appliqué aux épisodes.

**Le mot et le dessin changent — et c'est volontaire.** « Favori » convient à un modèle d'examens qu'on choisit ; appliqué à la liste des maladies de quelqu'un, il dit une *préférence* — « mon AVC favori ». En médecine générale l'écran est régulièrement tourné vers le patient, et c'est le test qui tranche.

Le glyphe suit le mot : une étoile dit « j'aime », une épingle dit « j'y reviens ». Garder l'étoile en disant « épinglé » aurait laissé à l'écran le décalage que l'objection pointait, là où il se voit le plus — dans la colonne, face au patient. Ce qui est réutilisé d'XMED reste l'essentiel : la colonne de 30 px en tête de grille, la bascule au clic gauche, le rendu plein ou creux, les lignes marquées en tête, la case de filtre, le tri au clic sur l'entête. Ce qui change tient en deux images et une étiquette : **« Favoris » pour des modèles d'examens, « Épinglé » dans un dossier patient**.

| Élément | Déjà en place dans XMED |
|---------|-------------------------|
| La marque, pleine ou creuse | Même colonne étroite en tête de grille, même bascule au clic, même rendu plein ou creux. Seul le dessin diffère — une épingle au lieu d'une étoile — au même emplacement, à la même taille, avec le même geste. |
| Les éléments marqués en tête | Comportement identique, déjà visible ailleurs. L'utilisateur n'a rien à apprendre : il s'y attend. |
| La case de filtre | Même contrôle, même position en haut à droite de la zone de recherche. Seule l'étiquette change : « Favoris seulement » là-bas, « Épinglés seulement » ici. |
| Le geste | Un clic gauche sur une cellule. Conforme au fait que le logiciel n'utilise pas le clic droit. |
| Le développement | Un contrôle existant à reprendre plutôt qu'un rendu propriétaire à écrire, et aucune formation à prévoir. |

Les quatre pistes du §5 demandaient toutes l'inverse : une colonne dessinée en propriétaire, un vocabulaire visuel inédit, une convention à faire adopter. **Cohérence avec l'existant contre finesse du signal : le premier l'emporte**, parce qu'il s'adopte sans effort et ne crée pas de dette d'apprentissage.

## 3. La proposition

Colonne d'épingles de 30 px en tête de grille, dans le cadre compact comme dans la vue détaillée. Clic : l'épingle bascule et la ligne rejoint — ou quitte — le bloc de tête immédiatement. Le mouvement est le retour d'information ; aucune confirmation n'est nécessaire.

**Emplacements précis, calés sur les fenêtres actuelles :**

- **Colonne d'épingle** — entre la gouttière d'indicateur (celle qui porte le ▶ de la ligne courante) et la première colonne de données : `Début` dans le cadre compact, `Acteur` dans la vue détaillée. Elle ne déplace rien d'autre.
- **Case « Épinglés seulement »** — à droite du bandeau de regroupement de la vue détaillée, juste avant la loupe. Aucune ligne d'écran supplémentaire n'est consommée.
- **Case « Épinglé »** dans le panneau de détail du bas, sur la rangée des cases `Immunodépression / Chirurgical / AT / MP`, en vis-à-vis de `Facteur de risque`. C'est le second point de saisie, cohérent avec la façon dont les autres drapeaux de l'épisode se posent déjà. Elle reflète et modifie la même donnée que l'épingle de la grille.

### Ce que ce modèle abandonne, et pourquoi c'est acceptable

Une épingle ne gradue rien : le bloc de tête n'a pas de hiérarchie interne. C'est le reproche fait à `À suivre`, et il reste vrai — mais il change de portée :

- **Le bloc est tenu court par construction.** On épingle ce qu'on veut voir, pas ce qui est grave. S'il grossit, le praticien le constate et l'élague : aucune règle à calibrer, aucune dérive à surveiller.
- **Il n'y a plus rien à rattraper.** L'état par défaut — pas d'épingle — est parfaitement signifiant. La contrainte « la machine n'attribue rien » ne coûte donc plus rien, alors qu'avec trois niveaux elle laissait des dossiers entiers vides.
- **Aucune calibration entre praticiens.** Une épingle est une épingle.

## 4. Tri, filtre, historique

| Règle | Détail |
|-------|--------|
| **Tri au clic sur l'entête** | Comme partout ailleurs dans XMED : un clic sur l'entête trie sur cette colonne, un second inverse le sens, et la flèche ▲ / ▼ marque la colonne active. Aucun contrôle de tri supplémentaire n'est ajouté à la fenêtre. |
| **Épinglés en tête, toujours** | Clé de tri primaire permanente, et non une colonne parmi d'autres. Quel que soit l'entête cliqué, le bloc des épinglés reste en haut et le tri choisi s'applique à l'intérieur de chaque bloc. |
| **Un clic, pas de confirmation** | L'épingle bascule, la ligne rejoint son bloc. Annulable par un second clic. |
| **« Épinglés seulement »** | Même case que dans la fenêtre des modèles, au même endroit. |
| **Conservé dans l'historique** | Épinglage et retrait datés et signés dans l'historique du dossier. L'épingle reste attachée à l'épisode, y compris après clôture. |
| **Impression** | Épingle pleine ou creuse : la forme porte l'information sans la couleur, rien de particulier à prévoir. |

Point laissé de côté volontairement : dans la fenêtre des modèles, la colonne étoile porte une flèche de tri et peut être inversée. Ici la règle est « toujours en tête », donc l'entête n'est pas une cible de tri. Si la symétrie exacte est préférée, c'est une ligne à changer.

## 5. Les solutions étudiées qui ne convenaient pas

Archive des quatre représentations explorées avant d'en arriver à l'épingle. Toutes reposaient sur une échelle à trois niveaux — importance haute, moyenne, basse — et toutes partageaient le même défaut de fond : **elles inventaient un vocabulaire visuel que XMED n'a pas**, et demandaient une calibration que l'épingle supprime.

| Piste | Verdict |
|-------|---------|
| **Trois petits carrés** (3 rouges / 2 orange / 1 vert, gouttière à gauche) | La plus aboutie des quatre : on compte au lieu de mesurer, et le compte survit à l'impression comme au daltonisme. Écartée pour une seule raison — elle demande de choisir un niveau, donc une convention partagée. **À garder en réserve** si une gradation redevient nécessaire. |
| **Barre verticale segmentée** | À 24 px de hauteur de ligne, deux segments contre trois se distinguent mal, et un filet plein se lit comme une bordure décorative plutôt que comme une donnée. |
| **Feu tricolore remplaçant « À suivre »** | Trois pastilles pâles dont celle du niveau se sature au clic. Posait trois marques colorées sur chaque ligne : la distinction tenait à une saturation et non à une quantité, écart bien plus faible au milieu d'une masse chromatique uniforme. |
| **Rang manuel** (flèches haut/bas) | Le coût est celui du dossier et non de l'épisode : chaque nouvel épisode oblige à se situer face à tous les autres. Et deux praticiens qui reclassent s'écrasent l'un l'autre. |

Étaient également attachés à ces pistes, et tombent avec elles : la proposition de niveau pré-remplie à valider (écartée — la machine n'attribue rien), le menu contextuel (écarté — pas de clic droit dans XMED), et le signalement de péremption d'un niveau.

## 6. Ce qui reste à trancher

| Sujet | État |
|-------|------|
| **Épingle partagée ou personnelle** | **Le point principal.** Dans la fenêtre des modèles, le favori est manifestement propre à l'utilisateur. Pour un dossier patient je recommande l'inverse : **partagée, attachée au dossier, signée de son auteur** — la liste des épisodes est un document clinique commun, un remplaçant gagne à voir ce que le médecin traitant a épinglé, et l'exigence d'historique suppose une trace partagée plutôt qu'une préférence privée. L'option personnelle reste défendable si l'épingle est tenue pour un pur confort de navigation. |
| **Coexistence avec « À suivre »** | **Résolue sur le principe**, à valider à l'usage : affirmation clinique d'un côté, décision de navigation de l'autre. À vérifier qu'elles ne soient pas remplies au hasard l'une pour l'autre. |
| **Entête de la colonne d'épingle** | **Ouvert.** Non triable ici pour tenir la règle « toujours en tête » ; triable dans la fenêtre des modèles. À décider si la symétrie prime sur la règle. |
| **Les trois niveaux plus tard** | **En réserve.** Si le bloc des épinglés enfle sur les dossiers très lourds, la piste des trois carrés est documentée et prête à être reprise. |

---

*Le dossier d'exemple est dérivé d'un cas réel : libellés et codes CIM10 conservés, jours et mois des dates de début décalés, notes libres généralisées.*
