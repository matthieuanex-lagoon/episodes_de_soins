# Épisodes de soins — favoris du dossier

Proposition d'ergonomie pour le module **« Episodes et suivis en cours »** : une étoile par ligne, les favoris toujours en tête, une case « Favoris seulement ».

> **Voir d'emblée ce qui doit être priorisé et important.**

## La maquette

**→ [matthieuanex-lagoon.github.io/episodes_de_soins](https://matthieuanex-lagoon.github.io/episodes_de_soins/)**

Les fenêtres calquées sur XMED, la grille manipulable, et l'archive des solutions étudiées. Même forme que la [maquette Prévention](https://matthieuanex-lagoon.github.io/maquette-prevention/).

## L'argument central

**Tout cela existe déjà dans XMED.** La fenêtre de sélection des modèles d'examens utilise une étoile par ligne, remonte les favoris en tête de liste, et offre une case « Favoris seulement ». La proposition ne fait que porter ce standard maison là où il manque : même glyphe, même comportement, même case, même geste au clic gauche. Rien de nouveau à concevoir, aucune formation à prévoir, un contrôle existant à reprendre côté développement.

## Le problème

Le cadre n'est pas mal trié — il est trié sur des critères qui **ne portent aucune information clinique**. Sur le dossier d'exemple, l'AVC ischémique est en troisième position parce qu'il commence par un A, et le vertige positionnel bénin ouvert ce matin passerait en tête d'un tri par date.

La case « À suivre » a servi de contournement, mais elle répond à une autre question : elle affirme qu'une pathologie appelle une surveillance, là où le praticien veut dire « celui-là, je veux le voir en premier ».

## Principes actés

- **Rien n'est attribué par la machine** : aucune étoile n'est posée sans décision du praticien.
- **Pas de clic droit** : le logiciel ne l'utilise pas.
- **La mise en favori est conservée dans l'historique** du dossier, datée et signée.

## Fichiers

| Fichier | Contenu |
|---------|---------|
| [`index.html`](index.html) | La maquette publiée. Page autonome, ouvrable aussi en local. |
| [`Proposition-favoris.md`](Proposition-favoris.md) | La même proposition en texte. |
| [`CLAUDE.md`](CLAUDE.md) | Conventions du projet : principes actés, identité visuelle, état des arbitrages. |

## Archive

Quatre solutions plus riches ont été étudiées puis écartées — trois petits carrés, barre verticale segmentée, feu tricolore remplaçant « À suivre », rang manuel. Toutes reposaient sur une échelle à trois niveaux et inventaient un vocabulaire visuel que XMED n'a pas. Elles restent documentées dans la section 05 de la maquette, avec leur verdict.

---

Le dossier d'exemple est dérivé d'un cas réel : libellés et codes CIM10 conservés, jours et mois des dates de début décalés, notes libres généralisées.
