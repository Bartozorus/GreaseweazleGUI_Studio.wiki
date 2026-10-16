# Autres onglets

## En bref

Cette page présente les onglets qui ne disposent pas d'une page dédiée :
- « Accueil » : les cartes des tâches courantes, le test de la carte et des lecteurs, le réglage du jitter et la courbe de calibration ;
- « Bibliothèque » : retrouver une image disque dans vos dossiers, archives ZIP comprises, et l'écrire sur une disquette en un clic ;
- « Lecture / Dump » : sauvegarder une disquette dans un fichier ;
- les onglets du mode expert, « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre », décrits dans la section « Mode expert » ci-dessous.

Le bouton « Aide » du bandeau, ou la touche F1, ouvre cette page depuis chacun de ces onglets, sauf depuis l'onglet « Accueil », qui ouvre [Premiers pas](Premiers-pas). Les autres onglets disposent de leur propre page : [Restaurer une disquette](Restaurer-une-disquette), [Écriture](Écriture), [Qualité et alignement](Qualité-et-alignement). Les termes techniques sont définis dans le [Glossaire](Glossaire).

## Accueil

### En bref

L'onglet « Accueil » s'affiche au lancement. Sous la question « Que voulez-vous faire ? », il propose huit cartes : un clic sur une carte ouvre l'onglet correspondant, déjà configuré, ou lance l'action annoncée.

![L'onglet Accueil et ses huit cartes](images/accueil.png)

| Carte | Effet |
|---|---|
| « Restaurer une disquette » | Ouvre l'onglet « Restauration » : voir [Restaurer une disquette](Restaurer-une-disquette). |
| « Écrire une image sur une disquette » | Ouvre l'onglet « Bibliothèque » (section suivante). |
| « Sauvegarder une disquette » | Ouvre l'onglet « Lecture / Dump » (plus bas sur cette page). |
| « Vérifier une disquette ou un lecteur » | Ouvre l'onglet « Qualité & alignement » : voir [Qualité et alignement](Qualité-et-alignement). |
| « Tester le Greaseweazle » | Lance `gw info`, puis cherche les lecteurs branchés (A, B, 0 à 3) : voir ci-dessous. |
| « Guide pas à pas » | Ouvre la page [Premiers pas](Premiers-pas) du wiki dans votre navigateur. |
| « Régler le jitter » | Ouvre la fenêtre « Réglage du jitter » : voir ci-dessous. |
| « Courbe de calibration » | Affiche la courbe de précompensation de la dernière calibration : voir ci-dessous. |

### Tester la carte et détecter les lecteurs

Le choix « Lecteur : » du bandeau désigne le lecteur utilisé : A ou B pour un lecteur branché sur une nappe PC avec twist, 0 à 3 pour une nappe droite (lecteur Amiga typique). L'application cherche elle-même le lecteur branché, à deux occasions :

- **au démarrage**, une seconde après l'ouverture de la fenêtre, si `gw.exe` est présent : elle essaie le lecteur mémorisé, puis A, B, 0, 1, 2 et 3, et s'arrête au premier qui répond ;
- **sur un clic sur la carte « Tester le Greaseweazle »** : elle lance `gw info`, qui vérifie que la carte répond (voir [Premiers pas](Premiers-pas)), puis essaie tous les lecteurs et les liste.

Pour essayer un lecteur, l'application lui demande de ramener sa tête au cylindre 0 (`gw seek`). La tête se déplace, mais le moteur ne tourne pas et rien n'est écrit : une disquette insérée ne risque rien. Un lecteur absent, non alimenté ou mal branché ne signale jamais le cylindre 0. Ces essais ne sont pas affichés dans le journal, seul leur résultat l'est. Si le lecteur trouvé n'est pas celui du bandeau, le choix « Lecteur : » passe sur le lecteur trouvé.

**Exemple : un lecteur Amiga sur nappe droite, en position 0, alors que le bandeau indiquait A.** Au démarrage, le journal affiche :

```
Détection des lecteurs : recherche de la piste 0 sur A, B, 0, 1, 2, 3 (gw seek : la tête se déplace, sans rotation ni écriture).
Lecteur 0 sélectionné : le lecteur A ne répond pas.
```

Si le lecteur du bandeau répond, la dernière ligne devient « Lecteur A détecté. ». Avec la carte « Tester le Greaseweazle », une ligne « Lecteur(s) détecté(s) : ... » liste en plus tous les lecteurs qui ont répondu ; elle est précédée, si A, B, 1 ou 2 a répondu, d'un message d'information sur la ligne de sélection partagée (voir « En cas de problème » ci-dessous), que la recherche du démarrage n'écrit pas.

### Régler le jitter

Le jitter mesure la dispersion des intervalles entre les transitions magnétiques d'une piste, en nanosecondes (voir le [Glossaire](Glossaire)) : plus il est faible, plus la piste est nette. Deux seuils de jitter contribuent à l'état de chaque piste, SAINE, À SURVEILLER ou CRITIQUE ; une piste n'est SAINE que si son jitter est sous le premier seuil et si ses erreurs, ses trous de signal et sa stabilité sont bons.

![La fenêtre Réglage du jitter](images/reglage-jitter.png)

1. Cliquez sur la carte « Régler le jitter » de l'onglet « Accueil ». La fenêtre « Réglage du jitter » s'ouvre et rappelle ce que fixent ces seuils.
2. Dans « Préréglage : », choisissez l'un des trois préréglages, ou saisissez vous-même les valeurs de « SAIN si le jitter est inférieur à : » et de « À SURVEILLER s'il est inférieur à : » ; le préréglage affiche alors « Personnalisé ». Au-delà du second seuil, la piste est CRITIQUE. « Valeurs par défaut » revient au préréglage Standard.
3. Cliquez sur « Enregistrer ». Le journal confirme, par exemple pour le préréglage Strict : « Réglage du jitter : SAIN sous 90 ns, À SURVEILLER sous 180 ns, CRITIQUE au-delà (prochaines mesures). ». Comme le rappelle la fenêtre, les nouvelles valeurs valent pour les prochaines mesures.

| Préréglage | SAIN sous | À SURVEILLER sous | CRITIQUE à partir de |
|---|---|---|---|
| « Standard (120 / 250 ns) », par défaut | 120 ns | 250 ns | 250 ns |
| « Strict (90 / 180 ns) » | 90 ns | 180 ns | 180 ns |
| « Très strict (70 / 140 ns) » | 70 ns | 140 ns | 140 ns |

Ces seuils s'appliquent à l'onglet « Qualité & alignement » (état de chaque piste et couleurs de la colonne « Jitter »), au [contrôle après écriture](Contrôle-après-écriture) et au contrôle de la copie pendant une [restauration](Restaurer-une-disquette). Après une écriture contrôlée, une piste qui n'est pas SAINE est réécrite, dans la limite des passes de réécriture : un réglage plus strict fait donc réécrire davantage de pistes, c'est-à-dire davantage d'écritures sur la disquette. Gardez le préréglage Standard si vous n'avez pas de raison précise d'en changer.

Certains jugements gardent toujours les seuils Standard (120 / 250 ns), quel que soit votre réglage : le garde-fou du contrôle après écriture (plus de la moitié des pistes faibles : aucune réécriture), l'état de la disquette d'origine pendant une restauration, et l'analyse d'une image SCP avant son écriture. Un réglage strict ne fait ainsi que réécrire davantage de pistes de la copie ; il ne rejette pas un original lisible et ne bloque pas les réécritures.

### Courbe de calibration

La carte « Courbe de calibration » affiche la courbe de précompensation mesurée par la dernière calibration : pour chaque cylindre, la correction appliquée à l'écriture (voir [Précompensation et calibration](Précompensation-et-calibration), qui explique comment la lire). Elle ouvre la même fenêtre que le bouton « Courbe » de l'onglet « Écriture » (voir [Écriture](Écriture)), sans qu'il soit nécessaire de choisir une image : parmi les familles standard et long track, celle dont la courbe est la plus récente est affichée, avec une courbe par tête si la dernière calibration a été faite en écriture lente.

Si aucune calibration n'est enregistrée, une boîte « Courbe de calibration » l'indique : « Aucune calibration enregistrée. La courbe apparaît après une première calibration : bouton « Calibrer » de l'onglet Écriture, ou première écriture depuis la Bibliothèque. ». C'est aussi le cas juste après une mise à jour de l'application : les calibrations d'une version précédente ne sont pas reprises (voir [Précompensation et calibration](Précompensation-et-calibration)).

### En cas de problème

- **« Aucun lecteur détecté : vérifiez l'alimentation du lecteur, la nappe et son sens, puis le type de nappe (A ou B : nappe PC avec twist ; 0 à 3 : nappe droite). »** Aucun lecteur n'a signalé le cylindre 0. Vérifiez ces trois points, puis cliquez sur « Tester le Greaseweazle ». Ce résultat est mémorisé : au démarrage suivant, seul le lecteur du bandeau est essayé, et le journal l'annonce par « Détection des lecteurs : aucun lecteur au dernier démarrage, seul le lecteur A est testé (carte « Tester le Greaseweazle » de l'Accueil : tous les lecteurs). ».
- **« Lecteur ... : non pris en charge par cette carte (ligne de sélection absente). »** gw a répondu `Invalid unit number` : ce modèle de carte ne câble pas la ligne de sélection de ce lecteur. Le lecteur est sauté ; ce message n'indique pas une panne.
- **« A et 2 utilisent la même ligne de sélection : la détection ne peut pas les distinguer (A ou B : nappe PC avec twist ; 0 à 3 : nappe droite). »** Message d'information, écrit seulement par la carte « Tester le Greaseweazle » : A et 2 passent par la même broche de la nappe, de même que B et 1, et l'essai ne permet pas de savoir lequel est branché. L'application retient A (ou B), sauf si 2 (ou 1) était déjà choisi dans le bandeau ; et si la lettre ainsi préférée a été essayée sans répondre alors que l'autre de la paire a répondu, c'est celle qui a répondu qui est retenue. La recherche du démarrage applique la même règle, sans écrire ce message. Si votre lecteur est en position 2 sur une nappe droite, choisissez 2 vous-même dans « Lecteur : » : au démarrage suivant, ce lecteur est essayé en premier et conservé.
- **« Détection des lecteurs interrompue : ... »** gw a répondu par une erreur sans rapport avec un lecteur, par exemple une carte absente ou un port COM occupé : la cause figure après les deux-points. Voir [Dépannage](Dépannage).
- **« Opération en cours : modifiez le réglage du jitter une fois l'opération terminée. »** Le réglage du jitter est refusé pendant une écriture, une calibration, un contrôle ou une restauration, pour que les critères ne changent pas en cours de route. La carte « Tester le Greaseweazle » est, elle, sans effet pendant une opération.
- **« Le seuil À SURVEILLER doit dépasser le seuil SAIN d'au moins 10 ns. »** Augmentez le second seuil, ou choisissez un préréglage.
- **L'écriture lente réécrit beaucoup de pistes depuis un changement de réglage.** Un préréglage strict classe davantage de pistes À SURVEILLER : revenez au préréglage Standard.

