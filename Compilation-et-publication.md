# Compilation et publication

Cette page s'adresse aux développeurs : elle décrit l'organisation de la source, la compilation de l'exécutable, sa signature et la publication d'une version.

## La source : modules et assemblage

Depuis la version 12.8, la source est découpée en modules, les fichiers `src/modules/NNN-nom.ps1`, exécutés dans l'ordre de leur numéro. La version 12.8.2 en compte 50 :

- **000 à 040, amorce** : en-tête et version (`000-entete.ps1`), textes anglais (`010-i18n.ps1`, complété par `012` à `015` pour les textes des versions 12.8.1 et 12.8.2), blocs C#, état initial, table des réglages et des formats ;
- **100 à 300, fonctions** (`NNN-fn-domaine.ps1`) : uniquement des définitions de fonction, regroupées par domaine ;
- **500 à 600, déroulé** : fenêtre, onglets, état des domaines, minuteur, démarrage.

`tools/Assemble-Source.ps1` les concatène tels quels dans `src/GreaseweazleGUI.ps1`, avec une seule marque d'ordre des octets (BOM) en tête. Ce fichier assemblé est celui que compile PS2EXE, que publie chaque release et que l'on lance avec `powershell -File`. Il est généré : **ne le modifiez jamais à la main**. Modifiez le module, puis réassemblez :

```powershell
pwsh -NoProfile -File tools\Assemble-Source.ps1
pwsh -NoProfile -File tools\Assemble-Source.ps1 -Check
```

L'assembleur contrôle chaque module avant d'écrire quoi que ce soit : nom, UTF-8 avec BOM, fins de ligne CRLF, analyse sans erreur, et, pour un module `fn`, rien d'autre que des définitions de fonction. Il refuse d'écraser un fichier assemblé modifié à la main depuis le dernier assemblage, et nomme la première ligne différente. `-Check` n'écrit rien et échoue si le fichier assemblé est absent, périmé ou modifié à la main.

`src/GreaseweazleGUI.map.json` garde le SHA-256 du fichier assemblé et les lignes de chaque module. Les erreurs de PowerShell et de PS2EXE citent les lignes du fichier assemblé : `tools/Resolve-ModuleLine.ps1 -Line <N>` donne le module et sa ligne. Le détail, avec la liste des modules et la place du nouveau code, est dans `src/modules/README.md` du dépôt.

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

Lancé depuis PowerShell 7, il se relance de lui-même sous Windows PowerShell 5.1, qu'exige PS2EXE. Si PS2EXE ne produit rien, le script échoue au lieu de réutiliser un ancien exe.

## Signature

Règle du projet : tout exécutable livré est signé.

- **Certificat.** `Build-Exe.ps1` signe avec le certificat de signature de code `CN=Greaseweazle Studio` du magasin utilisateur `My`, et réutilise celui qui est encore valide. S'il n'en trouve pas, il le crée auto-signé, valable 5 ans, et le déclare de confiance dans les magasins utilisateur `Root` et `TrustedPublisher`, sans droits administrateur.
- **Horodatage.** La signature est horodatée chez DigiCert.
- **Sans signature.** `-Sign:$false` est le seul moyen de compiler sans signer.

Un certificat auto-signé n'est reconnu que sur les machines qui lui font confiance. Sur un poste d'entreprise géré, déclarer de confiance un certificat auto-signé contourne la politique de sécurité : compilez-y avec `-Sign:$false`, ou faites signer l'exécutable avec le certificat interne.

## Publier une version

1. Mettez à jour `$script:Version` dans `src/modules/000-entete.ps1`, réassemblez, puis mettez à jour le CHANGELOG. Le commit contient les modules modifiés, `src/GreaseweazleGUI.ps1` et `src/GreaseweazleGUI.map.json` : un fichier assemblé périmé fait échouer le workflow de release, qui appelle `Build-Exe.ps1`.
2. Faites le commit, posez le tag `vX.Y`, ou `vX.Y.Z` pour une version corrective comme `v12.8.2`, puis poussez le commit et le tag.
3. Le workflow [release.yml](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/.github/workflows/release.yml) vérifie que le tag correspond à `$script:Version` et compile sur un runner Windows. Il crée ensuite la release, avec pour notes la section du CHANGELOG, et y attache `GreaseweazleGUI.exe` et `GreaseweazleGUI.ps1`.

Le workflow signe l'exécutable si les secrets `CODESIGN_PFX_BASE64` et `CODESIGN_PFX_PASSWORD` existent dans le dépôt. Avec le certificat auto-signé du projet, il accepte l'état `UnknownError` : l'exe est signé, mais le runner ne reconnaît pas la chaîne. Sans ces secrets, il publie l'exécutable non signé et l'indique dans son journal. Dans ce cas, remplacez celui de la release par l'exécutable signé localement par `Build-Exe.ps1` :

```powershell
gh release upload vX.Y .\dist\GreaseweazleGUI.exe --clobber
```

Le README du dépôt détaille la création des deux secrets à partir du certificat.

Un lancement manuel du workflow (workflow_dispatch) régénère les notes d'une release existante depuis le CHANGELOG, sans toucher aux fichiers attachés. Il vise le tag saisi dans le formulaire, sinon le dernier tag de la branche. Sans aucun tag, il fait une simple compilation de test, dont l'exe est attaché au workflow comme artefact.
