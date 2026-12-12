# Compilation et publication

Cette page s'adresse aux développeurs : elle décrit l'organisation de la source, les tests, la compilation de l'exécutable, sa signature et la publication d'une version.

## La source : modules et assemblage

Depuis la version 12.8, la source est découpée en modules, les fichiers `src/modules/NNN-nom.ps1`, exécutés dans l'ordre de leur numéro. La version 12.14 en compte 65 :

- **000 à 040, amorce** : en-tête et version (`000-entete.ps1`), textes anglais (`010-i18n.ps1` à `019-i18n-1211.ps1`, regroupés par domaine et par version ; les textes récents sont surtout dans `011-i18n-1212.ps1` et `015-i18n-qualite-index.ps1`), assemblies et chemins (`020-amorce.ps1`), blocs C# (`030-csharp.ps1`), état initial, table des réglages et des formats (`040-etat-formats.ps1`) ;
- **100 à 300, fonctions** (`NNN-fn-domaine.ps1`) : uniquement des définitions de fonction, regroupées par domaine ;
- **500 à 600, déroulé** : fenêtre, pages et onglets (`5NN-ui-…`), état des domaines (`5NN-etat-…`), minuteur et démarrage (`600-minuteur-demarrage.ps1`).

`tools/Assemble-Source.ps1` les concatène tels quels dans `src/GreaseweazleGUI.ps1`, avec une seule marque d'ordre des octets (BOM) en tête. Ce fichier assemblé est celui que compile PS2EXE, que publie chaque release et que l'on lance avec `powershell -File`. Il est généré : **ne le modifiez jamais à la main**. Modifiez le module, puis réassemblez :

```powershell
pwsh -NoProfile -File tools\Assemble-Source.ps1
pwsh -NoProfile -File tools\Assemble-Source.ps1 -Check
```

L'assembleur contrôle chaque module avant d'écrire quoi que ce soit : nom, UTF-8 avec BOM, fins de ligne CRLF, analyse sans erreur, et, pour un module `fn`, rien d'autre que des définitions de fonction. Il refuse d'écraser un fichier assemblé modifié à la main depuis le dernier assemblage, et nomme la première ligne différente. `-Check` n'écrit rien et échoue si le fichier assemblé est absent, périmé ou modifié à la main.

`src/GreaseweazleGUI.map.json` garde le SHA-256 du fichier assemblé et les lignes de chaque module. Les erreurs de PowerShell et de PS2EXE citent les lignes du fichier assemblé : `tools/Resolve-ModuleLine.ps1 -Line <N>` donne le module et sa ligne. Le détail, avec la liste des modules et la place du nouveau code, est dans `src/modules/README.md` du dépôt.

L'application vise Windows PowerShell 5.1 : pas d'opérateurs propres à PowerShell 7 (`??`, `?.`, ternaire, `&&`), et du C# 5 dans les blocs C#. Chaque texte de l'interface passe par la fonction `T` avec sa clé française et reçoit sa traduction anglaise dans un module `01N-i18n`.

## Tester

Le dossier `tests/` contient les contrôles de la source et les tests logiques hors ligne. Ils ne demandent ni Greaseweazle, ni `gw.exe`, ni lecteur, et n'ouvrent aucune fenêtre :

```powershell
pwsh -NoProfile -File tests\Run-Tests.ps1
```

Le lanceur enchaîne, un processus par étape :

1. `tools\Assemble-Source.ps1 -Check` : le fichier assemblé correspond aux modules ;
2. `tests\check-source.ps1` : encodage, analyse syntaxique, constructions propres à PowerShell 7, blocs C#, textes sans traduction anglaise ;
3. chaque `tests\logic-*.ps1`, par ordre de nom : ces tests chargent les fonctions réelles des modules et simulent le reste (gw, fenêtres, configuration).

