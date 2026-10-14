# Autres onglets

## Bibliothèque

Arborescence des images disque d'un dossier racine. Les archives ZIP sont parcourues à la volée, sans extraction préalable.

- **Index.** Un index persistant de la racine est construit en arrière-plan, avec un bouton de réindexation, et la recherche se fait au fil de la frappe.
- **Filtre.** « Images seulement » masque les fichiers qui ne sont pas des images disque, à l'exception des archives ZIP. Celles-ci restent affichées et, une fois dépliées, ne listent que les images qu'elles contiennent, ou « (aucune image) ».
- **Documents associés.** Les fichiers txt, pdf, jpg, png, gif, nfo et md s'ouvrent dans l'application par défaut.
- **Écriture rapide** et **Écriture lente.** Écrivent l'image sélectionnée avec les paramètres adaptés, après une calibration automatique si elle manque pour la famille de l'image. Une image secteur brute (IMG, ST...) exige d'abord un format choisi dans l'onglet Écriture. Voir [Écriture lente](Écriture-lente).

## Lecture / Dump

Options de `gw read` :
- fichier de sortie et format ;
- nombre de tours par piste, 5 recommandés pour un archivage en flux SCP ;
- retries et pistes ;
- flux brut, flippy (`--reverse`), densel et diskdefs.

## Conversion

Options de `gw convert` : fichier d'entrée, fichier de sortie, format et pistes.

## Comparaison

Compare le contenu physique d'une disquette à une image de référence. La référence est convertie par gw dans le format de décodage choisi. La disquette est lue dans ce même format, puis les deux fichiers sont comparés octet par octet, secteur par secteur.

Seules les pistes décodables dans ce format sont comparées : les pistes de protection d'un IPF, non AmigaDOS, n'apparaissent pas. Un flux brut SCP n'est jamais identique d'une lecture à l'autre, il n'existe donc pas de comparaison bit à bit au niveau du flux.

## Outils

Info périphérique, mesure de vitesse (`rpm`), bande passante USB, reset, mise à jour du firmware (`update`), ainsi que `erase`, `clean`, `seek` et `pin`.

## Délais

Réglage des délais du Greaseweazle avec `gw delays` : select, step, settle, motor, watchdog, pre-write, post-write et index mask. Chaque délai n'est transmis que si sa case est cochée.

## Commande libre

N'importe quelle ligne de commande `gw`, avec une aide par action.
