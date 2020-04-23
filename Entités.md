### tâche gérée par: 
+ Mathias
+ Johann
---
![](https://github.com/myclouet/DevMultiSupport/blob/master/documents/Diagramme%20de%20classe.JPG)

| abstract class Protagoniste |
|---|
| - id: string |
| - nom: string |
| - force: number |
| - chance: number |
| - endurance: number |
| + mourir( ) |

| Heros extends Protagoniste |
|---|
| - sesObjets: Objet[ ] |
| + choisir(scene) |
| + gagner( ) |
| + perdre( ) |
| + lancerDe( ) |
| + getForce( ): number |
| + getChance( ): number |
| + getEndurance( ): number |
| + setForce(valeur) |
| + setChance(valeur) |
| + setEndurance(valeur) |
| + getObjets( ): Object[ ] |
| + addObjet(Objet) |
| + utiliserObjet(objet) |
| + combattre( ) |
| + supprimerObjet(Objet) |


| Personnage extends Protagoniste |
|---|
| |

| Objet |
|---|
| - id: string |
| - description: string |
| - icon: string |

**| Arme |
**|---|
**| - id: string |
**| - description: string |

| Scene |
|---|
| - id: string |
| - nom: string |
| - description: string |
| - scenesSuivantes: Scene[ ] |
| - protagoniste: Protagoniste |
| - objet: Objet |
| - déjaVisité: Booléen |