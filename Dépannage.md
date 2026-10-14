# Dépannage

| Symptôme | Cause et solution |
|---|---|
| « gw.exe introuvable » au démarrage | L'exécutable ou le script n'est pas dans le répertoire de `gw.exe`. Le copier à côté de `gw.exe`. |
| `Command Failed: WriteProtected`, puis « opération incomplète » | La disquette est protégée en écriture. gw s'arrête avec le code 0 après la première piste. Déverrouiller la disquette et relancer. |
| Seule la piste 0 semble écrite | Même cause : disquette protégée en écriture. |
| « Opération incomplète » sans autre message | gw s'est arrêté avec le code 0 sans imprimer son bilan. Vérifier le lecteur, le câble USB et l'alimentation, puis relancer. |
| « Contrôle de toutes les pistes non applicable » | Format haute densité, GCR, secteurs durs ou lecteur 8 pouces. L'analyse de flux est calibrée pour le MFM double densité : l'écriture se fait sans contrôle. |
| « Plus de la moitié des pistes sont faibles » | Format non MFM, disquette inadaptée ou lecteur en défaut. Aucune réécriture automatique n'est lancée. Tester une autre disquette, puis le lecteur dans l'onglet Qualité et alignement. |
| Pistes encore faibles après toutes les passes | Support fatigué. Réécrire sur une autre disquette. Une protection à bits faibles reste aussi signalée faible. |
| Calibration : « aucune mesure exploitable » | Cylindres de test illisibles : utiliser une disquette double face en bon état. En calibration par tête, si le journal indique pour la tête 1 que « le décalage ne varie pas avec la précompensation écrite », l'image est d'un format simple face (IMG, ST...) et gw n'a pas écrit cette face : calibrer avec une image double face de la même famille, ou décocher « Écriture lente » pour une calibration commune. |
| Calibration impossible sur un SCP | gw n'applique pas la précompensation aux flux. Calibrer avec une image à bits ou secteurs : ADF, IPF, HFE, IMG. |
| Écriture lente refusée : « ni la tête 0 ni la tête 1 » | Le champ Pistes contient un `h=` sans tête 0 ni 1. Le corriger ou le vider. |
| Écriture lente refusée : « nombre de faces de l'image inconnu » | Image IMG, ST, D64... avec « Effacer les pistes vides » coché. Indiquer `h=0-1` (double face) ou `h=0` (simple face) dans Pistes, ou décocher l'option. |
| Écriture lente : les profils par tête ne sont plus appliqués | Une calibration commune plus récente existe pour la famille : elle prime. Recalibrer en écriture lente pour retrouver des profils par tête. |
| SmartScreen ou antivirus bloque l'exécutable | Faux positif fréquent sur les exécutables PS2EXE. Utiliser le script `.ps1`, identique. |
| Le bouton « Écrire la disquette » n'est pas visible | Fenêtre trop basse : l'onglet Écriture défile, ou agrandir la fenêtre ou masquer le journal. |
