# Rubriques et pages

Depuis la 12.12, un rail, à gauche de la fenêtre, mène à cinq rubriques : « Accueil », « Bibliothèque », « Disquettes », « Lecteurs » et « Paramètres ». Cette page décrit les rubriques et les pages qui n'ont pas de page dédiée dans ce wiki : l'[Accueil](#accueil), la [Bibliothèque](#bibliothèque), les rubriques [Disquettes](#disquettes), [Lecteurs](#lecteurs) et [Paramètres](#paramètres), la page [Lecture / Dump](#lecture--dump), puis les [pages techniques](#pages-techniques) : « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre ». Le rail, la bande de titre et l'ancienne place de chaque onglet sont décrits dans [Se repérer dans la fenêtre](Premiers-pas#se-repérer-dans-la-fenêtre).

Le bouton « Aide » du bandeau, ou la touche F1, ouvre cette page depuis la Bibliothèque, « Lecture / Dump » et les pages techniques. Depuis l'Accueil et les pages d'entrée des rubriques « Disquettes », « Lecteurs » et « Paramètres », il ouvre [Premiers pas](Premiers-pas). Les autres pages ont leur propre page de wiki : [Restaurer une disquette](Restaurer-une-disquette), [Écriture](Écriture), pour la page « Écrire » et l'onglet « Écriture », et [Qualité et alignement](Qualité-et-alignement), que la page « Assistant d'alignement » ouvre aussi. Les termes techniques sont définis dans le [Glossaire](Glossaire).

## Accueil

La page « Accueil » est la première rubrique du rail. L'application s'ouvre sur elle tant que le dossier de la Bibliothèque n'est pas réglé, et sur la Bibliothèque ensuite. Sous la question « Que voulez-vous faire ? », dix cartes ouvrent la page d'une tâche courante ou lancent directement une action.

![La page « Accueil » et ses cartes](images/accueil.png)

*La page « Accueil » et ses dix cartes, dont « Lecteurs », en bas à droite. À gauche, le rail des cinq rubriques ; en haut à droite, la pastille du bandeau, entre « Aide » et « Changer » (lecteurs fictifs).*

| Carte | Effet |
|---|---|
| « Restaurer une disquette » | Ouvre la page « Restauration » : voir [Restaurer une disquette](Restaurer-une-disquette). |
| « Écrire une image sur une disquette » | Ouvre la page [Bibliothèque](#bibliothèque). |
| « Sauvegarder une disquette » | Ouvre la page [Lecture / Dump](#lecture--dump). |
| « Vérifier une disquette ou un lecteur » | Ouvre l'onglet « Qualité & alignement », dans la rubrique « Disquettes » : voir [Qualité et alignement](Qualité-et-alignement). |
| « Calibrer le lecteur » | Ouvre la fenêtre « Calibrer le lecteur » : voir [Calibrer depuis l'Accueil](Précompensation-et-calibration#calibrer-depuis-laccueil). |
| « Nettoyer les têtes du lecteur » | Ouvre la fenêtre « Nettoyage des têtes » : voir [Nettoyer les têtes](Nettoyer-les-têtes). |
| « Tester le Greaseweazle » | Lance `gw info`, puis dit quelles connexions répondent. |
| « Guide pas à pas » | Ouvre la page [Premiers pas](Premiers-pas) dans votre navigateur. |
| « Régler le jitter » | Ouvre la fenêtre « Réglage du jitter ». |
| « Lecteurs » | Ouvre la page [Lecteurs](#lecteurs), comme le bouton « Changer » du bandeau ou un clic sur sa pastille. |

### Progression d'une calibration

Pendant une calibration, complète ou rapide, préchauffage compris, une zone remplace le titre « Que voulez-vous faire ? » et la phrase qui le suit. Elle s'affiche quel que soit l'endroit d'où la calibration a été lancée : carte « Calibrer le lecteur », bouton « Calibrer », Bibliothèque ou restauration. Elle s'affiche aussi pendant le préchauffage d'une écriture lente. Les cartes ne bougent pas.

![La zone de progression en haut de l'Accueil, pendant une calibration](images/accueil-progression.png)

*La zone de progression de l'Accueil, à la place du titre, pendant une calibration lancée depuis la carte « Calibrer le lecteur » : type `amiga.amigados`, test standard, une courbe par tête, passe 3 sur 5 en cours d'écriture. La carte affiche la même progression ; pendant la commande gw, le lien « Afficher le journal » n'apparaît pas (gw simulé).*

La zone compte trois lignes :

1. **Le titre**, en gras. Par exemple « Calibration en cours : lecteur A, ibm.720, test standard, une courbe par tête », « Calibration rapide en cours : lecteur A, ibm.720, une courbe par tête » ou « Préchauffage avant l'écriture lente : lecteur A ». Il nomme le type de disquette pour une calibration lancée depuis la carte, sinon la famille de calibration, par exemple « Standard 2 us ».
2. **La barre de progression**, la même que celle de l'onglet « Écriture ». Depuis la 12.11, elle avance avec les pistes que gw efface, écrit puis relit, et le détail indique « effacement » pendant l'effacement. Pendant une passe, elle ne recule pas ; elle peut revenir en arrière quand la calibration ajoute une passe. Le temps restant reste une estimation, « reste environ ».
3. **Le détail**, la ligne de calibration de l'onglet « Écriture », ramenée à une ligne. Par exemple « Calibration : 46 %, reste environ 5 s (passe 3/5, 0/30/100 ns, écriture) ». Pendant la fenêtre « Contrôle de surface », elle devient « Calibration en attente : décision sur le contrôle de surface (lecteur A). ». Pendant une calibration refaite sur une autre disquette, elle commence par « Calibration B ».

Pendant la fenêtre de décision d'un résultat douteux, ou la fenêtre de comparaison de deux calibrations, le titre devient « Calibration terminée : décision demandée ».

**Le bilan.** À la fin d'une calibration lancée depuis la carte « Calibrer le lecteur », la zone garde le bilan. Son titre est « Calibration terminée : courbe convergée », « Calibration terminée avec réserves : voir le journal », « Calibration abandonnée » ou « Calibration arrêtée ». « Calibration abandonnée » suit un refus dans la fenêtre de décision, « Calibration arrêtée » un clic sur « Arrêter » ou une calibration sans mesure exploitable. La barre disparaît. Le détail donne la première réserve, sinon la ligne de fin de la calibration, par exemple « Calibration terminée en 11 s ». À droite du titre, « Afficher la courbe » ouvre la fenêtre « Courbe » de la famille, s'il existe une courbe, et « Fermer » remet le titre de l'Accueil. Le bilan s'efface aussi quand vous cliquez sur une carte, et au démarrage d'une nouvelle opération : commande gw, calibration, contrôle après écriture ou restauration.

Une calibration lancée ailleurs que depuis la carte n'a pas de bilan sur l'Accueil : à sa fin, la zone disparaît et le titre revient.

**Le journal.** La zone n'affiche jamais le journal d'elle-même. S'il est masqué, le lien « Afficher le journal » apparaît à droite du titre, en particulier au bilan. Pendant une commande gw, les pages sont grisées et ce lien n'est pas affiché : cliquez alors sur « Afficher journal », dans la barre du bas, ou sur « Journal », en bas du rail.

### Tester la carte et détecter les lecteurs

Le lecteur qui écrit, choisi dans « Lecteur qui écrit les disquettes : » de la page [Lecteurs](#lecteurs) et rappelé dans la pastille du bandeau, désigne le lecteur utilisé : A ou B pour une nappe PC avec twist, 0 à 3 pour une nappe droite (lecteur Amiga typique), ou un lecteur que vous avez nommé. Depuis la 12.11, l'application ne cherche plus le lecteur au démarrage et ne le change plus d'elle-même : elle garde celui que vous avez choisi. Elle ne peut pas reconnaître le lecteur branché ; seul votre choix dans cette liste le change.

La carte « Tester le Greaseweazle » de l'Accueil, comme le bouton du même nom de la page [Lecteurs](#lecteurs), reste un diagnostic. Elle vérifie d'abord que la carte répond (`gw info`), puis essaie les six connexions, celle du lecteur qui écrit en premier. Chaque essai demande au lecteur de ramener sa tête au cylindre 0 (`gw seek`) : le moteur ne tourne pas et rien n'est écrit. Un lecteur absent, non alimenté ou mal branché ne signale jamais ce cylindre. Le journal dit quelles connexions répondent, par exemple :

```
Détection des lecteurs : recherche de la piste 0 sur A, B, 0, 1, 2, 3 (gw seek : la tête se déplace, sans rotation ni écriture).
A et 2 utilisent la même ligne de sélection : la détection ne peut pas les distinguer (A ou B : nappe PC avec twist ; 0 à 3 : nappe droite).
Connexions qui répondent : A.
```

Si la connexion du lecteur qui écrit ne répond pas, une ligne l'ajoute : « La connexion 0 du lecteur choisi ne répond pas. Le lecteur choisi reste « 0 » : branchez-le, ou choisissez le lecteur branché dans la page « Lecteurs ». ». La liste à utiliser est « Lecteur qui écrit les disquettes : », en haut de la page « Lecteurs ». Le résultat de `gw info` est expliqué dans [Premiers pas](Premiers-pas).

A et 2 utilisent la même ligne de sélection, de même que B et 1 : l'essai ne peut pas les distinguer, et la liste n'en garde qu'un. Si votre lecteur est en position 2 sur une nappe droite, choisissez 2 vous-même dans « Lecteur qui écrit les disquettes : ».

### Régler le jitter

Le jitter mesure la dispersion des intervalles entre les transitions magnétiques d'une piste, en nanosecondes : plus il est faible, plus la piste est nette. Deux seuils de jitter contribuent à l'état de chaque piste, SAINE, À SURVEILLER ou CRITIQUE. Un réglage plus strict fait réécrire davantage de pistes après une écriture contrôlée : gardez « Standard » sauf raison précise.

Les deux seuils se règlent aussi dans la page « Paramètres », thème « Contrôle et qualité » : « Jitter maximal d'une piste saine, en ns » et « Jitter maximal d'une piste à surveiller, en ns ».

1. Cliquez sur la carte « Régler le jitter ».
2. Dans « Préréglage : », choisissez « Standard (120 / 250 ns) » (par défaut), « Strict (90 / 180 ns) » ou « Très strict (70 / 140 ns) ». Vous pouvez aussi saisir vos propres seuils ; le préréglage affiche alors « Personnalisé ». « Valeurs par défaut » revient au préréglage Standard.
3. Cliquez sur « Enregistrer ». Le journal confirme, par exemple pour « Strict » : « Réglage du jitter : SAIN sous 90 ns, À SURVEILLER sous 180 ns, CRITIQUE au-delà (prochaines mesures). ».

![La fenêtre Réglage du jitter](images/reglage-jitter.png)

*La fenêtre « Réglage du jitter », ouverte par la carte du même nom.*

La fenêtre, sous son bandeau « Seuils de jitter des pistes », montre les états avec leurs icônes : SAIN en vert, À SURVEILLER en orange, « Au-delà : CRITIQUE. » en rouge. Une saisie incorrecte s'affiche dans la fenêtre, qui reste ouverte. Entrée n'enregistre rien : cliquez sur le bouton.

Les seuils valent pour les prochaines mesures de l'onglet « Qualité & alignement », du [contrôle après écriture](Contrôle-après-écriture) et du contrôle de la copie pendant une [restauration](Restaurer-une-disquette). Le résultat affiché dans l'onglet « Qualité & alignement » est alors marqué « PÉRIMÉ » : relancez la mesure. Un réglage strict ne rejette pas pour autant un original lisible : l'état de l'original en restauration et le garde-fou du contrôle après écriture gardent toujours les seuils Standard. Le détail est dans [Qualité et alignement](Qualité-et-alignement).

### Calibrer le lecteur

La carte « Calibrer le lecteur » affiche la courbe d'un type de disquette et calibre le lecteur pour ce type, sans image. Elle sert par exemple après un changement de lecteur, ou pour calibrer avant d'écrire. Une calibration complète écrit son motif de test plusieurs fois sur les mêmes pistes : insérez une [disquette sacrifiée](Glossaire#disquette-sacrifiée). Une calibration rapide se fait sur la disquette que vous allez écrire. La fenêtre et le pas à pas sont décrits dans [Calibrer depuis l'Accueil](Précompensation-et-calibration#calibrer-depuis-laccueil).

Depuis la 12.11, son bouton « Calibration croisée pour un lecteur cible… » ouvre la fenêtre de choix de la calibration croisée, avec le type de disquette, les cylindres et la case « Une courbe par tête » choisis dans la fenêtre ; la progression s'affiche sur la carte comme pour les autres calibrations (voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible)).

**Haute densité.** Les 15 types MFM haute densité de gw 1.23 à 300 tr/min et 1 µs par cellule se calibrent, dans la famille « Haute densité 1 us ». Ils sont rangés dans les groupes « Amiga haute densité » (`amiga.amigados_hd`) et « Haute densité : PC et autres » (`ibm.1440`, `ibm.1680`, `ibm.dmf`, les formats à 1,6 Mo, entre autres). Les autres types de ce second groupe, à 360 tr/min, en très haute densité ou à codage propre, ne se calibrent pas. Pour les types calibrables, la fenêtre propose la calibration complète, en test standard ou en test fin. La calibration rapide est grisée : « Indisponible : la haute densité n'a pas encore de calibration rapide : faites une calibration complète. ». Le détail du type rappelle qu'il faut une disquette et un lecteur haute densité. Les réglages de cette calibration sont provisoires : ils seront ajustés d'après les premières mesures sur matériel réel.

Restent non calibrables, avec leur raison dans le détail du type : la haute densité à 360 tr/min (`ibm.1200`, par exemple), pas encore validée sur un lecteur réel, la très haute densité (`ibm.2880`), le FM, le GCR, les codages propres et la double densité à 360 tr/min.

### Nettoyer les têtes du lecteur

La carte « Nettoyer les têtes du lecteur » ouvre la fenêtre « Nettoyage des têtes », sans passer par le mode expert. La procédure, les réglages et les messages sont décrits dans [Nettoyer les têtes](Nettoyer-les-têtes). N'y insérez jamais une vraie disquette : elle risquerait d'être rayée et de perdre ses données.

### En cas de problème

| Situation | Que faire |
|---|---|
| « Aucun lecteur détecté : vérifiez l'alimentation du lecteur, la nappe et son sens, puis le type de nappe … » | Vérifiez ces trois points, puis cliquez de nouveau sur « Tester le Greaseweazle ». |
| « La connexion … du lecteur choisi ne répond pas. Le lecteur choisi reste « … » : … » | Le lecteur qui écrit n'est pas branché sur sa connexion, ou ne répond pas. Branchez-le, ou choisissez le lecteur réellement branché dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs » : l'application ne le fait plus d'elle-même. |
| Dans la fenêtre « Lecteurs », un geste répond par un refus | La raison s'affiche dans la fenêtre, par exemple un nom vide, trop long, déjà pris, réservé ou qui désigne une connexion, un caractère non admis, ou une opération en cours. Corrigez le nom, ou attendez la fin de l'opération. |
| « Lecteur … : non pris en charge par cette carte (ligne de sélection absente). » | Ce modèle de carte ne câble pas la ligne de sélection de ce lecteur : il est sauté. Ce n'est pas une panne. |
| « Détection des lecteurs interrompue : … » | gw a renvoyé une erreur sans rapport avec un lecteur, par exemple une carte absente ou un port COM occupé. Branchez la carte, puis cliquez sur « Tester le Greaseweazle ». Voir [Dépannage](Dépannage). |
| « Opération en cours : modifiez le réglage du jitter une fois l'opération terminée. » | Attendez la fin de l'opération en cours : commande gw, écriture, calibration, contrôle ou restauration. |
| « Opération en cours : ouvrez la calibration une fois l'opération terminée. » ou « Opération en cours : lancez le nettoyage une fois l'opération terminée ou arrêtée. » | Attendez la fin de l'opération en cours, ou arrêtez-la. Le nettoyage attend aussi la fin de la mesure continue de l'onglet « Qualité & alignement ». |
| « Calibrer » grisé dans la fenêtre « Calibrer le lecteur » | Le type choisi n'est pas calibrable : le cadre de droite en donne la raison, et parfois le format à choisir à la place. |
| « Calibration non lancée : … » | La fin du message donne la raison, également notée au journal. Corrigez-la, puis relancez. |
| « Test rapide (niveau de la disquette insérée) » grisé pour un type haute densité | Normal : la haute densité n'a pas encore de calibration rapide. Choisissez une calibration complète. |
| Fenêtre « Contrôle de surface » pendant la calibration | La disquette insérée paraît très défectueuse, ou le lecteur ne tourne pas à la vitesse du type choisi. Voir [Dépannage](Dépannage#contrôle-de-surface-et-vitesse-du-lecteur). |
| La zone en haut de l'Accueil reste affichée après la calibration | C'est le bilan d'une calibration lancée depuis la carte. Cliquez sur « Fermer », ou sur une carte. |
| Le lien « Afficher le journal » n'apparaît pas pendant la calibration | Normal pendant une commande gw, qui grise les pages. Cliquez sur « Afficher journal », dans la barre du bas, ou sur « Journal », en bas du rail. |
| « Le seuil À SURVEILLER doit dépasser le seuil SAIN d'au moins 10 ns. », dans la fenêtre « Réglage du jitter » | Augmentez le second seuil, ou choisissez un préréglage, puis cliquez de nouveau sur « Enregistrer ». |
| L'écriture lente réécrit beaucoup de pistes depuis un changement de réglage du jitter. | Revenez au préréglage Standard. |

### Détails techniques

- **Détection.** Seule la carte « Tester le Greaseweazle » en lance une, depuis la 12.11 : plus rien au démarrage. Chaque essai lance `gw seek --drive=<connexion> 0`, avec `--device=` si « Port COM : » est rempli. Le journal n'affiche que le résultat, et la barre d'état revient à « Prêt. ». « Arrêter » l'interrompt. La carte est sans effet pendant une opération, préchauffage et mesure continue de l'onglet « Qualité & alignement » compris. Elle ne change jamais le lecteur qui écrit.
- **Paires A et 2, B et 1.** Elles partagent respectivement les broches 14 et 12 de la nappe : une seule entrée par paire est retenue dans la liste des connexions qui répondent, A (ou B), sauf si 2 (ou 1) est la connexion du lecteur qui écrit.
- **Restauration.** La page « Restauration » utilise toujours le lecteur qui écrit.
- **Types de la fenêtre « Calibrer le lecteur ».** Les 141 formats de gw 1.23, et trois types d'image propres à l'application : « Amiga longues pistes (IPF, HFE) », « Flux : SCP, RAW, KF, A2R, CTR » et « Géométrie libre : IMD, TD0, D88, MSA, DSK CPC ». Un format ajouté à gw après la 1.23 n'y figure pas. Le dernier type choisi est présélectionné à l'ouverture suivante, `amiga.amigados` au premier lancement.
- **Test proposé.** À l'ouverture, la fenêtre reprend le choix de « Calibration précomp : » de l'onglet « Écriture ». Une calibration rapide indisponible laisse la place au test fin. Le test, la case « Une courbe par tête (écriture lente et restauration) », cochée par défaut, les cylindres et le préchauffage sont retenus au lancement de la calibration.
- **Taille.** La fenêtre « Calibrer le lecteur » demande un écran d'au moins 1 024 pixels de large. Sur un écran bas, elle se ramène à la hauteur de la zone de travail, avec un défilement.
- **Zone de progression.** Elle recopie la barre et la ligne de calibration de l'onglet « Écriture ». Un texte trop long pour une ligne perd d'abord ses détails de fin entre parenthèses, puis se termine par « … ». Le titre et le détail gardent leurs couleurs pendant les commandes gw, qui grisent les onglets.

## Bibliothèque

La Bibliothèque montre les jeux du dossier où vous rangez vos images disque, la « racine », archives ZIP comprises. Depuis la 12.12, elle les liste dès son ouverture, sans recherche : un jeu réunit toutes ses variantes, ses langues et ses disquettes. Elle retrouve un jeu par son nom, décrit l'image choisie, et son bouton « Écrire sur disquette » ouvre la page « Écrire » (voir [La page « Écrire »](Écriture#la-page--écrire-)). Tout le contenu de la disquette écrite est remplacé.

### Avant de commencer

- Un dossier qui contient vos images (ADF, IPF, SCP...), éventuellement dans des archives ZIP.
- La disquette à écrire, non protégée en écriture.
- Pour la première écriture d'un type d'image, si possible une [disquette sacrifiée](Glossaire) pour la calibration du lecteur.
- Facultatif : une liste de référence (fichier DAT) de votre collection, pour savoir quelles images sont des originaux (voir [La liste de référence](#la-liste-de-référence)).

### Pas à pas

1. Cliquez sur « Bibliothèque » dans le rail, ou sur la carte « Écrire une image sur une disquette » de l'Accueil. Une fois le dossier réglé, l'application s'ouvre directement sur cette page.
2. La première fois, le bandeau « Dossier et options » est déplié de lui-même. À droite de « Dossier : », cliquez sur le bouton dossier (infobulle « Choisir le dossier racine ») et choisissez le dossier de vos images, par exemple `D:\Amiga`. L'application l'indexe en arrière-plan pour accélérer la recherche. Le bouton « Dossier et options » replie ou déplie ensuite ce bandeau, qui porte aussi « Actualiser la Bibliothèque », « Réindexer », « Liste de référence… » et les cases « Aussi dans les dossiers » et « Images seulement ».
3. La liste montre tous les jeux du dossier, triés par titre ; elle se remplit pendant que le compteur donne l'avancement. Pour réduire la liste, saisissez un nom dans le champ « Rechercher un jeu… » : la recherche porte sur le **nom des fichiers**, plusieurs mots sont tous exigés, par exemple `monkey 2 fr`, et la casse est ignorée. Cochez « Aussi dans les dossiers » pour chercher aussi les mots dans le nom des dossiers. Une fois l'index prêt, les résultats s'affichent au fil de la frappe ; avant, appuyez sur Entrée ou cliquez sur « Chercher ». Un champ vide montre de nouveau tous les jeux.
4. Choisissez l'affichage dans la liste « Affichage : » : « Grandes icônes », « Petites icônes » ou « Détails », comme dans l'Explorateur de Windows, ou « Dossiers » pour l'arborescence des dossiers (voir [La liste des jeux](#la-liste-des-jeux)). Votre choix est gardé.
5. Réduisez la liste au besoin avec les filtres « Format : », « Langue : », « Masquer les copies modifiées » et « Originaux seulement ».
6. Cliquez sur un jeu : ses variantes et ses disquettes s'affichent à droite, l'original d'abord choisi quand il y en a un. Choisissez la disquette à écrire dans cette liste ; le panneau la décrit (voir [Le panneau du jeu](#le-panneau-du-jeu)).
7. Insérez la disquette à écrire, puis cliquez sur « Écrire sur disquette ». La page « Écrire » s'ouvre, au titre du jeu et du disque : vous y choisissez les lecteurs, la façon d'écrire, « Rapide », « Soignée » ou « Sur mesure », puis vous lancez l'écriture (voir [La page « Écrire »](Écriture#la-page--écrire-)).
8. À la fin, la page « Écrire » affiche l'écran de fin. L'onglet « Écriture » garde l'image et tous les réglages de l'opération, qu'elle ait réussi, échoué, été arrêtée ou refusée : pour la reprendre ou la refaire autrement, changez ce que vous voulez dans l'onglet et cliquez sur « ÉCRIRE LA DISQUETTE ». Une image tirée d'une archive ZIP y reste aussi : son fichier extrait est gardé dans le dossier temporaire. Voir [Ce que règlent les cartes Rapide et Soignée](Écriture#ce-que-règlent-les-cartes-rapide-et-soignée).

Une image SCP dont certaines pistes changent d'un tour à l'autre, signe probable d'une protection contre la copie, ouvre d'abord la fenêtre « Protection contre la copie » : voir [Écriture](Écriture).

Pour un document rangé avec vos images (notice, scan...), sélectionnez-le dans la liste des fichiers du jeu ou dans les documents associés du panneau, puis cliquez sur l'icône « Ouvrir », à droite du titre du jeu : il s'ouvre dans l'application par défaut de Windows. Un double-clic dans les documents associés fait de même. L'icône voisine, « Ouvrir le dossier », ouvre l'Explorateur Windows sur l'élément sélectionné.

### La liste des jeux

![La Bibliothèque : liste des jeux et panneau du jeu choisi](images/bibliotheque.png)

*La Bibliothèque : à gauche, la liste des jeux ; à droite, le panneau du jeu choisi, avec la liste de ses fichiers et la description du fichier choisi (collection fictive).*

Un jeu réunit les fichiers qui portent le même titre : ses variantes, ses langues et ses disquettes. La liste « Affichage : » propose quatre présentations :

| Affichage | Ce qu'il montre |
|---|---|
| « Grandes icônes » | Une case par jeu, avec l'image de sa boîte quand un de ses dossiers en contient une (« Box_front », ou « boxFront » dans un dossier « media ») ; sinon l'initiale de son titre. Quand le dossier contient plusieurs images de la boîte, la face avant est choisie. |
| « Petites icônes » | Les titres en colonnes, avec une petite image. |
| « Détails » | Une ligne par jeu, avec les colonnes « Jeu », « Disquettes » (nombre de disquettes), « Format », « Langues » et « État ». |
| « Dossiers » | L'arborescence des dossiers, des fichiers et du contenu des archives ZIP, que vous dépliez dossier par dossier. Une recherche tapée depuis « Dossiers » ramène la liste des jeux. |

- **Titres.** Les cases et les colonnes s'accordent à la longueur des titres ; un titre très long est coupé, et son infobulle le donne en entier.
- **Clavier.** Taper une lettre dans la liste mène au premier jeu dont le titre commence ainsi. Depuis la 12.13, avec une flèche tenue (ou Page précédente, Page suivante, Début, Fin), le panneau du jeu attend le relâchement de la touche pour se remplir : il montre alors le jeu choisi à ce moment.
- **Tri.** La liste des jeux est triée par titre. Depuis la 12.13, en affichage « Détails », un clic sur un en-tête (« Jeu », « Disquettes », « Format », « Langues », « État ») la trie par cette colonne, et un second clic inverse l'ordre ; une flèche dans l'en-tête montre la colonne triée et le sens. À valeur égale, les jeux restent dans l'ordre des titres, et le jeu choisi reste choisi. « État » va du meilleur fichier du jeu au moins bon : officiel, structure SPS, image vérifiée, sans mention, copie modifiée, image défectueuse. Sur une grande collection, les colonnes de tous les jeux sont d'abord calculées : le compteur indique « tri …/… », et la liste reste dans l'ordre des titres d'ici là. Pour « État », les états qui restent à lire dans les fichiers (bloc INFO d'un IPF, identification par la liste de référence) sont d'abord lus pour tous les jeux de la liste : elle est triée à la fin de ces lectures, et un clic sur un autre en-tête la trie aussitôt par cette colonne. Avec une liste de référence, tous les fichiers de la liste sont alors identifiés, comme avec « Originaux seulement » : sur une grande collection, la première fois peut durer. Avec « Originaux seulement », la liste est triée une fois tous les fichiers identifiés : d'ici là, les jeux arrivent dans l'ordre des titres. Les autres affichages gardent l'ordre des titres. La liste des fichiers du jeu, à droite, a son propre tri par colonne.
- **Vignettes.** Elles suivent l'index : une image de boîte ajoutée dans le dossier d'un jeu apparaît après « Réindexer ».
- **Toute la collection.** Tous les noms de fichiers sont analysés, par tranches, sans plafond : la liste se remplit pendant que la fenêtre reste disponible. Une recherche vide ne liste que les images et les archives ; un document se trouve en tapant son nom, ou dans « Dossiers ».
- **Filtres.** « Format : » et « Langue : » proposent les valeurs présentes dans les résultats. « Masquer les copies modifiées » masque les noms qui portent une mention TOSEC de modification : `[cr]` déplombée, `[f]` corrigée, `[h]` et `[m]` modifiée, `[p]` pirate, `[t]` entraîneur, `[tr]` traduite. « Originaux seulement » ne garde que les IPF de structure SPS sans liste de référence, et seulement les fichiers officiels avec une liste. Ce filtre doit lire les fichiers : un jeu n'apparaît qu'une fois ses fichiers identifiés, et la liste se remplit au fil des lectures. Toutes les images sont lues, mais les archives ZIP ne le sont que pour les 2 000 premières : le compteur indique alors combien n'ont pas été examinées ; précisez la recherche pour les voir. Ni les filtres ni « Aussi dans les dossiers » ne sont enregistrés.

**La ponctuation compte dans la recherche.** « king quest » trouve `KingsQuest` et `King's Quest`, mais « kings » ne trouve pas `King's` : tapez le début du mot, sans l'apostrophe.

### Le panneau du jeu

Le panneau de droite montre le jeu choisi : son titre, avec à droite les icônes « Ouvrir » et « Ouvrir le dossier », puis la liste de ses fichiers, puis la description du fichier choisi, au fil des lectures. « … » s'affiche pendant qu'un fichier est lu, et l'interface reste disponible. Deux séparateurs se font glisser à la souris : l'un, à gauche du panneau, règle sa largeur ; l'autre, sous la liste des fichiers, règle la hauteur de celle-ci. Un double-clic sur un séparateur rend la taille automatique, et vos réglages sont gardés.

**La liste des fichiers du jeu.**

| Colonne | Contenu |
|---|---|
| « Variante » | Badge du format et de l'état, puis la variante indiquée dans le nom (TOSEC, No-Intro), sinon le nom du fichier. L'infobulle donne le chemin relatif. |
| « Disq. » | Disquette dans le jeu, par exemple « 2/4 », « 2 » ou « B ». |
| « Version » | Version indiquée dans le nom. |
| « Langue » | Langues indiquées dans le nom, ou langue du pays, en gris. « M3 » : trois langues, non détaillées. |
| « État » | Identification par la liste de référence (« officiel », « modifié », « inconnu »), structure de l'IPF (« SPS », « utilisateur », « CRC faux »), mentions TOSEC du nom (`[cr]`, `[h]`…). « … » pendant la lecture. |
| « Format », « Taille », « Dossier » | Type de fichier, taille, dossier relatif à la racine. |

- **Tri.** Un clic sur le titre d'une colonne trie la liste, une flèche indique le sens ; un second clic l'inverse.
- **Badges.** Le badge donne le format et, par une icône, l'état : ✓ vert pour un fichier officiel ou une image vérifiée `[!]`, ! orange pour une copie modifiée, ✗ rouge pour une image défectueuse ou un IPF au CRC faux, disquette du logo pour un IPF de structure SPS, disquette grise pour un IPF utilisateur, ? pour un bloc INFO illisible.
- **Disquettes manquantes.** Quand les noms d'un jeu numérotent ses disquettes et qu'il en manque une dans le dossier, la description le dit : « Jeu incomplet : … ».

![Le panneau du jeu choisi](images/bibliotheque-panneau.png)

*Le panneau d'un jeu fictif en deux disquettes : titre et icônes « Ouvrir » et « Ouvrir le dossier », liste des fichiers du jeu, puis description du fichier choisi (fichiers fictifs).*

**La description du fichier choisi.**

- **Titre** du jeu, puis ce que dit le nom : variante, disquette (« Disquette 1 sur 3 »), version, langue, et « Mentions : … » expliquées.
- **Ce que dit le fichier.** Un IPF : « IPF de structure SPS : publication n° …, révision … », avec la plate-forme et la date de création, d'après le bloc INFO du fichier ; ou « IPF utilisateur (disk-analyse) : copie personnelle, pas une publication SPS », ou « IPF : bloc INFO au CRC faux (fichier altéré ou incomplet) ». Un ADF : « ADF : AmigaDOS … », avec le nom du volume et « amorçable » s'il y a lieu, ou « ADF : bloc de démarrage non-DOS (chargeur propre, souvent protégé) ».
- **Identification par la liste de référence**, si vous en avez choisi une : « Liste de référence (…) : officiel, … », « modifié, même nom que …, contenu différent » ou « inconnu, absent de la liste ».
- « Jeu incomplet : … » si des disquettes du jeu manquent ; format, taille et chemin.
- **Documents associés**, dans la liste du bas : documents du même titre ou du dossier du jeu, et images du dossier `media\<titre>\`. Une **vignette** reprend l'image de la boîte si elle existe.
- **Archive ZIP** : « Archive ZIP, … : n entrée(s), dont m image(s) », puis ses entrées dans la liste du bas ; la première image est choisie pour l'écriture. Cliquez sur une autre entrée pour la choisir.

« IPF de structure SPS » est un indice d'origine, pas une preuve. Seule une liste de référence permet de dire qu'un fichier est officiel.

**Moins de lectures sur un partage réseau.** Le bloc d'information des IPF, les disquettes manquantes et l'identification par la liste de référence sont lus pour le jeu que vous choisissez et pour les jeux affichés en « Détails ». Ces lectures, comme le chargement des images de boîte, s'arrêtent pendant une écriture, une lecture ou une calibration. Un fichier dont le chemin complet atteint 260 caractères, cas fréquent d'une collection TOSEC rangée sur un partage, s'ouvre comme les autres depuis la 12.12.

### La liste de référence

Une liste de référence, ou fichier DAT, décrit les images d'une collection : nom, taille et empreintes. Les groupes de préservation en publient, par exemple TOSEC ou No-Intro. **Aucune liste n'est fournie ni téléchargée par l'application** : importez la vôtre.

![La Bibliothèque avec une liste de référence chargée](images/bibliotheque-dat.png)

*La Bibliothèque après le chargement d'une liste de référence (liste fictive) : le disque 1 du jeu choisi est « officiel » dans la colonne « État », avec son icône, et le panneau du bas cite la liste et l'empreinte SHA-1 ; le disque 2 montre encore « … », le temps que son empreinte soit calculée (fichiers fictifs).*

1. Cliquez sur « Dossier et options », puis sur « Liste de référence… ». La page « Paramètres », thème « Bibliothèque », propose le même choix : bouton « Choisir… » de la ligne « Liste de référence ».
2. Choisissez le fichier, au format Logiqx XML (TOSEC, No-Intro) ou clrmamepro, en `.dat` ou `.xml`.
3. Le nom de la liste et son nombre d'entrées s'affichent à côté du bouton. La croix à droite retire la liste, sans supprimer son fichier.

Chaque image, et chaque archive ZIP, est ensuite identifiée par sa taille, puis par son empreinte : SHA-1 ou MD5 si la liste les donne, sinon CRC-32. Trois états en résultent :

| État | Signification |
|---|---|
| officiel | Identique à une entrée de la liste. |
| modifié | Même nom qu'une entrée de la liste, contenu différent. |
| inconnu | Absent de la liste. |

- Une archive ZIP est identifiée par son répertoire central, sans être décompressée. Ses données ne sont contrôlées qu'à l'écriture : une image altérée dans une archive est alors refusée.
- La première identification d'un dossier calcule les empreintes, ce qui prend du temps sur une grande collection. Elles sont ensuite gardées en cache et reprises au passage suivant ; un fichier modifié depuis est identifié de nouveau.
- Une liste mal formée, ou d'un autre format, est refusée : « liste illisible » s'affiche à côté du bouton, et le journal en donne la raison.
- Avec une liste, « Originaux seulement » ne garde que les fichiers officiels.
- « Réinitialiser », dans la barre du bas, retire aussi la liste.

### Avant l'écriture : la calibration

La [précompensation](Glossaire) corrige l'écriture cylindre par cylindre, selon votre lecteur. L'application la mesure par une calibration, qui écrit un motif de test plusieurs fois sur les mêmes pistes et sollicite donc le support. Le résultat est enregistré pour la famille de l'image, standard, long track ou haute densité, et pour le lecteur qui écrit, qui l'a mesuré (voir [Courbes par lecteur](Précompensation-et-calibration#courbes-par-lecteur)). En règle générale, la calibration n'a donc lieu qu'à la première écriture « Rapide » (courbe commune aux deux têtes) et à la première écriture « Soignée » (une courbe par tête) de chaque famille double densité, pour chaque lecteur ; la ligne « Ce qui va se passer » de la page « Écrire » l'annonce. Un autre lecteur, choisi dans la page « Lecteurs », écrit avec ses propres courbes : sans calibration de la famille, il est calibré à sa première écriture, avec « Test standard » ou « Test fin ». Pour le calibrer d'avance, utilisez le bouton « Calibrer le lecteur qui écrit… » de la page « Lecteurs », la carte [« Calibrer le lecteur »](Précompensation-et-calibration#calibrer-depuis-laccueil) de l'Accueil, ou le bouton « Calibrer » de l'onglet « Écriture ». Avec un lecteur cible qui a un effet sur l'écriture, choisi dans « La disquette sera lue par : » ou dans l'onglet « Écriture », il n'y a ni calibration automatique ni mesure de la disquette : l'image est écrite avec la courbe croisée, ou refusée sans elle (voir [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible)). Une courbe mesurée sur nettement moins de cylindres que l'image est refaite avant l'écriture, et l'avertissement le signale. Un format non calibrable choisi dans « Format : » de l'onglet « Écriture » n'est pas calibré, et le journal l'indique : une image FM, GCR ou à codage propre est écrite sans précompensation, une image d'un autre format avec le profil courant ([Formats et limites](Formats-et-limites)).

Une image haute densité n'est jamais calibrée automatiquement. Si elle est calibrable, elle reçoit la courbe « Haute densité 1 us » quand elle existe, sinon le profil d'origine `0=70:40=100:65=140`. Le journal le dit par une ligne qui commence par « Image haute densité (…) : ». Pour calibrer cette famille, utilisez la carte « Calibrer le lecteur » ou le bouton « Calibrer », avec une disquette haute densité sacrifiée.

![La fenêtre Calibration precomp, avec la case de la disquette sacrifiée](images/calibration-avertissement.png)

*La fenêtre « Calibration precomp », ici pendant une restauration, d'où « la disquette de destination ». La durée estimée comprend le préchauffage et le conditionnement du lecteur (gw simulé). La ligne orange du compte à rebours n'apparaît qu'en écriture sans surveillance.*

Avant chaque calibration, la fenêtre « Calibration precomp » vous propose d'épargner la disquette à écrire :

1. Cochez la case « J'ai inséré une disquette sacrifiée : … ».
2. Remplacez la disquette à écrire par une [disquette sacrifiée](Glossaire), jamais par un original.
3. Cliquez sur « Lancer la calibration ». La touche Entrée ne lance rien.
4. À la fin, la fenêtre « Insérez la disquette à écrire » vous la redemande. Remettez-la, puis cliquez sur « Écrire l'image », ou sur « Mesurer le niveau et écrire » quand son niveau doit d'abord être mesuré. L'application ne vérifie pas la disquette remise.

Sans la case, la disquette insérée reçoit le motif de test, puis l'image. « Annuler » n'écrit rien.

La fenêtre attend votre réponse. Avec la case « Écriture sans surveillance » de l'onglet « Écriture » cochée, elle se valide seule au bout de 120 secondes, et la calibration démarre sur la disquette insérée ; cocher la case de la disquette sacrifiée arrête ce compte à rebours (voir [Écriture sans surveillance](Écriture#écriture-sans-surveillance)). La fenêtre qui redemande la disquette à écrire, elle, n'a pas de compte à rebours : elle attend votre clic, et rien n'est écrit d'ici là.

La première passe de la calibration contrôle aussi la disquette insérée et la vitesse du lecteur. Si la disquette paraît très défectueuse, la fenêtre « Contrôle de surface » propose « Changer de disquette », « Continuer » ou « Arrêter », sans compte à rebours. « Changer de disquette » reprend la calibration à la première passe, sur la disquette que vous venez d'insérer. « Arrêter » n'écrit pas l'image.

Si le résultat de la calibration est douteux, une fenêtre affiche la courbe et attend votre décision, sans compte à rebours : « Écrire l'image » écrit avec ce résultat, « Arrêter » n'écrit rien et ne le conserve pas. Pour une réserve qui peut venir du support, « Refaire sur une autre disquette » annule l'écriture et refait la même calibration sur une autre disquette sacrifiée. Vous choisissez ensuite la courbe dans une fenêtre de comparaison, puis relancez l'écriture depuis la Bibliothèque.

Une calibration complète, puis une écriture « Soignée », commencent par un [préchauffage](Glossaire#préchauffage) du lecteur : des lectures sans écriture, 5 minutes au plus, réduites ou sautées si le lecteur vient de travailler. Celui de l'écriture est en général sauté juste après une calibration. Le bouton « Passer le préchauffage », dans la barre du bas, le termine après la lecture en cours. Une écriture « Rapide » se fait sans préchauffage, sauf celui d'une calibration complète qui la précède. Voir [Écriture lente](Écriture-lente).

Avec « Test rapide : niveau et forme par disquette » choisi dans l'onglet « Écriture », chaque écriture commence par une courte mesure de la disquette à écrire, sans refaire la calibration du lecteur : son niveau, et sa forme si elle diffère de la référence. Avant une écriture « Soignée », le préchauffage a alors lieu avant cette mesure. Sans calibration complète de référence utilisable pour ce lecteur, l'écriture est refusée, rien n'est écrit ni calibré : calibrez d'abord le lecteur sur une disquette sacrifiée, par la carte « Calibrer le lecteur » de l'Accueil (voir [La calibration rapide](Précompensation-et-calibration#la-calibration-rapide)). Sans le test rapide, la case « Mesurer la disquette avant l'écriture lente : … » de l'onglet « Écriture », cochée par défaut, fait mesurer la disquette avant chaque écriture « Soignée » qui ne calibre pas le lecteur ; la fenêtre « Mesure de la disquette » peut retenir votre réponse (voir [La mesure sur l'image à écrire](Écriture-lente#la-mesure-sur-limage-à-écrire)). Par défaut, pour une image double densité MFM, la mesure se fait sur le contenu même de l'image, en 12 minutes environ ; avec « rapide, au motif » dans la liste « Mesure : », c'est la même mesure qu'au test rapide : voir [La mesure de la disquette avant l'écriture](Écriture-lente#la-mesure-de-la-disquette-avant-lécriture).

Après une mise à jour qui change le calcul de calibration, la fenêtre « Calibrations d'un autre calcul » s'ouvre au démarrage. Avec « Conserver ces courbes », les écritures « Rapide » et « Soignée » se font avec les anciennes courbes, et le journal le rappelle à chaque écriture. Avec « Recalibrer (conseillé) », elles calibrent d'abord le lecteur avec « Test standard » ou « Test fin » : prévoyez une disquette sacrifiée. Avec « Test rapide », elles refusent l'écriture sans nouvelle calibration complète du lecteur, à faire depuis la carte « Calibrer le lecteur » de l'Accueil. Si vous fermez la fenêtre sans choisir, elle revient au démarrage suivant ; d'ici là, les anciennes courbes ne servent pas, avec le même effet.

Ces fenêtres, le résultat douteux et le test rapide sont détaillés dans [Précompensation et calibration](Précompensation-et-calibration).

### Exemple : écrire le Workbench 1.3

Dossier `D:\Amiga`, recherche `workbench`. La liste montre le jeu « Workbench ». Un clic sur ce jeu liste ses fichiers à droite ; un clic sur `Workbench 1.3.adf` remplit la description : le titre, une ligne « ADF : AmigaDOS … » avec le nom du volume et « amorçable » si la disquette démarre, le format et la taille, puis le chemin `D:\Amiga\Workbench 1.3.adf`.

Après un clic sur « Écrire sur disquette », la page « Écrire » s'ouvre, avec la carte « Soignée » choisie au premier passage. Après « ÉCRIRE LA DISQUETTE », le journal résume les réglages appliqués dans l'onglet « Écriture » :

```
Image sélectionnée : D:\Amiga\Workbench 1.3.adf
Écriture lente : image entière, profil Auto, effacement avant l'écriture (haute fréquence en double densité, pré-effacement en haute densité), effacement des pistes vides, tête 0 puis tête 1, contrôle de toutes les pistes, 3 passes de réécriture ; vérification du contenu par l'application quand elle s'applique, sinon vérification gw, 10 essais.
Aucune calibration par tête pour la famille Standard 2 us : calibration automatique, puis écriture.
```

La dernière ligne n'apparaît que si aucune calibration par tête n'existe encore pour les images standard : la fenêtre « Calibration precomp » s'ouvre alors. L'effacement qu'annonce la deuxième ligne est décrit dans [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture), la vérification du contenu dans [Contrôle après écriture](Contrôle-après-écriture#vérification-du-contenu). La suite est décrite dans [Écriture lente](Écriture-lente). À la fin de l'opération, la page « Écrire » affiche l'écran de fin, et le journal ajoute « Bibliothèque : opération terminée. L'onglet Écriture garde l'image et les réglages de l'opération : …, … ».

Pour une image rangée dans une archive, cliquez sur l'archive : le panneau liste ses entrées, et la première image est choisie. Le journal ajoute une ligne `Extrait : Workbench 1.3.adf -> …` au moment de l'écriture.

### En cas de problème

| Situation | Que faire |
|---|---|
| « Écrire sur disquette » reste grisé. | La sélection n'est pas une image : dossier, document, archive sans image ou « (aucune image) ». |
| Le compteur affiche « racine introuvable ». | Le dossier a été déplacé ou renommé, ou son disque est débranché. Choisissez de nouveau le dossier, dans « Dossier et options ». |
| Une image récente n'apparaît pas dans la recherche. | Cliquez sur « Réindexer », dans « Dossier et options ». |
| Une image attendue n'apparaît pas, alors qu'elle est indexée. | Le mot cherché est peut-être dans le nom de son dossier : cochez « Aussi dans les dossiers ». Vérifiez aussi la ponctuation (« kings » ne trouve pas « King's ») et les filtres : le compteur indique les fichiers masqués. |
| Vous cherchez l'arborescence des dossiers. | Choisissez « Dossiers » dans la liste « Affichage : ». Une recherche vide montre tous les jeux. |
| Fenêtre « Format requis ». | Image secteur sans géométrie (IMG, IMA, ST, DSK) : choisissez son format dans « Format : » de l'onglet « Écriture », où l'image est déjà sélectionnée, puis relancez l'écriture depuis la Bibliothèque. |
| « ZIP illisible (…) : … » dans le journal. | L'archive est endommagée ou n'est pas une archive ZIP valide. |
| « Image altérée dans l'archive : CRC-32 … au lieu de …. Écriture annulée. » | L'image extraite ne correspond pas à l'empreinte que l'archive annonce : l'archive est endommagée. Rien n'a été écrit. Utilisez une autre copie de l'image. |
| « liste illisible » à côté de « Liste de référence… » | Le fichier n'est ni du Logiqx XML ni du clrmamepro, ou il est mal formé : le journal en donne la raison (« Liste de référence illisible (…) : … »). Choisissez une autre liste. |
| La colonne « État » reste à « … » | L'identification par la liste de référence est en cours : la première fois, chaque empreinte est calculée. Attendez la fin ; l'interface reste disponible. |
| « Écriture refusée : le test rapide n'a pas de référence utilisable pour cette image (…). Rien n'a été écrit. » | Le « Test rapide » de l'onglet « Écriture » mesure la disquette à partir d'une calibration complète du lecteur, qui manque ou ne convient pas. Calibrez d'abord le lecteur sur une disquette sacrifiée, par la carte « Calibrer le lecteur » de l'Accueil. |
| « Écriture annulée : la calibration n'a pas été lancée. » | Rien n'a été écrit. Relancez l'écriture quand vous êtes prêt. |
| « Écriture annulée : la disquette à écrire n'a pas été remise après la calibration. » | La calibration est enregistrée. Insérez la disquette à écrire et relancez l'écriture : l'image est écrite sans nouvelle calibration. |
| L'image a été écrite sur la disquette sacrifiée. | Elle était encore dans le lecteur quand vous avez cliqué sur « Écrire l'image ». Insérez la disquette à écrire et relancez l'écriture : la calibration n'est pas refaite. |
| « Écriture annulée : résultat de calibration refusé. » | Rien n'a été écrit et la calibration précédente est rétablie. Recalibrez avec « Calibrer » dans l'onglet « Écriture », en test fin ou sur une autre disquette sacrifiée. |
| « Écriture annulée : calibration refaite sur une autre disquette ; relancez l'écriture depuis la Bibliothèque une fois la courbe choisie. » | Vous avez cliqué sur « Refaire sur une autre disquette ». Choisissez la courbe dans la fenêtre de comparaison, puis relancez l'écriture. |
| « Écriture annulée : calibration interrompue. » | La calibration a été arrêtée, par exemple par « Arrêter » dans la fenêtre « Contrôle de surface » : l'image n'a pas été écrite. Relancez l'écriture, au besoin avec une autre disquette. |
| « Image haute densité (…) : pas de calibration … à jour pour la famille Haute densité 1 us (…) : … » | Normal : une image haute densité n'est jamais calibrée automatiquement, et elle est écrite avec le profil indiqué. Pour la calibrer, utilisez la carte « Calibrer le lecteur » avec une disquette haute densité sacrifiée. |
| « Écriture annulée : image protégée non écrite. » | Vous avez refusé l'écriture dans la fenêtre « Protection contre la copie » : rien n'a été écrit. Voir [Écriture](Écriture). |
| « Écriture annulée : préchauffage du lecteur interrompu. » | Vous avez cliqué sur « Arrêter » pendant le préchauffage : rien n'a été écrit. Relancez l'écriture. Pour écrire sans attendre, cliquez plutôt sur « Passer le préchauffage ». |

Les autres messages de la calibration sont expliqués dans [Précompensation et calibration](Précompensation-et-calibration) ; pour le reste, voir [Dépannage](Dépannage).

### Détails techniques

- **Index.** Un fichier par racine, `%LOCALAPPDATA%\GreaseweazleGUI\index-*.tsv`, rechargé aux lancements suivants. Pendant la construction, le compteur affiche « indexation : N fichiers... », puis le journal « Bibliothèque : index construit, N fichiers en S s. ». « Réindexer » le reconstruit après l'ajout ou le déplacement de fichiers.
- **Recherche.** L'index cherche chaque mot dans le chemin relatif à la racine, sans distinction de casse ; sans « Aussi dans les dossiers », seuls les fichiers dont le **nom** contient tous les mots sont gardés. Elle se lance 350 ms après la dernière frappe si l'index est prêt, ou aussitôt avec Entrée ou « Chercher ». Depuis la 12.12, toutes les correspondances sont analysées, par tranches au minuteur : la liste se remplit sans plafond, et ces tranches s'arrêtent pendant une opération. Si le module d'index n'a pas pu être compilé, la recherche ne part qu'avec Entrée ou « Chercher », parcourt les dossiers à chaque fois et cherche le texte saisi d'un seul bloc dans les noms de fichiers.
- **Noms.** Les noms suivent les conventions TOSEC et No-Intro (titre, variante, disquette, version, langue, mentions entre crochets) ; un nom hors convention est découpé au mieux. Le titre court sert à grouper les fichiers d'un même jeu.
- **Lectures.** Le bloc INFO des IPF (en tête de fichier), les blocs de démarrage et racine des ADF, et les empreintes de la liste de référence sont lus au minuteur, par tranches, sans bloquer l'interface.
- **Liste de référence.** Logiqx XML lu sans DTD ni ressource externe ; clrmamepro lu ligne à ligne. Correspondance par taille, puis par SHA-1, MD5 ou CRC-32. CRC-32 d'une image dans une archive : lu dans le répertoire central de l'archive ; d'un fichier isolé : calculé par la bibliothèque ZIP de .NET. Empreintes gardées dans `%LOCALAPPDATA%\GreaseweazleGUI\hash-*.tsv`, un fichier par racine (voir [Configuration et fichiers](Configuration-et-fichiers)). Chemin de la liste : clé `library.dat` de la configuration.
- **Affichage et panneau.** Le choix de « Affichage : », la largeur du panneau du jeu et la hauteur de la liste de ses fichiers sont enregistrés dans la configuration (clés `library.view`, `library.paneW` et `library.filesH`).
- **Archives ZIP.** Une entrée n'est extraite dans `%TEMP%\GreaseweazleGUI` qu'au moment de son utilisation, dans un sous-dossier propre à l'archive. Au démarrage, les images extraites lors des séances précédentes sont supprimées, sauf celle encore affichée dans l'onglet « Écriture », et le journal le dit : « Dossier temporaire : … dossier(s) d'archives extraites lors de séances précédentes supprimé(s). ». Une image extraite pour l'écriture est contrôlée contre la taille et le CRC-32 annoncés par l'archive. Les archives ZIP64 ne sont pas prises en charge par l'identification.
- **Extensions reconnues comme images** (`gw write --help`, gw 1.23) : a2r, adf, ads, adm, adl, ctr, d1m, d2m, d4m, d64, d71, d81, d88, dcp, dim, dmk, do, dsd, dsk, edsk, fd, fdi, hdm, hfe, ima, img, imd, ipf, mgt, msa, nfd, nsi, po, raw, sf7, scp, ssd, st, td0, xdf. Les fichiers txt, pdf, jpg, jpeg, png, gif, nfo et md sont des documents, ouverts dans l'application par défaut de Windows.
- **Réglages appliqués par « Rapide » et « Soignée »**, options conservées, format et cas sans calibration automatique : voir [Écriture](Écriture), [Écriture lente](Écriture-lente) et [Formats et limites](Formats-et-limites).

## Disquettes

La rubrique « Disquettes » réunit ce qui se fait avec une disquette, hors écriture d'un jeu. Sa page d'entrée pose la question « Que voulez-vous faire avec une disquette ? » et rappelle : « Pour écrire un jeu sur une disquette, passez par la Bibliothèque. ». Six cartes ouvrent chacune une page ou une fenêtre :

| Carte | Description de la carte | Ce qu'elle ouvre |
|---|---|---|
| « Sauvegarder » | « Lire une disquette et garder son image sur l'ordinateur. » | La page [Lecture / Dump](#lecture--dump). |
| « Restaurer » | « Copier une disquette d'origine sur une disquette vierge, avec les contrôles les plus stricts. » | La page « Restauration » : voir [Restaurer une disquette](Restaurer-une-disquette). |
| « Vérifier » | « Mesurer la qualité d'une disquette, piste par piste. » | L'onglet « Qualité & alignement » : voir [Qualité et alignement](Qualité-et-alignement). |
| « Comparer » | « Dire si une disquette est identique à une image. » | La page [Comparaison](#comparaison). |
| « Convertir » | « Changer le format d'une image de disquette. » | La page [Conversion](#conversion). |
| « Nettoyer » | « Nettoyer les têtes du lecteur. Disquette de nettoyage uniquement. » | La fenêtre « Nettoyage des têtes » : voir [Nettoyer les têtes](Nettoyer-les-têtes). |

![La page « Disquettes » et ses six cartes](images/disquettes.png)

*La page d'entrée de la rubrique « Disquettes » : six cartes, et le lien « Écrire une image choisie dans un fichier… » sous les cartes.*

Sous les cartes, le lien « Écrire une image choisie dans un fichier… » ouvre l'onglet « Écriture », pour écrire une image en réglant chaque option vous-même : voir [Avec le bouton « ÉCRIRE LA DISQUETTE »](Écriture#avec-le-bouton--écrire-la-disquette-).

Les pages ouvertes par ces cartes appartiennent à la rubrique : leur bande de titre commence par le lien « ‹ Disquettes », qui ramène aux six cartes. Aucune ne demande le mode expert.

## Lecteurs

La rubrique « Lecteurs » réunit ce qui touche aux lecteurs et à la carte Greaseweazle. Sa page s'ouvre par le rail, par le bouton « Changer » du bandeau ou un clic sur sa pastille, et par la carte « Lecteurs » de l'Accueil. Depuis la page « Écrire », le bouton « Lecteurs… » ouvre plutôt la fenêtre « Lecteurs », pour revenir aussitôt à l'écriture (voir [La fenêtre « Lecteurs »](#la-fenêtre--lecteurs-)).

**La pastille du bandeau.** À droite du bandeau, entre les boutons « Aide » et « Changer », une pastille résume le matériel : un point vert et « gw.exe prêt », ou un point rouge et « gw.exe introuvable », puis « Écrit : » suivi du lecteur qui écrit, et « Lu par : » suivi du lecteur cible, ou « Lu par : le même lecteur ». Son infobulle donne le lecteur qui écrit, le lecteur qui lira et le port du Greaseweazle (« auto » quand « Port COM : » est vide). Un clic sur la pastille, ou sur « Changer », ouvre cette page. Depuis la 12.12, le lecteur et le port ne se choisissent plus dans le bandeau, mais ici ; « Mode expert » et « Afficher les durées dans le journal » sont dans la rubrique [Paramètres](#paramètres).

![La pastille du bandeau : état de gw.exe, lecteur qui écrit, lecteur qui lira](images/bandeau-pastille.png)

*La pastille du bandeau, entre « Aide » et « Changer » : « gw.exe prêt », le lecteur qui écrit et le lecteur qui lira (lecteurs fictifs).*

![La page « Lecteurs » : qui écrit, qui lira, lecteurs enregistrés, carte Greaseweazle et fiche du lecteur choisi](images/page-lecteurs.png)

*La page « Lecteurs » avec deux lecteurs nommés fictifs, « Lecteur A » sur la connexion A et « Lecteur B » sur la connexion 0 : en haut, le cadre « Qui écrit, qui lira » ; à gauche, les lecteurs enregistrés et le cadre « Greaseweazle » ; à droite, la fiche du lecteur choisi et ses calibrations ; en bas, les boutons de calibration.*

### Qui écrit, qui lira

En haut de la page, le cadre « Qui écrit, qui lira » réunit les deux lecteurs d'une écriture :

- « Lecteur qui écrit les disquettes : » choisit le lecteur qui écrit, rappelé par « Écrit : … » dans la pastille du bandeau ; depuis la 12.12, il ne se choisit plus dans le bandeau, qui n'a plus de liste « Lecteur : » ;
- « Les disquettes seront lues par : » est la liste « Lecteur cible : » de l'onglet « Écriture », et « La disquette sera lue par : » de la page « Écrire ».

Il n'y a qu'un choix : changé ici, il l'est aussi dans la pastille du bandeau, dans l'onglet et dans la page « Écrire », et l'inverse. À droite, une ligne dit l'état de la calibration croisée entre les deux lecteurs :

| Titre | Ce que dit la ligne suivante |
|---|---|
| « Lecture par le même lecteur » | Les disquettes écrites par ce lecteur sont réglées pour lui-même ; aucune calibration croisée. |
| « Calibration croisée : faite », en vert | Les familles qui ont leurs courbes croisées, par exemple « Standard 2 us », et le rappel que les disquettes écrites sont réglées pour être lues par l'autre lecteur. |
| « Calibration croisée : à faire », en orange | « « Calibrer pour … » règle les écritures du lecteur … pour une lecture par … ». |

Voir [Calibration croisée pour un lecteur cible](Précompensation-et-calibration#calibration-croisée-pour-un-lecteur-cible) et [Écrire pour un lecteur cible](Écriture#écrire-pour-un-lecteur-cible).

### Vos lecteurs et la carte

- **À gauche**, « Lecteurs enregistrés » : la liste de la fenêtre « Lecteurs », groupée par connexion, avec les colonnes « Lecteur » et « Calibrations », et le bouton « Ajouter un lecteur… ». Depuis la 12.14, le bouton « Assistant d'alignement… », placé dessous, ouvre la page de l'[assistant d'alignement](#assistant-dalignement). Dessous, le cadre « Greaseweazle » donne l'état de `gw.exe` et porte le champ « Port COM : », l'ancien champ « COM : » du bandeau : laissez-le vide (texte gris « auto ») pour que la carte soit détectée automatiquement (voir [Port COM](Glossaire#port-com)). Viennent ensuite le bouton « Tester le Greaseweazle », qui fait le même test que la carte de l'Accueil (voir [Tester la carte et détecter les lecteurs](#tester-la-carte-et-détecter-les-lecteurs)), et trois liens : « Outils de la carte et du lecteur… » ouvre la page [Outils](#outils), « Nettoyer les têtes du lecteur… » la fenêtre de [nettoyage](Nettoyer-les-têtes), « Commande libre… » la page [Commande libre](#commande-libre).
- **À droite**, la fiche du lecteur choisi dans la liste : son nom, sa connexion, les boutons de ses gestes (renommer, changer de connexion, supprimer ; pour un lecteur sans nom, donner un nom ou supprimer ses calibrations), puis « Ses calibrations » : une ligne par courbe, avec les colonnes « Famille », « Courbe », « Test » et « Date », les courbes croisées à part. « Voir la courbe » ouvre la fenêtre « Courbe » de la ligne choisie, sans changer le lecteur qui écrit ; « Annuler le recalage… » retire le recalage d'une courbe croisée recalée. Le calcul et la borne de chaque courbe restent dans la fenêtre « Courbe » et dans la fenêtre « Lecteurs ».
- **En bas**, trois boutons : « Calibrer le lecteur qui écrit… » ouvre la fenêtre « Calibrer le lecteur » (voir [Calibrer depuis l'Accueil](Précompensation-et-calibration#calibrer-depuis-laccueil)) ; « Calibrer pour … », au nom du lecteur qui lira, lance la calibration croisée, et reste « Calibrer pour le lecteur qui lira… », grisé, tant que ce lecteur est le même ; « Calibration précédente… » ouvre la fenêtre « Revenir à une calibration précédente » (voir [Revenir à une calibration précédente](Configuration-et-fichiers#revenir-à-une-calibration-précédente)).

Les gestes sont ceux de la fenêtre « Lecteurs », décrits ci-dessous : mêmes fonctions, mêmes fenêtres de confirmation.

### Assistant d'alignement

Depuis la 12.14, la rubrique « Lecteurs » compte une page « Assistant d'alignement ». Elle s'ouvre par le bouton « Assistant d'alignement… » de la page « Lecteurs », ou par le lien du même nom de l'onglet « Qualité & alignement ». Elle aide à régler un lecteur après un démontage, en trois étapes : le capteur de piste 0, l'alignement des têtes, puis un contrôle final des deux têtes du bord au centre. Elle agit sur le lecteur branché au Greaseweazle, le lecteur qui écrit, et ne fait que lire la disquette de référence, une disquette au format standard (AmigaDOS ou PC) écrite par un lecteur bien réglé. Voir [la page Assistant d'alignement](Assistant-d'alignement) et son résumé dans [Qualité et alignement](Qualité-et-alignement#assistant-dalignement).

### La fenêtre « Lecteurs »

![La fenêtre Lecteurs : connexions et lecteurs à gauche, lecteur choisi et ses calibrations à droite](images/lecteurs.png)

*La fenêtre « Lecteurs », ouverte par le bouton « Lecteurs… » de la page « Écrire », avec les mêmes lecteurs fictifs. À gauche, les six connexions et leurs lecteurs ; à droite, « Lecteur A », le lecteur qui écrit, ses courbes propres et ses courbes croisées pour le lecteur cible « Lecteur B ».*

Depuis la 12.11, vous pouvez donner un nom à chacun de vos lecteurs de disquette et indiquer sa connexion au Greaseweazle (A, B, 0 à 3). Plusieurs lecteurs peuvent partager une connexion, quand ils s'y branchent l'un après l'autre : chacun garde ses calibrations, son lecteur cible et ses facteurs mesurés. Depuis la 12.12, le bouton « Changer » du bandeau, sa pastille et la carte « Lecteurs » de l'Accueil ouvrent la page « Lecteurs », qui reprend la liste et la fiche de cette fenêtre ; la fenêtre « Lecteurs » s'ouvre par le bouton « Lecteurs… » de la page « Écrire ».

- **À gauche**, les six connexions, toujours affichées. Chacune liste ses lecteurs nommés, puis son lecteur sans nom, par exemple « A (sans nom) » : celui des calibrations faites avec `A` comme lecteur qui écrit, comme en 12.10. La colonne « Calibrations » compte les courbes, par exemple « 7 courbe(s), dont 2 croisée(s) ». Le lecteur qui écrit est en gras.
- **À droite**, le lecteur choisi : sa connexion et sa nappe, ses gestes, puis « Ses calibrations », une ligne par courbe (famille, courbe commune ou tête, test, date, calcul, borne), les courbes croisées à part, et son lecteur cible. « Voir la courbe » ouvre la fenêtre « Courbe » de la ligne choisie, pour n'importe quel lecteur, sans changer le lecteur qui écrit. Pour une courbe croisée recalée, le recalage s'affiche sous la liste, et « Annuler le recalage… » le retire (voir [Recaler la courbe croisée](Précompensation-et-calibration#recaler-la-courbe-croisée-sur-une-relecture-par-le-lecteur-cible)).

Un bouton par geste ; chaque fenêtre dit ce que deviennent les données :

| Geste | Effet |
|---|---|
| « Ajouter un lecteur… » | Nom (24 caractères au plus) et connexion. Quand la connexion a déjà des calibrations sans nom, la fenêtre demande si elles ont été faites avec ce lecteur : « Non » par défaut, et il part sans calibration ; « Oui », elles deviennent les siennes. La case « C'est le lecteur branché en ce moment sur la connexion … : le choisir comme lecteur qui écrit » en fait aussitôt le lecteur qui écrit. |
| « Renommer… » | Tout ce qui est rangé sous le lecteur suit son nouveau nom : calibrations, lecteur cible, niveaux, mémoire par marque, facteurs mesurés. |
| « Changer de connexion… » | Rien n'est modifié : le lecteur garde ses calibrations. Choisissez la connexion où il est branché maintenant. |
| « Supprimer… » | Retire le lecteur et ses calibrations. « Retirer seulement le nom », quand il est proposé, laisse ses calibrations sous la connexion, sans nom de lecteur. |
| « Donner un nom… » (lecteur sans nom) | Les calibrations de « A (sans nom) » passent sous le nom choisi ; la connexion garde un lecteur sans nom, sans calibration. |
| « Supprimer ses calibrations… » (lecteur sans nom) | Retire les calibrations faites sans nom de lecteur sur cette connexion. |

![La fenêtre Ajouter un lecteur de disquette : nom et connexion](images/lecteurs-ajouter.png)

*« Ajouter un lecteur… » : le champ « Nom : », les six connexions avec leur nappe et leurs lecteurs nommés, ici A (« déjà : Lecteur A ») choisie, et la case qui fait du nouveau lecteur le lecteur qui écrit (noms fictifs). Quand la connexion a des calibrations sans nom, la fenêtre ajoute la question sur ces calibrations, « Non » par défaut.*

Avant de nommer, de renommer ou de supprimer un lecteur qui a des calibrations, l'application copie la configuration dans un fichier « ….lecteurs-….bak » (voir [Configuration et fichiers](Configuration-et-fichiers#où-sont-vos-fichiers)). Les gestes sont refusés pendant une opération.

**Choisir le lecteur branché.** Choisissez-le dans « Lecteur qui écrit les disquettes : », en haut de la page « Lecteurs », qui propose les six connexions puis vos lecteurs nommés : il retrouve sa courbe sans recalibrer. Un choix fait à la main dans cette liste déroulée vaut confirmation du lecteur branché. Quand une connexion porte plusieurs lecteurs et que vous n'avez pas choisi vous-même le lecteur qui écrit dans la liste déroulée, la première écriture, calibration, mesure ou restauration ouvre la fenêtre « Lecteur branché » : cochez la case si c'est bien ce lecteur, sinon fermez-la et choisissez le bon. Au démarrage, l'application reprend le dernier lecteur nommé choisi sur la connexion. La liste est inactive pendant une opération.

**Rien à recalibrer.** Vos calibrations restent en place, sous le lecteur sans nom de leur connexion. Tant que vous n'enregistrez aucun lecteur, le fichier de configuration n'a pas de bloc de lecteurs : une 12.10 le relit en ignorant les clés propres à la 12.11. Les détails sont dans [Configuration et fichiers](Configuration-et-fichiers#lecteurs-drives).

## Paramètres

La rubrique « Paramètres » réunit les réglages durables de l'application. Chaque réglage n'a qu'une valeur : changé ici, il l'est aussi dans la page ou la fenêtre où il se règle d'ordinaire, par exemple l'onglet « Écriture », et l'inverse.

- **À gauche**, les thèmes : « Général », « Écriture », « Mesure de la disquette », « Précompensation », « Contrôle et qualité », « Sauvegarde et restauration », « Bibliothèque » et « Avancé ».
- **À droite**, les réglages du thème choisi : un titre, une description, puis la case, le nombre, la liste ou le bouton du réglage. Un réglage différent de sa valeur par défaut porte le lien « modifié » : un clic l'y ramène, ce réglage seul. En haut de la colonne, une ligne compte les réglages modifiés, par exemple « 2 réglages différents de leur valeur par défaut », ou dit « Réglages à leur valeur par défaut ».
- **En haut**, le champ « Rechercher un réglage… » trouve un réglage dans tous les thèmes, sans tenir compte des accents ni des majuscules ; la colonne s'intitule alors « Recherche : « … » ». Sans résultat : « Aucun réglage ne correspond à la recherche. ». Un clic sur un thème vide le champ.
- **« Rétablir les réglages par défaut »** fait le même geste que « Réinitialiser » de la barre du bas, avec la même confirmation : tous les réglages de l'interface reviennent à leur valeur par défaut, et vos lecteurs et leurs calibrations ne sont pas touchés (voir [Enregistrer ou remettre à zéro les réglages](Configuration-et-fichiers#enregistrer-ou-remettre-à-zéro-les-réglages)).

![La page « Paramètres », thème « Écriture »](images/parametres.png)

*La page « Paramètres », thème « Écriture » : les thèmes à gauche, les réglages du thème à droite, chacun avec son titre, sa description et sa valeur.*

![La page « Paramètres » après la recherche « jitter »](images/parametres-recherche.png)

*La recherche « jitter » trouve les réglages de tous les thèmes qui contiennent ce mot.*

| Thème | Réglages |
|---|---|
| « Général » | « Mode expert » ; « Afficher les durées dans le journal », l'ancienne case « Chrono ». Depuis la 12.12, ces deux cases ne sont plus dans le bandeau. Depuis la 12.13, « Afficher les durées dans le journal » fait aussi écrire la durée du démarrage (« Durée : démarrage, … s ») et, pour chaque attente signalée de la fenêtre (« Durée : fenêtre sans réponse, … s »), la part de chaque étape (« par étape : … »). |
| « Écriture » | « Effacer la disquette avant d'écrire » ; « Effacer les pistes vides » ; « Nouveaux essais d'une piste mal écrite » ; « Contrôler toutes les pistes après l'écriture » ; « Passes de réécriture des pistes faibles » ; « Préchauffer le lecteur avant une écriture lente » ; « Durée du préchauffage, en minutes » ; « Corriger les zones écartées de l'attendu (lecteur cible) » ; « Corriger une tête écartée de l'attendu (lecteur cible) », depuis la 12.13, actif par défaut ; « Adapter la précompensation à la longueur de chaque piste (images IPF) », depuis la 12.14, actif par défaut (voir [Précompensation selon la longueur de chaque piste](Écriture#précompensation-selon-la-longueur-de-chaque-piste-images-ipf)) ; « Ne pas faire vérifier l'écriture par gw ». |
| « Mesure de la disquette » | « Mesurer la disquette avant une écriture lente » ; « Type de mesure » ; « Fenêtre de la mesure » : « Demander à chaque fois », « Mesurer la disquette, sans demander » ou « Écrire sans mesure, sans demander » (voir [La mesure sur l'image à écrire](Écriture-lente#la-mesure-sur-limage-à-écrire)) ; « Mesures gardées sur cet ordinateur ». |
| « Précompensation » | « Profil de précompensation » ; « Calibration du lecteur » ; « Préchauffer le lecteur avant une calibration complète ». |
| « Contrôle et qualité » | « Jitter maximal d'une piste saine, en ns » ; « Jitter maximal d'une piste à surveiller, en ns » ; « Juger les mesures pour le lecteur cible » ; « Pistes mesurées ». |
| « Sauvegarde et restauration » | « Tours lus par piste » ; « Nouveaux essais d'une piste mal lue » ; « Format de la restauration » ; « Format de la comparaison » ; « Nouveaux essais d'une piste (comparaison) ». |
| « Bibliothèque » | « Liste de référence », avec le bouton « Choisir… ». |
| « Avancé » | « Nettoyage des têtes : passes » ; « Nettoyage des têtes : temps de contact par pas, en ms » ; « Délais du lecteur », avec le bouton « Ouvrir… », qui ouvre la page [Délais](#délais). |

Chaque ligne garde les bornes et l'effet du réglage d'origine, décrits dans les pages qui le concernent : [Écriture](Écriture#réglages-recommandés), [Écriture lente](Écriture-lente), [Qualité et alignement](Qualité-et-alignement#régler-le-jitter), [Nettoyer les têtes](Nettoyer-les-têtes). Les options de l'onglet « Écriture » restent aussi dans ses « Options avancées… ». La page « Délais » est rangée dans cette rubrique : sa bande de titre porte le lien « ‹ Paramètres ».

## Lecture / Dump

« Lecture / Dump » lit une disquette et l'enregistre dans un fichier. La page s'ouvre par Disquettes > Sauvegarder, ou par la carte « Sauvegarder une disquette » de l'Accueil. Un `.scp` conserve le [flux](Glossaire), le signal magnétique lu tour après tour : c'est la copie la plus fidèle, protections comprises, pour archiver. Un `.adf` (Amiga) ne garde que les données des secteurs, ce que lisent les émulateurs. Pour copier une disquette sur une autre, utilisez plutôt la page « Restauration » : voir [Restaurer une disquette](Restaurer-une-disquette).

![La page « Lecture / Dump »](images/lecture.png)

*La page « Lecture / Dump » avant une lecture : « Sortie : », « Format : », « Tours : », « Essais : », « Pistes : » et les options, puis le bouton « LIRE LA DISQUETTE ».*

### Pas à pas

1. Protégez l'original en écriture : fenêtre de protection ouverte sur une 3,5", encoche couverte sur une 5,25". La lecture n'écrit rien, mais la précaution vaut contre une fausse manœuvre.
2. Vérifiez le lecteur qui écrit, « Écrit : … » dans la pastille du bandeau (voir [Tester la carte et détecter les lecteurs](#tester-la-carte-et-détecter-les-lecteurs)).
3. Dans « Sortie : », cliquez sur le bouton dossier, choisissez le type (« Flux SCP (préservation) », « ADF (AmigaDOS) », « Kryoflux stream » ou « HFE ») et saisissez un nom. Choisissez la sortie avant le format : un `.adf` met « Format » sur `amiga.amigados`, un autre type le remet sur « (auto) ».
4. « Format » : par exemple `amiga.amigados` pour une disquette Amiga double densité. Avec un format, gw vérifie chaque secteur et relit les pistes incomplètes ; « (auto) » lit le flux sans le décoder.
5. « Tours » : rotations lues par piste, 5 par défaut, valeur recommandée pour un SCP. « Essais » : relectures d'une piste incomplète, 10 par défaut, avec un format seulement. « Pistes » : vide pour toute la disquette.
6. « Flux brut (--raw) » : cochez-le pour un `.scp` ou un `.raw` lu avec un format. Le fichier garde alors le flux réel, et le format ne sert qu'au contrôle des secteurs et aux relectures. Sans cette case, gw enregistre un flux reconstitué à partir des secteurs décodés. L'application ne la coche jamais d'elle-même.
7. Cliquez sur « LIRE LA DISQUETTE ».

« Face B flippy (--reverse) », « Densel » et « Diskdefs » ne servent que dans des cas particuliers (voir les détails techniques).

### Exemple : sauvegarder une disquette Amiga en SCP

Sortie `D:\Archives\Ma disquette.scp`, format `amiga.amigados`, 5 tours, 10 essais, « Flux brut (--raw) » coché. Le journal affiche :

```
>>> gw read --drive=A --revs=5 --retries=10 --raw --format=amiga.amigados "D:\Archives\Ma disquette.scp"
Reading c=0-79:h=0-1 revs=5
Format amiga.amigados
T0.0: AmigaDOS (11/11 sectors) from Raw Flux (...)
...
Found 1760 sectors of 1760 (100%)
<<< Terminé (code retour : 0, ... s, ... ligne(s) reçues)
```

Chaque ligne `T<cylindre>.<tête>` donne les secteurs décodés d'une piste. Une grille `Cyl->` / `H. S:` résume ensuite la lecture : un point par secteur lu, un `X` par secteur manquant. `Found 1760 sectors of 1760 (100%)` confirme les 1 760 secteurs de la disquette (80 × 2 × 11), et le code retour 0 une fin sans erreur.

Une piste incomplète est relue (`... (Retry #1.1)`). Au bout des essais, `Giving up: 2 sectors missing` signale des secteurs perdus : le flux de la piste est tout de même enregistré, et `Found` passe sous 100 %. Si, dans cet exemple, « Flux brut (--raw) » reste décoché, le journal commence par l'avertissement « Lecture : flux avec un format, sans « Flux brut » : … ».

**Disquette protégée ou de format inconnu.** Laissez « Format » sur « (auto) » et « Flux brut (--raw) » décoché : un `.scp` sans format est déjà un flux brut. Chaque piste s'affiche `T0.0: Raw Flux (...)`. gw ne vérifie et ne relit rien, mais il garde les pistes de protection telles quelles. Sans format, il lit les cylindres 0 à 81.

**Un ADF pour un émulateur.** Choisissez `Ma disquette.adf` avec le bouton dossier : « Format » passe sur `amiga.amigados`, et le fichier fera 901 120 octets. Pour obtenir à la fois une archive et un ADF, lisez la disquette une seule fois en SCP, puis convertissez-la dans la page [Conversion](#conversion) (Disquettes > Convertir).

### En cas de problème

| Situation | Que faire |
|---|---|
| « Indiquez un fichier de sortie. » | Remplissez le champ « Sortie ». |
| `Sector image requires a disk format to be specified` | Sortie `.img`, `.ima`, `.st` ou `.dsk` avec « (auto) » : choisissez le format. |
| `Giving up: N sectors missing`, `Found` sous 100 % | Nettoyez les têtes ([Nettoyer les têtes](Nettoyer-les-têtes)), augmentez les « Essais », essayez un autre lecteur ou mesurez la disquette dans [Qualité et alignement](Qualité-et-alignement). Dans un ADF, un secteur manquant est rempli du motif `-=[BAD SECTOR]=-` : préférez un SCP pour une disquette usée. Sur une disquette protégée, ce résultat est normal : utilisez « (auto) ». |
| `Bad Kryoflux image name pattern` | Le nom doit finir par deux chiffres, un point, la tête et `.raw`, par exemple `track00.0.raw` : gw écrit un fichier par piste. |
| `Command Failed: ...` ou « ERREUR : opération incomplète, … » | Voir [Dépannage](Dépannage). |

### Détails techniques

| Réglage | Option gw | Remarques |
|---|---|---|
| Lecteur qui écrit, « Port COM : » (page « Lecteurs ») | `--drive=`, `--device=` | `--device` seulement si « Port COM : » est rempli |
| « Tours » (1 à 30) | `--revs=` | toujours transmis ; sans lui, gw lit 1,1 tour pour `amiga.amigados` |
| « Essais » (0 à 50) | `--retries=` | toujours transmis ; ignoré par gw sans format |
| « Flux brut (--raw) » | `--raw` | ignoré pour une image secteur (voir ci-dessous) |
| « Face B flippy (--reverse) » | `--reverse` | face B d'une disquette flippy (5,25" retournée), lue à l'envers |
| « Format » | `--format=` | omis pour « (auto) » ; saisie libre possible |
| « Pistes » | `--tracks=` | par exemple `c=0-79:h=0-1` ; vide : pistes du format, ou `c=0-81:h=0-1` sans format |
| « Densel » | `--densel=H` ou `L` | force le signal de densité ; « (non) » le laisse au lecteur |
| « Diskdefs » | `--diskdefs="..."` | définitions de formats personnalisés ; vide : formats intégrés à gw |

- **Sans `--raw`**, gw enregistre la piste décodée puis re-synthétisée. Un secteur manquant y devient un secteur valide contenant `-=[BAD SECTOR]=-`, checksum recalculé : toute conversion ou écriture ultérieure afficherait 100 %.
- **Image secteur** (`.adf`, `.img`, `.ima`, `.st`, `.dsk`) : gw ne peut pas y écrire de flux, donc « Flux brut (--raw) » est ignoré, et le journal l'indique (« Lecture : image secteur, --raw ignoré (gw le refuse pour ce type de fichier). »). Un `.adf` sans format est lu en `amiga.amigados` ; les autres images secteur exigent un format.
- **Relectures** : jusqu'à « Essais » relectures de `max(Tours, 3)` tours. Les secteurs corrects s'accumulent d'une relecture à l'autre. Avec `--raw`, les tours relus sont ajoutés au flux, mais un SCP ne déclare qu'un nombre de tours, le plus petit de toutes les pistes : les tours ajoutés sont ignorés à la relecture du fichier, et la ligne `Found` reflète les relectures, pas le contenu du fichier.
- **Fichier existant** : la fenêtre de Windows demande confirmation ; un nom saisi directement dans le champ remplace le fichier sans confirmation.

## Pages techniques

Cinq pages regroupent les fonctions techniques de gw. Depuis la 12.12, chacune s'ouvre depuis sa rubrique :

| Page | Où la trouver |
|---|---|
| « Conversion » | Disquettes > Convertir |
| « Comparaison » | Disquettes > Comparer |
| « Outils » | Lecteurs, lien « Outils de la carte et du lecteur… » du cadre « Greaseweazle » |
| « Commande libre » | Lecteurs, lien « Commande libre… » du cadre « Greaseweazle » |
| « Délais » | Paramètres, thème « Avancé », bouton « Ouvrir… » de « Délais du lecteur » |

**Le mode expert.** La case « Mode expert », dans le thème « Général » de la page « Paramètres », ne garde que deux pages en réserve : « Délais » et « Commande libre ». Décochée, ces deux pages ne sont pas proposées ; « Conversion », « Comparaison » et « Outils » le sont toujours. Ouvrir « Délais » ou « Commande libre » coche la case d'elle-même. La case affiche aussi les options avancées de l'onglet « Écriture ». Une première installation démarre sans le mode expert ; une configuration d'une version qui ne connaissait pas ce réglage l'active. Pendant une restauration, la case est verrouillée.

### Conversion

« Conversion » transforme un fichier image en un autre format, sans lecteur ni disquette, par exemple un SCP d'archive en ADF pour un émulateur.

![La page « Conversion »](images/conversion.png)

*La page « Conversion » : « Source : », « Destination : », « Format : », « Pistes : » et le bouton « CONVERTIR ».*

1. Dans « Source : », choisissez le fichier à convertir.
2. Dans « Destination : », indiquez le fichier à créer : son extension fixe le type. Un `.adf` choisi avec le bouton dossier met « Format » sur `amiga.amigados`.
3. « Format : » est nécessaire pour passer d'un flux (SCP, RAW) à une image secteur (ADF). Laissez « Pistes : » vide pour tout convertir.
4. Cliquez sur « CONVERTIR ». Depuis la 12.11, la barre d'état affiche la piste en cours et le total pendant la conversion.

**Exemple.** De `Ma disquette.scp` vers `Ma disquette.adf` en `amiga.amigados` :

```
>>> gw convert --format=amiga.amigados "D:\Archives\Ma disquette.scp" "D:\Archives\Ma disquette.adf"
Converting c=0-79:h=0-1 -> c=0-79:h=0-1
...
Found 1760 sectors of 1760 (100%)
```

La commande ne contient ni `--drive` ni `--device` : la conversion n'utilise pas le Greaseweazle. `Found ... (100%)` confirme un ADF complet de 901 120 octets.

**En cas de problème.**

| Situation | Que faire |
|---|---|
| « Fichier source introuvable. » ou « Indiquez un fichier de destination. » | Vérifiez les deux champs. |
| `Sector image requires a disk format to be specified` | Destination `.img`, `.st`... avec « (auto) » : choisissez le format. |
| `Found` sous 100 % | Les secteurs illisibles du flux sont remplis de `-=[BAD SECTOR]=-` dans l'ADF. Les pistes de protection ne se décodent pas en AmigaDOS (`0/11 sectors`) : conservez le SCP. |

**Détails techniques.** Commande : `gw convert [--format=F] [--tracks=T] "source" "destination"`. Sans format, gw prend celui de la source, puis celui de la destination (`amiga.amigados` pour un `.adf`). Un fichier de destination existant est remplacé ; s'il est choisi avec le bouton dossier, la fenêtre d'enregistrement de Windows demande d'abord confirmation.

### Comparaison

« Comparaison » vérifie qu'une disquette contient exactement les données d'un fichier image, par exemple juste après son écriture. La disquette est lue et décodée, puis comparée octet par octet à l'image.

![La page « Comparaison » en détection automatique](images/comparaison.png)

*La page « Comparaison » avec « (détection automatique) » : le format `amiga.amigados` est déduit de la référence ADF et confirmé sur la disquette, puis la comparaison donne IDENTIQUE (gw simulé).*

1. Dans « Référence : », choisissez l'image (ADF, IPF, SCP...), ou cliquez sur « Reprendre l'image de l'onglet Écriture », qui recopie l'image et son format ; un format « (auto) » dans l'onglet « Écriture » donne ici la détection automatique.
2. « Format : » : « (détection automatique) » par défaut, ou le format de décodage commun, choisi dans la liste ou saisi (tout format de gw). « Essais : » : 10 par défaut.
3. Insérez la disquette, vérifiez le lecteur, « Écrit : … » dans la pastille du bandeau, puis cliquez sur « COMPARER LA DISQUETTE ».

Les lectures de la disquette reprennent les options de lecteur de l'onglet « Écriture » : « Face B flippy (--reverse) », « Densel : » et « Fake index : ». Vérifiez-les avant de comparer une disquette ordinaire.

**Détection automatique.** Le format est d'abord déduit de la référence, sans lire la disquette :

- un ADF est toujours AmigaDOS, double ou haute densité, et son nombre de cylindres vient de sa taille ;
- un ST, un IMG ou un IMA est reconnu par le secteur de démarrage (BPB) quand il annonce la taille du fichier, sinon par sa taille ;
- un IPF, un SCP ou un HFE est décodé par gw sur ses pistes 0.0 et 0.1, avec les formats candidats de sa densité, jusqu'au premier qui les décode entièrement.

La ligne à droite du bouton « COMPARER LA DISQUETTE » affiche « Format détecté à la lecture », puis le résultat. L'application lit ensuite les pistes 0.0 et 0.1 de la disquette dans ce format, sur 2 tours et sans nouvel essai :

- au moins un secteur lu : lecture complète, puis comparaison ;
- aucun secteur : l'application détecte le format de la disquette, comme la [restauration](Restaurer-une-disquette#détection-automatique-du-format). Le même format donne quand même une lecture complète. Un autre format donne aussitôt « RÉSULTAT : DIFFÉRENT - formats différents (référence …, disquette …) », sans lecture complète, avec une ligne « Disquette : » qui décrit le format trouvé et les scores des décodeurs.

Une disquette dont la piste 0 n'est pas formatée, comme certains originaux protégés, donne ainsi « formats différents » : choisissez alors le format vous-même dans la liste, pour forcer la lecture complète.

**Exemple.** Après l'écriture de `Workbench 1.3.adf`, en détection automatique, la comparaison affiche dans son cadre :

```
Référence : Workbench 1.3.adf
Format    : amiga.amigados (détecté : référence ADF de 901 120 octets ; disquette 22/22 secteurs sur les pistes 0.0 et 0.1)
Taille    : référence 901120 o / disquette 901120 o
SHA1 ref  : <empreinte>
SHA1 disq : <empreinte>

RÉSULTAT : IDENTIQUE - la disquette correspond octet pour octet à la référence
           sur l'ensemble des pistes décodables au format amiga.amigados.
```

Les deux empreintes SHA1, des signatures calculées sur tout le fichier, sont égales quand les fichiers sont identiques. En cas d'écart, le résultat devient `RÉSULTAT : DIFFÉRENT - <n> octet(s) sur <n> secteur(s) / <total>`, suivi des `Pistes en écart` avec leurs secteurs. Le journal résume par « Comparaison : IDENTIQUE (901120 octets) ». Avec un format choisi, la ligne `Format` ne donne que le format.

**Secteurs illisibles des deux côtés.** Une piste protégée, ou une copie ratée, donne dans la référence convertie comme dans la lecture le motif « secteur illisible » de gw : ces secteurs sont égaux octet pour octet, mais rien n'y est vérifié. Le résultat devient alors « RÉSULTAT : IDENTIQUE SUR LES SECTEURS LUS - n secteur(s) illisible(s) des deux côtés, non comparé(s) (pistes …) », jamais « IDENTIQUE » sans réserve.

**Image de plus de 80 cylindres.** gw ne lit que les cylindres de la définition du format, 80 pour `amiga.amigados`. Pour un ADF de 81 à 83 cylindres, les cylindres suivants sont annoncés au journal et signalés en réserve (« Réserve : cylindres 80 à 81 de la référence non relus : … »), sans être comptés comme différents.

**En cas de problème.**

| Situation | Que faire |
|---|---|
| « Image de référence introuvable. » ou « Choisissez un format de décodage. » | Vérifiez les deux champs. |
| « ÉCHEC : format de la référence non reconnu (…) : choisissez le format de décodage dans la liste. » | La détection automatique n'a pas reconnu la référence : choisissez son format dans la liste. |
| « RÉSULTAT : DIFFÉRENT - formats différents (…) » | La disquette n'a aucun secteur dans le format de la référence. Vérifiez la disquette et le lecteur ; pour une disquette dont la piste 0 n'est pas formatée, choisissez le format dans la liste. |
| « (tailles différentes : vérifier le format de décodage) » | Le format ne correspond pas à la disquette ou à la référence, par exemple DD au lieu de HD. |
| Tous les secteurs d'une piste diffèrent. | Piste probablement illisible ou protégée. Si seuls quelques secteurs diffèrent, le support est marginal : mesurez-le dans [Qualité et alignement](Qualité-et-alignement). |
| « ÉCHEC : gw a retourné le code N. Voir le journal. » | La conversion ou la lecture a échoué : consultez le journal. |

**Détails techniques.** La référence est convertie dans le format retenu (`gw convert`), sauf si elle a déjà l'extension du format décodé : `.adf` pour `amiga.*`, `.st` pour `atarist.*`, `.img` pour les autres. En détection automatique, ses pistes 0.0 et 0.1 sont d'abord décodées (`gw convert --format=<candidat> --tracks=c=0:h=0-1`) : `amiga.amigados`, `atarist.880`, `atarist.800`, puis `ibm.720` en double densité, `amiga.amigados_hd` puis `ibm.1440` en haute densité. La sonde de la disquette est `gw read --format=<format> --tracks=c=0:h=0-1 --revs=2 --retries=0`. La lecture complète se fait dans ce format sans `--revs`, donc 1,1 tour par piste pour `amiga.amigados`, avec les « Essais » de l'onglet. Les écarts sont regroupés par piste d'après la géométrie du format ; pour un format inconnu, la liste donne les secteurs logiques et leur offset, 40 au plus. Au plus 60 pistes sont listées. Les fichiers décodés restent dans `%TEMP%\GreaseweazleGUI`. Seules les pistes décodables sont comparées : les pistes de protection d'un IPF n'apparaissent pas. Aucune comparaison du flux lui-même n'est possible, car un flux SCP n'est jamais identique d'une lecture à l'autre. La comparaison est refusée pendant une autre opération, un préchauffage ou une mesure continue de la qualité.

### Outils

« Outils » teste la carte et le lecteur, et regroupe les commandes de maintenance de gw. Vérifiez le lecteur qui écrit et le port COM, rappelés par la pastille du bandeau et son infobulle, puis cliquez sur un bouton : sa commande s'affiche dans le journal après `>>>`.

![La page « Outils »](images/outils.png)

*La page « Outils », ouverte depuis la rubrique « Lecteurs », sans le mode expert : sa bande de titre porte le lien « ‹ Lecteurs ».*

| Bouton | Commande | Rôle |
|---|---|---|
| « Tester la carte (info) » | `gw info` | vérifie que la carte répond, comme la carte « Tester le Greaseweazle » de l'Accueil |
| « Mesurer la vitesse (rpm) » | `gw rpm --drive=A` | vitesse de rotation, une disquette insérée |
| « Débit USB (bandwidth) » | `gw bandwidth` | débit de la liaison USB entre le PC et la carte |
| « Réinitialiser la carte (reset) » | `gw reset` | remet la carte dans son état de démarrage |
| « Mise à jour firmware » | `gw update` | installe le dernier firmware, après confirmation |
| « Positionner » (« Cylindre (seek) : ») | `gw seek --drive=A <cylindre>` | déplace la tête, sans lire ni écrire |
| « EFFACER » (« Pistes (erase) : ») | `gw erase --drive=A --hfreq [--tracks=...]` | efface en haute fréquence la disquette ou les pistes indiquées, après confirmation |
| « NETTOYER » (« Passes : », « Durée par position (ms) : ») | `gw clean --drive=A --passes=3 --linger=500` | ouvre la fenêtre « Nettoyage des têtes », avec ces réglages comme durée : voir [Nettoyer les têtes](Nettoyer-les-têtes) |
| « Appliquer » (« Broche (pin) : ») | `gw pin --drive=A <broche> <H ou L>` | inopérant avec les versions actuelles de gw (ci-dessous) |

> **Opérations à risque.**
>
> - **« EFFACER »** efface définitivement. La fenêtre « Effacement irréversible » le rappelle : « Toute la disquette du lecteur A sera effacée : son contenu ne pourra pas être récupéré. », ou les pistes indiquées. Cochez « La disquette du lecteur A peut être effacée », puis cliquez sur « Effacer la disquette ». Vérifiez le lecteur qui écrit et la disquette insérée avant de confirmer ; « Fermer » n'efface rien. La fenêtre précise que l'effacement se fait en haute fréquence. Aucun effacement n'est nécessaire avant une écriture, qui efface elle-même ses pistes. N'effacez jamais en continu une disquette double densité à écrire, avec un aimant par exemple. Écrite ensuite par un lecteur haute densité, elle perdrait de la marge de lecture (voir [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture)).
> - **« NETTOYER »** ouvre la fenêtre « Nettoyage des têtes », la même que la carte « Nettoyer les têtes du lecteur » de l'Accueil. Son bandeau rouge rappelle « NE LANCEZ JAMAIS LE NETTOYAGE AVEC UNE VRAIE DISQUETTE » : la tête frotte toute la surface, et une vraie disquette risquerait d'être rayée. Le nettoyage ne démarre qu'une fois cochée la case « J'ai inséré une disquette de nettoyage dans le lecteur … ». Voir [Nettoyer les têtes](Nettoyer-les-têtes).
> - **« Mise à jour firmware »** : la fenêtre « Mettre à jour le firmware du Greaseweazle » rappelle « Ne débranchez pas le Greaseweazle pendant l'opération. » ; « Mettre à jour » lance la commande. gw télécharge le firmware sur Internet : une connexion est nécessaire.
> - **« Appliquer » (Pin)** : depuis gw 0.28, la commande attend `pin set` ou `pin get`, et gw répond `usage: gw pin get|set [-h] ...` sans rien modifier. Utilisez la [Commande libre](#commande-libre), par exemple `pin set 2 L`.

**Exemple.** « Tester la carte (info) » affiche `Host Tools:` (la version de gw), puis sous `Device:` le port, le modèle, le firmware et la vitesse USB de la carte. gw signale un firmware plus récent par `*** New firmware version ... is available`. « Mesurer la vitesse (rpm) », une disquette insérée, affiche `Rate: ... rpm ; Period: ... ms`. Un lecteur 3,5" standard tourne à 300 tr/min, soit 200 ms par tour.

**En cas de problème.**

| Situation | Que faire |
|---|---|
| `Not found` après `Device:` | La carte n'est pas détectée : vérifiez le câble USB et le pilote, ou videz « Port COM : » dans la page « Lecteurs ». Voir [Dépannage](Dépannage). |
| `Rate:` très éloigné de 300 rpm sur un lecteur 3,5" | Courroie ou moteur usé, ou mauvais lecteur sélectionné. |
| `**WARNING** BELOW REQUIRED MIN.` après « Débit USB (bandwidth) » | Branchez la carte directement sur le PC, sans hub, et changez de câble. |
| « Positionner » refusé avec une valeur négative | gw refuse les valeurs négatives depuis sa version 1.10, malgré l'infobulle. Au-delà de 83, gw attend une confirmation au clavier que l'application ne peut pas transmettre : restez entre 0 et 83. |

**Détails techniques.**

- `gw info` ne reçoit que `--device`, si « Port COM : » est rempli ; `rpm`, `seek`, `erase` et `pin` reçoivent `--drive` du lecteur qui écrit et `--device` du port, et `erase` toujours `--hfreq` ; `bandwidth`, `reset` et `update` n'en reçoivent aucun. `clean` reçoit le lecteur choisi dans la fenêtre de nettoyage, `--device` du port, et `--cyls=40` pour un lecteur 40 pistes. `gw info` interroge GitHub pour connaître le dernier firmware.
- `gw reset` conserve, depuis gw 1.21, les délais de la page « Délais » ; `gw reset --delays`, dans la « Commande libre », les remet aux valeurs d'usine.
- `gw update` affiche `Done.` après la mise à jour, ou `** SKIPPING UPDATE:` si la carte est à jour. Certains modèles demandent ensuite de retirer un cavalier (`** Unplug device and remove the Update Jumper`).
- Plages de l'interface : « Cylindre (seek) » de -8 à 85, sans mise en marche du moteur ; « Passes » de 1 à 20 (3 par défaut) ; « Durée par position (ms) », temps de contact par pas (option `--linger` de gw), de 0 à 5 000 ms (500 par défaut), ces deux réglages formant la durée « Réglage de l'onglet Outils : … passe(s), … ms par position » de la fenêtre de nettoyage, et se changeant aussi dans la page « Paramètres », thème « Avancé » ; « Broche (pin) » de 1 à 34 (2 par défaut), niveau H ou L. « Pistes (erase) » vide efface `c=0-81:h=0-1`.
- Depuis la version 12.8, le nettoyage de la page fait 3 passes de 500 ms par position par défaut, comme le préréglage « Standard » de la fenêtre de nettoyage. Une configuration restée à l'ancien défaut, 3 × 100 ms, passe à 3 × 500 ms au démarrage, avec une ligne du journal ; toute autre valeur est gardée.

### Délais

« Délais » règle les temporisations de la carte Greaseweazle, comme l'attente après un pas de la tête. N'y touchez que si un lecteur, souvent ancien, ne parvient pas à se positionner (`Track 0 not found`, déplacements de tête en échec).

1. Cliquez sur « Afficher les délais actuels » : `gw delays` liste les valeurs de la carte.
2. Cochez la case du délai à modifier et saisissez la valeur. Les valeurs pré-remplies sont les valeurs d'usine, à titre indicatif.
3. Cliquez sur « Appliquer les valeurs cochées » : seuls les délais cochés sont transmis.

Les modifications ne survivent pas à un débranchement de la carte. La note de la page cite aussi le reset : avec gw 1.21 et suivants, « Réinitialiser la carte (reset) » les conserve pourtant, et seul `gw reset --delays` les remet aux valeurs d'usine.

**Exemple.** Une lecture échoue sur `Track 0 not found`. La note de la page conseille d'augmenter Step (20 000 à 40 000 µs), puis Settle (40 ms). Cochez « Step Delay (us) : », saisissez 20000, puis cliquez sur « Appliquer les valeurs cochées » : le journal affiche `>>> gw delays --step=20000`, puis la liste à jour. Relancez la lecture ; si l'erreur persiste, augmentez Step, puis cochez « Settle Time (ms) : » et saisissez 40.

**En cas de problème.**

| Situation | Que faire |
|---|---|
| « Cochez au moins un paramètre à modifier. » | Aucune case n'est cochée. |
| `Option --pre-write requires updated firmware` (ou `--post-write`, `--index-mask`) | Mettez à jour le firmware (page « Outils ») ou décochez la case. |

**Détails techniques.** Chaque délai n'est transmis à `gw delays` que si sa case est cochée.

| Champ | Option gw | Valeur d'usine | Rôle (aide de gw) |
|---|---|---|---|
| « Select Delay (us) : » | `--select` | 10 µs | attente après la sélection du lecteur |
| « Step Delay (us) : » | `--step` | 10 000 µs | attente après chaque pas de la tête |
| « Settle Time (ms) : » | `--settle` | 15 ms | attente après la fin d'un déplacement de tête |
| « Motor Delay (ms) : » | `--motor` | 750 ms | attente après le démarrage du moteur |
| « Watchdog (ms) : » | `--watchdog` | 10 000 ms | inactivité avant la désélection des lecteurs et l'arrêt des moteurs |
| « Pre-Write (us) : » | `--pre-write` | 100 µs | délai minimal entre un changement de piste et une écriture |
| « Post-Write (us) : » | `--post-write` | 1 000 µs | délai minimal entre une écriture et un changement de piste |
| « Index Mask (us) : » | `--index-mask` | 200 µs | masquage après une impulsion d'index |

### Commande libre

« Commande libre » exécute une commande gw que vous saisissez vous-même, pour une option que l'interface ne propose pas.

1. Dans « Arguments passés à gw (sans "gw") : », saisissez la commande sans le mot `gw`.
2. Cliquez sur « EXÉCUTER ».

**Important :** le lecteur qui écrit et le port COM ne sont **pas** ajoutés. Sans `--drive=`, gw utilise le lecteur A. La ligne est transmise telle quelle, guillemets compris. Seule la case « Afficher les durées dans le journal » de la page « Paramètres » s'applique : elle ajoute `--time`, et gw affiche le temps écoulé.

« gw help » liste les commandes de gw. Pour les options d'une commande, choisissez-la dans la liste voisine, puis cliquez sur « --help ».

**Exemple : mesurer la vitesse sur cinq tours.** Pour un lecteur Amiga sur nappe droite, saisissez `rpm --drive=0 --nr=5` :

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

Après une ligne par tour, gw donne la mesure la plus rapide, la moyenne, la médiane et la plus lente. Un écart important entre la plus rapide et la plus lente révèle une rotation irrégulière.

Le champ contient au départ un exemple à adapter : `write --erase-empty --retries=10 --precomp 40=140 "jeu.ipf"` écrit `jeu.ipf` avec 140 ns de précompensation à partir du cylindre 40. Sans `--drive`, il écrirait sur le lecteur A. Cette commande n'efface pas les pistes avant de les écrire. Pour une disquette double densité, lancez d'abord, comme l'onglet « Écriture », `erase --drive=A --hfreq` avec les pistes à écrire (voir [L'effacement avant l'écriture](Écriture#leffacement-avant-lécriture)). Une configuration d'une version précédente garde l'ancien exemple, avec `--pre-erase` : pour une disquette double densité, retirez cette option.

**En cas de problème.**

| Situation | Que faire |
|---|---|
| La commande agit sur le mauvais lecteur. | Ajoutez `--drive=`, et `--device=` si nécessaire. |
| La commande ne se termine pas, ou attend une réponse. | gw pose parfois une question au clavier, par exemple `seek` au-delà du cylindre 83 : l'application ne peut pas y répondre. Cliquez sur « Arrêter ». |