Une étape réussit si son code de sortie est 0 et, pour un test, si sa dernière ligne « === bilan … : N conformes sur M » compte autant de cas conformes que de cas. Les sorties vont dans `tests\out\`, ignoré par git. Options du lanceur :

| Option | Effet |
|---|---|
| `-Filter 'calib-*'` | Ne lance que les tests dont le nom, sans le préfixe `logic-`, correspond. |
| `-NoChecks` | Tests seuls, sans les étapes 1 et 2. |
| `-Wiki <dossier>` | Copie locale de ce wiki : active les cas qui vérifient des passages de ses pages (sautés sans elle). |
| `-Ci` | Lancé par la CI : active les cas réservés au runner, dont la compilation de tous les blocs C#. |

Le workflow [tests.yml](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/.github/workflows/tests.yml) lance ce même lanceur, avec `-Ci`, sous Windows PowerShell 5.1, l'édition que vise l'application, à chaque push sur `main` ou sur une branche `release-*`, à chaque pull request et à la demande. Il ne publie rien et n'utilise aucun secret ; ses sorties sont jointes à chaque exécution. La release ne l'attend pas : avant de publier, vérifiez à la main, dans l'onglet Actions du dépôt, qu'il est vert sur le commit à publier.

Les tests couvrent les calculs et les décisions de l'application : calibration, lecteur cible, restauration, qualité, assistant d'alignement, textes de l'interface. Ils ne couvrent ni le matériel ni l'affichage, qui relèvent d'essais sur un lecteur réel. `tests/README.md` décrit les paramètres du lanceur, les contrôles de la source et la façon d'écrire un test.

## Compiler l'exécutable

Prérequis : Windows PowerShell 5.1 et le module [PS2EXE](https://www.powershellgallery.com/packages/ps2exe).

```powershell
Install-Module -Name ps2exe -Scope CurrentUser
```

```powershell
powershell -ExecutionPolicy Bypass -File .\Build-Exe.ps1
```

`Build-Exe.ps1` enchaîne quatre opérations :

1. Il assemble les modules avec `tools/Assemble-Source.ps1`. Une erreur d'assemblage arrête la construction. Si l'assemblage modifie `src/GreaseweazleGUI.ps1`, la construction s'arrête aussi : ce fichier n'est pas celui qui a été contrôlé. Contrôlez-le et testez-le, puis relancez `Build-Exe.ps1`.
2. Il lit la version dans `src/GreaseweazleGUI.ps1` (`$script:Version`) et supprime l'exe précédent.
3. Il compile avec l'icône `src/GreaseweazleGUI.ico` et écrit `dist/GreaseweazleGUI.exe`.
4. Il signe l'exécutable.

Lancé depuis PowerShell 7, il se relance de lui-même sous Windows PowerShell 5.1, qu'exige PS2EXE. Si PS2EXE ne produit rien, le script échoue au lieu de réutiliser un ancien exe. Le dossier `dist/` est ignoré par git.

## Signature

Règle du projet : tout exécutable livré est signé.

- **Certificat.** `Build-Exe.ps1` signe avec le certificat de signature de code `CN=Greaseweazle Studio` du magasin utilisateur `My`, et réutilise celui qui est encore valide. S'il n'en trouve pas, il le crée auto-signé, valable 5 ans, et le déclare de confiance dans les magasins utilisateur `Root` et `TrustedPublisher`, sans droits administrateur.
- **Horodatage.** La signature est horodatée chez DigiCert.
- **Sans signature.** `-Sign:$false` est le seul moyen de compiler sans signer.

Un certificat auto-signé n'est reconnu que sur les machines qui lui font confiance. Sur un poste d'entreprise géré, déclarer de confiance un certificat auto-signé contourne la politique de sécurité : compilez-y avec `-Sign:$false`, ou faites signer l'exécutable avec le certificat interne.

## Publier une version

1. Dans `src/modules/000-entete.ps1`, mettez à jour `$script:Version` et `$script:VersionLabel`, la version montrée dans le titre de la fenêtre, le journal et les rapports : la même que `$script:Version` pour une version publiée, suivie de « rcN » pour une préversion. Réassemblez, puis mettez à jour le CHANGELOG. Le commit contient les modules modifiés, `src/GreaseweazleGUI.ps1` et `src/GreaseweazleGUI.map.json` : un fichier assemblé périmé fait échouer le workflow de release, qui appelle `Build-Exe.ps1`.
2. Faites le commit et poussez-le. Vérifiez que le workflow « Tests » est vert sur ce commit.
3. Posez le tag `vX.Y`, ou `vX.Y.Z` pour une version corrective comme `v12.8.2`, puis poussez-le. Un tag `vX.Y-rcN`, ou `vX.Y-rcN.M`, publie une préversion.
4. Le workflow [release.yml](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/.github/workflows/release.yml) vérifie que le tag correspond à `$script:Version` et compile sur un runner Windows. Il crée ensuite la release, avec pour notes la section du CHANGELOG, et y attache `GreaseweazleGUI.exe` et `GreaseweazleGUI.ps1`.

Une préversion est marquée « Pre-release », jamais « Latest » : sa version de script est `X.Y`, et ses notes, celles de la section `X.Y` du CHANGELOG, commencent par un avertissement. Des notes de plus de 120 000 caractères voient leur section « Pour les développeurs » remplacée par un renvoi au CHANGELOG du dépôt ; encore trop longues, le workflow échoue plutôt que de les couper.

Le workflow signe l'exécutable si les secrets `CODESIGN_PFX_BASE64` et `CODESIGN_PFX_PASSWORD` existent dans le dépôt. Avec le certificat auto-signé du projet, il accepte l'état `UnknownError` : l'exe est signé, mais le runner ne reconnaît pas la chaîne. Sans ces secrets, il publie l'exécutable non signé et l'indique dans son journal. Dans ce cas, remplacez celui de la release par l'exécutable signé localement par `Build-Exe.ps1`, depuis le même commit :

```powershell
gh release upload vX.Y .\dist\GreaseweazleGUI.exe --clobber
```

Le README du dépôt détaille la création des deux secrets à partir du certificat.

Un lancement manuel du workflow (workflow_dispatch) régénère les notes d'une release existante depuis le CHANGELOG, sans toucher aux fichiers attachés. Il vise le tag saisi dans le formulaire, sinon le dernier tag de la branche, qui peut être un tag de préversion : saisissez le tag voulu. Sans aucun tag, il fait une simple compilation de test, dont l'exe est attaché au workflow comme artefact.
