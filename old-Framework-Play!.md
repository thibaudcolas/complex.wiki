# Play! : framework de développement web moderne #

[Play!](http://www.playframework.org/) est un framework pour le développement web. Nous avons choisi d'utiliser Play! pour accélérer la construction de notre application, en partant sur des bases solides avec une [architecture d'application web](http://www.playframework.org/documentation/2.0.4/Anatomy) générique, un [moteur de templates](http://www.playframework.org/documentation/2.0.4/JavaTemplates) basé sur Scala, une gestion avancée du [routage des requêtes](http://www.playframework.org/documentation/2.0.4/JavaActions), et enfin la possibilité de travailler avec [n'importe quel IDE](http://www.playframework.org/documentation/2.0.4/IDE) ou encore [via la console](http://www.playframework.org/documentation/2.0.4/PlayConsole).

## Installation ##

Pour installer Play, il suffit de télécharger la [dernière version du framework](http://www.playframework.org/download), puis de créer la variable d'environnement `PLAY_HOME`et d'y assigner le chemin vers Play! avant de l'ajouter au PATH.

```bash
export PLAY_HOME=/Users/Will/.play
export PATH=$PATH:$PLAY_HOME
```

Voilà !

## Création / import d'une application Play ##

### Création ex-nihilo ###

Tout d'abord, pour [créer une application](http://www.playframework.org/documentation/2.0.4/NewApplication) à partir de rien, on utilise la commande `play new NOM_PROJET`. Cette commande va créer un nouveau dossier contenant les bases d'un projet Play! Scala ou Java.

### Import du projet existant ###

On utilise tout d'abord `git clone https://github.com/masalthunlass/complex.git` pour récupérer les sources du projet. Une fois toute la hiérarchie du code téléchargée, tout est fin prêt pour être lancé.

Il faut ensuite aller dans le dossier du projet `cd NOM_PROJET` puis de nouveau lancer `play` pour accéder à la console Play!, qui va servir à gérer notre processus de développement.

### Utilisation d'Eclipse et autres IDE ###

Play! permet de développer sans utiliser d'autre outil que le terminal et un éditeur de texte, toutefois il est possible de configurer un projet pour le [modifier au sein d'un IDE](http://www.playframework.org/documentation/2.0.4/IDE) comme Eclipse. Pour ce faire, une commande spécifique permet de rendre le projet compatible avec Eclipse : `play eclipsify`.

Une fois lancée, les fichiers de configuration habituels des projets Eclipse sont créés pour correspondre à l'architecture locale du développeur, éliminant ainsi les problèmes d'incompatibilité de configuration entre les IDE de différents contributeurs. Il ne reste plus qu'à ouvrir Eclipse et lancer l'import d'un projet existant (File/Import/General/Existing project).

## Développement ##

Play! repose sur le système de build [SBT](http://www.scala-sbt.org/) (Scala Build Tool). La [console Play!](http://www.playframework.org/documentation/2.0.4/PlayConsole), accessible avec la commande `play` permet en réalité de lancer des tâches de SBT :

- `run` pour lancer le projet en mode développement à l'adresse `http://localhost:9000`.
- `compile` pour compiler le projet sans le lancer
- `debug` pour lancer l'exécution dans un mode compatible avec les fonctions de débogage des IDE.

Une documentation plus détaillée est disponible sur le [site de Play!](http://www.playframework.org/documentation/2.0.4/PlayConsole).