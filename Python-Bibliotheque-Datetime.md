> # import datetime

# 🐍 Numéro de semaine
* champdate = "`03/07/2017`"
* annee = int(champdate[6:10])
* mois = int(champdate[3:5])
* jour = int(champdate[0:2])
* print(datetime.date(annee, mois, jour).isocalendar()[1])