# Black Jack

Bonjour et bienvenue !

Ce document a pour but de vous préparer à l'exercice technique que nous réaliserons ensemble.
Il s'agit d'une session de pair programming d'environ une heure. L'objectif n'est pas de vous piéger,
mais de simuler une situation de travail collaborative pour évaluer votre manière de réfléchir, de communiquer et de coder en Python.

N'hésitez pas à poser des questions pendant l'exercice, comme vous le feriez avec un collègue.

## Que faire si j'ai oublié la syntaxe ?
Pour information, tu as le droit d'utiliser tous les outils que tu veux : Javadoc, Documentation en ligne, StackOverflow, Google... fais en bon usage.

## Prérequis
Python 3.11+

## But de l'exercice

Dans ce pair programming, nous allons implémenter les règles du Black Jack. 

### Règles du jeu

Pour nous concentrer sur la logique,  nous ne gérerons ni les mises, ni l'argent, ni les actions complexes comme "splitter" ou "l'assurance".

**La condition de victoire** : Obtenir un score plus proche de 21 que celui du croupier, sans jamais dépasser 21.

#### Valeur des cartes :

- Les cartes de 2 à 10 valent leur valeur nominale. 
- Les têtes (Valet, Dame, Roi) valent 10.
- L'As vaut 1 ou 11, la valeur la plus avantageuse pour la main sera choisie automatiquement.

#### Déroulement :

1. Le joueur et le croupier reçoivent deux cartes. Une seule carte du croupier est visible.

2. Le joueur joue en premier. Il peut "tirer" (hit) pour recevoir une carte supplémentaire ou "rester" (stand) pour terminer son tour.

3. Si le joueur dépasse 21, il "saute" (bust) et perd immédiatement.

**Règle du croupier** : Une fois que le joueur a terminé son tour, le croupier révèle sa carte cachée et tire des cartes jusqu'à ce que son score total soit de 17 ou plus.