### Détails techniques

- **Détection des lecteurs.** Chaque essai lance `gw seek --drive=<lecteur> 0` (avec `--device=` si « COM : » est rempli) ; un lecteur absent coûte environ 2,6 s. Au démarrage, l'ordre est : lecteur mémorisé, puis A, B, 0, 1, 2, 3, arrêt au premier qui répond ; la carte « Tester le Greaseweazle » essaie les six. A et 2 partagent la broche 14 de la nappe, B et 1 la broche 12 : une seule entrée est retenue par paire. Si l'origine et la destination de l'onglet « Restauration » désignaient toutes deux l'ancien lecteur, elles passent aussi sur le lecteur trouvé (« Restauration : lecteur A remplacé par 0 (origine et destination). »). L'absence de lecteur au dernier démarrage est mémorisée dans la configuration (`detectNone`, section `global`). Si une opération a commencé avant la détection automatique, celle-ci attend la fin de l'opération ; le bouton « Arrêter » interrompt la détection.
- **Seuils de jitter.** « SAIN si le jitter est inférieur à : » accepte de 30 à 300 ns, « À SURVEILLER s'il est inférieur à : » de 40 à 600 ns, au moins 10 ns au-dessus du premier. Ils sont enregistrés dans la configuration, section `quality` (`jitterOk`, `jitterWatch`). La colonne « Jitter » de l'onglet « Qualité & alignement » a quatre couleurs, dont les bornes suivent le réglage : la moitié du seuil SAIN, le seuil SAIN, puis la plus grande de deux valeurs, 80 % du seuil À SURVEILLER ou la moyenne des deux seuils (60, 120 et 200 ns en Standard). L'infobulle du tableau rappelle les seuils en vigueur. L'asymétrie ne colore que sa colonne et le score : elle n'intervient pas dans l'état de la piste.
- **Courbe de calibration.** Pour chaque famille, standard et long track, la carte retient les courbes par tête si elles sont à jour, sinon la courbe commune aux deux têtes, puis affiche la famille dont cette courbe est la plus récente.

## Bibliothèque

### En bref

La bibliothèque affiche le contenu d'un dossier d'images disque, que vous choisissez une fois pour toutes : la « racine ». Elle ouvre les archives ZIP sans les extraire, recherche un nom au fil de la frappe, et écrit l'image choisie avec les réglages appropriés grâce aux boutons « Écriture rapide » et « Écriture lente ». La carte « Écrire une image sur une disquette » de l'onglet « Accueil » renvoie vers cet onglet.

### Pas à pas

