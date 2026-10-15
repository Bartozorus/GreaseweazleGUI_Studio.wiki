# Installation

## En bref

Greaseweazle Studio est une interface graphique qui pilote `gw.exe`, le programme officiel de la carte Greaseweazle. Aucune installation au sens Windows du terme n'est nécessaire : il suffit de brancher la carte et le lecteur, de placer `GreaseweazleGUI.exe` dans le dossier de `gw.exe`, puis de le lancer. Cette page vous guide du câblage jusqu'au premier test, qui confirme que la carte répond. Les termes techniques sont expliqués dans le [Glossaire](Glossaire).

Matériel et logiciels nécessaires :

- un PC sous Windows 10 ou 11 ;
- une carte Greaseweazle et un câble USB qui transporte les données (certains câbles ne servent qu'à la charge) ;
- un lecteur de disquette, par exemple un lecteur 3,5" de PC ou d'Amiga ;
- une nappe 34 fils (le câble plat qui relie la carte au lecteur), de PC avec torsade ou droite ;
- une source d'alimentation pour le lecteur ;
- les « host tools » Greaseweazle, c'est-à-dire `gw.exe`, et Greaseweazle Studio.

## Pas à pas

### 1. Brancher le lecteur sur la carte

1. Travaillez hors tension : câble USB débranché, alimentation du lecteur coupée.
2. Reliez la carte au lecteur avec la nappe. Respectez la broche 1 des deux côtés : sur la nappe, il s'agit en général du fil de couleur. Sur une carte V4.1, la broche 1 est du côté opposé au connecteur d'alimentation de la carte (voir la page [V4.1 Setup](https://github.com/keirf/greaseweazle/wiki/V4.1-Setup) du wiki Greaseweazle ; pour un autre modèle, consultez la page de votre modèle sur ce même wiki).
3. Notez sur quel connecteur de la nappe le lecteur est branché, avant ou après la torsade : ce détail détermine le réglage « Lecteur : » (étape 2).
4. Alimentez le lecteur. Un lecteur 3,5" n'a en général besoin que du 5 V : sur une V4.1, il peut le plus souvent être alimenté par le connecteur d'alimentation de la carte. Un lecteur 5,25" demande en général aussi du 12 V : il nécessite une alimentation séparée. Si la carte et le lecteur sont alimentés par une même alimentation externe, branchée sur le connecteur d'alimentation de la carte, retirez le cavalier « USB 5V ENABLE » de la V4.1. La même page recommande de brancher le lecteur, puis l'USB, et seulement ensuite l'alimentation séparée du lecteur.
5. Branchez le câble USB sur le PC. Sous Windows 10 et 11, le pilote s'installe automatiquement : la carte apparaît comme un port COM (par exemple `COM3`), visible dans le Gestionnaire de périphériques, rubrique « Ports (COM et LPT) ».

### 2. Repérer le bon réglage « Lecteur : »

La carte prend en charge deux familles de lecteurs. Le bon choix dépend de la nappe et du lecteur, pas du type de disquette.

| Votre montage | Réglage « Lecteur : » |
|---|---|
| Lecteur de PC branché **après la torsade** d'une nappe de PC (les fils croisés entre deux connecteurs) | `A` |
| Lecteur de PC branché **avant la torsade**, ou sur une nappe droite | `B` |
| Lecteur Amiga ou autre lecteur « Shugart » sur une **nappe droite** | `0`, `1` ou `2`, selon le cavalier de sélection du lecteur (DS0, DS1 ou DS2) |

Le cas le plus simple est un lecteur 3,5" de PC seul au bout d'une nappe de PC : `A`, la valeur par défaut. Un lecteur de PC lit et écrit aussi les disquettes Amiga double densité : le codage est pris en charge par gw, sur le PC. Le détail figure sur la page [Drive Select](https://github.com/keirf/greaseweazle/wiki/Drive-Select) du wiki Greaseweazle, et l'infobulle de la liste « Lecteur : » rappelle la règle. Un mauvais choix n'endommage rien : le lecteur ne répond simplement pas (voir [Dépannage](Dépannage)).

### 3. Mettre les fichiers au bon endroit

1. Téléchargez l'archive Windows des host tools depuis les [releases Greaseweazle](https://github.com/keirf/greaseweazle/releases). La version 1.23 a servi au développement et aux tests de Greaseweazle Studio.
2. Extrayez l'archive (clic droit sur le fichier `.zip`, « Extraire tout... »), par exemple dans `C:\greaseweazle-1.23\`. Choisissez un dossier accessible en écriture, et non `C:\Program Files` : l'application y enregistre ses réglages.
3. Téléchargez `GreaseweazleGUI.exe` depuis la page [Releases](https://github.com/Bartozorus/GreaseweazleGUI_Studio/releases) de Greaseweazle Studio.
4. Copiez `GreaseweazleGUI.exe` dans le dossier qui contient `gw.exe`, à côté de lui. Laissez `gw.exe` dans son dossier d'origine, avec les fichiers extraits en même temps que lui.

L'application cherche `gw.exe` uniquement dans son propre dossier. Elle y crée aussi, au premier enregistrement, son fichier de réglages `GreaseweazleGUI.json` (voir [Configuration et fichiers](Configuration-et-fichiers)).

### 4. Lancer l'application

1. Double-cliquez sur `GreaseweazleGUI.exe`.
2. Si une fenêtre bleue « Windows a protégé votre ordinateur » s'affiche, suivez la section suivante.
3. La fenêtre « Greaseweazle Studio » s'ouvre sur l'onglet « Accueil », qui demande « Que veux-tu faire ? ».

### 5. Si Windows bloque le lancement (SmartScreen)

SmartScreen est le filtre de Windows qui avertit avant de lancer un programme téléchargé qu'il ne connaît pas. Il réagit presque toujours à `GreaseweazleGUI.exe` : ce comportement est attendu (explication dans « Détails techniques »).

1. Dans la fenêtre « Windows a protégé votre ordinateur », cliquez sur le lien « Informations complémentaires ».
2. Vérifiez que le nom de l'application affiché est bien `GreaseweazleGUI.exe`.
3. Cliquez sur « Exécuter quand même ».

Autre méthode, avant le premier lancement : clic droit sur `GreaseweazleGUI.exe`, « Propriétés », onglet « Général », cochez « Débloquer » en bas de la fenêtre, puis « OK ». En PowerShell, la commande `Unblock-File -Path .\GreaseweazleGUI.exe`, lancée dans le dossier, produit le même effet.

Si votre antivirus met le fichier en quarantaine, ou si Windows ne propose pas « Exécuter quand même » (poste géré par une entreprise, par exemple), utilisez le script `GreaseweazleGUI.ps1` publié avec chaque release : il offre exactement les mêmes fonctions et son code peut être lu dans n'importe quel éditeur de texte. Sur un poste géré, consultez d'abord son administrateur.

### 6. Lire le bandeau

Le bandeau est la bande bleue en haut de la fenêtre.

![L'onglet Accueil et le bandeau au premier lancement](images/accueil.png)

| Élément | Ce qu'il faut y voir |
|---|---|
| « ● gw.exe prêt », en vert | `gw.exe` a été trouvé : la configuration est correcte. Placez le pointeur de la souris dessus pour afficher son chemin complet. « ● gw.exe introuvable », en rouge, signifie que `GreaseweazleGUI.exe` n'est pas dans le dossier de `gw.exe` : reprenez l'étape 3. |
| « Lecteur : » | Le réglage choisi à l'étape 2. `A` au premier lancement. |
| « COM : » | Laissez-le vide : le texte gris « auto » signifie que la carte est trouvée automatiquement. Ne saisissez un port, par exemple `COM3`, que si la détection échoue ou si plusieurs cartes sont branchées. |
| « Mode expert » | Décoché lors d'une première installation : seuls les six onglets du quotidien sont affichés (« Accueil », « Restauration », « Bibliothèque », « Écriture », « Lecture / Dump », « Qualité & alignement »). Cochez-le pour afficher aussi « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre ». Lors d'une mise à jour depuis une ancienne version, il est déjà coché, afin que vous retrouviez tous vos onglets. |
| « Aide » | Ouvre dans votre navigateur la page de ce wiki qui correspond à l'onglet affiché. La touche F1 a le même effet. |
| « Chrono » | Facultatif : affiche le temps écoulé à la fin de chaque commande gw (option `--time`). |

### 7. Tester la carte

1. Dans l'onglet « Accueil », cliquez sur la carte « Tester le Greaseweazle ». Si elle n'est pas visible, faites défiler l'onglet vers le bas : elle se trouve sur la troisième ligne, à gauche.
2. Consultez le journal, la zone de texte noire en bas de la fenêtre : il affiche la commande lancée, la réponse de gw, puis une ligne de fin. L'exemple ci-dessous explique chaque ligne.

Ce test n'utilise ni le lecteur ni la disquette : il vérifie seulement que la carte répond. Pour vérifier aussi le lecteur, reportez-vous à la fin de l'exemple.

### 8. Changer la langue (facultatif)

L'interface suit la langue d'affichage de Windows : français si elle est française, anglais pour toute autre langue. Pour forcer une langue, ajoutez `-Language en` ou `-Language fr` au lancement :

1. Clic droit sur `GreaseweazleGUI.exe`, puis « Créer un raccourci » (sous Windows 11, cette commande se trouve dans « Afficher d'autres options »).
2. Clic droit sur le raccourci créé, « Propriétés ».
3. Dans le champ « Cible », ajoutez ` -Language en` après le chemin de l'exécutable, puis « OK ». Par exemple : `C:\greaseweazle-1.23\GreaseweazleGUI.exe -Language en`.
4. Lancez l'application par ce raccourci.

## Exemple : premier lancement avec une V4.1 et un lecteur de PC

Montage : une carte Greaseweazle V4.1 sur un port USB, un lecteur 3,5" de PC au bout d'une nappe de PC avec torsade, alimenté par la carte. `gw.exe` et `GreaseweazleGUI.exe` sont dans `C:\greaseweazle-1.23\`.

**Au démarrage**, le bandeau affiche « ● gw.exe prêt » et « Lecteur : » vaut `A`, ce qui convient à ce montage. Le journal affiche :

```
Greaseweazle Studio v12.0
Répertoire  : C:\greaseweazle-1.23
gw.exe      : trouvé
Config      : aucune, valeurs par défaut
Extraction  : C:\Users\<utilisateur>\AppData\Local\Temp\GreaseweazleGUI
Index       : C:\Users\<utilisateur>\AppData\Local\GreaseweazleGUI
```

| Ligne | Signification |
|---|---|
| `Greaseweazle Studio v12.0` | La version de l'application (la vôtre peut être plus récente). |
| `Répertoire  : ...` | Le dossier de l'application, là où elle cherche `gw.exe`. |
| `gw.exe      : trouvé` | `gw.exe` se trouve bien dans le même dossier. Sinon : `gw.exe      : ABSENT - place ce script dans le répertoire de gw.exe`. |
| `Config      : aucune, valeurs par défaut` | Premier lancement : aucun réglage enregistré. Aux lancements suivants : `Config      : chargée depuis GreaseweazleGUI.json`. |
| `Extraction  : ...` | Le dossier temporaire de l'application (images extraites des archives ZIP, fichiers de mesure). |
| `Index       : ...` | Le dossier de l'index de la Bibliothèque, qui sert à la recherche rapide. |

**Clic sur « Tester le Greaseweazle »** : le journal affiche

```
>>> gw info
Host Tools: 1.23
Device:
  Port:     COM3
  Model:    Greaseweazle V4.1
  MCU:      ...
  Firmware: ...
  Serial:   ...
  USB:      ...
<<< Terminé (code retour : 0, ...)
```

Les valeurs marquées `...` dépendent de votre carte et de votre PC.

| Ligne | Signification |
|---|---|
| `>>> gw info` | La commande lancée par l'application, en bleu dans le journal. Avec un port saisi dans « COM : », elle devient `gw info --device=COM3`. |
| `Host Tools: 1.23` | La version de `gw.exe`. |
| `Port:` | Le port COM que Windows a attribué à la carte. |
| `Model:` | Le modèle de la carte. |
| `MCU:` | Le microcontrôleur, la puce principale de la carte. |
| `Firmware:` | La version du firmware, le programme interne de la carte. `(Bootloader)` à la suite signifie que la carte est en mode mise à jour. |
| `Serial:` | Le numéro de série de la carte. |
| `USB:` | La vitesse de la liaison USB. |
| `<<< Terminé (code retour : 0, ...)` | Ligne de l'application : gw a terminé. Le code retour 0 signifie « sans erreur ». Suivent la durée en secondes et le nombre de lignes reçues de gw. |

La carte répond : l'installation est terminée. Deux variantes sont possibles :

- `Device:` suivi de `  Not found`, en rouge : la carte n'est pas détectée. Le code retour vaut tout de même 0 ; seule la ligne `Not found` fait foi. Voir « En cas de problème ».
- `*** New firmware version ... is available`, suivi de `To perform an Update:` et de la marche à suivre : gw a vérifié en ligne qu'un firmware plus récent existe. Cette mise à jour n'est pas nécessaire pour commencer ; elle s'effectue dans l'onglet « Outils » (« Mode expert » coché), bouton « Mise à jour firmware ».

**Pour vérifier aussi le lecteur** : insérez une disquette quelconque, cochez « Mode expert », ouvrez l'onglet « Outils » et cliquez sur « Mesurer la vitesse (rpm) ». Le lecteur tourne brièvement et le journal affiche

```
>>> gw rpm --drive=A
Rate: ... rpm ; Period: ... ms
<<< Terminé (code retour : 0, ...)
```

`--drive=A` est le réglage « Lecteur : » du bandeau. `Rate` est la vitesse de rotation mesurée, en tours par minute : un lecteur 3,5" tourne à 300 tours par minute, la valeur doit en être proche. `Period` est la durée d'un tour, en millisecondes. Si le journal affiche à la place une ligne `Command Failed:` contenant `No Index`, le lecteur n'a détecté aucun tour : disquette absente, mauvais réglage « Lecteur : » ou lecteur non alimenté. Vous pouvez ensuite décocher « Mode expert ».

Pour la suite, la page [Premiers pas](Premiers-pas) décrit pas à pas deux opérations complètes : écrire un jeu Amiga sur une disquette, puis sauvegarder une disquette dans un fichier.

## En cas de problème

| Ce qui se passe | Que faire |
|---|---|
| Le bandeau affiche « ● gw.exe introuvable » | `GreaseweazleGUI.exe` n'est pas dans le dossier de `gw.exe`. Déplacez-le à côté de `gw.exe` et relancez l'application. |
| `Device:` puis `  Not found` au test de la carte | Essayez un autre câble USB (de données, pas seulement de charge) et un autre port USB, branché directement sur le PC. Vérifiez que « COM : » est vide. Contrôlez que la carte apparaît dans le Gestionnaire de périphériques, rubrique « Ports (COM et LPT) ». |
| Le test affiche les lignes de la carte, puis `** FATAL ERROR:` | gw a voulu vérifier en ligne la dernière version du firmware, sans y parvenir (PC sans accès à Internet, par exemple). Si `Model:` et `Firmware:` sont affichés, la carte répond : vous pouvez continuer. |
| Windows ou l'antivirus empêche le lancement | Suivez l'étape 5, ou utilisez le script `GreaseweazleGUI.ps1` (voir « Détails techniques »). |
| L'interface est en anglais | La langue d'affichage de Windows n'est pas le français : forcez le français avec `-Language fr` (étape 8). |

Les autres cas, de la lecture à la restauration, sont classés par situation dans la page [Dépannage](Dépannage).

## Détails techniques

### Prérequis logiciels

- Windows 10 ou 11.
- Windows PowerShell 5.1, inclus dans Windows, ou PowerShell 7 pour le script. L'exécutable, produit par PS2EXE, s'appuie sur Windows PowerShell 5.1.
- .NET Framework 4.x, inclus dans Windows : WinForms pour l'interface et compilation à la volée des helpers C# (voir plus bas).
- Greaseweazle host tools : `gw.exe`, extrait de l'archive Windows d'une [release Greaseweazle](https://github.com/keirf/greaseweazle/releases). Développé et testé avec la version 1.23 ; la liste des extensions d'images reconnues par l'application est alignée sur `gw write --help` de cette version.

### Recherche de `gw.exe`

`gw.exe` est cherché dans le répertoire du script ou de l'exécutable, jamais dans le répertoire courant, qui dépend du raccourci utilisé. Cela fonctionne aussi depuis un partage réseau (chemin UNC, `\\serveur\partage\...`) : un éventuel préfixe de fournisseur PowerShell (`Microsoft.PowerShell.Core\FileSystem::`) est retiré du chemin. S'il est absent, le bandeau affiche « ● gw.exe introuvable », le journal le signale au démarrage, et toute commande gw est refusée avec le message « gw.exe introuvable : ... Place ce script dans le même répertoire que gw.exe. ». gw est lancé directement, sans `cmd.exe` intermédiaire, avec le dossier de l'application comme répertoire de travail.

### Lancer le script plutôt que l'exécutable

Copiez `GreaseweazleGUI.ps1`, depuis une release ou depuis `src/` du dépôt, dans le dossier de `gw.exe`, puis lancez-le depuis ce dossier :

```powershell
powershell -ExecutionPolicy Bypass -File .\GreaseweazleGUI.ps1
```

`-ExecutionPolicy Bypass` autorise l'exécution de ce script pour cette seule session, sans changer la stratégie d'exécution de Windows. Le paramètre `-Language fr` ou `-Language en` s'ajoute à la fin de la commande, comme pour l'exécutable :

```powershell
.\GreaseweazleGUI.exe -Language en
powershell -ExecutionPolicy Bypass -File .\GreaseweazleGUI.ps1 -Language en
```

Sans ce paramètre (valeur `auto`), la langue est déduite de la langue d'affichage de Windows (`CurrentUICulture`) : `fr` donne le français, toute autre langue l'anglais.

### Helpers C# compilés au démarrage

Trois traitements lourds sont écrits en C# et compilés au démarrage par `Add-Type` : la comparaison rapide de secteurs, l'analyse de flux SCP et l'index de la bibliothèque. Chaque helper est compilé séparément, et un échec n'empêche pas l'application de démarrer.

- **Comparaison** : en cas d'échec, la comparaison bascule sur une boucle PowerShell, plus lente.
- **Index de la bibliothèque** : en cas d'échec, la recherche se fait sans index, directement sur le disque ; le journal de démarrage affiche alors `Index       : module indisponible, recherche directe`.
- **Analyse de flux SCP** : elle n'a pas d'équivalent PowerShell. Sans elle, la mesure de l'onglet « Qualité & alignement » et la calibration de la précompensation sont refusées (« Le module d'analyse SCP n'a pas pu être compilé (Add-Type). », « Calibration : module d'analyse SCP indisponible (Add-Type). »), le contrôle après écriture est ignoré, le profil Auto traite tout flux SCP comme une image standard 2 µs, les boutons « Écriture rapide » et « Écriture lente » écrivent sans calibration automatique, avec le profil courant, et la restauration est refusée (« Restauration impossible : le module d'analyse de flux n'a pas pu être compilé, le contrôle strict des pistes n'est donc pas disponible. »).

Les textes indicatifs gris des champs vides passent par un appel à `user32.dll`, déclaré lui aussi par `Add-Type` : s'il échoue, ces textes ne s'affichent pas, sans autre effet.

### SmartScreen, antivirus et signature

L'exécutable est produit par PS2EXE, qui embarque le script dans un hôte .NET. Ce type de binaire déclenche fréquemment SmartScreen et des faux positifs antivirus. L'exécutable de la dernière release est signé avec le certificat auto-signé du projet, `CN=Greaseweazle Studio`, et non par une autorité reconnue : la signature atteste que le fichier n'a pas été modifié depuis sa signature, mais elle n'est pas reconnue sur un poste tiers, ne prouve pas l'auteur (n'importe qui peut créer un certificat auto-signé au même nom), et SmartScreen avertit quand même. Des releases plus anciennes peuvent contenir un exécutable non signé. Sur un poste d'entreprise géré, déclarer ce certificat de confiance contournerait la politique de sécurité du poste : ne le faites pas sans l'accord de son administrateur. En cas de doute, utilisez le script `.ps1`, lisible et fonctionnellement identique. La compilation et la signature sont décrites dans [Compilation et publication](Compilation-et-publication).
