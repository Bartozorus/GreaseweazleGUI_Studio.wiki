# Écriture lente

La case « Écriture lente » de l'onglet Écriture sépare l'écriture par tête : toutes les pistes de la tête 0 d'abord, puis toutes celles de la tête 1, en deux commandes `gw write` successives. gw n'appliquant `--precomp` que par cylindre, c'est le seul moyen de donner à chaque tête sa propre précompensation. L'écriture est plus longue, car le disque est balayé deux fois.

## Utilisation

1. Cocher « Écriture lente ». Le champ de précompensation devient « Précomp. tête 0 », et un second champ, « Précomp. tête 1 », s'active.
2. En profil Auto, les deux champs reçoivent les courbes calibrées par tête pour la famille de l'image si elles existent, sinon le profil commun.
3. Cliquer « Écrire la disquette ». Le journal annonce les deux commandes et la précompensation de chaque tête.

Exemple de commandes envoyées :

```
gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=58:1=59:... --tracks=h=0 "jeu.adf"
gw write --drive=A --pre-erase --erase-empty --retries=10 --format=amiga.amigados --precomp 0=66:2=67:... --tracks=h=1 "jeu.adf"
```

## Règles

- Un champ de précompensation vide écrit la tête correspondante sans `--precomp`. La case placée devant le premier champ s'intitule « Précomp. tête 0 » en écriture lente, mais elle vaut pour les deux têtes : décochée, aucune tête ne reçoit `--precomp`. Pour retirer la précompensation d'une seule tête, vider son champ en profil Manuel, pour qu'il ne soit pas rempli de nouveau.
- Le champ « Pistes » est respecté : `c=0-9:h=1` n'écrit que la tête 1. Les éléments `step`, `h0.off`, `h1.off` et `hswap` sont conservés. Un champ qui ne retient ni la tête 0 ni la tête 1, comme `h=2`, est refusé.
- Avec `hswap`, la tête logique 0 est écrite par la tête physique 1. Chaque tête logique reçoit donc le profil de la tête physique qui l'écrit.
- Sans `c=` dans le champ Pistes, gw garde ses cylindres par défaut, comme pour une écriture normale.
- Sans `h=` dans le champ Pistes, les têtes écrites sont celles de l'image quand elle les déclare : IPF, HFE et ADF. Une image à une seule face n'écrit que la tête 0. Pour les autres images (IMG, ST, D64...), le nombre de faces dépend du format : si « Effacer les pistes vides » est coché, l'écriture est refusée tant que `h=0-1` ou `h=0` n'est pas indiqué. Sinon gw effacerait toute la tête 1 d'un format simple face, par exemple la face B d'une disquette flippy.
- Si la commande de la tête 0 échoue ou reste incomplète, par exemple sur une disquette protégée en écriture, celle de la tête 1 n'est pas lancée.
- Avec « Contrôler toutes les pistes », le contrôle relit les pistes écrites par les deux commandes. Les réécritures de pistes faibles se font aussi tête par tête, chacune avec sa précompensation. Voir [Contrôle après écriture](Contrôle-après-écriture).

## Calibration par tête

Lancée avec « Écriture lente » cochée, la calibration mesure chaque tête séparément :

- Les trois passes de mesure restent communes, la même valeur étant écrite sur les deux faces, mais le décalage de pic est analysé face par face. Chaque tête obtient sa droite par cylindre, sa courbe et son incertitude.
- La passe de vérification écrit la tête 0 puis la tête 1, chacune avec son profil. Chaque courbe est corrigée d'après sa propre mesure. Une nouvelle passe revérifie les deux têtes si l'une a changé.
- Les deux courbes sont enregistrées pour la famille de l'image, sans toucher au profil commun. Le profil Auto les applique en écriture lente, tant qu'aucune calibration commune plus récente n'a été faite. Après un changement de lecteur suivi d'une calibration commune, l'écriture lente reprend le profil commun pour les deux têtes, et le libellé du profil l'indique.
- Une tête illisible, ou une tête que gw n'a pas écrite, avec une image ou un format simple face, interrompt la calibration sans rien enregistrer. Une image qui ne déclare qu'une face est refusée dès le départ.

Quand « Écriture lente » est cochée et que les courbes par tête de la famille sont à jour, le bouton « Courbe » affiche les deux courbes, tête 0 en bleu et tête 1 en orange, avec le tableau des valeurs de chacune. Sinon, il affiche la courbe commune, s'il en existe une.

![Courbe par tête, données de simulation](images/courbe-par-tete.png)

*Exemple issu d'une calibration simulée : têtes identiques sauf un écart local de 10 ns sur la tête 0 au cylindre 40, en test standard.*
