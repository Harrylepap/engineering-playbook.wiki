# 10. Mesurer

> On mesure un système, jamais une personne.

## Pourquoi

Sans mesure, on pilote à l'intuition, et l'intuition d'un responsable est biaisée par ce qu'il voit : les incidents spectaculaires, les personnes qui parlent fort en réunion, la dernière livraison ratée. Avec de mauvaises mesures, c'est pire : on optimise ce qui se compte au détriment de ce qui compte.

Les quatre indicateurs de DORA ont un mérite rare. Ils ont été validés sur des dizaines de milliers d'équipes, ils mesurent des résultats et non des activités, et ils s'équilibrent : on ne peut pas améliorer les uns en sacrifiant les autres sans que cela se voie.

## En pratique

### Les quatre indicateurs

| Indicateur | Comment le calculer | Ce qu'il révèle quand il se dégrade |
|---|---|---|
| Fréquence de déploiement | Nombre de mises en production par semaine | Livraisons trop grosses, peur du déploiement |
| Délai de mise en production | Temps entre la fusion d'un changement et sa mise en production | Étapes manuelles, files d'attente, validations superflues |
| Taux d'échec des changements | Part des mises en production suivies d'un incident ou d'un retour arrière | Tests insuffisants, changements trop gros |
| Temps de rétablissement | Durée moyenne entre le début d'impact et le retour à la normale | Observabilité faible, retours arrière difficiles |

Les deux premiers mesurent le débit. Les deux derniers mesurent la stabilité. Une équipe qui accélère en cassant tout verra ses deux derniers indicateurs se dégrader. Une équipe qui se protège en livrant moins verra les deux premiers chuter.

### Commencer simplement

Pas besoin d'un outil coûteux. L'historique des déploiements de la CI et la liste des incidents suffisent pour une première version, calculée à la main une fois par mois. Ce qui compte, c'est la tendance sur plusieurs mois, pas la précision au jour près.

### Ce que DORA ne voit pas

Une équipe peut afficher d'excellents chiffres en s'épuisant. Le cadre SPACE, proposé par Nicole Forsgren et des chercheurs de GitHub et Microsoft, rappelle cinq dimensions :

- **S**atisfaction et bien-être ;
- **P**erformance, c'est-à-dire les résultats ;
- **A**ctivité ;
- **C**ommunication et collaboration ;
- **E**fficacité et fluidité du travail.

La leçon principale de SPACE : ne jamais se fier à une seule dimension, et ne jamais réduire la productivité à l'activité. Le nombre de commits ou de lignes écrites ne dit rien de la valeur produite.

Je recueille ces dimensions par un questionnaire court chaque trimestre (cinq questions, anonymes) et, surtout, par les entretiens individuels réguliers. Les signaux faibles n'apparaissent jamais dans un tableau de bord.

### Les règles d'usage

**On mesure un système, jamais une personne.** Le jour où le nombre de demandes de fusion sert à évaluer un développeur, il découpe son travail en morceaux absurdes. Le jour où le nombre de bugs corrigés sert à évaluer, les bugs prolifèrent. C'est la loi de Goodhart : une mesure qui devient un objectif cesse d'être une bonne mesure.

**On regarde des tendances.** Une semaine isolée ne veut rien dire : un départ en vacances, un gros incident, une période de fêtes. Trois mois de pente, si.

**Chaque indicateur suivi déclenche une décision possible.** Avant d'ajouter un graphique à un tableau de bord, on se demande : si cette courbe monte ou descend, que ferons-nous de différent ? Si la réponse est « rien », on ne la suit pas.

**Les chiffres se discutent avec l'équipe.** Les indicateurs ne sont pas un outil de reporting vers la direction. Ce sont des questions posées à l'équipe : pourquoi le délai a-t-il doublé ce mois-ci ? Elle connaît presque toujours la réponse.

## Signaux d'alerte

- Un classement des développeurs par nombre de commits ou de points livrés.
- Des tableaux de bord que personne ne regarde.
- Des indicateurs qui ne s'améliorent que juste avant une revue trimestrielle.
- La vélocité en points comparée entre équipes.
- Aucune mesure de la santé de l'équipe, seulement de sa production.

## Objections

**« Sans mesure individuelle, comment évaluer les gens ? »**
Par ce qu'ils apportent à l'équipe et au produit, observé et discuté : la qualité de leurs revues, les problèmes qu'ils résolvent, les personnes qu'ils aident, les décisions qu'ils éclairent. C'est plus exigeant qu'un chiffre, et c'est la seule évaluation qui ne se manipule pas.

**« La direction veut des chiffres. »**
Elle peut avoir les quatre indicateurs DORA de l'équipe, qui sont des chiffres de résultat. Ce sont aussi ceux qui parlent le mieux à une direction : vitesse de livraison et stabilité.

## Pour aller plus loin

- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate*, IT Revolution, 2018.
- DORA, [dora.dev](https://dora.dev), et les rapports annuels *State of DevOps*.
- Nicole Forsgren et al., « The SPACE of Developer Productivity », ACM Queue, 2021.
- Charles Goodhart, et la reformulation de Marilyn Strathern sur les mesures devenues objectifs.
