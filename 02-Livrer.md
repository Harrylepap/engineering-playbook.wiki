# 02. Livrer

> Des changements petits, fréquents, réversibles.

## Pourquoi

Les travaux de DORA, résumés dans *Accelerate*, ont établi une chose que beaucoup d'équipes refusent encore de croire : la vitesse et la stabilité ne s'opposent pas. Les équipes qui déploient le plus souvent sont aussi celles qui ont le moins d'incidents et qui les résolvent le plus vite.

L'explication tient en une phrase. Un petit changement est facile à relire, facile à tester, facile à annuler, et quand il casse, on sait immédiatement lequel. Une grosse livraison accumule les risques, et le jour où elle casse, quarante modifications sont suspectes en même temps.

## En pratique

### Des branches qui vivent quelques jours

Le développement trunk-based ne veut pas dire « tout le monde pousse directement sur la branche principale ». Il veut dire que les branches sont courtes : quelques jours au plus, idéalement moins. Au-delà, la branche diverge, la fusion devient douloureuse, et la relecture se transforme en formalité parce que personne n'a le courage de lire 2 000 lignes.

Si une fonctionnalité demande trois semaines, elle arrive en dix livraisons, pas en une.

### Découper une fonctionnalité

Quelques techniques qui marchent :

- **Par couche, sans exposition** : d'abord le schéma et le code de lecture, puis l'écriture, puis l'interface. Chaque étape part en production, aucune n'est visible.
- **Derrière un drapeau** : le code est livré, désactivé, puis ouvert progressivement.
- **Par cas d'usage** : le cas nominal d'abord, les cas limites ensuite, chacun avec ses tests.
- **Par branche par abstraction** : on introduit une interface devant l'ancien code, on construit le nouveau derrière, on bascule, on supprime l'ancien.

### Les drapeaux de fonctionnalité

Un drapeau sépare deux moments que l'on confond trop souvent : déployer, qui est une opération technique, et activer, qui est une décision produit. Il permet d'ouvrir à 1 % des utilisateurs, de regarder les indicateurs, puis d'élargir.

Les règles que j'impose :

1. Chaque drapeau a un propriétaire et une date de fin prévue.
2. Un drapeau ouvert à 100 % depuis deux semaines est supprimé, avec son code mort.
3. On teste les deux états du drapeau, pas seulement le nouveau.

### Les migrations de schéma en plusieurs temps

C'est le piège classique : une livraison renomme une colonne et le code qui l'utilise, en même temps. Pendant le déploiement, l'ancienne version du code tourne encore sur certaines instances et ne trouve plus sa colonne.

La méthode dite *expand and contract* évite le problème :

```mermaid
flowchart LR
  A["Ajouter la nouvelle colonne"] --> B["Écrire dans les deux"]
  B --> C["Recopier l'historique"]
  C --> D["Lire la nouvelle"]
  D --> E["Arrêter d'écrire l'ancienne"]
  E --> F["Supprimer l'ancienne"]
```

Chaque flèche est une livraison séparée. Chaque étape peut être annulée sans perte de données.

### Ce que doit faire l'intégration continue

Une CI utile répond en moins de dix minutes. Au-delà, les développeurs passent à autre chose et ne reviennent qu'une heure plus tard. Elle compile, lance les tests unitaires et d'intégration, vérifie le formatage et les dépendances vulnérables. Les tests plus lents, de bout en bout par exemple, peuvent tourner après la fusion, à condition que leur échec bloque la livraison suivante.

Une CI rouge sur la branche principale est un incident. On arrête ce qu'on fait et on la répare.

## Signaux d'alerte

- Les demandes de fusion dépassent régulièrement 500 lignes.
- On « gèle » les livraisons avant une date importante. Cela veut dire qu'on n'a pas confiance dans le processus normal.
- Les mises en production se font le soir, à plusieurs, avec un plan de bataille.
- Des drapeaux de plus de six mois traînent dans le code.
- Personne ne sait combien de temps prend un retour arrière, parce qu'on n'en a jamais fait.

## Objections

**« Chez nous, on ne peut pas livrer tous les jours, le métier ne suivrait pas. »**
Livrer ne veut pas dire exposer. Le métier peut ne voir une nouveauté qu'une fois par mois, si c'est son rythme ; le code, lui, sera parti en production par petits morceaux depuis des semaines. C'est précisément le rôle des drapeaux.

**« Nos tests ne sont pas assez bons pour livrer souvent. »**
C'est vrai, et c'est le vrai problème. Livrer moins souvent ne rend pas les tests meilleurs, cela rend seulement les livraisons plus risquées. On commence par poser un filet sur les parcours critiques, puis on accélère. Voir [Tester](03-Tester).

**« Un drapeau par fonctionnalité, c'est de la complexité en plus. »**
Oui, temporairement. C'est pourquoi chaque drapeau a une date de fin. La complexité d'un drapeau bien géré est très inférieure à celle d'une branche qui vit deux mois.

## Pour aller plus loin

- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate*, IT Revolution, 2018.
- Jez Humble, David Farley, *Continuous Delivery*, Addison-Wesley, 2010.
- Paul Hammant, [trunkbaseddevelopment.com](https://trunkbaseddevelopment.com).
- Martin Fowler, « Feature Toggles » et « Branch By Abstraction », sur martinfowler.com.
