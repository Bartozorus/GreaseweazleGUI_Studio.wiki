# Onglet Écriture

L'onglet construit une commande `gw write` complète. La commande exacte apparaît dans le journal, précédée de `>>>`, avant chaque lancement.

## Image à écrire

- **Image** : IPF, ADF, SCP, HFE, IMG, ST, DSK, RAW, D64, IMD... Pour un ADF, le format `amiga.amigados` est rempli automatiquement, ou `amiga.amigados_hd` pour un ADF haute densité, reconnu à sa taille.
- **Format** : `(auto)` ne transmet aucun `--format`, ce qui est obligatoire pour IPF, SCP et HFE. Saisie libre possible.
- **Profil précomp.** :
  - **Auto (selon image)** : la cellule de l'image est mesurée (IPF et HFE : bits par piste, HFE v3 : débit ; SCP : flux). Une cellule courte, sous 1 950 ns, désigne une image long track, sinon le profil standard 2 µs s'applique. Les images secteur, ADF, IMG, ST, sont standard par définition.
  - **Standard 2 us** ou **Long track 1,89 us** : profil forcé.
  - **Manuel** : le champ `--precomp` n'est jamais modifié.
- **Courbe** : affiche la courbe de précompensation calibrée pour la famille de l'image, voir [Précompensation et calibration](Précompensation-et-calibration).

## Options d'écriture

| Option | Effet |
|---|---|
| Pré-effacer chaque piste | `--pre-erase` : efface la piste juste avant de l'écrire. Recommandé sur une disquette déjà utilisée. |
| Effacer les pistes vides | `--erase-empty` : efface les pistes vides de l'image au lieu de les sauter. |
| Sans vérification | `--no-verify` : déconseillé, supprime la relecture de contrôle de gw. |
| Retries | `--retries` : réécritures d'une piste dont la vérification gw échoue. |
| Écriture lente | Tête 0 puis tête 1, une précompensation par tête, voir [Écriture lente](Écriture-lente). |
| Précompensation (--precomp) | Transmet le profil `cylindre=ns:cylindre=ns...`. Coché automatiquement quand un profil est appliqué. |
| Contrôler toutes les pistes | Relecture complète après écriture, voir [Contrôle après écriture](Contrôle-après-écriture). |
| Passes de réécriture | Nombre maximal de passes de réécriture des pistes faibles, de 0 à 10, 3 par défaut. |
| Calibration précomp | Test standard ou fin, puis « Calibrer » ; « Effacer les calibrations » remet les profils d'origine. Voir [Précompensation et calibration](Précompensation-et-calibration). |

## Options avancées

| Option | Effet |
|---|---|
| Pistes | `--tracks`, par exemple `c=0-79:h=0-1`, ou `c=24` pour réécrire seulement le cylindre 24, ou `c=0:h=0` pour la seule piste 0 face 0. |
| Densel | `--densel` : force le signal density select, broche 2, sur les lecteurs qui l'exploitent. |
| Fake index | `--fake-index`, par exemple `300rpm` ou `200ms`, pour un lecteur sans capteur d'index. |
| Diskdefs | `--diskdefs` : fichier de définitions de formats personnalisé. |
| Flippy | `--reverse`, pour les disquettes flippy. |
| Secteurs durs | `--hard-sectors`. |
| TG43 | `--gen-tg43`, pour les lecteurs 8 pouces. |

## Pendant l'écriture

La barre d'état indique la piste en cours, la progression et les retries. Les pistes qui ont demandé des retries sont listées en fin d'écriture. Le bouton Arrêter interrompt gw et toute séquence en cours, y compris entre deux commandes.

Si gw s'arrête avec le code 0 sans imprimer sa ligne de bilan, l'application signale une opération incomplète et n'enchaîne aucune étape. C'est notamment le cas d'une disquette protégée en écriture : gw affiche alors `Command Failed: WriteProtected`.
