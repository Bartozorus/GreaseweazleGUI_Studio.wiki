# Installation

## En bref

Greaseweazle Studio est une fenêtre qui pilote `gw.exe`, le programme officiel de la carte Greaseweazle. Il n'y a rien à installer au sens Windows du terme : tu branches la carte et le lecteur, tu poses `GreaseweazleGUI.exe` dans le dossier de `gw.exe`, puis tu le lances. Cette page te guide du câblage jusqu'au premier test qui prouve que la carte répond. Un mot inconnu ? Le [Glossaire](Glossaire) l'explique.

Ce qu'il te faut :

- un PC sous Windows 10 ou 11 ;
- une carte Greaseweazle et un câble USB qui transporte les données (certains câbles ne servent qu'à la charge) ;
- un lecteur de disquette, par exemple un lecteur 3,5" de PC ou d'Amiga ;
- une nappe 34 fils (le câble plat qui relie la carte au lecteur), de PC avec torsade ou droite ;
- de quoi alimenter le lecteur ;
- les « host tools » Greaseweazle, c'est-à-dire `gw.exe`, et Greaseweazle Studio.

## Pas à pas

### 1. Brancher le lecteur sur la carte

1. Travaille hors tension : câble USB débranché, alimentation du lecteur coupée.
2. Relie la carte au lecteur avec la nappe. Respecte la broche 1 des deux côtés : sur la nappe, c'est en général le fil de couleur. Sur une carte V4.1, la broche 1 est du côté opposé au connecteur d'alimentation de la carte (voir la page [V4.1 Setup](https://github.com/keirf/greaseweazle/wiki/V4.1-Setup) du wiki Greaseweazle ; pour un autre modèle, consulte la page de ton modèle sur ce même wiki).
3. Note sur quel connecteur de la nappe le lecteur est branché, avant ou après la torsade : c'est ce qui décide du réglage « Lecteur : » (étape 2).
4. Alimente le lecteur. Un lecteur 3,5" n'a en général besoin que du 5 V : sur une V4.1, il peut le plus souvent être alimenté par le connecteur d'alimentation de la carte. Un lecteur 5,25" demande en général aussi du 12 V : il lui faut une alimentation séparée. Si tu alimentes la carte et le lecteur par une même alimentation externe, branchée sur le connecteur d'alimentation de la carte, retire le cavalier « USB 5V ENABLE » de la V4.1. La même page conseille de brancher le lecteur, puis l'USB, et seulement ensuite l'alimentation séparée du lecteur.
5. Branche le câble USB sur le PC. Sous Windows 10 et 11, le pilote s'installe tout seul : la carte apparaît comme un port COM (par exemple `COM3`), visible dans le Gestionnaire de périphériques, rubrique « Ports (COM et LPT) ».

### 2. Repérer le bon réglage « Lecteur : »

La carte sait parler à deux familles de lecteurs. Le bon choix dépend de la nappe et du lecteur, pas du type de disquette.

| Ton montage | Réglage « Lecteur : » |
|---|---|
| Lecteur de PC branché **après la torsade** d'une nappe de PC (les fils croisés entre deux connecteurs) | `A` |
| Lecteur de PC branché **avant la torsade**, ou sur une nappe droite | `B` |
| Lecteur Amiga ou autre lecteur « Shugart » sur une **nappe droite** | `0`, `1` ou `2`, selon le cavalier de sélection du lecteur (DS0, DS1 ou DS2) |

Le cas le plus simple est un lecteur 3,5" de PC seul au bout d'une nappe de PC : `A`, la valeur par défaut. Un lecteur de PC lit et écrit aussi les disquettes Amiga double densité : c'est gw, sur le PC, qui s'occupe du codage. Le détail figure sur la page [Drive Select](https://github.com/keirf/greaseweazle/wiki/Drive-Select) du wiki Greaseweazle, et l'infobulle de la liste « Lecteur : » rappelle la règle. Un mauvais choix ne casse rien : le lecteur ne répond simplement pas (voir [Dépannage](Dépannage)).

### 3. Mettre les fichiers au bon endroit

1. Télécharge l'archive Windows des host tools depuis les [releases Greaseweazle](https://github.com/keirf/greaseweazle/releases). La version 1.23 a servi au développement et aux tests de Greaseweazle Studio.
2. Extrais l'archive (clic droit sur le fichier `.zip`, « Extraire tout... »), par exemple dans `C:\greaseweazle-1.23\`. Choisis un dossier où tu as le droit d'écrire, pas `C:\Program Files` : l'application y enregistre ses réglages.
3. Télécharge `GreaseweazleGUI.exe` depuis la page [Releases](https://github.com/Bartozorus/GreaseweazleGUI_Studio/releases) de Greaseweazle Studio.
4. Copie `GreaseweazleGUI.exe` dans le dossier qui contient `gw.exe`, à côté de lui. Laisse `gw.exe` dans son dossier d'origine, avec les fichiers extraits en même temps que lui.

L'application cherche `gw.exe` uniquement dans son propre dossier. Elle y crée aussi, au premier enregistrement, son fichier de réglages `GreaseweazleGUI.json` (voir [Configuration et fichiers](Configuration-et-fichiers)).

### 4. Lancer l'application

1. Double-clique sur `GreaseweazleGUI.exe`.
2. Si une fenêtre bleue « Windows a protégé votre ordinateur » s'affiche, suis la section suivante.
3. La fenêtre « Greaseweazle Studio » s'ouvre sur l'onglet « Accueil », qui demande « Que veux-tu faire ? ».

### 5. Si Windows bloque le lancement (SmartScreen)

SmartScreen est le filtre de Windows qui avertit avant de lancer un programme téléchargé qu'il ne connaît pas. Il réagit presque toujours à `GreaseweazleGUI.exe` : c'est attendu (explication dans « Détails techniques »).

1. Dans la fenêtre « Windows a protégé votre ordinateur », clique sur le lien « Informations complémentaires ».
2. Vérifie que le nom de l'application affiché est bien `GreaseweazleGUI.exe`.
3. Clique sur « Exécuter quand même ».

Autre méthode, avant le premier lancement : clic droit sur `GreaseweazleGUI.exe`, « Propriétés », onglet « Général », coche « Débloquer » en bas de la fenêtre, puis « OK ». En PowerShell, la commande `Unblock-File -Path .\GreaseweazleGUI.exe`, lancée dans le dossier, fait la même chose.

Si ton antivirus met le fichier en quarantaine, ou si Windows ne propose pas « Exécuter quand même » (poste géré par une entreprise, par exemple), utilise le script `GreaseweazleGUI.ps1` publié avec chaque release : il fait exactement la même chose et son code se lit dans n'importe quel éditeur de texte. Sur un poste géré, vois d'abord avec la personne qui l'administre.

### 6. Lire le bandeau

Le bandeau est la bande bleue en haut de la fenêtre.

![L'onglet Accueil et le bandeau au premier lancement](images/accueil.png)

| Élément | Ce qu'il faut y voir |
|---|---|
| « ● gw.exe prêt », en vert | `gw.exe` a été trouvé : tout va bien. Passe la souris dessus pour voir son chemin complet. « ● gw.exe introuvable », en rouge, signifie que `GreaseweazleGUI.exe` n'est pas dans le dossier de `gw.exe` : reprends l'étape 3. |
| « Lecteur : » | Le réglage choisi à l'étape 2. `A` au premier lancement. |
| « COM : » | Laisse-le vide : le texte gris « auto » signifie que la carte est trouvée automatiquement. N'y saisis un port, par exemple `COM3`, que si la détection échoue ou si plusieurs cartes sont branchées. |
| « Mode expert » | Décoché lors d'une première installation : seuls les six onglets du quotidien sont affichés (« Accueil », « Restauration », « Bibliothèque », « Écriture », « Lecture / Dump », « Qualité & alignement »). Coche-le pour voir aussi « Conversion », « Comparaison », « Outils », « Délais » et « Commande libre ». Si tu mets à jour une ancienne version, il est déjà coché, pour que tu retrouves tous tes onglets. |
| « Aide » | Ouvre dans ton navigateur la page de ce wiki qui correspond à l'onglet affiché. La touche F1 fait la même chose. |
| « Chrono » | Facultatif : affiche le temps écoulé à la fin de chaque commande gw (option `--time`). |

### 7. Tester la carte

1. Dans l'onglet « Accueil », clique sur la carte « Tester le Greaseweazle ». Si tu ne la vois pas, fais défiler l'onglet vers le bas : elle est sur la troisième ligne, à gauche.
2. Regarde le journal, la zone de texte noire en bas de la fenêtre : il affiche la commande lancée, la réponse de gw, puis une ligne de fin. L'exemple ci-dessous explique chaque ligne.

Ce test n'utilise ni le lecteur ni la disquette : il vérifie seulement que la carte répond. Pour vérifier aussi le lecteur, vois la fin de l'exemple.

### 8. Changer la langue (facultatif)

L'interface suit la langue d'affichage de Windows : français si elle est française, anglais pour toute autre langue. Pour forcer une langue, ajoute `-Language en` ou `-Language fr` au lancement :

1. Clic droit sur `GreaseweazleGUI.exe`, puis « Créer un raccourci » (sous Windows 11, il se trouve dans « Afficher d'autres options »).
2. Clic droit sur le raccourci créé, « Propriétés ».
3. Dans le champ « Cible », ajoute ` -Language en` après le chemin de l'exécutable, puis « OK ». Par exemple : `C:\greaseweazle-1.23\GreaseweazleGUI.exe -Language en`.
4. Lance l'application par ce raccourci.

## Exemple : premier lancement avec une V4.1 et un lecteur de PC

Montage : une carte Greaseweazle V4.1 sur un port USB, un lecteur 3,5" de PC au bout d'une nappe de PC avec torsade, alimenté par la carte. `gw.exe` et `GreaseweazleGUI.exe` sont dans `C:\greaseweazle-1.23\`.

**Au démarrage**, le bandeau affiche « ● gw.exe prêt » et « Lecteur : » vaut `A`, ce qui convient à ce montage. Le journal affiche :

```
Greaseweazle Studio v12.0
Répertoire  : C:\greaseweazle-1.23
gw.exe      : trouvé
Config      : aucune, valeurs par défaut
Extraction  : C:\Users\<ton nom>\AppData\Local\Temp\GreaseweazleGUI
Index       : C:\Users\<ton nom>\AppData\Local\GreaseweazleGUI
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `Greaseweazle Studio v12.0` | La version de l'application (la tienne peut être plus récente). |
| `Répertoire  : ...` | Le dossier de l'application, là où elle cherche `gw.exe`. |
| `gw.exe      : trouvé` | `gw.exe` est bien à côté. Sinon : `gw.exe      : ABSENT - place ce script dans le répertoire de gw.exe`. |
| `Config      : aucune, valeurs par défaut` | Premier lancement : aucun réglage enregistré. Les fois suivantes : `Config      : chargée depuis GreaseweazleGUI.json`. |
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

Les valeurs marquées `...` dépendent de ta carte et de ton PC.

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
| `<<< Terminé (code retour : 0, ...)` | Ligne de l'application : gw a fini. Le code retour 0 veut dire « sans erreur ». Suivent la durée en secondes et le nombre de lignes reçues de gw. |

La carte répond : l'installation est terminée. Deux variantes possibles :

- `Device:` suivi de `  Not found`, en rouge : la carte n'est pas trouvée. Le code retour vaut quand même 0 ; c'est la ligne `Not found` qui compte. Voir « Si ça ne marche pas ».
- `*** New firmware version ... is available`, suivi de `To perform an Update:` et de la marche à suivre : gw a vérifié en ligne qu'un firmware plus récent existe. Cette mise à jour n'est pas nécessaire pour commencer ; elle se fait dans l'onglet « Outils » (« Mode expert » coché), bouton « Mise à jour firmware ».

**Pour vérifier aussi le lecteur** : insère une disquette quelconque, coche « Mode expert », ouvre l'onglet « Outils » et clique sur « Mesurer la vitesse (rpm) ». Le lecteur tourne brièvement et le journal affiche

```
>>> gw rpm --drive=A
Rate: ... rpm ; Period: ... ms
<<< Terminé (code retour : 0, ...)
```

`--drive=A` est le réglage « Lecteur : » du bandeau. `Rate` est la vitesse de rotation mesurée, en tours par minute : un lecteur 3,5" tourne à 300 tours par minute, la valeur doit en être proche. `Period` est la durée d'un tour, en millisecondes. Si tu obtiens à la place une ligne `Command Failed:` qui contient `No Index`, le lecteur n'a vu passer aucun tour : pas de disquette, mauvais réglage « Lecteur : » ou lecteur non alimenté. Tu peux ensuite décocher « Mode expert ».

Pour la suite, la page [Premiers pas](Premiers-pas) déroule deux opérations complètes : écrire un jeu Amiga sur une disquette, puis sauvegarder une disquette dans un fichier.

## Si ça ne marche pas

| Ce qui se passe | Que faire |
|---|---|
| Le bandeau affiche « ● gw.exe introuvable » | `GreaseweazleGUI.exe` n'est pas dans le dossier de `gw.exe`. Déplace-le à côté de `gw.exe` et relance. |
| `Device:` puis `  Not found` au test de la carte | Essaie un autre câble USB (de données, pas seulement de charge) et un autre port USB, branché directement sur le PC. Vérifie que « COM : » est vide. Regarde si la carte apparaît dans le Gestionnaire de périphériques, rubrique « Ports (COM et LPT) ». |
| Le test affiche les lignes de la carte, puis `** FATAL ERROR:` | gw a voulu vérifier en ligne la dernière version du firmware, sans y parvenir (PC sans accès à Internet, par exemple). Si `Model:` et `Firmware:` sont affichés, la carte répond : tu peux continuer. |
| Windows ou l'antivirus empêche le lancement | Suis l'étape 5, ou utilise le script `GreaseweazleGUI.ps1` (voir « Détails techniques »). |
| L'interface est en anglais | La langue d'affichage de Windows n'est pas le français : force-la avec `-Language fr` (étape 8). |

Les autres cas, de la lecture à la restauration, sont rangés par situation dans la page [Dépannage](Dépannage).

## Détails techniques

### Prérequis logiciels

- Windows 10 ou 11.
- Windows PowerShell 5.1, inclus dans Windows, ou PowerShell 7 pour le script. L'exécutable, produit par PS2EXE, s'appuie sur Windows PowerShell 5.1.
- .NET Framework 4.x, inclus dans Windows : WinForms pour l'interface et compilation à la volée des helpers C# (voir plus bas).
- Greaseweazle host tools : `gw.exe`, extrait de l'archive Windows d'une [release Greaseweazle](https://github.com/keirf/greaseweazle/releases). Développé et testé avec la version 1.23 ; la liste des extensions d'images reconnues par l'application est alignée sur `gw write --help` de cette version.

### Recherche de `gw.exe`

`gw.exe` est cherché dans le répertoire du script ou de l'exécutable, jamais dans le répertoire courant, qui dépend du raccourci utilisé. Cela fonctionne aussi depuis un partage réseau (chemin UNC, `\\serveur\partage\...`) : un éventuel préfixe de fournisseur PowerShell (`Microsoft.PowerShell.Core\FileSystem::`) est retiré du chemin. S'il est absent, le bandeau affiche « ● gw.exe introuvable », le journal le signale au démarrage, et toute commande gw est refusée avec le message « gw.exe introuvable : ... Place ce script dans le même répertoire que gw.exe. ». gw est lancé directement, sans `cmd.exe` intermédiaire, avec le dossier de l'application comme répertoire de travail.

### Lancer le script plutôt que l'exécutable

Copie `GreaseweazleGUI.ps1`, depuis une release ou depuis `src/` du dépôt, dans le dossier de `gw.exe`, puis lance-le depuis ce dossier :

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

L'exécutable est produit par PS2EXE, qui embarque le script dans un hôte .NET. Ce type de binaire déclenche fréquemment SmartScreen et des faux positifs antivirus. L'exécutable de la dernière release est signé avec le certificat auto-signé du projet, `CN=Greaseweazle Studio`, et non par une autorité reconnue : la signature atteste que le fichier n'a pas été modifié depuis sa signature, mais elle n'est pas reconnue sur un poste tiers, ne prouve pas l'auteur (n'importe qui peut créer un certificat auto-signé au même nom), et SmartScreen avertit quand même. Des releases plus anciennes peuvent contenir un exécutable non signé. Sur un poste d'entreprise géré, déclarer ce certificat de confiance contournerait la politique de sécurité du poste : ne le fais pas sans l'accord de son administrateur. En cas de doute, utilise le script `.ps1`, lisible et fonctionnellement identique. La compilation et la signature sont décrites dans [Compilation et publication](Compilation-et-publication).
