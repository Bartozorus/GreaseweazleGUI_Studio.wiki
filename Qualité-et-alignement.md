# Qualité et alignement

L'onglet mesure la qualité de lecture d'une disquette, de préférence une disquette pressée en bon état, pour évaluer un lecteur et régler son alignement. Chaque cycle lit en flux les cylindres choisis, puis analyse chaque piste.

## Réglages

- **Mesure** : préréglage des cylindres, Rapide (cylindres 0, 20, 40, 60 et 79), Standard (0 à 70 par pas de 10) ou Complet (0 à 79). Le champ **Cylindres** accepte aussi une liste libre de cylindres de 0 à 83, séparés par des virgules ; une saisie dans ce champ fait passer le préréglage à Personnalisé.
- **Tête** : 0, 1 ou les deux.
- **Tours** lus par piste.
- **Continu** : relance un cycle après une pause, pour suivre l'effet d'un réglage en direct.
- **Fixer comme référence** : mémorise la mesure courante. Les mesures suivantes affichent leur écart à cette référence.
- **Mode réglage du lecteur (guide)** : accompagne le réglage de la position de la tête, cran par cran.

## Mesures par piste

| Mesure | Signification |
|---|---|
| Cellule | Durée de cellule mesurée, en ns |
| Jitter | Dispersion des intervalles de deux cellules, en ns |
| Asymétrie | Écart des intervalles de trois et quatre cellules à leur valeur théorique |
| Erreurs | Intervalles hors classe, qui ne valent ni 2, 3 ou 4 cellules MFM ni un marqueur de 5 cellules, en moyenne par tour |
| Trous | Absences de signal anormalement longues |
| Stabilité | Écart entre les tours lus |

Chaque piste reçoit un état, SAIN, À SURVEILLER ou CRITIQUE, selon ses erreurs, ses trous, sa stabilité et son jitter. Une piste dont le flux est inexploitable est marquée ILLISIBLE. Deux bandeaux résument la mesure. Le premier, en gros caractères, donne l'état du support : SUPPORT SAIN, SUPPORT À SURVEILLER ou SUPPORT CRITIQUE ; une seule piste critique ou illisible suffit à le rendre CRITIQUE. Le second donne la qualité de lecture, EXCELLENT, BON, MOYEN ou MAUVAIS, d'après le score moyen des seules pistes lisibles : plus ce score est bas, meilleure est la lecture. Il dépend du contenu et ne se compare que sur une même image, par exemple entre deux lecteurs ou deux réglages.

Le contrôle après écriture utilise exactement les mêmes critères et affiche son résultat dans cet onglet. Voir [Contrôle après écriture](Contrôle-après-écriture).
