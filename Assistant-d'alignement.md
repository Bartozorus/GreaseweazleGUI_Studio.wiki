# Assistant d'alignement

Depuis la 12.14, la page « Assistant d'alignement » aide à remettre en service un lecteur de disquette démonté puis remonté, en particulier quand le capteur de piste 0 a été déplacé. Elle guide trois réglages dans l'ordre : le capteur de piste 0, l'alignement des têtes, puis un contrôle final du bord au centre de la disquette. Les termes techniques sont définis dans le [Glossaire](Glossaire).

L'assistant ne fait que lire : il n'écrit jamais sur la disquette insérée, ni sur aucune autre. Il n'enregistre aucun réglage et ne modifie aucune calibration.

## Avant de commencer

- Le lecteur à régler, branché au Greaseweazle et alimenté, et choisi comme lecteur qui écrit dans la page « Lecteurs ». L'assistant agit sur ce lecteur, celui de toute l'application : son nom est rappelé en haut de la page, après « Lecteur réglé : ». Pour régler un autre lecteur, branchez-le et choisissez-le dans « Lecteur qui écrit les disquettes : » de la page « Lecteurs ».
- Une **disquette de référence** au format standard, AmigaDOS ou PC, écrite par un lecteur bien réglé : une disquette du commerce, ou une disquette écrite par votre autre lecteur. Jamais une disquette écrite par le lecteur à régler : elle porte ses défauts. L'assistant y lit le numéro de cylindre inscrit dans les en-têtes de secteurs, pour savoir sur quel cylindre la tête se trouve vraiment.
- Pour un réglage du capteur, le lecteur ouvert, le capteur accessible et de quoi le fixer.

## Ouvrir l'assistant

- Rubrique « Lecteurs » du rail, bouton « Assistant d'alignement… » de la page « Lecteurs » ;
- ou, dans l'onglet « Qualité & alignement » (Disquettes > Vérifier), le lien « Assistant d'alignement… », au-dessus de la case « Mode réglage du lecteur (guide) ».

La bande de titre de la page commence par « ‹ Lecteurs », qui ramène à la page « Lecteurs ». La touche F1 et le bouton « Aide » ouvrent la page [Qualité et alignement](Qualité-et-alignement), qui renvoie ici.

Les trois boutons du haut, « 1. Capteur de piste 0 », « 2. Alignement des têtes » et « 3. Contrôle final », choisissent l'étape affichée. Chaque étape garde son dernier résultat. Pendant un contrôle, l'étape ne change pas, et l'assistant refuse de démarrer quand une autre opération est en cours (« Assistant d'alignement : opération en cours (…). Réessayez quand elle est terminée. »).

Les étapes 1 et 3 ont la même disposition : à gauche, les boutons, un compteur et le texte de l'étape ; à droite, un bandeau coloré qui donne le verdict en gros caractères, lisible de loin pendant que vous travaillez sur le lecteur, puis un conseil et le tableau des pistes lues. Le bandeau est vert pour un résultat correct, orange pour un résultat à confirmer, rouge pour un défaut. Avant tout contrôle, il dit « Aucun contrôle lancé », avec le conseil « Insérez la disquette de référence, puis lancez le contrôle. ».

