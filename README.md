# Quartiers & Comptes

Jeu de plateau éducatif de comptabilité (partie double), de 2 à 6 joueurs sur un seul appareil.
Fichier unique : `quartiers-et-comptes.html` (aucune installation, aucun Internet).

**Jouer en ligne :** https://sgirouard-rb.github.io/Quartiers-et-Comptes/ (GitHub Pages). La partie est sauvegardée dans le navigateur de chaque appareil ; pour changer d'appareil, utiliser « Exporter la partie » puis « Importer une partie ».

## Notice pour l'enseignant

### Mise en place
1. Copier `quartiers-et-comptes.html` sur l'appareil (ordinateur, tablette, Chromebook), puis l'ouvrir par un double-clic.
2. Suivre les 3 étapes de mise en place : nombre de joueurs ; nom et couleur de chacun (les noms se choisissent dans une liste, aucune saisie libre) ; options (investissement de départ, durée en tours ou date de fin, mode guidé ou examen, vérification par un pair activée ou non).
3. Chaque joueur inscrit d'abord son investissement initial. Ensuite, à chaque opération, l'appareil indique à qui le passer (« Passe l'appareil à… »).
   - **Vérification par un pair** (activée par défaut) : avant la 1re correction de chaque écriture, le joueur suivant dans l'ordre la vérifie. Il la confirme (le jeu corrige aussitôt et lui montre le résultat) ou la retourne à l'auteur en indiquant son doute (compte, côté, montant, date, équilibre, explication) et les lignes douteuses. Un retour ne compte pas comme essai. Après 2 retours, seule la confirmation reste possible : la correction du jeu tranche.
4. La partie est sauvegardée automatiquement dans le navigateur. Pour changer d'appareil ou archiver : Menu → « Exporter la partie » (fichier JSON), puis « Importer une partie ».
5. En fin de partie, chaque joueur, à son tour, calcule ses soldes, remplit sa balance de vérification et ses trois états financiers. L'écran de résultats donne les classements (meilleure comptabilité, meilleure entreprise et, si la vérification est activée, meilleur vérificateur) et le résumé pour l'enseignant (boutons « Imprimer » et « Exporter CSV »).

### Durée prévue (estimation, à valider en classe)
- Une écriture prend environ 1 à 2 minutes à un élève débutant. Un tour de joueur produit en général 1 ou 2 écritures (2 pour un loyer : une par joueur).
- 3 joueurs × 8 tours : environ 60 à 75 minutes de jeu, plus 15 à 20 minutes par joueur pour les travaux de fin de partie, qui se font l'un après l'autre.
- La vérification par un pair ajoute un passage de l'appareil par écriture : prévoir environ 30 % de temps en plus, ou réduire le nombre de tours.
- Pour une seule période de 75 minutes : 3 joueurs et 4 à 5 tours. Sinon, répartir la partie sur deux périodes, en exportant la partie entre les deux.

### Modifier la configuration
Ouvrir le fichier dans un éditeur de texte (Bloc-notes, TextEdit en mode texte brut, VS Code). L'objet `CONFIG`, en haut du script, est commenté :
- `regles` : investissement et nombre de tours par défaut, honoraires du Départ, taux du loyer, multiplicateur de groupe, jours par tour, tranche du prêt automatique.
- `nomsJoueurs` : liste des noms offerts aux joueurs (nom + emoji servant de pion) ; `nomsParPage` : nombre de noms affichés à la fois.
- `comptes` : plan comptable (numéros et intitulés ; `{nom}` = prénom du joueur).
- `plateau` : nom, groupe et prix des immeubles et des cases spéciales. Le nombre de cases doit être un multiple de 4.
- `speciales` : montants minimal et maximal des cases Électricité, Publicité, Assurance et Réparations.
- `operations` : énoncés et écritures attendues.
- `chance` : cartes Chance (opération, montants minimal et maximal, fréquence relative `poids`).

Garder des montants entiers, multiples de 50 $. Après toute modification, lancer l'autotest (Menu → Outils de l'enseignant → « Lancer l'autotest », ou ajouter `?test` à la fin de l'adresse) : il doit afficher « OK ».
