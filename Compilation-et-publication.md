# Compilation et publication

Cette page s'adresse aux développeurs : elle décrit la compilation de l'exécutable, sa signature et la publication d'une version.

## Compiler l'exécutable

Prérequis : Windows PowerShell 5.1 et le module [PS2EXE](https://www.powershellgallery.com/packages/ps2exe).

```powershell
Install-Module -Name ps2exe -Scope CurrentUser
```

```powershell
powershell -ExecutionPolicy Bypass -File .\Build-Exe.ps1
```

`Build-Exe.ps1` enchaîne trois opérations :

1. Il lit la version dans `src/GreaseweazleGUI.ps1` (`$script:Version`) et supprime l'exe précédent.
2. Il compile avec l'icône `src/GreaseweazleGUI.ico` et écrit `dist/GreaseweazleGUI.exe`.
3. Il signe l'exécutable.

Lancé depuis PowerShell 7, il se relance de lui-même sous Windows PowerShell 5.1, qu'exige PS2EXE. Si PS2EXE ne produit rien, le script échoue au lieu de réutiliser un ancien exe.

## Signature

Règle du projet : tout exécutable livré est signé.

- **Certificat.** `Build-Exe.ps1` signe avec le certificat de signature de code `CN=Greaseweazle Studio` du magasin utilisateur `My`, et réutilise celui qui est encore valide. S'il n'en trouve pas, il le crée auto-signé, valable 5 ans, et le déclare de confiance dans les magasins utilisateur `Root` et `TrustedPublisher`, sans droits administrateur.
- **Horodatage.** La signature est horodatée chez DigiCert.
- **Sans signature.** `-Sign:$false` est le seul moyen de compiler sans signer.

Un certificat auto-signé n'est reconnu que sur les machines qui lui font confiance. Sur un poste d'entreprise géré, déclarer de confiance un certificat auto-signé contourne la politique de sécurité : compilez-y avec `-Sign:$false`, ou faites signer l'exécutable avec le certificat interne.

## Publier une version

1. Mettez à jour `$script:Version` dans `src/GreaseweazleGUI.ps1` et le CHANGELOG.
2. Faites le commit, posez le tag `vX.Y`, puis poussez le commit et le tag.
3. Le workflow [release.yml](https://github.com/Bartozorus/GreaseweazleGUI_Studio/blob/main/.github/workflows/release.yml) vérifie que le tag correspond à `$script:Version` et compile sur un runner Windows. Il crée ensuite la release, avec pour notes la section du CHANGELOG, et y attache `GreaseweazleGUI.exe` et `GreaseweazleGUI.ps1`.

Le workflow signe l'exécutable si les secrets `CODESIGN_PFX_BASE64` et `CODESIGN_PFX_PASSWORD` existent dans le dépôt. Avec le certificat auto-signé du projet, il accepte l'état `UnknownError` : l'exe est signé, mais le runner ne reconnaît pas la chaîne. Sans ces secrets, il publie l'exécutable non signé et l'indique dans son journal. Dans ce cas, remplacez celui de la release par l'exécutable signé localement par `Build-Exe.ps1` :

```powershell
gh release upload vX.Y .\dist\GreaseweazleGUI.exe --clobber
```

Le README du dépôt détaille la création des deux secrets à partir du certificat.

Un lancement manuel du workflow (workflow_dispatch) régénère les notes d'une release existante depuis le CHANGELOG, sans toucher aux fichiers attachés. Il vise le tag saisi dans le formulaire, sinon le dernier tag de la branche. Sans aucun tag, il fait une simple compilation de test, dont l'exe est attaché au workflow comme artefact.
