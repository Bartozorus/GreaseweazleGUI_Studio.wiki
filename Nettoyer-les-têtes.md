# Nettoyer les têtes

Des têtes encrassées lisent et écrivent mal : secteurs manquants, pistes faibles à réécrire, calibration moins sûre. La fenêtre « Nettoyage des têtes » guide leur nettoyage avec une disquette de nettoyage, en cinq étapes illustrées. Elle s'ouvre par la carte « Nettoyer » de la rubrique « Disquettes », par la carte « Nettoyer les têtes du lecteur » de la page « Accueil », par le lien « Nettoyer les têtes du lecteur… » de la page « Lecteurs », ou par le bouton « NETTOYER » de la page « Outils ». Un nettoyage dure moins d'une minute en réglage Standard, plus le séchage après une disquette humide.

> **NE LANCEZ JAMAIS LE NETTOYAGE AVEC UNE VRAIE DISQUETTE**
>
> Pendant le nettoyage, la tête balaie toute la surface en va-et-vient, moteur en marche, pour frotter sa saleté contre le tissu. Une vraie disquette (données, original ou disquette vierge à garder) risquerait d'être rayée par cette saleté et de perdre ses données, sans retour possible. N'insérez qu'une disquette de nettoyage, et suivez d'abord la notice de son kit.
>
> Dans l'application, ce texte figure en tête de la fenêtre, dans un bandeau rouge, au-dessus de la procédure.

![La fenêtre Nettoyage des têtes : avertissement, cinq étapes illustrées, réglages et case de confirmation](images/nettoyage.png)

*La fenêtre « Nettoyage des têtes » avant le lancement : tant que la case n'est pas cochée, « Lancer le nettoyage » reste grisé.*

## Avant de commencer

