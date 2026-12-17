# Quartiers & Comptes

Jeu de plateau éducatif de comptabilité (partie double), de 2 à 6 joueurs sur un seul appareil.
Fichier unique : `quartiers-et-comptes.html` (aucune installation, aucun Internet).

**Jouer en ligne :** https://sgirouard-rb.github.io/Quartiers-et-Comptes/ (GitHub Pages). La partie est sauvegardée dans le navigateur de chaque appareil ; pour changer d'appareil, utiliser « Exporter la partie » puis « Importer une partie ».

## Notice pour l'enseignant

### Mise en place
1. Copier `quartiers-et-comptes.html` sur l'appareil (ordinateur, tablette, Chromebook), puis l'ouvrir par un double-clic.
2. Suivre les 3 étapes de mise en place : nombre de joueurs ; nom et couleur de chacun (les noms se choisissent dans une liste, aucune saisie libre) ; options. L'écran des options propose d'abord une **façon de jouer** en un clic : 🌱 *Découverte* (recommandé : correction guidée, audit 1 sur 4, commis, courrier, indices sur demande, sans frais), 💪 *Défi* (audit 1 sur 2, frais de 100 $) ou 📝 *Évaluation* (mode examen, sans commis ni audit, aucun indice). Choisir ensuite l'investissement de départ (5 000, 10 000, 15 000 ou 20 000 $) et la durée (4 à 16 tours, chacun avec une estimation en minutes pour le nombre de joueurs ; le lien « Choisir plutôt une date de fin… » permet une date de fin). La section repliée « ⚙️ Personnaliser (6 options) » donne accès à chaque option ci-dessous ; le bouton ⓘ de chaque ligne en explique l'effet. Une modification affiche « Personnalisé ». Le bas de l'écran résume la partie (joueurs, investissement, durée, façon de jouer) et reste visible.
3. Chaque joueur vérifie d'abord son investissement initial, préparé par le commis. Ensuite, à chaque opération, l'appareil indique à qui le passer (« Passe l'appareil à… »).
4. Pendant son tour, le bandeau **Mon entreprise** montre l'encaisse, l'emprunt bancaire et les immeubles du joueur (groupe complet ou non, loyer). Ces soldes ne comptent que les écritures déjà validées. Toucher un immeuble le met en évidence sur le plateau.

### Options pédagogiques
| Option | Découverte | Effet |
|---|---|---|
| 🎲 **Audit surprise** | 1 sur 4 | À la 1re soumission d'une écriture, un tirage au hasard décide si elle est vérifiée par un autre joueur, lui aussi tiré au hasard. Le tirage ne dépend pas de l'exactitude de l'écriture. Le vérificateur confirme (le jeu corrige aussitôt) ou retourne l'écriture en indiquant son doute (compte, côté, montant, date, équilibre, explication). Un retour ne compte pas comme essai ; après 2 retours, la correction du jeu tranche. Choix : jamais, 1 sur 4, 1 sur 2, toujours. |
| 🧑‍💼 **Commis comptable** | Activé | Le commis prépare l'écriture de départ et chaque type d'opération que le joueur a déjà réussi du premier coup. Il glisse une erreur dans environ 30 % des cas (côtés inversés, mauvais compte, mauvais montant ou mauvaise date). Le joueur approuve ou corrige. Une erreur du joueur le ramène à la rédaction de ce type d'opération. En mode examen, le commis prend un type d'opération en charge dès que le joueur l'a rédigé une fois. |
| 📬 **Courrier** | Activé | Une écriture causée par le tour d'un autre joueur (loyer reçu, carte Chance à deux joueurs) attend le début du tour de son destinataire, au lieu d'interrompre le tour en cours. Le courrier restant est inscrit avant les travaux de fin de partie. |
| 🧾 **Frais comptables** | Aucun | Mode guidé seulement. Montants offerts : 50, 100 ou 200 $. Option plus exigeante, à activer quand les élèves maîtrisent les écritures composées. Écriture erronée : l'auteur paie les frais (une fois par écriture ; l'écriture de départ est exemptée). Erreur repérée à l'audit : le vérificateur touche ces frais. Fausse alerte : le vérificateur paie 50 $. La note de frais est réglée au passage du Départ (et en fin de partie) par une seule écriture composée : 650 Frais de comptabilité, 420 Honoraires de vérification et 100 Encaisse pour le solde net. Ces deux comptes n'existent que si l'option est activée. |
| 💡 **Indices après une erreur** | Sur demande | Mode guidé seulement. *Automatiques* : message, puis indice et ligne surlignée, puis corrigé. *Sur demande* : bouton 💡 à 3 niveaux (explication, ligne fautive, corrigé), 50 $ chacun si les frais sont activés. *Désactivés* : seule la nature de l'erreur est donnée ; le corrigé apparaît au 4e essai. |

