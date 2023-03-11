! DISCLAIMER -- Deze pagina is nog in ontwerp !

# Databank software
Voor dit project werd er gekozen om gebruik te maken van de realtionele databank software [postgresql](https://www.postgresql.org/).
De databank staat in contact met de rest van de applicatie via de ORM bibliotheek [prisma](https://www.prisma.io/). Zie [deze](https://github.com/SELab-2/Dr-Trottoir-1/wiki/ORM) wiki pagina voor meer info hierover.

# Logisch ontwerp
Het onderstaande logisch ontwerp beschrijft de structuur van de databank.

![Logisch ontwerp](https://github.com/SELab-2/Dr-Trottoir-1/blob/develop/database/Logisch_ontwerp.png)

# Aanmaak tabellen
In deze sectie bespreken we hoe we alle tabellen en de relaties ertussen zoals beschreven in het [logisch ontwerp](https://github.com/SELab-2/Dr-Trottoir-1/wiki/Databank#logisch-ontwerp) kunnen toevoegen aan een lege postgresql databank. Voor het opzetten van een lege postgresql databank zie [deze](https://github.com/SELab-2/Dr-Trottoir-1/wiki/Server#databank) wiki pagina.

TODO: beschrijving om sql tabel aanmaak script uit te voeren.

# Vullen tabellen
Eenmaal de databank en zijn tabellen succesvol aangemaakt zijn kan men de effectieve data inladen in de databank.

TODO: beschrijving om databankdump in te laden in de db.

# Datadump maken
Men kan een backup maken van de databank in de vorm van een datadump. Deze kan gebruikt worden de databank later om opnieuw te vullen, zoals [hierboven](https://github.com/SELab-2/Dr-Trottoir-1/wiki/Databank#vullen-tabellen) beschreven.

TODO: beschrijving hoe men een databank dump maakt.
