# REPORTING 1

## Point évoqués :

### Comment etre sur que le sentiment analysé correspond au sujet étudié ?

Il faut restreindre le domaine d'analyse des tweets et utiliser les hashtags.

### Répartition géographique des sentiments pour la visualisation et l’évolution temporelle des sentiments ? 

Interessant pour la visualisation mais est un livrable bonus (ne fait pas parti du MVP : minimum viable project).

### Justification Choix technologiques ?

Spark et plus performant que MapReduce et permet l'utilisation de Scala.

### Préfiltrage des tweets selon la pertinence (on récupère pas tous les tweets pour un # donné ) Se pencher dessus ? pourquoi ? quel impact ? 

Garder à l'esprit que lors d'une requête à l'API twitter, des tweets peuvent passer au travers. 