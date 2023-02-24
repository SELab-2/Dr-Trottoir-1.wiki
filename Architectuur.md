---DISCLAIMER: Deze pagina is nog in ontwerp en komt mogelijks niet helemaal overeen met de werkelijkheid. ---
# Architecturaal diagram
Om het project gestructureerd te houden volgt het project de volgende architectuur.

![Architecturaal diagram](https://github.com/SELab-2/Dr-Trottoir-1/blob/documentatie/documentatie/architectuur_diagram.png)

# Legende
A) [Client](https://github.com/SELab-2/Dr-Trottoir-1/wiki/Client): Het client gedeelte van de applicatie is het deel van de applicatie dat op het apparaat van de gebruiker uitgevoerd zal worden.
  - 1. User Interface: Dit is de grafische gebruikers interface. Hiermee kan de gebruiker het systeem bevragen of updaten.
  - 2. User Databank: Dit is de lokale databank van de gebruiker. Deze wordt gebruikt om data te kunnen opvragen of updaten wanneer de gebruiker geen internet verbinding heeft. 
  - 3. User Logica: De client logica heeft als doel de operaties van de gebruiker af te handelen.

B) [Server](https://github.com/SELab-2/Dr-Trottoir-1/wiki/Server): Het server gedeelte van de applicatie is het deel van de applicatie dat op de server uitvoert.
  - 1. REST API: Dit is de API, hij volgt de [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) architectuurstijl.
  - 2. Databank Interface: De interface die de API kan gebruiken om de databank te bevragen.
  - 3. Databank: De databank: Hierin worden alle nodige gegevens opgeslagen. 

