# ADR-02 : <Décisions sur les règles de validation>


- **Date** : 10/12/2026
- **Statut** : Accepté 
- **Auteurs** : Abdennour/Lola
- **Liens** : US-02, US-03, US-04 - tests test_moteur_regles.py


## Contexte

Définition des conditions pour valider une estimation ou demander un nouveau vote, ainsi que pour les carte spéciales

## Options envisagées

1. **Strict** : Etre sûr que tout le monde est d'accord / Peux prendre plusieurs tour pour une seul étape
2. **Médiane** : Jeu plus rapide / Certains vote ne seront donc pas pris en compte

## Décision

Nous avons séléctionné les 2, et avons donné le choix pour séléctionné le méthode voulu

## Conséquences

- Positives : Les 2 règles fonctionnes et remplissent les attentes des joueurs
- **Négatives** les 2 règles ont chacune un défaut (trop long/imprécis)
- Ce qui nous ferait revenir sur cette décision : partie trop longue, ou résultat incohérent