![L'assistant d'alignement à l'ouverture : étape 1, aucun contrôle lancé](images/assistant-alignement.png)

*L'assistant à l'ouverture, sur l'étape 1, avant tout contrôle (lecteur fictif « Lecteur A »).*

## Étape 1 : le capteur de piste 0

Le capteur de piste 0 dit au lecteur que sa tête est au bord de la disquette, sur le cylindre 0. Mal placé, il fait compter les cylindres à partir d'un autre cran : toutes les pistes sont alors lues ou écrites un ou plusieurs cylindres à côté.

### Contrôler le capteur

1. Insérez la disquette de référence.
2. Cliquez sur « Contrôler le capteur ». La tête s'éloigne jusqu'au cylindre 6, le Greaseweazle est remis dans son état de mise sous tension (`gw reset`), puis il ramène la tête jusqu'au capteur, comme au démarrage, et l'assistant lit les cylindres 0 à 3 de la tête 0.
3. Lisez le bandeau, puis suivez le conseil.

![L'étape 1 de l'assistant : bandeau vert « Capteur correct : retour au cylindre 0 »](images/assistant-alignement-correct.png)

*L'étape 1 après un contrôle du capteur sur le « Lecteur A » : le cylindre lu est le cylindre demandé sur les quatre pistes.*

| Verdict | Signification et conseil |
|---|---|
| « Capteur correct : retour au cylindre 0 » (vert, « 0 ») | Le cylindre lu est le cylindre demandé. Le capteur est dans le bon pas : centrez-le dans sa marge (voir plus bas), puis testez la répétabilité. |
| « Capteur décalé de N cylindre(s) : tête trop près du centre » (rouge, « +N ») | Le capteur se déclenche trop tôt : la tête s'arrête avant la piste 0. Déplacez le capteur dans le sens où la tête s'éloigne du centre de la disquette (vers la piste 0), puis contrôlez de nouveau. |
| « Capteur décalé de N cylindre(s) : tête au-delà de la piste 0 » (rouge, « −N ») | Le capteur se déclenche trop tard : la tête dépasse la piste 0. Déplacez le capteur dans le sens où la tête se rapproche du centre de la disquette, puis contrôlez de nouveau. |
| « Une seule piste lue : résultat à confirmer » (orange) | Une seule piste porte des en-têtes lisibles. Relancez le contrôle, ou essayez une autre disquette de référence. |
| « Résultat incohérent : écarts différents selon les pistes » (orange) | Les pistes lues ne donnent pas le même écart : disquette qui n'est pas au format standard sur toutes ses pistes, ou lecteur qui perd des pas. Essayez une autre disquette de référence. |
| « Aucun en-tête de secteur reconnu » (orange) | Aucune piste lue ne porte d'en-tête AmigaDOS ou PC lisible : vérifiez que la disquette de référence est insérée. Si elle l'est, la tête est peut-être loin de la piste 0, ou l'alignement des têtes est à reprendre (étape 2). |
| « Capteur de piste 0 introuvable » (rouge, « ! ») | Le capteur ne se déclenche pas : trop loin dans le sens où la tête s'éloigne du centre, débranché ou en panne. gw répond de la même façon quand aucun lecteur n'est relié et alimenté : vérifiez d'abord que la tête se déplace. Si oui, déplacez le capteur dans le sens où la tête se rapproche du centre. |
| « Signal de piste 0 absent au cylindre … » ou « Signal de piste 0 actif au cylindre … » (rouge) | gw contrôle le signal du capteur après chaque déplacement. Le capteur est en limite de déclenchement, se déclenche beaucoup trop tôt, ou son signal reste bloqué (capteur, câblage) : le conseil dit dans quel sens le déplacer quand ce sens est connu. |
| « gw a échoué » (rouge) | Autre erreur de gw : le conseil cite sa dernière ligne ; le détail est au journal. |

Le gros chiffre du bandeau est l'écart en cylindres : cylindre lu moins cylindre demandé. Un cylindre lu n'est retenu que si au moins 3 en-têtes de secteurs de la piste s'accordent et forment au moins 60 % des en-têtes reconnus. Une piste sans en-tête reconnu est signalée à la fin du conseil (« … piste(s) lue(s) sans en-tête reconnu. »), sauf quand la tête dépasse la piste 0 et que la piste demandée tombe alors avant le cylindre 0 de la disquette : elle n'a rien à lire.

**Le claquement de fin de course.** Pendant la recherche du capteur, la tête peut buter en fin de course quand le capteur ne se déclenche pas : un claquement est alors attendu. La recherche s'arrête d'elle-même au bout d'un moment.

![L'étape 1 : bandeau rouge « Capteur décalé de 1 cylindre(s) : tête trop près du centre »](images/assistant-alignement-plus1.png)

*Un capteur qui se déclenche un cylindre trop tôt : le bandeau affiche « +1 », et le conseil donne le sens du déplacement.*

![L'étape 1 : bandeau rouge « Capteur de piste 0 introuvable »](images/assistant-alignement-introuvable.png)

*Un capteur qui ne se déclenche pas : le bandeau affiche « ! », le conseil rappelle de vérifier d'abord que la tête se déplace, et le tableau reste vide.*

### En continu, pendant le réglage

Cochez « En continu » avant de cliquer sur « Contrôler le capteur » : le contrôle se relance après la pause choisie dans « Pause (s) : » (2 secondes par défaut, de 0 à 30), jusqu'à un clic sur « Arrêter ». Le bandeau se met à jour pendant que vous déplacez le capteur. Décocher la case pendant la pause arrête aussi le contrôle. Le compteur, sous les boutons, donne le numéro du contrôle et l'heure du dernier résultat, par exemple « Contrôle n° 4 · dernier résultat à 14:05:12 ».

### Centrer le capteur dans sa marge

L'assistant voit sur quel cylindre la tête s'arrête, pas la position du capteur à l'intérieur d'un pas : un capteur « correct » peut être en limite et déclencher tantôt un cran, tantôt l'autre. La page décrit la méthode, sous « Méthode pour centrer le capteur » :

1. Cochez « En continu » et lancez le contrôle.
2. Déplacez très légèrement le capteur dans un sens jusqu'à ce que le résultat change : repérez la position.
3. Revenez dans l'autre sens jusqu'au changement opposé : repérez-la aussi.
4. Fixez le capteur au milieu des deux repères, puis testez la répétabilité.

### Tester la répétabilité

« Tester la répétabilité (10 retours) » ramène dix fois de suite la tête au capteur, depuis des cylindres de départ différents (2, 5, 10, 20, 40, 79, 1, 3, 60 et 30), et lit à chaque retour les cylindres 0 et 1. Le tableau montre alors une ligne par retour, avec les colonnes « Retour » et « Départ ».

| Verdict | Signification |
|---|---|
| « Capteur répétable : 10 retours sur 10 au cylindre 0 » (vert) | La tête revient au cylindre 0 depuis tous les cylindres de départ : passez au contrôle final (étape 3). |
| « Capteur instable : le retour change d'une fois à l'autre » (rouge) | Le capteur est en limite de déclenchement : recentrez-le, puis refaites le test. |
| « Capteur décalé à chaque retour : … cylindre(s) » (rouge) | Le même écart à chaque retour : déplacez le capteur dans le sens indiqué. |
| « Test de répétabilité non concluant » (orange) | Des retours n'ont pas donné de lecture exploitable : vérifiez la disquette de référence, contrôlez le capteur, puis refaites le test. |

![Le test de répétabilité : bandeau rouge « Capteur instable »](images/assistant-alignement-instable.png)

*Un capteur en limite de déclenchement : selon le cylindre de départ, la tête revient au cylindre 0 ou s'arrête un cylindre plus loin.*

![Le test de répétabilité : bandeau vert « Capteur répétable : 10 retours sur 10 au cylindre 0 »](images/assistant-alignement-repetable.png)

*Un capteur bien centré : « 10/10 », la tête revient au cylindre 0 depuis les dix cylindres de départ.*

## Étape 2 : l'alignement des têtes

Si seul le circuit du capteur de piste 0 a été déplacé, le moteur pas à pas n'a pas bougé : l'alignement des têtes n'a pas à être retouché. Réglez le capteur (étape 1), puis faites le contrôle final (étape 3).

Sinon, « Ouvrir le guide de réglage » montre l'onglet « Qualité & alignement » avec la case « Mode réglage du lecteur (guide) » cochée : voir [Qualité et alignement](Qualité-et-alignement). Un alignement des têtes se juge sur plusieurs disquettes du commerce, jamais sur une disquette écrite par le lecteur à régler. Sans disquette d'alignement analogique ni oscilloscope, l'application ne mesure pas l'alignement lui-même : le guide cherche seulement la position qui donne la meilleure lecture.

![L'étape 2 de l'assistant et son bouton « Ouvrir le guide de réglage »](images/assistant-alignement-etape2.png)

*L'étape 2 : le rappel sur l'alignement des têtes et l'accès au guide de réglage.*

## Étape 3 : le contrôle final

Faites ce contrôle une fois le capteur réglé et répétable. « Lancer le contrôle final » ramène la tête au capteur, puis lit les cylindres 0, 1, 2, 39, 40, 41, 78 et 79 avec les deux têtes, deux tours par piste, et compare le cylindre et la tête inscrits dans les en-têtes à ceux demandés.

| Verdict | Signification et conseil |
|---|---|
| « Capteur correct, têtes 0 et 1 lues sur les bons cylindres » (vert, « OK ») | Les 16 pistes contrôlées, du bord au centre, portent les en-têtes du cylindre demandé. |
| « Capteur correct, mais … piste(s) sans en-tête reconnu » (orange) | Essayez une autre disquette de référence ; si les mêmes pistes restent illisibles, reprenez l'alignement des têtes (étape 2). |
| « Capteur correct, mais … piste(s) aux en-têtes de l'autre tête » (orange) | Le lecteur n'a peut-être lu qu'une seule tête (sélection de tête, nappe), ou la disquette n'est pas au format standard sur ses deux faces : essayez une autre disquette de référence. |
| Un verdict de l'étape 1 (capteur décalé, résultat incohérent…) | Le contrôle final juge d'abord le capteur : reprenez l'étape 1. |

Le tableau donne, pour chaque piste, « Cylindre demandé », « Tête », « Cylindre lu », « En-têtes » (nombre d'en-têtes reconnus), « Écart » et « Jitter ns ». La colonne « Jitter ns » est indicative, en double densité seulement : elle dépend aussi de la disquette.

![Le contrôle final : bandeau vert « Capteur correct, têtes 0 et 1 lues sur les bons cylindres »](images/assistant-alignement-etape3-correct.png)

*Le contrôle final réussi : seize pistes, du cylindre 0 au cylindre 79, lues sur le cylindre demandé par les deux têtes.*

Ce contrôle dit sur quel cylindre la tête se trouve, du bord au centre, pas la marge de lecture. Pour juger la qualité de lecture du lecteur réglé, mesurez plusieurs disquettes du commerce dans l'onglet « Qualité & alignement ».

## Ce que l'assistant ne fait pas

- Il n'écrit jamais sur une disquette : la disquette de référence n'est pas modifiée.
- Il ne mesure pas la marge du capteur à l'intérieur d'un pas : seule la méthode de l'étape 1 la centre.
- Il ne mesure pas l'alignement radial des têtes : il faudrait une disquette d'alignement analogique ou un oscilloscope.
- Il ne lit que les disquettes au format standard AmigaDOS ou PC : une disquette protégée ou d'un autre format ne convient pas comme référence.
- Il n'enregistre rien dans la configuration : ni la case « En continu », ni la pause, ni les résultats.

## En cas de problème

| Situation | Que faire |
|---|---|
| « Capteur de piste 0 introuvable » dès le premier contrôle | Vérifiez que le lecteur est alimenté et relié, et que la tête se déplace. Vérifiez le lecteur choisi dans la page « Lecteurs ». Si la tête bouge, le capteur est trop loin, débranché ou en panne. |
| « Aucun en-tête de secteur reconnu » | Disquette absente, protégée contre la copie ou d'un format non standard, ou têtes très mal alignées : essayez une autre disquette de référence, puis voyez l'étape 2. |
| Le verdict change d'un contrôle à l'autre sans que vous touchiez au capteur | Le capteur est en limite de déclenchement : centrez-le, puis faites le test de répétabilité. |
| L'assistant refuse de démarrer | Une autre opération est en cours : attendez sa fin, ou arrêtez-la. |

Les autres cas sont décrits dans le [Dépannage](Dépannage).

## Détails techniques

- **Ce que fait un contrôle.** Trois commandes gw à la suite : `gw seek` vers le cylindre de départ, `gw reset` pour que le firmware oublie sa position et cherche de nouveau le capteur au déplacement suivant, puis `gw read` en flux brut des pistes voulues vers un fichier SCP du dossier temporaire. Exemple du contrôle du capteur : `gw seek --drive=A 6`, `gw reset`, puis `gw read --drive=A --revs=1 --tracks=c=0,1,2,3:h=0 "…"`. L'assistant n'emploie jamais `--force` : le contrôle du signal du capteur par gw, après chaque déplacement, fait partie du diagnostic.
- **Lecture des en-têtes.** Le module d'analyse SCP de l'application lit les en-têtes de secteurs AmigaDOS et PC (IBM MFM) d'un tour, sans vérifier leur somme de contrôle. Sans ce module, l'assistant refuse de démarrer.
- **Journal.** Chaque contrôle y est annoncé, par exemple « Assistant d'alignement : contrôle du capteur de piste 0 (lecteur A). », avec les commandes gw et leur sortie.
