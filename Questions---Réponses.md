### Questions concernant l'ORGANISATION

| Prénom | Date | Question | Réponse |
| --- | --- | --- | --- |
| Johann | 27/04 | Qui saisit les dates de début et fin de tâche dans le planing ? | Johann : merci d'avoir posé la question. Ceux qui sont en charge de la tâche|
| Johann | 27/04 | Qui met à jour le kanban board ? | Johann : tout le monde. Chaque binôme est responsable de ses étiquettes |
| Anabelle| 28/04 | Réorganisation temporaire sur les tâches du binome Yvan/Thierry? |Anabelle: nous sommes à dispo d'Yvan si besoin selon les retours de la réunion du 29/04 à 13h |
| Hervé | 01/05 | Le planning est en mode lecture uniquement, on ne peut pas le modifier ? | Anabelle: le planning peut être modifié, il faut juste faire une demande d'autorisation la 1ere fois|
> Pour info, ces liens se trouvent en base de chaque pages dans le footer

### Questions concernant la CONCEPTION

| Prénom | Date | Question | Réponse |
| --- | --- | --- | --- |
| Johann | 27/07 | Combien de scènes crée-t-on ? Une par binôme ? | Anabelle: réponse après la réunion de 13h le 29/04? |
| Boris | 27/07 | Combien de personnages ? | Johann : pas plus que de scènes :smile: |
| Johann | 28/07 | Les maquettes, on les fait en mode paysage ou portrait ? | Groupe le 29/04: mode portrait|

### Questions concernant le JEU (règles, déroulement)

| Prénom | Date | Question | Réponse |
| --- | --- | --- | --- |
| Mathias | 25/04 | Quand le héros fuit un combat, revient-il sur la scène précédente ? | Johann : ça me conviendrait |
| Johann | 27/04 | Est-ce que Dhareshsaw peut ne pas rencontrer de personnage sur une scène ? |Elodie: oui dans la mesure ou Daresh récupère des objets une scène peut aussi être dédiée à la récupération ( début par exemple) |
|Vanessa | 27/04| Les personnages peuvent-ils gagner des pouvoirs (télékinesie, force, lévitation, illusion, feu, protection, télépathie...)|Groupe le 29/04: force, endurance et chance|
|Vanessa | 27/04 |Nombre de fins alternatives et affrontement final ?| Johann : une seule fin. Boss final : éventuellement Hervé le sanglier |
|Vanessa|27/04|Cible : âge d'ou découle langage, combats ...| Johann : on va buter des limaces à la bière alors... PEGI 16 |
|Vanessa|27/04|Plusieurs niveaux de difficulté ?| Johann : dans la v2 ? :smile: |
|Vanessa|27/04| Possibilité de tricher avec une contrepartie ?| Johann : dans la v3 ? |
|Anabelle|28/04|Doit on identifier les objets de l’inventaire avant que les scènes soient écrites ?| Johann : non |
|Anabelle|28/04|Est-ce qu’on se dit que chaque objet ne peut être obtenu par le héros qu’une fois ?| Johann : oui |
|Anabelle|28/04|Propose t on au héros de choisir son inventaire initial ou lui impose t on ou est ce que c’est un random? | Johann : suite réu du 29, il part à poil |
|Anabelle|28/04|On part sur quelle capacité max pour l’inventaire ? 2 armes et 5 objets et 1 objet spécial par exemple ?| Johann : par souci de simplification, il n'y aura pas de différenciation entre un objet et une arme. A priori pas de limite mais c'est faisable car la méthode removeObject() est prévue |
|Anabelle|28/04|Sur quoi se base t on pour dire si tel ou tel objet permet de gagner ou de perdre X caractéristiques ? | Johann : l'objet a un attribut bonusPower |
|Anabelle|28/04|Quelles sont les points des caractéristiques de base ?| Johann : pour le héros ? Tiré au hasard en début de partie |

### Questions concernant le DÉVELOPPEMENT 

| Prénom | Date | Question | Réponse |
| --- | --- | --- | --- |
| Johann | 27/04 | On fait comment pour Git ? | Johann : voir la page [Gitflow](https://github.com/myclouet/DevMultiSupport/wiki/Gitflow) |
| Boris | 27/04 | Pourquoi l'id des classes est un string ? | Johann : les back-ends génèrent des séquences de chiffres et de lettres, plus sécurisées que des nombres |
| Johann | 27/04 | On sauvegarde comment la progression dans les scènes ? SQLite ? | Et si on gardait une archi client-serveur pour mettre en  pratique ce qu'on a déjà vu ==> Express NodeJS et Mongo db ? Johann : ok si quelqu'un sait comment on fait tourner node sur un téléphone |