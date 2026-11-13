# 01. Principes

> Les règles couvrent les cas prévus. Les principes servent pour tous les autres.

## Pourquoi

Aucun processus ne survit au contact d'un vrai vendredi soir. Il y aura toujours un correctif urgent qui ne rentre dans aucune case, un partenaire qui change son API sans prévenir, une demande commerciale qui tombe au milieu d'une migration. Ce jour-là, personne n'ira relire un document de quarante pages. On décidera avec ce qu'on a en tête.

Les principes sont ce qu'on a en tête. Ils doivent donc être peu nombreux, courts, et assez concrets pour trancher un vrai dilemme. Un principe qui ne départage jamais deux options n'en est pas un ; c'est une affiche.

## En pratique

### La production d'abord

Concrètement, cela veut dire trois choses.

- Une alerte de production interrompt une réunion de planification. L'inverse n'arrive jamais.
- Une fonctionnalité qui dégrade un indicateur de production repart en arrière, même si le client l'attend. On la remet après correction.
- Le temps passé à stabiliser n'est pas du temps perdu sur la feuille de route. Il figure dans la feuille de route.

Ce principe a un coût, et il faut l'assumer devant les équipes métier : certaines dates glissent. La contrepartie est qu'on ne passe pas le trimestre suivant à éteindre des feux.

### Petit, souvent, réversible

Le test est simple : peut-on annuler ce changement en moins de dix minutes, sans réunion ? Si la réponse est non, on le découpe encore. Une migration de schéma se fait en plusieurs livraisons. Une nouvelle fonctionnalité arrive derrière un drapeau. Une refonte avance par petits morceaux qui cohabitent avec l'ancien code. Le détail se trouve dans [Livrer](02-Livrer).

### Écrire pour décider

Le seuil que j'applique : dès qu'une décision engage plus d'une personne ou plus d'une semaine de travail, elle s'écrit. Pas forcément longuement. Trois paragraphes suffisent souvent. Ce qui compte, c'est qu'on puisse la retrouver, la relire et la contester sans dépendre de la mémoire de quelqu'un. Voir [Décider](05-Decider).

### Le comportement réel fait foi

Avant d'affirmer qu'un système fait ceci ou cela, on le vérifie : dans le code qui tourne, dans les journaux, dans un test. J'ai vu des semaines perdues sur la foi d'une spécification que le code n'avait jamais respectée, et des incidents prolongés parce qu'un ingénieur expérimenté « savait » d'où venait le problème. Il se trompait, de bonne foi.

### Pas de coupable, des causes

Quand quelque chose casse, on cherche ce qui a rendu l'erreur possible, pas qui l'a commise. Ce n'est pas de la gentillesse. C'est de l'efficacité : une équipe qui craint d'être désignée cache ses erreurs, et une erreur cachée revient. Voir [Gérer un incident](07-Gerer-un-incident).

### Le produit et la technique forment une seule équipe

Je ne veux pas d'un produit qui « commande » et d'une technique qui « exécute ». Je veux des développeurs qui connaissent le client et des responsables produit qui savent ce que coûte une demande. Ayant fait les deux métiers, je sais à quel point la frontière est artificielle, et à quel point elle coûte cher quand on la laisse se durcir.

### Garder la main dans le code

Je relis des demandes de fusion, j'écris des tests, je lis les journaux pendant un incident. Pas pour contrôler, et sûrement pas pour devenir le goulot d'étranglement. Pour garder un jugement technique crédible au moment d'arbitrer, et pour sentir la friction que vivent les équipes avant qu'elle n'apparaisse dans un indicateur.

## Signaux d'alerte

- On justifie une décision par « c'est la règle » sans savoir dire pourquoi la règle existe.
- Les mêmes débats reviennent tous les trois mois, parce que la conclusion précédente n'a jamais été écrite.
- Les incidents sont racontés à voix basse, ou pas du tout.
- Le produit découvre la complexité d'une demande au moment de la livraison.
- Le manager ne sait plus lancer le projet en local.

## Objections

**« Des principes aussi généraux, tout le monde est d'accord avec. »**
Justement, non. « La production d'abord » veut dire qu'une date commerciale peut glisser. « Petit et réversible » veut dire qu'on refuse une grosse demande de fusion même quand elle est bonne. Un principe se juge aux choses qu'il interdit.

**« Garder la main dans le code, à ce niveau, c'est de la micro-gestion. »**
C'est de la micro-gestion si je réécris le code des autres ou si j'impose mes choix dans chaque revue. Lire n'est pas imposer. Et un responsable qui ne lit plus le code finit par arbitrer sur la foi de présentations.

## Pour aller plus loin

- Camille Fournier, *The Manager's Path*, O'Reilly, 2017.
- Will Larson, *An Elegant Puzzle: Systems of Engineering Management*, Stripe Press, 2019.
- Google, *Site Reliability Engineering*, chapitre « Embracing Risk ».
