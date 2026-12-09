Nous avons récemment terminé notre premier projet d'analyse de données en R sur le dataset "Air Quality" de l'UCI Machine Learning Repository. 
L'objectif était d'analyser l'évolution temporelle des concentrations de certains polluants atmosphériques (CO, NO2, C6H6, NOx) dans une ville italienne de mars 2004 à février 2005 ([Informations sur la base de données](docs/infos_donnees.txt)).
Après nettoyage des données (gestion des valeurs manquantes, création de variables temporelles), nous avons réalisé une analyse descriptive permettant de déterminer pour les concentrations de chaque polluants atmosphérique:
- les variations horaires;
- les variations journalières;
- les variations mensuelles;
- les variations jours ouvrables/week-end;
- et les variations jour/nuit.

Les données révèlent un pic de pollution le matin (8h-10h) et un pic plus élevé en soirée (18h-20h). Le trafic routier est le principal suspect. La pollution est plus élevée pendant les jours ouvrables (avec un pic plus élevé les vendredis) et beaucoup plus faible le week-end (très faible le dimanche) ([Rapport](outpouts/rapport.pdf))


projet_air_quality/
├── [data/](data)
├── [scripts/](scripts)
├── outputs/
│   ├── [figures/](outputs/figures)
└── README.md

data/raw/ : données brutes (lecture seule).

data/processed/ : données nettoyées.

scripts/ : scripts R numérotés et commentés.

output/figures/ : figures exportées.

output/tables/ : tableaux exportés.

rapport/ : fichier Rmd/Qmd et rapport final.

README.md : description du projet, comment reproduire, résultats clés.

Le code complet, les figures et le rapport sont disponibles sur mon GitHub : 
#DataAnalysis #RStats #AirQuality #DataScience #Portfolio #Statistique #Quarto
