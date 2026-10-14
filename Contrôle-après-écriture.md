# Contrôle après écriture

Avec la case « Contrôler toutes les pistes » de l'onglet Écriture, chaque écriture réussie est suivie d'un contrôle complet.

## Déroulement

1. **Relecture.** Les pistes que gw a réellement écrites sont relues en flux, sur trois tours, avec le lecteur et les options de lecteur de l'écriture. Une piste vide de l'image, seulement effacée, n'est pas contrôlée. Si le champ « Pistes » est rempli, seules ces pistes sont concernées.
2. **Classement.** Chaque piste est classée avec les critères de l'onglet [Qualité et alignement](Qualité-et-alignement) : erreurs hors classe, trous de signal, stabilité entre tours et jitter. Une piste À SURVEILLER, CRITIQUE, illisible ou absente de la relecture est faible.
3. **Réécriture.** Les pistes faibles, et elles seules, sont réécrites avec pré-effacement, puis seules remesurées. Les commandes visent exactement ces pistes : cylindres à deux faces faibles en `h=0-1`, sinon une face à la fois. En [écriture lente](Écriture-lente), chaque tête est réécrite par sa propre commande, avec sa précompensation.
4. **Répétition.** L'opération se répète tant qu'il reste des pistes faibles, au plus le nombre de « Passes de réécriture », 3 par défaut, de 0 à 10. À 0, le contrôle signale les pistes faibles sans rien réécrire.

## Résultat

Le journal détaille chaque passe. À la fin, l'onglet Qualité et alignement affiche l'état final de chaque piste, avec le nombre de réécritures ou de retries, et le verdict :

- toutes les pistes saines, éventuellement après réécriture ;
- pistes encore faibles : support fatigué, à recopier sur une autre disquette.

Une piste volontairement instable, comme une protection à bits faibles, restera signalée faible : le nombre de passes borne alors les réécritures inutiles.

## Garde-fous

- **Plus de la moitié des pistes faibles** au premier contrôle, à partir de 20 pistes : aucune réécriture n'est lancée. C'est le signe d'un format non MFM, d'une disquette inadaptée ou d'un lecteur en défaut.
- **Formats non pris en charge.** L'analyse de flux est calibrée pour le MFM double densité. Le contrôle est désactivé, avec un message, pour :
  - les images haute densité : format gw à 500 ou 1 000 kbit/s comme `_hd`, `.1440` ou `raw.500`, format implicite d'un HDM, XDF, FDI, DIM, DCP, D2M ou D4M, ADF HD, IMD à 500 kbit/s, image secteur brute d'au moins 1 200 000 octets, IPF ou HFE à cellule courte, flux SCP haute densité ;
  - les formats et images GCR : Commodore 1541, Apple II, Mac ;
  - les secteurs durs et l'option « TG43 lecteur 8 pouces » (`--gen-tg43`). Un lecteur 8 pouces utilisé sans cette option n'est pas détecté : le contrôle reste actif.

  L'écriture se fait alors sans contrôle.
- **Erreur gw pendant une passe de réécriture.** Le contrôle s'arrête avec un verdict qui tient compte des pistes déjà remesurées.
- **Arrêt.** Le bouton Arrêter interrompt le contrôle à tout moment, entre deux commandes comprises.
