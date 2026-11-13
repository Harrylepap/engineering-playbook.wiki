# 06. Exprimer un besoin

> Un besoin se lit du point de vue de celui qui l'utilise.

## Pourquoi

La plupart des projets qui dérapent ne dérapent pas dans le code. Ils dérapent avant, dans une demande qui décrivait une solution au lieu d'un problème, qui oubliait un cas, ou que deux personnes lisaient de deux façons différentes. Quand l'écart apparaît, à la recette ou en production, il est déjà coûteux.

Une bonne demande ne cherche pas à tout prévoir. Elle cherche à rendre les malentendus visibles tôt, quand ils coûtent une conversation et pas une itération.

## En pratique

### Le problème, pas la solution

Comparer :

- « Ajouter un bouton d'export CSV sur l'écran des transactions. »
- « Le service comptable passe deux heures par mois à recopier les transactions dans son tableur pour le rapprochement. »

La première demande sera livrée telle quelle, même si un export automatique mensuel par e-mail aurait réglé le problème sans un clic. La seconde laisse l'équipe proposer la bonne solution, et permet de mesurer le succès : les deux heures ont-elles disparu ?

### Trois regards séparés

```mermaid
flowchart TB
  D["Demande"] --> M["Métier"]
  D --> T["Technique"]
  D --> E["Estimation"]
  M --> M1["Pour qui, quel problème, quelle valeur, quel critère de succès"]
  T --> T1["Applications touchées, risques, dépendances, hors périmètre"]
  E --> E1["Points, par l'équipe qui réalise"]
```

On les sépare parce qu'ils n'appartiennent pas aux mêmes personnes. Le métier appartient au responsable produit. La technique, à l'équipe. L'estimation, exclusivement à ceux qui feront le travail : une estimation donnée par le demandeur est une date limite déguisée.

### Les vrais noms

Une demande doit se lire sans dictionnaire. Si les utilisateurs appellent une application par un surnom, on écrit ce surnom, avec le nom technique entre parenthèses la première fois. L'inverse produit des demandes que seuls les développeurs comprennent, et des recettes où le métier ne retrouve pas ses écrans.

### Des critères qu'on peut transformer en tests

Gherkin a un mérite rarement cité : il oblige à écrire des exemples concrets. « Le statut doit être cohérent » ne se teste pas. Ceci, si :

```gherkin
Fonctionnalité: Opposition d'une carte

  Scénario: Le client fait opposition sur une carte active
    Étant donné une carte active
    Quand le client fait opposition depuis l'application
    Alors la carte passe au statut "opposée"
    Et toute nouvelle autorisation sur cette carte est refusée

  Scénario: Opposition sur une carte déjà opposée
    Étant donné une carte opposée
    Quand le client tente une nouvelle opposition
    Alors il reçoit un message indiquant que la carte est déjà opposée
    Et aucun frais n'est appliqué
```

Le second scénario est celui qu'on oublie, et c'est lui qui génère les tickets au support. Écrire des exemples fait surgir ces cas avant le développement.

### Découper en lots

Un lot doit être utile à lui seul. Si le lot 1 n'apporte rien tant que le lot 3 n'est pas livré, ce ne sont pas des lots, ce sont des étapes d'un même projet.

Le premier lot est le plus petit qui apporte une valeur réelle. Il a une seconde fonction, souvent plus précieuse : vérifier qu'on a bien compris le besoin. Un premier lot livré en deux semaines et mis entre les mains des utilisateurs vaut mieux qu'un cahier des charges de trente pages relu en comité.

### Le cycle de vie d'une demande

1. Le responsable produit rédige la partie métier et les premiers scénarios.
2. Une séance courte réunit produit, développement et test (les « trois amigos ») pour compléter les scénarios et lever les ambiguïtés.
3. L'équipe rédige la partie technique et estime.
4. On découpe en lots si l'estimation dépasse ce qu'on livre en une itération.
5. La demande est prête quand chaque scénario peut devenir un test.

[Modèle de demande](https://github.com/Harrylepap/engineering-playbook/blob/main/modeles/demande.md).

## Signaux d'alerte

- Les demandes décrivent des écrans et des boutons, jamais des problèmes.
- La recette découvre des cas que personne n'avait envisagés.
- Les estimations viennent du demandeur, ou d'une seule personne pour toute l'équipe.
- Un « lot 1 » qui ne sert à rien sans le lot 2.
- Les développeurs ne savent pas qui utilisera ce qu'ils construisent.

## Objections

**« Gherkin, c'est lourd pour les petites demandes. »**
Pour une correction de libellé, oui. Je ne l'impose que lorsqu'il y a un comportement à décrire. Et un scénario Gherkin court se rédige en cinq minutes.

**« Le métier ne sait pas écrire en Gherkin. »**
Il n'a pas à le faire seul. La séance à trois sert précisément à transformer ce que dit le métier en exemples précis. Le métier valide, l'équipe formalise.

## Pour aller plus loin

- Dan North, « Introducing BDD », 2006, sur dannorth.net.
- Jeff Patton, *User Story Mapping*, O'Reilly, 2014.
- Gojko Adzic, *Specification by Example*, Manning, 2011.
- Mike Cohn, *User Stories Applied*, Addison-Wesley, 2004.
