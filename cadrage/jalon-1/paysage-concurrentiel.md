# Paysage concurrentiel

## Matrice de positionnement

![Matrice de positionnement](matrice.png)

**Axes retenus**

- **Axe X — Finalité** : *Pilotage administratif / institutionnel* ←→ *Usage quotidien en classe*.
- **Axe Y — Portée** : *Mono-utilisateur, en silo* ←→ *Multi-acteurs, partagé* (enseignant, remplaçant, AESH, et à terme famille).

Ces deux axes traduisent directement les attentes exprimées par les enseignants interrogés (cf. [preuves_terrain.md](preuves_terrain.md)) : une information *fonctionnelle* exploitable au quotidien plutôt qu'une fiche administrative de plus, et un outil *transmissible* qui ne se perde pas au changement de titulaire ou lors d'un remplacement.

## Tableau comparatif

| Alternative | Nature | Ce qu'elle couvre bien | Limite majeure |
|---|---|---|---|
| **Cahier / mémoire** | Bricolage individuel (statu quo papier) | Rapide, zéro friction, aucun apprentissage | Pas transmissible ; perdu au changement d'enseignant ou pour un remplaçant |
| **Excel / Google Sheets** | Tableur personnel (statu quo numérique) | Flexible, déjà utilisé par certains | Aucune structure dédiée aux besoins particuliers ; conformité RGPD incertaine |
| **[LPI — Livret de parcours inclusif](https://eduscol.education.gouv.fr/5436/le-livret-de-parcours-inclusif-lpi)** | Outil institutionnel (DGESCO) | Centralise PPS, PAP, PPRE, GEVA-Sco ; interconnecté ONDE, SIECLE, MDPH | Logique administrative de traçabilité ; pas conçu pour la préparation de séance ni pour être lu en un coup d'œil |
| **Pronote / ENT généralistes** | Produits commerciaux de gestion scolaire | Déjà déployés, familiers des équipes | Suivi handicap marginal, champ libre sans structure dédiée aux adaptations |
| **[École Inclusive (GPLv3)](https://linuxfr.org/news/ecole-inclusive-une-application-libre-pour-la-prise-en-charge-des-eleves-en-situation-de-handicap)** | Open source (SQLPage) | Suivi horaire des AESH, emplois du temps, gestion fine des permissions | Cible le pilotage RH des AESH, pas le suivi pédagogique quotidien de l'élève |
| **Evolia** | Projet proposé | Information fonctionnelle lisible en un coup d'œil ; multi-acteurs ; pensé pour la classe et le remplacement | À construire ; pas encore de validation d'usage à l'échelle |

> Outils écartés après vérification : [OPEN.Scol](http://www1.ac-lille.fr/cid132355/outils-aide-personnalisation-des-parcours-scolaires-open-scol.html) (pas spécifique aux besoins particuliers) et [Suivi Complet](https://suivicomplet.com/) (cible CPE / infirmiers scolaires).

## Conclusion — créer ou contribuer ?

Le paysage se partage entre un outil institutionnel (LPI) orienté traçabilité administrative et des bricolages personnels (papier, Excel) non transmissibles. L'open source existant (École Inclusive) couvre le suivi horaire des AESH, pas l'usage pédagogique quotidien demandé par les enseignants interrogés. Nous choisissons donc de **créer un nouveau projet** : contribuer au LPI est fermé par gouvernance (DGESCO), et détourner École Inclusive déplacerait trop sa cible initiale.
