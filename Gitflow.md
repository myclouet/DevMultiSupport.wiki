Afin d'uniformiser notre utilisation de Git, nous vous proposons de suivre le flux de travail [Gitflow](https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow).

Il s'agit d'un modèle hiérarchique simple qui tend à s'universaliser. On crée une branche _develop_ à partir de la _master_ puis des branches pour chaque _feature_ à partir de la develop. Une fois la feature terminée, on fusionne avec le develop. Et quand toutes les branches feature sont fusionnées, on pousse la develop dans la master (le lien ci-dessus évoque également un branche _release_ mais comme il y a peu de chances qu'on fasse de multiples versions de l'appli, on peut s'en passer).

Ce mode de fonctionnement permet de garder la master bien propre ;)

![Gitflow](https://wac-cdn.atlassian.com/dam/jcr:b5259cce-6245-49f2-b89b-9871f9ee3fa4/03%20(2).svg?cdnVersion=974)


***
> :triangular_flag_on_post: 
> ### Pour voir un exemple de création de feature et de bug fix, c'est [ici](https://docs.google.com/presentation/d/1BXvTcnmLALPZvkY2cV-t-W-BLw8ow6-Oqcm70Wloj7Y/edit?usp=sharing) !  
> (le sommaire est cliquable)