# Jeux

Petits jeux web autonomes, sans dépendance ni serveur.

## Île Déserte — Acte 1

Jeu de survival / factory must build inspiré de Factorio, en un seul fichier `index.html`
(HTML + CSS + JavaScript intégrés, aucune bibliothèque externe).

Un jeune adolescent naïufragé sur une île déserte doit construire une industrie automatisée
pour fabriquer un bateau et rejoindre le continent.

### Jouer

Ouvrez simplement `index.html` dans un navigateur (ordinateur et mobile). Aucun serveur requis.
La partie est sauvegardée automatiquement dans le navigateur (localStorage).

### Contrôles

- **ZQSD / flèches** : déplacement du personnage
- **Molette** : zoom (boutons +/− sur mobile)
- **Clic sur un arbre / minerai** : récolte manuelle (à portée du personnage)
- **Barre d'outils (touches 1 à 8)** : sélectionner une machine à construire
- **Clic sur la carte** : placer / utiliser ; **R** : rotates le fantôme ou l'élément survolé
- **Clic sur une machine sans outil** : changer sa recette ; **E** près du chantier naval : livrer des pièces
- **T** : arbre de recherche ; **H** : aide ; **Tab** : inventaire

### Contenu de l'Acte 1

- Île en pixel art avec eau animée, arbres, pierre, minerai de fer, charbon, sable
- Récolte manuelle puis automatisation : foreuse, scierie, four, assembleur, générateur à charbon
- Tapis roulants directionnels et bras mécaniques (inserters)
- Chaînes de production : bois → planches, minerai de fer → plaques → engrenages → moteurs, sable → verre
- Électricité (générateur à charbon), arbre de recherche, inventaire, production par minute
- Objectif : construire le bateau (coque, voiles, gouvernails, moteurs)

### Feuille de route

- **Acte 2 — Le continent** : carte plus grande, cuivre, pétrole, uranium, silicium,
  raffinerie, usine chimique, centrale électrique, construction de la fusée
- **Acte 3 — La planète** : écran de victoire avec statistiques, puis mode libre