Les dés utilisent `crypto.getRandomValues`. Chaque lancer est conservé : historique de la partie → « Statistiques des dés » (fréquence observée de chaque somme comparée à la fréquence théorique, derniers lancers). Le journal des lancers est inclus dans l'exportation JSON.
5. La partie est sauvegardée automatiquement dans le navigateur. Pour changer d'appareil ou archiver : Menu → « Exporter la partie » (fichier JSON), puis « Importer une partie ».
6. En fin de partie, chaque joueur calcule ses soldes, remplit sa balance de vérification et ses trois états financiers. Deux façons de procéder, au choix :
   - **📱 En même temps, chacun sur son appareil** (plus rapide) : un tableau montre une carte par joueur.
     - **Code QR** : l'élève le scanne avec l'appareil photo de sa tablette ou de son téléphone. Le lien ouvre la version en ligne avec ses propres écritures (Internet requis sur l'appareil de l'élève ; l'appareil principal peut rester hors ligne). Le bouton « 🖥️ Tous les codes QR » les affiche tous à la fois pour le projecteur.
     - **Fichier (sans Internet)** : l'élève ouvre le jeu sur son appareil, puis Menu → Importer le fichier.
     - **Faire sur cet appareil** : pour un joueur sans appareil.
     - À la fin, l'élève obtient un **code de résultat** de 10 caractères (ex. `MXV75-6EX1M`). On l'inscrit dans sa carte (« Entrer le code »). Le code est lié à la partie et au joueur : le code d'un autre joueur ou d'une autre partie est refusé. Les résultats décodés s'affichent pour comparaison avec l'écran de l'élève avant l'enregistrement.
     - Les travaux de l'élève restent sur son appareil (un rechargement ne les efface pas et ne permet pas de recommencer) ; seuls les résultats sont transmis.
   - **🔁 À tour de rôle sur cet appareil** : un joueur à la fois, comme auparavant.

   L'écran de résultats donne les classements (meilleure comptabilité, meilleure entreprise et, si la vérification est activée, meilleur vérificateur) et le résumé pour l'enseignant (boutons « Imprimer » et « Exporter CSV »). Le résumé indique aussi, selon les options, les erreurs du commis repérées, les frais payés et gagnés, et le nombre d'indices utilisés.

### Durée prévue (estimation, à valider en classe)
- Une écriture prend environ 1 à 2 minutes à un élève débutant. Un tour de joueur produit en général 1 ou 2 écritures (2 pour un loyer : une par joueur).
- 3 joueurs × 8 tours : environ 60 à 75 minutes de jeu, plus 15 à 20 minutes par joueur pour les travaux de fin de partie à tour de rôle, ou 15 à 20 minutes en tout s'ils se font en même temps sur les appareils des élèves.
- Simulation de 400 parties à 4 joueurs et 8 tours : environ 11 écritures par joueur. Avec le commis, environ 65 % d'entre elles deviennent des vérifications (approuver ou corriger), plus rapides qu'une rédaction complète. Le courrier évite environ 22 % des passages d'appareil en cours de tour.
- L'audit surprise ajoute deux passages de l'appareil par écriture auditée : à 1 sur 4, prévoir environ 10 % de temps en plus ; à « toujours », environ 30 %.
- Pour une seule période de 75 minutes : 3 joueurs et 4 à 5 tours. Sinon, répartir la partie sur deux périodes, en exportant la partie entre les deux.

### Modifier la configuration
Ouvrir le fichier dans un éditeur de texte (Bloc-notes, TextEdit en mode texte brut, VS Code). L'objet `CONFIG`, en haut du script, est commenté :
- `urlEnLigne` : adresse de la version en ligne ouverte par les codes QR de fin de partie (à changer si le jeu est hébergé ailleurs).
- `profils` : les trois façons de jouer (nom, emoji, description et valeur de chaque option). Le premier profil est appliqué par défaut.
- `options` : taux d'audit offerts, taux d'erreur du commis, montants des frais, frais de fausse alerte et d'indice, nombre d'essais avant le corrigé quand les indices sont désactivés.
- `confusions` : erreurs de compte que le commis peut glisser.
- `regles` : investissement et nombre de tours par défaut, montants d'investissement et nombres de tours offerts (`investissementsOfferts`, `toursOfferts`), minutes estimées par tour et par joueur (`minutesParTourJoueur`), honoraires du Départ, taux du loyer, multiplicateur de groupe, jours par tour, tranche du prêt automatique.
- `nomsJoueurs` : liste des noms offerts aux joueurs (nom + emoji servant de pion) ; `nomsParPage` : nombre de noms affichés à la fois.
- `comptes` : plan comptable (numéros et intitulés ; `{nom}` = prénom du joueur).
- `plateau` : nom, groupe et prix des immeubles et des cases spéciales. Le nombre de cases doit être un multiple de 4.
- `speciales` : montants minimal et maximal des cases Électricité, Publicité, Assurance et Réparations.
- `operations` : énoncés et écritures attendues.
- `chance` : cartes Chance (opération, montants minimal et maximal, fréquence relative `poids`).

Garder des montants entiers, multiples de 50 $. Après toute modification, lancer l'autotest (Menu → Outils de l'enseignant → « Lancer l'autotest », ou ajouter `?test` à la fin de l'adresse) : il doit afficher « OK ».
