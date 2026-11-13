# 09. Accueillir

> Un premier commit en production la première semaine.

## Pourquoi

L'arrivée d'une personne est le meilleur audit gratuit qu'une équipe puisse recevoir. Tout ce que les anciens ne voient plus, documentation périmée, script qui ne marche que sur une machine, jargon jamais expliqué, saute aux yeux de celui qui arrive. Encore faut-il lui donner l'occasion de le dire, et l'écouter.

C'est aussi une question de coût. Un ingénieur qui met trois mois à devenir autonome au lieu d'un coûte deux mois de salaire, et autant d'énergie à ses collègues. Et les premières semaines décident souvent si la personne restera.

## En pratique

### Avant le premier jour

- Les accès sont ouverts : messagerie, dépôts, outils, environnements de test.
- Le poste est prêt, ou la procédure pour le préparer tient sur une page.
- Un parrain ou une marraine est désigné. Ce n'est pas le manager. C'est un pair, disponible, à qui l'on peut poser une question bête sans y réfléchir à deux fois.
- La première tâche est déjà choisie : petite, réelle, utile.

### Première semaine

```mermaid
flowchart LR
  J1["Jour 1<br/>le projet tourne en local"] --> J2["Jours 2 et 3<br/>première tâche avec le parrain"]
  J2 --> J4["Jour 4<br/>revue et fusion"]
  J4 --> J5["Jour 5<br/>déploiement par la personne elle-même"]
```

**Le projet tourne en local le premier jour.** Si ce n'est pas le cas, la première contribution de l'arrivant consiste à corriger la documentation qui l'en a empêché. C'est une contribution réelle, et elle profitera au suivant.

**Un changement en production avant la fin de la semaine.** Pas un exercice. Une vraie correction, petite, relue, fusionnée, déployée par la personne. L'objectif n'est pas la productivité. C'est de parcourir une fois toute la chaîne, du ticket à la production, et de comprendre qu'elle n'a rien d'effrayant.

**Une demi-journée avec le support ou les utilisateurs.** Voir le produit depuis l'autre côté change la façon de coder. On ne développe pas de la même façon un écran dont on a vu un client se plaindre.

### Premier mois

- Relire des demandes de fusion d'autres personnes, et voir les siennes relues. La revue est le premier canal de transmission. Voir [Relire le code](04-Relire-le-code).
- Suivre un incident en observateur, ou lire deux post-mortems récents. On y apprend plus sur l'architecture réelle qu'en lisant n'importe quel schéma.
- Lire les ADR principales du périmètre. Voir [Décider](05-Decider).
- Tenir une liste de tout ce qui a paru étrange, lent, incompréhensible ou non documenté.

Cette liste est précieuse et périssable. Au bout de six semaines, la personne s'est habituée et ne voit plus les problèmes. On la recueille à la fin du premier mois, on la partage à l'équipe, et on traite au moins les trois premiers points.

### Trois mois

Un entretien franc, dans les deux sens.

- Ce que l'équipe attendait, et ce qu'elle observe.
- Ce que la personne attendait, et ce qu'elle a trouvé.
- Ce qui ne correspond pas à ce qu'on lui avait dit au recrutement.

Le troisième point est le plus délicat et le plus utile. Un écart entre la promesse et la réalité, s'il n'est pas traité, devient une démission six mois plus tard.

### Le rôle du parrain

Le parrainage prend du temps : comptez une à deux heures par jour la première semaine, puis beaucoup moins. Ce temps doit être prévu dans la charge du parrain, pas pris sur ses soirées. Un parrain débordé envoie un message clair à l'arrivant : ici, on n'a pas le temps pour toi.

## Signaux d'alerte

- Il faut plus d'une semaine pour faire tourner le projet en local.
- Les nouveaux arrivants posent toujours les mêmes questions, et on leur répond à l'oral.
- La première tâche est un « petit sujet pour te familiariser » sans utilité réelle.
- On découvre au bout de six mois que la personne n'avait jamais compris le métier.
- Les départs se concentrent dans la première année.

## Objections

**« Une mise en production la première semaine, c'est risqué. »**
Si une petite correction relue et testée est risquée à déployer, le risque n'est pas la nouvelle personne, c'est la chaîne de livraison. Voir [Livrer](02-Livrer).

**« On n'a pas de temps à consacrer au parrainage. »**
Vous le dépenserez de toute façon, en interruptions non planifiées, en erreurs à reprendre, en départ prématuré. Autant le planifier.

## Pour aller plus loin

- Camille Fournier, *The Manager's Path*, chapitre « Mentoring », O'Reilly, 2017.
- Matthew Skelton, Manuel Pais, *Team Topologies*, IT Revolution, 2019, sur la charge cognitive.
- Michael Lopp, *Managing Humans*, Apress, 2016.
