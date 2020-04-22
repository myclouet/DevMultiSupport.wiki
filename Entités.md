| Joueur |
|---|
| - nom: string |
| + choisir(scene) |
| + gagner( ) |
| + perdre( ) |

| Personnage |
|---|
| - id: string |
| - nom: string |
| - force: number |
| - chance: number |
| - endurance: number |
| - sesObjets: Objet[ ] |
| - sesArmes: Arme[ ] |
| + getForce( ): number |
| + getChance( ): number |
| + getEndurance( ): number |
| + getObjets( ): Object[ ] |
| + getArmes( ): Arme[ ] |
| + setForce(valeur) |
| + setChance(valeur) |
| + setEndurance(valeur) |
| + addObjet(Objet) |
| + addArme(arme) |
| + utiliserObjet(objet) |
| + combattre( ) |
| + utiliserArme(arme) |
| + mourir( ) |

| Objet |
|---|
| - id: string |
| - description: string |

| Arme |
|---|
| - id: string |
| - description: string |

| Scene |
|---|
| - id: string |
| - nom: string |
| - description: string |
| - scenesSuivantes: Scene[ ] |