# Description sommaire

Stretto est une application d'analyse et de génération musicale. L'application permet à l'utilisateur de créer ses propres procédures afin d'extraire de l'information intéressante à partir de fichiers midi afin de la consulter, de la transformer, ou de l'utiliser comme donnée d'entrée à des algorithmes de génération musicale. L'utilisateur 

# Description de haut niveau

# Description de moyen niveau

# Description de bas niveau


Graphe orienté acyclique.
Noeuds de différents types:
	- Données en entrées (fichiers midis, données de formats documentés par les 	 	pluggins, configs...)
	- Module de traitement (analyse, génération) (unités atomiques de traitement)
	- Procédés de traitement (sous-graphes)
	- Données en sorties (fichiers midids, fichiers xml, fichiers textes...)
Les arrêtes représentes les données intermédiaires
	
Un plugin est un ensemble de modules de traitement groupé dans une fonctionnalité de plus haut niveau (ex.: détection de progression d'accords, extraction de riffs).

### Cas d'utilisations 1
## Extraire les "riffs" d'une chanson rock / métal
1. Créer un nouveau 
2. Importer un fichier midi dans le projet.
3. 