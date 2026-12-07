# Épisodes de soins — épingler en tête du dossier

Proposition d'ergonomie pour le module **« Episodes et suivis en cours »** : une épingle par ligne, les épisodes épinglés toujours en tête, une case « Épinglés seulement ».

> **Voir d'emblée ce qui doit être priorisé et important.**

## La maquette

**→ [matthieuanex-lagoon.github.io/episodes_de_soins](https://matthieuanex-lagoon.github.io/episodes_de_soins/)**

La démo est en tête de page : posez une épingle, triez en cliquant un entête, cochez le filtre. Même forme que la [maquette Prévention](https://matthieuanex-lagoon.github.io/maquette-prevention/).

## L'argument central

**Tout cela existe déjà dans XMED.** La fenêtre de sélection des modèles d'examens utilise une étoile par ligne, remonte les éléments marqués en tête de liste, et offre une case de filtre. La proposition ne fait que porter ce standard maison là où il manque : même colonne, même comportement, même geste au clic gauche, tri au clic sur l'entête de colonne. Rien de nouveau à concevoir, aucune formation à prévoir, un contrôle existant à reprendre côté développement.

**Le mot, en revanche, change.** « Favori » convient à un modèle d'examens qu'on choisit ; appliqué à la liste des maladies de quelqu'un, il dit une préférence. En médecine générale l'écran est régulièrement tourné vers le patient, et c'est le test qui tranche. Le glyphe suit le mot : une étoile dit « j'aime », une épingle dit « j'y reviens ». C'est une **épingle**, et on dit **« épinglé »**.

## Le problème

Le cadre n'est pas mal trié — il est trié sur des critères qui **ne portent aucune information clinique**. Sur le dossier d'exemple, l'AVC ischémique est en troisième position parce qu'il commence par un A, et le vertige positionnel bénin ouvert ce matin passerait en tête d'un tri par date.

La case « À suivre » a servi de contournement, mais elle répond à une autre question : elle affirme qu'une pathologie appelle une surveillance, là où le praticien veut dire « celui-là, je veux le voir en premier ».

## Principes actés

- **Rien n'est attribué par la machine** : aucune épingle n'est posée sans décision du praticien.
- **Pas de clic droit** : le logiciel ne l'utilise pas.
- **Tri au clic sur l'entête de colonne**, comme partout ailleurs dans XMED. Aucun contrôle de tri ajouté à côté de la grille.
- **L'épinglage est conservé dans l'historique** du dossier, daté et signé.

## Fichiers

| Fichier | Contenu |
|---------|---------|
| [`index.html`](index.html) | La maquette publiée. Page autonome, ouvrable aussi en local. |
| [`Proposition-epingles.md`](Proposition-epingles.md) | La même proposition en texte. |
| [`CLAUDE.md`](CLAUDE.md) | Conventions du projet : principes actés, identité visuelle, état des arbitrages. |

## Archive

Quatre solutions plus riches ont été étudiées puis écartées — trois petits carrés, barre verticale segmentée, feu tricolore remplaçant « À suivre », rang manuel. Toutes reposaient sur une échelle à trois niveaux et inventaient un vocabulaire visuel que XMED n'a pas. Elles restent documentées dans la section 06 de la maquette, avec leur verdict.

---

Le dossier d'exemple est dérivé d'un cas réel : libellés et codes CIM10 conservés, jours et mois des dates de début décalés, notes libres généralisées.