1. Ouvrez l'onglet « Bibliothèque », ou cliquez sur la carte « Écrire une image sur une disquette » de l'onglet « Accueil ».
2. À droite du champ « Racine : », cliquez sur le bouton dossier (infobulle « Choisir le dossier racine ») et choisissez le dossier qui contient vos images, par exemple `D:\Amiga`. L'arborescence s'affiche, et le compteur indique « N élément(s) ». La première fois, l'application construit un index du dossier en arrière-plan ; le journal affiche « Bibliothèque : indexation de D:\Amiga en arrière-plan... ». Le bouton voisin (infobulle « Actualiser l'arborescence ») recharge l'affichage.
3. Dépliez les dossiers, ou saisissez un nom dans « Recherche : » (« Nom d'image à rechercher ») : une fois l'index construit, les résultats s'affichent au fil de la frappe ; auparavant, appuyez sur Entrée. Lorsque plusieurs mots sont saisis, tous sont exigés, par exemple `monkey 2 fr` (l'exemple de l'infobulle). Videz le champ pour revenir à l'arborescence.
4. Cochez « Images seulement » pour masquer tout ce qui n'est pas une image disque. Les archives ZIP restent affichées : une fois dépliées, elles ne listent que leurs images, ou « (aucune image) ».
5. Cliquez sur une image. Le cadre de droite affiche son type, sa taille et son chemin, et les boutons « Écriture rapide » et « Écriture lente » deviennent actifs.
6. Insérez la disquette de destination (tout son contenu sera remplacé), vérifiez le « Lecteur » du bandeau, puis cliquez sur :
   - « Écriture lente » pour une copie soignée : la tête 0 puis la tête 1, chacune avec son réglage, puis le contrôle de toutes les pistes et la réécriture des pistes faibles, 3 passes au plus ;
   - « Écriture rapide » pour gagner du temps : une seule passe, les deux têtes ensemble, sans contrôle complet.
7. L'application bascule sur l'onglet « Écriture » pour que vous puissiez suivre l'opération. Si aucune calibration utilisable n'est encore enregistrée pour ce type d'image, elle doit d'abord calibrer le lecteur : avant d'écrire quoi que ce soit, elle ouvre la fenêtre « Calibration precomp », où vous choisissez la disquette qui recevra le motif de test (voir « Avant l'écriture : l'avertissement de calibration » ci-dessous). Sans réponse de votre part dans les 120 secondes, la calibration démarre d'elle-même sur la disquette insérée, puis l'image est écrite. Si le résultat de la calibration est douteux, par exemple non convergé sur certains cylindres, une fenêtre de décision vous montre la courbe avant l'écriture (voir « Après la calibration : résultat douteux » ci-dessous). Avec « Test rapide : niveau par disquette » choisi dans l'onglet « Écriture », chaque écriture commence au contraire par une courte mesure du niveau sur la disquette à écrire, sans refaire la calibration du lecteur. Voir aussi [Écriture lente](Écriture-lente) et [Précompensation et calibration](Précompensation-et-calibration).

Pour une image SCP dont certaines pistes changent d'un tour à l'autre, signe probable d'une protection contre la copie, la fenêtre « Protection contre la copie » demande confirmation avant l'écriture : voir [Écriture](Écriture).

Pour un document rangé avec vos images (notice, scan de la boîte...), sélectionnez-le puis cliquez sur « Ouvrir (application par défaut) ». « Ouvrir le dossier » ouvre l'Explorateur Windows sur le fichier sélectionné.

### Exemple : écrire le Workbench 1.3

Racine `D:\Amiga`, recherche `workbench`. La liste affiche `Workbench 1.3.adf  (880 Ko)`. Un clic sur cette entrée remplit le cadre de droite :

```
Image disquette (.adf)
Taille : 880 Ko
D:\Amiga\Workbench 1.3.adf
```

Un ADF de disquette Amiga double densité a toujours une taille de 901 120 octets (80 cylindres × 2 têtes × 11 secteurs × 512 octets), soit 880 Ko à l'affichage. Après un clic sur « Écriture lente », le journal affiche :

```
Image sélectionnée : D:\Amiga\Workbench 1.3.adf
Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
```

La première ligne confirme le fichier. La seconde résume les réglages appliqués dans l'onglet « Écriture » : l'image entière est écrite, la précompensation (une correction de l'écriture, voir le [Glossaire](Glossaire)) est choisie automatiquement, chaque piste est effacée avant d'être écrite, les pistes vides de l'image sont effacées aussi, gw relit chaque piste et la réécrit jusqu'à 10 fois si la relecture échoue, puis l'application contrôle toutes les pistes. La suite de l'opération se déroule dans l'onglet « Écriture » : voir [Écriture lente](Écriture-lente).

Si l'image se trouve dans une archive, par exemple `Workbench.zip`, dépliez l'archive et cliquez sur l'image : le cadre affiche « Dans l'archive : Workbench.zip », « Entrée : Workbench 1.3.adf », la taille et « Extrait dans un dossier temporaire avant usage. ». Au clic sur un bouton d'écriture, le journal ajoute `Extrait : Workbench 1.3.adf -> C:\Users\<utilisateur>\AppData\Local\Temp\GreaseweazleGUI\Workbench 1.3.adf`.

### Avant l'écriture : l'avertissement de calibration

Pour écrire correctement, l'application applique à chaque cylindre une correction propre à votre lecteur, la précompensation (voir le [Glossaire](Glossaire)). Elle la mesure par une calibration : le lecteur écrit un motif de test sur des cylindres de test, le relit et ajuste la correction, en plusieurs passes. Le résultat est enregistré pour la famille de l'image (standard ou long track), et non pour un lecteur précis, puis réutilisé par les écritures suivantes. En règle générale, la calibration n'a donc lieu qu'à la première écriture d'une famille, puis de nouveau après une mise à jour de l'application (les cas où elle est refaite figurent dans les détails techniques) : une fois pour « Écriture rapide » (calibration commune aux deux têtes), une fois pour « Écriture lente » (calibration par tête). Elle n'est pas refaite automatiquement si vous changez de lecteur : pour calibrer le nouveau lecteur, utilisez le bouton « Calibrer » de l'onglet « Écriture » (voir [Précompensation et calibration](Précompensation-et-calibration)).

Ces écritures répétées sur les mêmes pistes sollicitent le support magnétique et peuvent le fatiguer. Avant chaque calibration, l'application affiche donc la fenêtre « Calibration precomp » et vous propose de calibrer sur une disquette sacrifiée, c'est-à-dire une disquette sans valeur réservée à cet usage, plutôt que sur la disquette à écrire.

![La fenêtre Calibration precomp, avec la case de la disquette sacrifiée](images/calibration-avertissement.png)

*La fenêtre « Calibration precomp » pendant une restauration (image `Workbench 1.3 - original.adf`, test fin, 5 passes, 19 min). Depuis la Bibliothèque, le texte et la case parlent de « la disquette à écrire » au lieu de « la disquette de destination ». Capture faite avec un gw simulé.*

La fenêtre contient, de haut en bas :
- avant une écriture, la phrase « Calibration automatique avant l'écriture : la disquette insérée reçoit d'abord le motif de test, puis l'image. » ;
- la description de la calibration : lecteur, type de test (réglage « Calibration précomp : » de l'onglet « Écriture », « Test standard : 1 cylindre sur 10 » par défaut ; une restauration impose le test fin), image et famille, cylindres de test, durée estimée et nombre de passes ;
- l'avertissement « ATTENTION : la calibration écrit le motif de test sur les mêmes pistes à chaque passe (5 passes prévues, jusqu'à 8 si la courbe demande un encadrement ou des mesures complémentaires (30 cylindres au plus)). Ces écritures répétées sollicitent le support magnétique et peuvent le fatiguer. » en test standard ; en test fin, la parenthèse devient « (5 passes prévues, jusqu'à 6 si la courbe demande un encadrement) » ;
- la consigne « Pour épargner la disquette à écrire, cochez la case ci-dessous (le compte à rebours s'arrête), remplacez-la par une disquette sacrifiée (sans valeur, jamais l'original), puis cliquez sur « Lancer la calibration » : après la calibration, l'application vous demandera de remettre la disquette à écrire. Sinon, la calibration utilise la disquette insérée. » ;
- la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration » ;
- en orange, « Sans réponse, la calibration démarre automatiquement dans 120 s. », qui décompte les secondes ;
- les boutons « Lancer la calibration » (touche Entrée) et « Annuler » (touche Échap, ou la croix de la fenêtre).

Choisissez la réponse adaptée à votre situation :

| Votre situation | Que faire | Ce qui se passe |
|---|---|---|
| Vous tenez à la disquette à écrire (disquette ancienne, rare ou fragile) et vous disposez d'une disquette sans valeur | Cochez la case, retirez la disquette à écrire, insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration » | La disquette sacrifiée reçoit le motif de test. À la fin, l'application vous demande de remettre la disquette à écrire, puis écrit l'image (exemple ci-dessous). |
| La disquette à écrire n'a pas de valeur particulière | Cliquez sur « Lancer la calibration » sans cocher la case | La disquette insérée reçoit le motif de test, puis l'image, sans autre intervention de votre part. |
| Vous n'êtes pas prêt | Cliquez sur « Annuler » | Rien n'est écrit. Le journal affiche « Écriture annulée : la calibration n'a pas été lancée. ». |

**Le compte à rebours.** Si personne ne répond, la calibration démarre quand le décompte atteint zéro, comme sur un clic sur « Lancer la calibration », avec la disquette insérée, et le journal l'indique : « Calibration : avertissement validé automatiquement après 120 s sans réponse. ». Ce délai permet à une écriture lancée juste avant une absence d'aller à son terme. Cocher ou décocher la case arrête le compte à rebours, et la ligne orange devient « Compte à rebours arrêté : insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». » (case cochée) ou « Compte à rebours arrêté : cliquez sur « Lancer la calibration » pour calibrer avec la disquette insérée. » (case décochée). La fenêtre attend alors votre clic, sans limite de temps : case cochée, cet avertissement n'est donc jamais validé automatiquement. La fenêtre qui redemande la disquette à écrire après la calibration a, elle, son propre compte à rebours (étape 4 de l'exemple ci-dessous).

**Choix de la disquette sacrifiée.** Ses cylindres de test sont écrasés à chaque passe, et l'application ne vérifie pas la disquette que vous insérez : n'utilisez jamais un original ni une disquette dont le contenu vous importe.

#### Exemple : calibrer sur une disquette sacrifiée

Aucune calibration par tête encore enregistrée pour les images standard, lecteur A, image `D:\Amiga\Workbench 1.3.adf`, réglage « Calibration précomp : » de l'onglet « Écriture » sur « Test standard : 1 cylindre sur 10 ».

1. Cliquez sur « Écriture lente ». Le journal affiche :

   ```
   Image sélectionnée : D:\Amiga\Workbench 1.3.adf
   Écriture lente : image entière, profil Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture.
   Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
   ```

   La troisième ligne signale qu'aucune calibration par tête n'existe encore pour les images standard. La fenêtre « Calibration precomp » s'ouvre ; elle annonce notamment « Cylindres de test : 0,10,20,30,40,50,60,70,79 (2 faces), ÉCRASÉS à chaque passe. Durée estimée : 2 min pour 5 passes. ».
2. Cochez la case « J'ai inséré une disquette sacrifiée : me redemander la disquette à écrire après la calibration ». Le compte à rebours s'arrête et la ligne orange affiche « Compte à rebours arrêté : insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». ».
3. Retirez la disquette à écrire, insérez la disquette sacrifiée, puis cliquez sur « Lancer la calibration ». Le journal affiche :

   ```
   Calibration sur une disquette sacrifiée : la disquette à écrire sera redemandée avant l'écriture.
   === Calibration precomp : lecteur A, image Workbench 1.3.adf (Standard 2 us, test standard, un cylindre sur 10, une courbe par tête (écriture lente)) ===
   Cylindres de test : 0,10,20,30,40,50,60,70,79 (80 cylindres d'après l'image)
   ...
   ```

   Le déroulement de la calibration est détaillé dans [Précompensation et calibration](Précompensation-et-calibration).
4. À la fin de la calibration, une fenêtre « Calibration precomp » s'ouvre :

   ```
   Calibration terminée.

   Retirez la disquette sacrifiée du lecteur A et insérez la disquette à écrire, puis cliquez sur « Écrire l'image ».
   Annuler : l'image n'est pas écrite.
   ```

   En dessous, en orange, la ligne « Sans réponse, l'écriture de l'image démarre automatiquement dans 120 s. » décompte les secondes. Remettez la disquette à écrire, puis cliquez sur « Écrire l'image » (touche Entrée). Le journal affiche « Calibration terminée : écriture de l'image avec le profil obtenu. » et l'écriture lente commence. La calibration reste enregistrée et sera réutilisée par les écritures lentes suivantes d'images standard.

   Sans réponse au bout de 120 secondes, l'image est écrite sur la disquette présente dans le lecteur, comme sur un clic sur « Écrire l'image », et le journal le signale : « Calibration : remise de la disquette validée automatiquement après 120 s sans réponse. ». Si la disquette sacrifiée est encore dans le lecteur, c'est donc elle qui reçoit l'image : remettez la disquette à écrire avant de vous absenter. « Annuler » (touche Échap, ou la croix de la fenêtre) n'écrit rien.

#### Après la calibration : résultat douteux

Une calibration peut se terminer sur un résultat douteux : courbe non convergée, quand, à la dernière vérification, elle ne suit pas la mesure sur certains cylindres, plafond de 300 ns ou plancher de 0 ns atteint, courbe éloignée des mesures ou, en calibration rapide, forme qui ne correspond pas à la référence (voir [Précompensation et calibration](Précompensation-et-calibration)). Avant d'écrire l'image, l'application ouvre alors une fenêtre « Calibration precomp » qui affiche la courbe obtenue, sous un texte de ce type :

```
La calibration ne donne pas un bon résultat :
  - non convergée aux cylindres <liste>

Écrire l'image : la courbe est conservée et l'image est écrite avec elle.
Arrêter : l'image n'est pas écrite et cette calibration n'est pas conservée (la calibration précédente est rétablie).
```

`<liste>` donne chaque cylindre concerné, suivi de son écart résiduel en nanosecondes entre parenthèses, ou de « non relu ». Cette fenêtre n'a pas de compte à rebours : elle attend votre décision. Deux boutons :
- « Écrire l'image » écrit l'image avec cette courbe, et le journal l'indique : « Calibration : résultat accepté malgré les réserves. » ;
- « Arrêter », la touche Échap ou la croix de la fenêtre n'écrit rien : le journal affiche « Écriture annulée : résultat de calibration refusé. », et la calibration précédente est rétablie.

Avec « Test rapide : niveau par disquette », un troisième bouton, « Calibration complète », refait la référence en test fin, sauf après « Mesurer le niveau et écrire ». Après une calibration sur une disquette sacrifiée, cette fenêtre vient en premier, quand la disquette sacrifiée est encore dans le lecteur ; la fenêtre qui redemande la disquette à écrire suit. Le détail est dans « Résultat douteux : la fenêtre de décision » de [Précompensation et calibration](Précompensation-et-calibration).

### En cas de problème

- **Les boutons d'écriture restent grisés.** La sélection n'est pas une image : dossier, document, archive ZIP non dépliée ou « (aucune image) ».
- **Le compteur affiche « racine introuvable ».** Le dossier racine a été déplacé ou renommé, ou le disque qui le contient a été débranché.
- **Une image ajoutée récemment n'apparaît pas dans la recherche.** Cliquez sur « Réindexer » : l'index est reconstruit en arrière-plan.
- **Message « Format requis ».** Image secteur sans géométrie (IMG, IMA, ST, DSK) : gw doit connaître son format. Choisissez-le dans le champ « Format » de l'onglet « Écriture », où l'image est déjà sélectionnée, puis cliquez de nouveau sur le bouton de la bibliothèque.
- **« ZIP illisible (...) » dans le journal.** L'archive est endommagée ou n'est pas une archive ZIP valide.
- **« Écriture annulée : la calibration n'a pas été lancée. »** Vous avez fermé la fenêtre « Calibration precomp » par « Annuler », Échap ou la croix : rien n'a été écrit. Cliquez de nouveau sur le bouton d'écriture quand vous êtes prêt.
- **La calibration a démarré seule pendant votre absence.** Le journal affiche « Calibration : avertissement validé automatiquement après 120 s sans réponse. ». La disquette insérée, celle à écrire, a reçu le motif de test, puis l'image : l'écriture se déroule normalement, seule cette disquette a subi les passes de calibration. Pour l'éviter, restez devant l'écran au lancement de l'écriture et répondez à la fenêtre ; cocher la case, même pour la décocher ensuite, arrête le compte à rebours.
- **« Écriture annulée : la disquette à écrire n'a pas été remise après la calibration. »** Vous avez cliqué sur « Annuler » dans la fenêtre de fin de calibration (« Calibration terminée. ... ») : l'image n'a pas été écrite, mais la calibration est terminée et enregistrée. Insérez la disquette à écrire et cliquez de nouveau sur le même bouton d'écriture : l'image est écrite sans nouvelle calibration.
- **Case cochée sans changer de disquette.** La calibration a été faite sur la disquette à écrire. Quand la fenêtre de fin de calibration vous demande de la remettre, elle est déjà dans le lecteur : cliquez sur « Écrire l'image ».
- **La disquette sacrifiée est restée dans le lecteur au moment de « Écrire l'image ».** L'application ne vérifie pas la disquette remise : l'image a été écrite sur la disquette sacrifiée. Insérez la disquette à écrire et cliquez de nouveau sur le bouton d'écriture ; la calibration n'est pas refaite.
- **« Calibration : remise de la disquette validée automatiquement après 120 s sans réponse. »** Personne n'a répondu à la fenêtre de fin de calibration : l'image a été écrite sur la disquette présente dans le lecteur. Si c'était encore la disquette sacrifiée, procédez comme au point précédent.
- **« Écriture annulée : résultat de calibration refusé. »** Vous avez cliqué sur « Arrêter » dans la fenêtre de décision qui suit une calibration au résultat douteux : rien n'a été écrit, et la calibration précédente est rétablie. Pour obtenir une meilleure courbe, refaites d'abord la calibration avec le bouton « Calibrer » de l'onglet « Écriture », en test fin ou sur une autre disquette sacrifiée.
- **« Calibration : résultat accepté malgré les réserves. »** Vous avez cliqué sur « Écrire l'image » dans cette fenêtre : l'image a été écrite avec la courbe obtenue. Une courbe non convergée ainsi conservée est réutilisée par l'écriture suivante, sans nouvelle fenêtre ; le journal le rappelle par « Calibration ... de la famille ... non convergée (...) : écriture avec cette courbe. Pour la refaire, bouton « Calibrer » de l'onglet Écriture, de préférence en test fin. », avec « commune » ou « par tête », la famille et la date de la calibration. Si le contrôle après écriture signale des pistes faibles sur les cylindres cités, refaites la calibration, puis réécrivez l'image.
- **« Écriture annulée : image protégée non écrite. »** Vous avez répondu « Non » à la fenêtre « Protection contre la copie » d'une image SCP : rien n'a été écrit. Voir [Écriture](Écriture).

Pour les autres cas, voir [Dépannage](Dépannage).

### Détails techniques

- **Index.** Un index persistant de la racine est construit en arrière-plan, un fichier par racine dans `%LOCALAPPDATA%\GreaseweazleGUI\index-*.tsv`, puis rechargé aux lancements suivants. « Réindexer » le reconstruit : opération à effectuer après l'ajout ou le déplacement de fichiers. Pendant la construction, le compteur affiche « indexation : N fichiers... », puis le journal « Bibliothèque : index construit, N fichiers en S s. » ; l'infobulle du compteur indique la date de construction.
- **Recherche.** Elle porte sur le chemin relatif à la racine, noms de dossiers compris, sans distinction de casse ; tous les mots sont exigés. Elle se lance 350 ms après la dernière frappe si l'index est prêt, ou immédiatement avec Entrée ou le bouton loupe (« Chercher ») ; lancée pendant l'indexation, elle n'affiche ses résultats qu'à la fin de celle-ci. Au plus 2 000 résultats sont affichés (« 2000 premiers sur N »). Si le module d'index (C#) n'a pas pu être compilé, la recherche ne se lance qu'avec Entrée ou la loupe, parcourt les dossiers à chaque fois, plus lentement, et cherche le texte saisi d'un seul bloc dans les noms de fichiers.
- **Archives ZIP.** Elles sont parcourues à la volée, sans extraction préalable. Une entrée n'est extraite dans `%TEMP%\GreaseweazleGUI` qu'au moment de son utilisation, et ce dossier n'est pas vidé ensuite.
- **Filtre.** « Images seulement » masque les fichiers qui ne sont pas des images disque, à l'exception des archives ZIP.
- **Extensions reconnues comme images**, d'après la liste de `gw write --help` en 1.23 : a2r, adf, ads, adm, adl, ctr, d1m, d2m, d4m, d64, d71, d81, d88, dcp, dim, dmk, do, dsd, dsk, edsk, fd, fdi, hdm, hfe, ima, img, imd, ipf, mgt, msa, nfd, nsi, po, raw, sf7, scp, ssd, st, td0, xdf.
- **Documents associés.** Les fichiers txt, pdf, jpg, jpeg, png, gif, nfo et md s'ouvrent dans l'application par défaut de Windows.
- **Écriture rapide et Écriture lente.** Elles écrivent l'image sélectionnée avec les paramètres adaptés : image entière, profil de précompensation Auto, pré-effacement, effacement des pistes vides, vérification gw, 10 essais. Rapide : une commande pour les deux têtes, sans contrôle complet. Lente : tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture. Une calibration automatique précède l'écriture si elle manque pour la famille de l'image (commune en rapide, par tête en lente) ou si elle doit être refaite : mesurée sur le contenu d'une image avant l'introduction du motif de test, ou, en lente, courbes par tête antérieures à la calibration commune. Son type de test est celui du réglage « Calibration précomp : » de l'onglet « Écriture ». La restauration, elle, ne refait jamais une calibration existante : voir [Restaurer une disquette](Restaurer-une-disquette).
  - Avertissement : la fenêtre « Calibration precomp » précède chaque calibration, celles de la Bibliothèque comme celle du bouton « Calibrer » de l'onglet « Écriture » et celle d'une restauration. Sans réponse, elle est validée au bout de 120 s, comme par « Lancer la calibration », et le journal le signale ; cocher ou décocher la case arrête le décompte. La case n'existe qu'avant une écriture : pour une calibration seule (bouton « Calibrer »), la consigne devient « Insérez de préférence une disquette sacrifiée (vierge ou sans valeur), puis validez. ».
  - Disquette sacrifiée, depuis la Bibliothèque : case cochée, la calibration terminée est enregistrée dans la configuration, puis une fenêtre « Écrire l'image » / « Annuler » redemande la disquette à écrire, avec le même compte à rebours que l'avertissement (120 s). « Écrire l'image », ou l'absence de réponse, écrit l'image avec le profil obtenu, sans vérifier la disquette insérée ; « Annuler » n'écrit rien et conserve la calibration. Pendant une restauration, la disquette de destination est redemandée à l'étape « Changer de disquette » ; sans réponse au bout de 120 s, la restauration reprend seule. Que vous répondiez ou non, la disquette insérée y est de nouveau vérifiée avant l'écriture, et l'original reste refusé : voir [Restaurer une disquette](Restaurer-une-disquette).
  - Résultat douteux : avant d'écrire, la fenêtre de décision « Calibration precomp » affiche la courbe (« Écrire l'image » / « Arrêter »), sans compte à rebours. « Arrêter » n'écrit rien et rétablit la calibration précédente ; pendant une restauration, la restauration s'arrête. Après le bouton « Calibrer », la même fenêtre propose « Conserver la courbe » ou « Abandonner la courbe ».
  - Test rapide : avec « Test rapide : niveau par disquette » choisi dans l'onglet « Écriture », les deux boutons mesurent avant chaque écriture le niveau de la dernière calibration complète sur la disquette à écrire, au plus 3 écritures du motif par piste sur 4 à 9 cylindres par tête, sans case de disquette sacrifiée. Voir « Calibration rapide : niveau par disquette » dans [Précompensation et calibration](Précompensation-et-calibration).
  - Calibrations d'une version précédente de l'application : elles ne sont jamais réutilisées. Après une mise à jour, la première écriture qui a besoin d'une calibration la refait : prévoyez une disquette sacrifiée. Voir [Précompensation et calibration](Précompensation-et-calibration).
  - Format : un ADF reçoit `amiga.amigados`, ou `amiga.amigados_hd` d'après sa taille. Une image secteur brute (IMG, IMA, ST, DSK sans signature CPC) exige d'abord un format choisi dans l'onglet « Écriture » ; ce format est conservé seulement si la source est la même (même fichier, ou même archive et même entrée). Les autres images sont traitées en `(auto)` : gw déduit le format.
  - Les options de lecteur de l'onglet « Écriture » (flippy, densel, fake index, diskdefs, secteurs durs, TG43) sont conservées, comme les éléments `step`, `h0.off`, `h1.off` et `hswap` du champ « Pistes ».
  - Nombre de faces de l'image inconnu : « Effacer les pistes vides » est décoché. Image à une seule face en écriture rapide : seule sa tête est écrite.
  - Cas sans calibration automatique (flux SCP, haute densité, secteurs durs, TG43...) : voir [Écriture lente](Écriture-lente) et [Formats et limites](Formats-et-limites).
  - Image SCP : avant l'écriture, l'application analyse le flux (« Analyse de l'image flux... » dans la barre d'état). Des pistes dont le contenu change d'un tour à l'autre déclenchent la fenêtre « Protection contre la copie » (Oui / Non, « Non » par défaut) ; si l'écriture continue, ces pistes et celles déjà critiques dans l'image ne sont ni réécrites ni comptées par le contrôle après écriture. Détail dans [Écriture](Écriture).

## Lecture / Dump

### En bref

« Lecture / Dump » lit une disquette et l'enregistre dans un fichier. Deux usages :
- **archiver** : un fichier `.scp` conserve le [flux](Glossaire), c'est-à-dire le signal magnétique tel qu'il a été lu, tour après tour. C'est la copie la plus fidèle, protections contre la copie comprises, à condition de cocher « Flux brut (--raw) » si vous choisissez un format ;
- **utiliser un émulateur** : un fichier `.adf` (Amiga) ne conserve que les données des secteurs, ce que lisent les émulateurs.

La carte « Sauvegarder une disquette » de l'onglet « Accueil » renvoie vers cet onglet. Pour copier une disquette directement sur une autre, l'onglet « Restauration » prend en charge l'ensemble de l'opération : voir [Restaurer une disquette](Restaurer-une-disquette).

### Pas à pas

1. Protégez l'original en écriture : sur une 3,5", ouvrez la fenêtre de protection ; sur une 5,25", couvrez l'encoche. Une lecture n'écrit rien, mais cette précaution protège l'original en cas de fausse manœuvre.
2. Vérifiez le « Lecteur » dans le bandeau : A ou B pour une nappe PC avec twist, 0 à 3 pour une nappe droite (lecteur Amiga typique). Au démarrage, l'application sélectionne le premier lecteur qui répond (voir « Accueil » ci-dessus). « COM » vide : détection automatique de la carte.
3. Dans « Sortie : », cliquez sur le bouton dossier, choisissez le type de fichier (« Flux SCP (préservation) », « ADF (AmigaDOS) », « Kryoflux stream », « HFE ») et saisissez un nom. La fenêtre de Windows demande confirmation avant de remplacer un fichier existant ; un fichier existant dont le nom est saisi directement dans le champ est remplacé sans confirmation.
4. « Format » : le format de la disquette, par exemple `amiga.amigados` pour une disquette Amiga double densité. Avec un format, gw vérifie chaque secteur et relit les pistes incomplètes. « (auto) » lit le flux sans rien décoder. Lorsque vous choisissez un fichier `.adf` avec le bouton dossier, le format `amiga.amigados` est renseigné automatiquement ; un autre type de fichier remet « Format » sur « (auto) » : choisissez donc la sortie avant le format.
5. « Tours » : nombre de rotations lues par piste, 5 par défaut, valeur recommandée pour un archivage SCP.
6. « Essais » : nombre de relectures d'une piste dont des secteurs manquent, 10 par défaut. Ce réglage n'a d'effet qu'avec un format.
7. « Pistes » : laissez le champ vide (« vide = toutes ») pour lire toute la disquette.
8. « Flux brut (--raw) » : le choix vous appartient, l'application ne l'ajoute jamais d'elle-même. Cochez-le pour un `.scp` ou un `.raw` lu avec un format : le fichier conserve le flux réel, et le format sert seulement à contrôler les secteurs et à relire les pistes incomplètes. Sans cette option, gw enregistre un flux reconstitué à partir des secteurs décodés, et le journal vous en avertit. Cette option est ignorée pour une image secteur (`.adf`, `.img`, `.ima`, `.st`, `.dsk`). « Face B flippy (--reverse) », « Densel » et « Diskdefs » ne servent que dans des cas particuliers (voir les détails techniques).
9. Cliquez sur « LIRE LA DISQUETTE » et suivez le journal.

### Exemple : sauvegarder une disquette Amiga en SCP

Réglages : « Lecteur » A, « Sortie » `D:\Archives\Ma disquette.scp` (type « Flux SCP (préservation) »), « Format » `amiga.amigados` choisi dans la liste, « Tours » 5, « Essais » 10, « Pistes » vide, « Flux brut (--raw) » coché. Cliquez sur « LIRE LA DISQUETTE ».

**Le journal :**

```
>>> gw read --drive=A --revs=5 --retries=10 --raw --format=amiga.amigados "D:\Archives\Ma disquette.scp"
Reading c=0-79:h=0-1 revs=5
Format amiga.amigados
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
T0.1: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
T79.1: AmigaDOS (11/11 sectors) from Raw Flux (...)
Cyl-> 0         1         2   ...
H. S: 0123456789012345678901234...
0. 0: .........................
...
1.10: .........................
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ... s, ... ligne(s) reçues)
```

Ligne par ligne :
- `>>> gw read ...` : la commande lancée. `--drive=A` provient du bandeau ; `--revs=5` de « Tours » ; `--retries=10` de « Essais » ; `--raw` provient de « Flux brut (--raw) » et enregistre le flux réel ; `--format=amiga.amigados` sert à vérifier les secteurs et à relire les pistes incomplètes ; le fichier à créer figure en dernier.
- `Reading c=0-79:h=0-1 revs=5` : gw va lire les cylindres 0 à 79 sur les têtes 0 et 1, 5 tours par piste. `Format amiga.amigados` confirme le format.
- `T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)` : piste 0 (cylindre 0, tête 0) : les 11 secteurs AmigaDOS de la piste ont été décodés. Entre parenthèses, gw indique le nombre de transitions et la durée lue.
- La grille `Cyl->` / `H. S:` résume la lecture : une ligne par tête et par secteur (`0. 0` = tête 0, secteur 0 ; `1.10` = tête 1, secteur 10), une colonne par cylindre ; un point `.` correspond à un secteur lu, un `X` à un secteur manquant. Les lignes réelles vont jusqu'au cylindre 79.
- `Found 1760 sectors of 1760 (100%)` : les 1 760 secteurs de la disquette (80 × 2 × 11) ont été lus.
- `<<< Terminé (code retour : 0, ...)` : gw a terminé sans erreur.

Si la lecture d'une piste est incomplète, gw la relit et l'indique : `T0.0: AmigaDOS (9/11 sectors) from Raw Flux (...) (Retry #1.1)`, jusqu'à `(Retry #1.10)` avec 10 essais, puis `T0.0: Giving up: 2 sectors missing` s'il manque toujours 2 secteurs. Le flux de la piste est tout de même enregistré, et `Found` passe sous 100 %.

Si vous laissez « Flux brut (--raw) » décoché, la commande ne contient pas `--raw` et le journal commence par : « Lecture : flux avec un format, sans « Flux brut » : gw enregistre un flux reconstitué à partir des secteurs décodés ; les pistes protégées ou illisibles ne sont pas conservées telles quelles. Cochez « Flux brut (--raw) » pour garder le flux réel. » Le fichier contient alors des pistes recalculées, et non le signal lu (voir les détails techniques).

### Variante : disquette protégée ou de format inconnu

Laissez « Format » sur « (auto) » et décochez « Flux brut (--raw) », inutile dans ce cas. La commande devient `gw read --drive=A --revs=5 --retries=10 "D:\Archives\Ma disquette.scp"`, sans `--raw` (un `.scp` sans format est déjà un flux brut), et chaque piste s'affiche `T0.0: Raw Flux (...)`. gw ne vérifie rien et ne relit rien : « Essais » est sans effet, mais les pistes de protection sont enregistrées telles quelles, sans perte de temps en relectures inutiles. Sans format, gw lit les cylindres 0 à 81.

### Variante : un ADF pour un émulateur

« Sortie » `D:\Archives\Ma disquette.adf`, choisi avec le bouton dossier : le format `amiga.amigados` est renseigné automatiquement. La commande devient `gw read --drive=A --revs=5 --retries=10 --format=amiga.amigados "D:\Archives\Ma disquette.adf"`. Si « Flux brut (--raw) » est coché, le journal affiche « Lecture : image secteur, --raw ignoré (gw le refuse pour ce type de fichier). ». Le fichier fait 901 120 octets. Pour obtenir les deux, archive et image pour émulateur, lisez la disquette une seule fois en SCP, puis convertissez le SCP en ADF dans l'onglet « Conversion » (mode expert).

### En cas de problème

- **« Indiquez un fichier de sortie. »** Le champ « Sortie » est vide.
- **`Sector image requires a disk format to be specified`.** Fichier `.img`, `.ima`, `.st` ou `.dsk` avec le format « (auto) » : choisissez le format de la disquette.
- **`Giving up: N sectors missing`, `Found` sous 100 %.** Nettoyez les têtes (onglet « Outils », « NETTOYER », en mode expert), relancez avec davantage d'« Essais », essayez un autre lecteur, ou mesurez la disquette dans [Qualité et alignement](Qualité-et-alignement). Dans un ADF, chaque secteur manquant est rempli du motif `-=[BAD SECTOR]=-` : préférez un SCP pour une disquette usée. Sur une disquette protégée, ce résultat est normal : utilisez « (auto) ».
- **`Bad Kryoflux image name pattern`.** Un flux Kryoflux est une série de fichiers, un par piste : le nom doit se terminer par deux chiffres, un point, la tête et `.raw`, par exemple `D:\Archives\Ma disquette\track00.0.raw`.
- **`Command Failed: ...` ou « ERREUR : opération incomplète ».** Voir [Dépannage](Dépannage).

### Détails techniques

Options de `gw read`, dans l'ordre où l'application les passe :

| Réglage | Option gw | Remarques |
|---|---|---|
| « Lecteur », « COM » du bandeau | `--drive=`, `--device=` | `--device` seulement si « COM » est rempli |
| « Tours » (1 à 30) | `--revs=` | toujours transmis : il remplace la valeur par défaut de gw, 1,1 tour, pour `amiga.amigados` |
| « Essais » (0 à 50) | `--retries=` | toujours transmis ; gw l'ignore sans format. L'onglet n'envoie pas `--seek-retries` (la restauration en ajoute 2) |
| « Flux brut (--raw) » | `--raw` | règles ci-dessous |
| « Face B flippy (--reverse) » | `--reverse` | face B d'une disquette flippy (5,25" retournée) : le flux est lu à l'envers |
| « Format » | `--format=` | omis pour « (auto) » ; saisie libre possible |
| « Pistes » | `--tracks=` | par exemple `c=0-79:h=0-1` ; vide : toutes les pistes du format, ou `c=0-81:h=0-1` sans format |
| « Densel » | `--densel=H` ou `L` | force le signal de densité du lecteur (broche 2) ; « (non) » le laisse au lecteur |
| « Diskdefs » | `--diskdefs="..."` | fichier de définitions de formats personnalisés ; vide : formats intégrés à gw |
| « Sortie » | fichier | son extension détermine le type d'image |

- **`--raw` au choix** : l'application ne l'ajoute jamais d'elle-même. Pour un `.scp` ou un `.raw` lu avec un format sans « Flux brut (--raw) », le journal émet un avertissement (« Lecture : flux avec un format, sans « Flux brut » : ... »). Sans `--raw`, gw émet la piste décodée, re-synthétisée en piste propre : les secteurs manquants y deviennent des secteurs valides contenant `-=[BAD SECTOR]=-` (checksums recalculés), et toute conversion ou écriture ultérieure afficherait 100 %.
- **`--raw` ignoré** pour une image secteur (`.adf`, `.img`, `.ima`, `.st`, `.dsk`) : gw ne peut pas y écrire de flux. Un `.adf` sans format est lu en `amiga.amigados`, le format par défaut de gw pour ce type ; les autres images secteur exigent un format.
- **Essais avec `--raw`** : à chaque relecture, gw ajoute les tours relus au flux de la piste. Un SCP déclare cependant dans son en-tête un nombre de tours unique, le plus petit de toutes les pistes, et ne relit que ces tours : les tours ajoutés par les essais sont écrits dans le fichier mais ignorés à la relecture, et la ligne `Found` reflète les relectures, pas le contenu du fichier.
- **Relectures** (avec un format) : jusqu'à « Essais » relectures physiques de `max(Tours, 3)` tours, soit 5 avec le réglage par défaut ; les secteurs corrects s'accumulent d'une relecture à l'autre.
- **Kryoflux** : un fichier par piste, nommé `<préfixe>NN.T.raw`.

## Mode expert

La case « Mode expert », en haut à droite du bandeau, détermine les onglets affichés :
- **décochée** : les six onglets utiles au quotidien, « Accueil », « Restauration », « Bibliothèque », « Écriture », « Lecture / Dump » et « Qualité & alignement » ;
- **cochée** : tous les onglets. « Conversion » et « Comparaison » s'insèrent après « Lecture / Dump » ; « Outils », « Délais » et « Commande libre » suivent « Qualité & alignement ».

Une première installation démarre sans le mode expert. Une configuration issue d'une version précédente, qui ne connaissait pas ce réglage, l'active, afin de préserver vos habitudes. Le choix est enregistré dans la configuration. Si une fonction a besoin d'un onglet masqué, l'application coche la case automatiquement. Pendant une restauration, la case est verrouillée.

### Conversion

#### En bref

« Conversion » transforme un fichier image en un autre format, sans lecteur ni disquette. Usage typique : produire, à partir d'un SCP d'archive, un ADF pour un émulateur.

#### Pas à pas

1. Cochez « Mode expert », puis ouvrez l'onglet « Conversion ».
2. « Source : » : le fichier à convertir (bouton dossier).
3. « Destination : » : le fichier à créer ; son extension détermine le type. Si vous choisissez un `.adf` avec le bouton dossier, le format `amiga.amigados` est renseigné automatiquement.
4. « Format : » : le format de décodage, nécessaire pour passer d'un flux (SCP, RAW) à une image secteur (ADF).
5. « Pistes : » : laissez le champ vide pour convertir toutes les pistes.
6. Cliquez sur « CONVERTIR ».

#### Exemple : du SCP à l'ADF

« Source » `D:\Archives\Ma disquette.scp` (le fichier de l'exemple « Lecture / Dump »), « Destination » `D:\Archives\Ma disquette.adf` choisi avec le bouton dossier, « Format » renseigné automatiquement avec `amiga.amigados`. Après un clic sur « CONVERTIR », le journal affiche :

```
>>> gw convert --format=amiga.amigados "D:\Archives\Ma disquette.scp" "D:\Archives\Ma disquette.adf"
Format amiga.amigados
Converting c=0-79:h=0-1 -> c=0-79:h=0-1
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
T79.1: AmigaDOS (11/11 sectors) from Raw Flux (...)
(grille Cyl-> / H. S: comme en lecture)
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ... s, ... ligne(s) reçues)
```

- `gw convert` : ni `--drive` ni `--device`, la conversion n'utilise pas le Greaseweazle. Viennent ensuite le format, puis la source et la destination.
- `Converting c=0-79:h=0-1 -> c=0-79:h=0-1` : pistes lues dans la source, puis pistes écrites dans la destination.
- `T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)` : la piste 0 du flux a été décodée, 11 secteurs sur 11.
- `Found 1760 sectors of 1760 (100%)` : l'ADF est complet, 901 120 octets.

#### En cas de problème

- **« Fichier source introuvable. »** ou **« Indiquez un fichier de destination. »** : vérifiez les deux champs.
- **`Sector image requires a disk format to be specified`.** Destination `.img`, `.st`... avec « (auto) » : choisissez le format.
- **`Found` sous 100 %.** Le flux contient des secteurs illisibles : ils sont remplis de `-=[BAD SECTOR]=-` dans l'ADF. Sur une disquette protégée, les pistes de protection ne se décodent pas en AmigaDOS (`0/11 sectors`) : l'ADF ne peut pas les contenir, conservez le SCP.

#### Détails techniques

Commande : `gw convert [--format=F] [--tracks=T] "source" "destination"`. Sans format, gw prend le format par défaut de la source, puis celui de la destination (`amiga.amigados` pour un `.adf`). « Pistes » limite les pistes lues et converties. Un fichier destination existant est remplacé ; la fenêtre « Enregistrer sous » de Windows demande confirmation.

### Comparaison

#### En bref

« Comparaison » vérifie qu'une disquette contient exactement les mêmes données qu'un fichier image, par exemple juste après son écriture. La disquette est lue, décodée, puis comparée octet par octet à l'image.

#### Pas à pas

1. Cochez « Mode expert », puis ouvrez l'onglet « Comparaison ».
2. « Référence : » : l'image de référence (ADF, IPF, SCP...). « Reprendre l'image de l'onglet Écriture » recopie l'image de l'onglet « Écriture » et son format.
3. « Format : » : le format de décodage commun, `amiga.amigados` par défaut. Cet onglet ne propose pas « (auto) ».
4. « Essais : » : relectures d'une piste incomplète, 10 par défaut.
5. Insérez la disquette, vérifiez le « Lecteur » du bandeau, puis cliquez sur « COMPARER LA DISQUETTE ».

#### Exemple : vérifier un Workbench fraîchement écrit

Après l'écriture de `D:\Amiga\Workbench 1.3.adf`, cliquez sur « Reprendre l'image de l'onglet Écriture » (Référence et Format `amiga.amigados` renseignés), réglez « Essais » sur 10, puis cliquez sur « COMPARER LA DISQUETTE ». Le journal affiche :

```
=== Comparaison : Workbench 1.3.adf (amiga.amigados) ===
Référence déjà au format décodé : copiée sans conversion.
>>> gw read --drive=A --retries=10 --format=amiga.amigados "C:\Users\<utilisateur>\AppData\Local\Temp\GreaseweazleGUI\cmp-AAAAMMJJ-HHMMSS-disquette.adf"
Reading c=0-79:h=0-1 revs=1.1
Format amiga.amigados
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ... s, ... ligne(s) reçues)
Comparaison : IDENTIQUE (901120 octets)
```

- `Référence déjà au format décodé` : la référence est déjà un ADF, elle est copiée telle quelle. Un IPF ou un SCP serait d'abord converti par `gw convert`.
- `gw read ... --format=amiga.amigados` : la disquette est lue et décodée dans un ADF temporaire. `revs=1.1` : cet onglet n'ayant pas de réglage « Tours », gw lit 1,1 tour par piste, sa valeur par défaut pour ce format.
- `Comparaison : IDENTIQUE` : les deux fichiers sont identiques.

Le cadre de l'onglet affiche :

```
Référence : Workbench 1.3.adf
Format    : amiga.amigados
Taille    : référence 901120 o / disquette 901120 o
SHA1 ref  : <empreinte>
SHA1 disq : <empreinte>

RÉSULTAT : IDENTIQUE - la disquette correspond octet pour octet à la référence
           sur l'ensemble des pistes décodables au format amiga.amigados.

Fichiers décodés conservés :
  C:\Users\<utilisateur>\AppData\Local\Temp\GreaseweazleGUI\cmp-AAAAMMJJ-HHMMSS-reference.adf
  C:\Users\<utilisateur>\AppData\Local\Temp\GreaseweazleGUI\cmp-AAAAMMJJ-HHMMSS-disquette.adf
```

Les deux empreintes SHA1 (une signature calculée sur l'ensemble du fichier) sont égales lorsque les fichiers sont identiques. En cas d'écart, le résultat devient `RÉSULTAT : DIFFÉRENT - <n> octet(s) sur <n> secteur(s) / <total>`, suivi de `Pistes en écart (<n>) :` et, pour chaque piste, d'une ligne `Cyl <c> Head <t> (piste <p>) secteurs : <liste>`.

#### En cas de problème

- **« Image de référence introuvable. »** ou **« Choisissez un format de décodage. »** : vérifiez les deux champs.
- **« (tailles différentes : vérifier le format de décodage) ».** Le format ne correspond pas à la disquette ou à la référence (DD au lieu de HD, par exemple).
- **Tous les secteurs d'une piste diffèrent.** La piste est probablement illisible ou non AmigaDOS (protection). Si seuls quelques secteurs isolés diffèrent, le support est marginal : mesurez-le dans [Qualité et alignement](Qualité-et-alignement).
- **« ÉCHEC : gw a retourné le code N. Voir le journal. »** La conversion ou la lecture a échoué : consultez le journal.

#### Détails techniques

La référence est convertie par gw dans le format de décodage choisi (`gw convert --format=F`), sauf si son extension est déjà celle du format décodé : `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour les autres. La disquette est lue dans ce même format (`gw read --drive --retries --format`, sans `--revs`), puis les deux fichiers sont comparés octet par octet, par secteurs de 512 octets. Les écarts sont regroupés par piste pour `amiga.amigados` (11 secteurs par piste), `amiga.amigados_hd` (22), `ibm.360`, `ibm.720` et `atarist.720` (9), `atarist.800` (10), `atarist.880` (11), `ibm.1440` (18) ; pour les autres formats, la liste donne les secteurs logiques et leur position (offset), 40 au plus. Au plus 60 pistes sont listées. Les fichiers décodés restent dans `%TEMP%\GreaseweazleGUI`.

Seules les pistes décodables dans ce format sont comparées : les pistes de protection d'un IPF, non AmigaDOS, n'apparaissent pas. Un flux brut SCP n'est jamais identique d'une lecture à l'autre : il n'existe donc pas de comparaison bit à bit au niveau du flux.

### Outils

#### En bref

« Outils » teste la carte et le lecteur, et regroupe les commandes de maintenance de gw. Trois boutons demandent une attention particulière : « EFFACER » (irréversible), « NETTOYER » (avec une disquette de nettoyage seulement) et « Mise à jour firmware » (ne pas débrancher).

#### Pas à pas

Cochez « Mode expert », ouvrez l'onglet « Outils », choisissez le lecteur et le port COM dans le bandeau, puis cliquez sur le bouton souhaité. Chaque bouton lance une commande gw, affichée dans le journal après `>>>` :

| Bouton | Commande | Rôle |
|---|---|---|
| « Tester la carte (info) » | `gw info` (+ `--device=` si « COM » est rempli) | vérifie que la carte répond ; la carte « Tester le Greaseweazle » de l'onglet « Accueil » lance la même commande, puis détecte les lecteurs |
| « Mesurer la vitesse (rpm) » | `gw rpm --drive=A` | vitesse de rotation du lecteur, une disquette insérée |
| « Débit USB (bandwidth) » | `gw bandwidth` | débit de la liaison USB entre le PC et la carte |
| « Réinitialiser la carte (reset) » | `gw reset` | remet la carte dans son état de démarrage |
| « Mise à jour firmware » | `gw update`, après confirmation | installe le dernier firmware de la carte |
| « Seek » (« Seek cylindre : ») | `gw seek --drive=A <cylindre>` | déplace la tête sur un cylindre, sans lire ni écrire |
| « EFFACER » (« Erase tracks : ») | `gw erase --drive=A [--tracks=...]`, après confirmation | efface la disquette, ou les pistes indiquées |
| « NETTOYER » (« Clean passes : », « linger : ») | `gw clean --drive=A --passes=3 --linger=100` | nettoie les têtes avec une disquette de nettoyage |
| « Appliquer » (« Pin : ») | `gw pin --drive=A <broche> <H ou L>` | voir l'avertissement ci-dessous |

> **Opérations à risque.**
>
> - **« EFFACER »** efface définitivement. L'application demande confirmation (« Confirmation effacement ») : « Opération IRRÉVERSIBLE : TOUTE la disquette dans le lecteur A sera effacée. Continuer ? », ou « les pistes ... » si « Erase tracks » est rempli. Vérifiez le lecteur du bandeau et la disquette insérée avant de répondre « Oui ».
> - **« NETTOYER »** frotte les têtes contre la disquette insérée. L'application rappelle : « Insérez une DISQUETTE DE NETTOYAGE (jamais une disquette de données) puis validez. » Une disquette de données serait abîmée.
> - **« Mise à jour firmware »** : « Mettre à jour le firmware du Greaseweazle ? Ne pas débrancher pendant l'opération. » gw télécharge le dernier firmware sur Internet : une connexion est donc nécessaire.
> - **« Appliquer » (Pin)** ne fonctionne pas avec les versions actuelles de gw : depuis gw 0.28, la commande attend `pin set` ou `pin get`, et gw répond `usage: gw pin get|set [-h] ...` sans rien modifier. Pour régler une broche, utilisez la « Commande libre », par exemple `pin set 2 L`.

#### Exemple : tester la carte et le lecteur

1. Cliquez sur « Tester la carte (info) » : le journal affiche `>>> gw info`, puis `Host Tools:` (la version de gw), `Device:` et, en dessous, `Port:`, `Model:`, `MCU:`, `Firmware:`, `Serial:` et `USB:`. Si la carte n'est pas trouvée, `Device:` est suivi de `Not found`. Si un firmware plus récent existe, gw ajoute `*** New firmware version ... is available`.
2. Insérez une disquette, puis cliquez sur « Mesurer la vitesse (rpm) » : `>>> gw rpm --drive=A` puis une ligne `Rate: ... rpm ; Period: ... ms`, la vitesse de rotation et la durée d'un tour. Un lecteur 3,5" standard tourne à 300 tr/min, soit 200 ms par tour. Pour plusieurs mesures successives, utilisez la « Commande libre » (exemple ci-dessous).

#### En cas de problème

- **`Not found` après `Device:`.** La carte n'est pas détectée : câble USB, pilote, ou port COM erroné dans le bandeau (videz-le pour activer la détection automatique). Voir [Dépannage](Dépannage).
- **`Rate:` très éloigné de 300 rpm** sur un lecteur 3,5". Courroie ou moteur usé, ou mauvais lecteur sélectionné.
- **`**WARNING** BELOW REQUIRED MIN.`** après « Débit USB (bandwidth) ». La liaison USB est trop lente : branchez la carte directement sur le PC, sans hub, et changez de câble.
- **« Seek » avec une valeur négative est refusé.** L'infobulle évoque des valeurs négatives pour un lecteur flippy, mais gw les refuse depuis la version 1.10. Au-delà de 83, gw demande une confirmation au clavier (`Seek to extreme cylinder ..., Yes/No?`) que l'application ne peut pas lui transmettre : restez entre 0 et 83.
- **`usage: gw pin get|set [-h] ...`** après « Appliquer » : voir l'avertissement ci-dessus.

#### Détails techniques

- `gw info` n'utilise que `--device` ; `rpm`, `seek`, `erase`, `clean` et `pin` reçoivent `--drive` et `--device` du bandeau ; `bandwidth`, `reset` et `update` ne reçoivent aucune option. Pour savoir si un firmware plus récent existe, `gw info` interroge GitHub.
- `gw bandwidth` affiche les débits minimal, moyen et maximal en écriture (`Write Bandwidth`) et en lecture (`Read Bandwidth`), en Mbit/s, puis `Estimated Consistent Min. Bandwidth`.
- `gw reset` remet la carte dans son état de démarrage. Depuis gw 1.21, il conserve les délais modifiés dans l'onglet « Délais » ; `gw reset --delays`, à saisir dans la « Commande libre », les remet aussi aux valeurs d'usine.
- `gw update` télécharge le dernier firmware publié. Messages possibles : `Updating Main Firmware to version ...` puis `Done.` ; `** SKIPPING UPDATE:` si la carte est déjà à jour ; `** Unplug device and remove the Update Jumper` sur un modèle qui demande un cavalier de mise à jour.
- « Seek cylindre » : de -8 à 85 dans l'interface ; gw 1.23 n'accepte que les valeurs positives et demande confirmation au-delà de 83. Le moteur du lecteur n'est pas mis en marche.
- « Erase tracks » : spécification de pistes facultative (`c=0-9:h=0`, par exemple) ; vide, gw efface `c=0-81:h=0-1`. gw affiche `Erasing ...` puis une ligne `T<c>.<t>: Erasing Track` par piste.
- « Clean passes » (1 à 20, 3 par défaut) et « linger » (0 à 5 000 ms, 100 par défaut, temps de contact par pas) : gw balaie les cylindres en zigzag ; chaque passe s'affiche `Pass 0:` suivi des cylindres parcourus.
- « Pin » : broche 1 à 34 (2 par défaut), niveau H ou L.

### Délais

#### En bref

« Délais » règle les temporisations de la carte Greaseweazle : attente après un pas de la tête, démarrage du moteur, etc. Ne modifiez ces valeurs que si un lecteur, souvent ancien, ne parvient pas à se positionner (`Track 0 not found`, déplacements de tête en échec).

#### Pas à pas

1. Cochez « Mode expert », puis ouvrez l'onglet « Délais ».
2. Cliquez sur « Afficher les délais actuels » : `gw delays` liste les valeurs de la carte.
3. Cochez la case du délai à modifier (le champ devient actif) et saisissez la valeur. Les valeurs pré-remplies sont les valeurs d'usine, à titre indicatif.
4. Cliquez sur « Appliquer les valeurs cochées ». Seuls les délais cochés sont transmis.

#### Exemple : un lecteur qui ne trouve pas la piste 0

Une lecture échoue sur une erreur contenant `Track 0 not found`. La note de l'onglet conseille d'augmenter Step (20 000 à 40 000 µs), puis Settle (40 ms).
1. Cliquez sur « Afficher les délais actuels » : `>>> gw delays`, puis une ligne par délai : `Select Delay:`, `Step Delay:`, `Settle Time:`, `Motor Delay:`, `Watchdog:` et, selon le firmware, `Pre-Write:`, `Post-Write:`, `Index Mask:`.
2. Cochez « Step Delay (us) : », saisissez 20000, puis cliquez sur « Appliquer les valeurs cochées » : `>>> gw delays --step=20000`, puis la liste à jour, avec `Step Delay:` à `20000us`.
3. Relancez la lecture. Si l'erreur persiste, essayez une valeur plus élevée, puis cochez « Settle Time (ms) : » et saisissez 40.

#### En cas de problème

- **« Cochez au moins un paramètre à modifier. »** Aucune case n'est cochée.
- **`Option --pre-write requires updated firmware`** (ou `--post-write`, `--index-mask`). Le firmware de la carte ne prend pas en charge ce délai : mettez-le à jour (« Outils », « Mise à jour firmware ») ou décochez la case.

#### Détails techniques

Réglage des délais du Greaseweazle avec `gw delays` ; chaque délai n'est transmis que si sa case est cochée.

| Champ | Option gw | Valeur d'usine indiquée | Rôle (aide de gw) |
|---|---|---|---|
| « Select Delay (us) : » | `--select` | 10 µs | attente après la sélection du lecteur |
| « Step Delay (us) : » | `--step` | 10 000 µs | attente après chaque pas de la tête |
| « Settle Time (ms) : » | `--settle` | 15 ms | attente après la fin d'un déplacement de tête |
| « Motor Delay (ms) : » | `--motor` | 750 ms | attente après le démarrage du moteur |
| « Watchdog (ms) : » | `--watchdog` | 10 000 ms | inactivité après laquelle les lecteurs sont désélectionnés et les moteurs arrêtés |
| « Pre-Write (us) : » | `--pre-write` | 100 µs | délai minimal entre un changement de piste et le début d'une écriture |
| « Post-Write (us) : » | `--post-write` | 1 000 µs | délai minimal entre la fin d'une écriture et un changement de piste |
| « Index Mask (us) : » | `--index-mask` | 200 µs | masquage après une impulsion d'index |

La note de l'onglet indique que les modifications ne survivent pas à un reset ni à un débranchement du Greaseweazle. Avec gw 1.21 et suivants, le bouton « Réinitialiser la carte (reset) » (`gw reset`) les conserve ; seul `gw reset --delays` les remet aux valeurs d'usine.

### Commande libre

#### En bref

« Commande libre » exécute n'importe quelle commande gw que vous saisissez vous-même. Cet onglet est utile pour une option que l'interface ne propose pas.

#### Pas à pas

1. Cochez « Mode expert », puis ouvrez l'onglet « Commande libre ».
2. Dans « Arguments passés à gw (sans "gw") : », saisissez la commande sans le mot `gw`.
3. Cliquez sur « EXÉCUTER ».

Pour consulter l'aide de gw : « gw help » liste les commandes ; choisissez une commande dans la liste (info, read, write, convert, erase, clean, seek, delays, update, pin, reset, bandwidth, rpm) puis cliquez sur « --help » pour afficher ses options.

**Important** : l'application ne complète pas la ligne. Le lecteur et le port COM du bandeau ne sont **pas** ajoutés : sans `--drive=`, gw utilise le lecteur A.

#### Exemple : mesurer la vitesse sur cinq tours

Lecteur Amiga sur nappe droite. Saisissez `rpm --drive=0 --nr=5`, puis cliquez sur « EXÉCUTER » :

```
>>> gw rpm --drive=0 --nr=5
Rate: ... rpm ; Period: ... ms
(cinq lignes en tout)
***
FASTEST:  Rate: ... rpm ; Period: ... ms
Ar.Mean:  Rate: ... rpm ; Period: ... ms
Median:   Rate: ... rpm ; Period: ... ms
SLOWEST:  Rate: ... rpm ; Period: ... ms
```

`--drive=0` désigne le lecteur 0 (nappe droite), `--nr=5` demande cinq mesures. Le journal affiche une ligne par tour mesuré, puis la mesure la plus rapide (`FASTEST`), la moyenne (`Ar.Mean`), la médiane (`Median`) et la plus lente (`SLOWEST`). Un écart important entre la plus rapide et la plus lente révèle une rotation irrégulière.

Le champ contient au départ un exemple à adapter : `write --pre-erase --erase-empty --retries=10 --precomp 40=140 "jeu.ipf"`. Cet exemple écrit `jeu.ipf` en effaçant chaque piste avant de l'écrire (`--pre-erase`), en effaçant aussi les pistes vides (`--erase-empty`), avec jusqu'à 10 réécritures d'une piste dont la vérification échoue (`--retries=10`) et une précompensation de 140 ns à partir du cylindre 40 (`--precomp 40=140`). Comme il ne contient pas `--drive`, il écrirait sur le lecteur A.

#### En cas de problème

- **La commande agit sur le mauvais lecteur.** Ajoutez `--drive=` (et `--device=` si nécessaire).
- **La commande ne se termine pas, ou s'arrête sur une question.** gw pose parfois une question au clavier (par exemple `seek` au-delà du cylindre 83) : l'application ne peut pas y répondre. Interrompez la commande avec « Arrêter ».

#### Détails techniques

N'importe quelle ligne de commande `gw`, avec une aide par action. La ligne est transmise telle quelle à `gw.exe`, guillemets compris. Seule la case « Chrono » du bandeau s'applique : elle ajoute `--time` en tête, et gw affiche alors le temps écoulé.
