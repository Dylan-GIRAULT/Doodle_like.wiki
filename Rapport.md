# Rapport Projet PHP CIv3
## Membres
* Dylan Girault
* Guillaume Toutain

## Lien du site de démonstration
[Site de démonstration](https://dwarves.iut-fbleau.fr/~toutain/wim/projet/)

## Temps de travail

| Dylan | Guillaume |
| -------- | -------- |
| ~48h | ~25h |

## Répartition des taches

| Dylan | Guillaume |
| -------- | -------- |
| Models | Views |
| Controlleurs | Conception |

## Conception

Les schémas de conception peuvent etre visionnées [ici](https://dwarves.iut-fbleau.fr/git/toutain/Projet_Wims_PHP_CI/wiki/Base+de+donn%25C3%25A9es)

## Particularitées de l'application

### Fonctionalitées optionelles

* 3 types de réponses : `Disponible` / `Si besoin` / `Non Disponible`
* Affichage de la proposition avec le plus de réponses `Disponible`
* Le créateur du sondage peut répondre ou non au sondage lors de sa création

### Url rewriting

L'url n'affiche pas le `index.php` de CI, grâce au moteur apache, et son `url rewriting engine`, l'url est réecrite pour se passer du index.php, et pour certaines routes de prendre le paramètre directement apres le dernier /