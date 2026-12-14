Nous avons récemment terminé notre premier projet d'analyse de données en R sur le dataset "Air Quality" de l'UCI Machine Learning Repository. 
L'objectif était d'analyser l'évolution temporelle des concentrations de certains polluants atmosphériques (CO, NO2, C6H6, NOx) dans une ville italienne de mars 2004 à février 2005 ([Informations sur la base de données](docs/infos_donnees.txt)).
Après nettoyage des données (gestion des valeurs manquantes, création de variables temporelles), nous avons réalisé une analyse descriptive permettant de déterminer pour les concentrations de chaque polluants atmosphérique:
- les variations horaires;
- les variations journalières;
- les variations mensuelles;
- les variations jours ouvrables/week-end;
- et les variations jour/nuit.

Les données révèlent un pic de pollution le matin (8h-10h) et un pic plus élevé en soirée (18h-20h). Le trafic routier est le principal suspect. La pollution est plus élevée pendant les jours ouvrables (avec un pic plus élevé les vendredis) et beaucoup plus faible le week-end (très faible le dimanche) ([Rapport](outpouts/rapport.pdf))



[data/](data) : données brutes 

[scripts/](scripts): scripts R numérotés et commentés.

[outputs/figures/](outputs/figures) : figures exportées.

[outputs/rapport.qmd](outputs/rapport.qmd) : fichier Quarto du rapport


#DataAnalysis #RStats #AirQuality #DataScience #Portfolio #Statistique #Quarto