- Une [disquette de nettoyage](Glossaire#disquette-de-nettoyage) au format du lecteur : une disquette à tissu, vendue pour cet usage, avec la notice de son kit. Jamais une disquette de données, un original ou une disquette vierge à garder.
- Pour une disquette humide, le liquide prévu par la notice du kit. À défaut de consigne, la pratique courante est l'alcool isopropylique à 90 % ou plus.
- Le lecteur à nettoyer, branché et alimenté. Vérifiez qu'il répond avec « Tester le Greaseweazle », dans la page « Lecteurs » ou sur la page « Accueil ».
- Aucune opération en cours : la fenêtre ne s'ouvre pas pendant une commande gw, une calibration, une restauration ou la mesure continue de l'onglet « Qualité & alignement ».

Le journal suggère un nettoyage dans plusieurs cas, par exemple des secteurs illisibles sur l'original d'une restauration (« … Nettoyez les têtes du lecteur et relancez, … »). Depuis la 12.14, une mesure de l'onglet « Qualité & alignement » qui trouve trop de pistes sans signal le conseille aussi : « SUPPORT À SURVEILLER » avec « … nettoyer la tête et relire », ou « AUCUNE PISTE FORMATÉE » (voir [Pistes sans signal](Qualité-et-alignement#pistes-sans-signal)). Une tête encrassée lit en effet du bruit, comme une piste jamais formatée : après le nettoyage, relisez la disquette. Les autres cas sont dans [Dépannage](Dépannage).

## Pas à pas

1. Dans le rail de gauche, cliquez sur « Disquettes », puis sur la carte « Nettoyer ». La fenêtre s'ouvre sur l'avertissement, puis les cinq vignettes de la procédure.
2. Sous les vignettes, choisissez le lecteur, son type, la disquette et la durée : voir [Les réglages](#les-réglages). Les textes des vignettes suivent vos choix.
3. « 1. Disquette de nettoyage » : prenez la disquette de nettoyage, jamais une disquette de données.
4. « 2. Humidifier le tissu » : pour une disquette humide, déposez quelques gouttes d'alcool isopropylique sur le tissu, par la fenêtre du volet. Le tissu doit être humide, pas détrempé. Avec une disquette sèche, la vignette est grisée : rien à faire.
5. « 3. Insérer » : insérez la disquette dans le lecteur que nomme la vignette, volet en avant, comme une disquette ordinaire.
6. « 4. Lancer le nettoyage » : cochez la case « J'ai inséré une disquette de nettoyage dans le lecteur … », puis cliquez sur « Lancer le nettoyage ». La tête va et vient pendant la durée estimée, et le bruit est normal.
7. « 5. Retirer, laisser sécher » : à la fin, retirez la disquette. Après une disquette humide, laissez sécher les têtes avant d'insérer une disquette de données : voir [Séchage](#séchage).

Les vignettes suivent l'avancement : les étapes faites en vert, l'étape en cours en bleu.

### La case de confirmation

Sans la case « J'ai inséré une disquette de nettoyage dans le lecteur … », le bouton « Lancer le nettoyage » reste grisé, et la touche Entrée ne lance rien. La case nomme le lecteur choisi. Elle se décoche à chaque changement de lecteur ou de type de lecteur, et à la fin de chaque nettoyage : cochez-la de nouveau pour relancer.

## Les réglages

| Réglage | Choix | Effet |
|---|---|---|
| « Lecteur : » | A, B, 0 à 3 | Le lecteur qui contient la disquette de nettoyage. À l'ouverture, c'est le lecteur qui écrit ; au lancement du nettoyage, le lecteur choisi devient le lecteur qui écrit. |
| « Type : » | « Lecteur 80 pistes : 3,5 pouces, ou 5,25 pouces haute densité » ou « Lecteur 40 pistes : 5,25 pouces double densité (360 Ko) » | La course de la tête. Un lecteur 40 pistes ne doit pas être envoyé au-delà de sa butée : choisissez pour lui « Lecteur 40 pistes … ». |
| « Disquette : » | « humide (alcool isopropylique) » ou « sèche » | Suivez la notice du kit. Le choix change les vignettes 2 et 5, et le message de fin. |
| « Durée : » | « Standard : 3 passes, 500 ms par position », « Courte : 3 passes, 100 ms par position (réglage de gw) » ou « Longue : 8 passes, 500 ms par position » | Une passe parcourt toute la course de la tête en zigzag, avec un arrêt à chaque position. Standard est le choix par défaut. La durée estimée s'affiche à droite de la liste. |

Depuis la page « Outils », la liste « Durée : » propose aussi « Réglage de l'onglet Outils : … passe(s), … ms par position » : voir [Depuis la page Outils](#depuis-la-page-outils).

Les choix de type, de disquette et de durée sont enregistrés au lancement du nettoyage, et repris à l'ouverture suivante. « Réinitialiser », dans la barre du bas, les remet à humide, 80 pistes et Standard.

## Ce que vous verrez

Pendant le nettoyage, les réglages sont figés, une barre de progression avance, et « Arrêter » remplace « Lancer le nettoyage ». Une ligne indique l'avancement, par exemple « Nettoyage en cours sur le lecteur A : passe 1 sur 3, reste environ 30 s. ». Le journal note le lancement, la commande et le bilan :

```
Nettoyage des têtes du lecteur A : 3 passe(s) en zigzag sur 80 cylindres, 500 ms à chaque position, durée estimée 33 s ; disquette de nettoyage humide.
>>> gw clean --drive=A --passes=3 --linger=500
Pass 0: 9 0 19 10 29 20 …
...
<<< Terminé (code retour : 0, ...)
Nettoyage terminé : retirez la disquette de nettoyage. Disquette humide : laissez sécher les têtes le temps indiqué par la notice du kit avant d'insérer une disquette de données ; à défaut, attendez par prudence jusqu'à 14:35. Comptez cette utilisation sur l'étiquette de la disquette de nettoyage : elle s'use.
```

L'heure de la dernière phrase est un exemple : c'est l'heure de fin plus 5 minutes. La fenêtre affiche le même texte de fin, en couleur, et marque la vignette « 4. Lancer le nettoyage » :

| Fin | Texte de fin | Vignette 4 |
|---|---|---|
| Réussite | « Nettoyage terminé : retirez la disquette de nettoyage. », puis le séchage ou « Le lecteur est prêt. », et le rappel de l'étiquette | verte |
| Arrêt | « Nettoyage interrompu. Le moteur du lecteur peut tourner encore jusqu'à la fin du délai de sécurité du Greaseweazle (watchdog, 10 s par défaut) : … » | orange |
| Échec | « Le nettoyage n'a pas abouti : retirez la disquette de nettoyage, vérifiez le lecteur choisi et son câblage (carte « Tester le Greaseweazle » de l'Accueil), puis relancez. » | rouge |

Après un échec, le journal précise la cause en rouge, par exemple `ÉCHEC du nettoyage des têtes : …` suivi de l'erreur de gw.

### Arrêter le nettoyage

Cliquez sur « Arrêter ». gw est arrêté aussitôt, mais le moteur du lecteur peut tourner encore jusqu'à la fin du délai de sécurité du Greaseweazle, le [watchdog](Glossaire#watchdog-délai-de-sécurité), 10 s par défaut. Attendez qu'il s'arrête avant de retirer la disquette.

« Fermer », Échap ou la croix arrêtent aussi un nettoyage en cours. La fenêtre reste alors ouverte sur le texte de fin ; un second clic la ferme.

### Séchage

Après une disquette humide, laissez sécher les têtes le temps indiqué par la notice du kit. À défaut, attendez 5 minutes par prudence : le texte de fin donne l'heure à attendre. La même consigne s'affiche après un arrêt, ou après un échec survenu une fois une passe faite.

L'application ne bloque aucune opération pendant ce délai. N'insérez pas de disquette de données, et ne lancez ni lecture, ni écriture, ni calibration avant la fin du séchage.

### Usure de la disquette de nettoyage

La disquette de nettoyage s'use à chaque passage. Après chaque nettoyage réussi, le texte de fin rappelle de compter cette utilisation sur son étiquette. Remplacez-la quand la notice du kit l'indique.

## Depuis la page Outils

La page « Outils » s'ouvre par le lien « Outils de la carte et du lecteur… » de la page « Lecteurs » ; depuis la 12.12, elle ne demande plus le mode expert. Son bouton « NETTOYER » ouvre la même fenêtre, avec le même avertissement et la même case. Ses réglages « Passes : » et « Durée par position (ms) : » y forment une quatrième durée, choisie d'office : « Réglage de l'onglet Outils : 3 passe(s), 500 ms par position » avec les valeurs par défaut. Ces deux réglages se changent aussi dans la page « Paramètres », thème « Avancé » : « Nettoyage des têtes : passes » et « Nettoyage des têtes : temps de contact par pas, en ms ». Jusqu'à la version 12.7, ces champs s'appelaient « Clean passes : » et « linger : », et valaient 3 passes de 100 ms : une configuration restée à cet ancien défaut passe à 3 × 500 ms, avec une ligne au journal ; toute autre valeur est gardée. Cette durée n'est pas enregistrée comme choix de la fenêtre.

## En cas de problème

| Situation | Que faire |
|---|---|
| « Lancer le nettoyage » reste grisé. | Cochez la case « J'ai inséré une disquette de nettoyage dans le lecteur … ». Elle se décoche à chaque changement de lecteur ou de type, et à la fin de chaque nettoyage. |
| « Opération en cours : lancez le nettoyage une fois l'opération terminée ou arrêtée. » | Attendez la fin de l'opération en cours, ou arrêtez-la, puis rouvrez la fenêtre. |
| « Le nettoyage n'a pas abouti : … » | Retirez la disquette. Vérifiez le lecteur choisi et son câblage avec la carte « Tester le Greaseweazle », puis relancez. |
| Le moteur tourne encore après « Arrêter ». | Normal : il peut tourner jusqu'à la fin du délai de sécurité du firmware (watchdog, 10 s par défaut), qui l'arrête. Attendez, puis retirez la disquette. |
| Lecteur 5,25 pouces 40 pistes | Choisissez « Lecteur 40 pistes : 5,25 pouces double densité (360 Ko) » dans « Type : » avant de lancer. |

Les messages du journal sont expliqués dans [Dépannage](Dépannage#nettoyage-des-têtes).

## Détails techniques

- **Commande.** `gw clean --drive=<lecteur> --passes=<passes> --linger=<ms>`. L'application ajoute `--device=` si « Port COM : » est rempli dans la page « Lecteurs », et `--cyls=40` pour un lecteur 40 pistes : sans cette option, gw prend 80 cylindres. « Afficher les durées dans le journal », dans la page « Paramètres », ajoute `--time` devant `clean`. Exemples : `gw clean --drive=A --passes=3 --linger=500` en Standard sur un lecteur 80 pistes, `gw clean --drive=B --cyls=40 --passes=8 --linger=500` en Longue sur un lecteur 40 pistes.
- **Ce que fait gw.** `gw clean` fait tourner le moteur, sans lire ni écrire. La tête parcourt toute sa course en zigzag, par blocs de 10 cylindres sur un lecteur 80 pistes et de 5 sur un 40 pistes. Elle reste `--linger` millisecondes à chaque position. Sans option, gw fait 3 passes de 100 ms par position. À la fin de chaque passe, il imprime une ligne `Pass N:`, numérotée à partir de 0, que la barre de progression compte.
- **Durée estimée.** Elle suit le parcours de gw, avec les délais d'usine du firmware : des délais allongés dans la page « Délais » rallongent le nettoyage. La barre suit les passes terminées ou le temps écoulé, et reste sous 100 % tant que gw tourne.

  | Durée | 80 pistes | 40 pistes |
  |---|---|---|
  | Standard | 33 s | 29 s |
  | Courte | 14 s | 10 s |
  | Longue | 1 min 27 s | 1 min 16 s |

- **Réussite.** Le nettoyage est réussi si gw rend le code 0, sans ligne `Command Failed` ni `FATAL`, après toutes ses passes. gw signale un lecteur qui ne répond pas par `Command Failed: …` avec le code 0 : l'application le traite comme un échec.
- **Arrêt.** gw arrêté net ne coupe pas le moteur : le firmware le coupe à la fin du watchdog, réglé dans la page « Délais ». Le temps par position reste sous ce délai : « Durée par position (ms) : » de la page « Outils » va jusqu'à 5 000 ms, pour un watchdog d'usine de 10 000 ms. Au-delà, le firmware couperait le moteur entre deux positions.
- **Activité du lecteur.** Un nettoyage terminé compte comme activité du lecteur : il réduit le [préchauffage](Glossaire#préchauffage) d'une calibration ou d'une écriture lente lancée dans les 5 minutes qui suivent. Après une disquette humide, attendez de toute façon la fin du séchage.
