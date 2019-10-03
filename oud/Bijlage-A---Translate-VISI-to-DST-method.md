# Bijlage A: Werkwijze voor het omzetten van een VISI raamwerk naar het DEMO standaard transactiepatroon

Er zijn een aantal handvatten die je kunt volgen om in VISI gebruik te kunnen maken van het standaard transactiepatroon zoals beschreven in de DEMO-methodiek. Hieronder worden de belangrijkste aandachtspunten beschreven. Ieder bericht in een (bestaande) VISI transactie moet geïdentificeerd worden als 1 van de 14 onderstaande verschillende fases in het DST om de transactie compatible te maken met het DST. 

De happy flow in het DEMO standaard transactiepatroon (afgekort als DST) bestaat uit 4 opeenvolgende stappen of statussen. NB: de “Execute” fase kennen we niet in deze toepassing van het DST aangezien we alleen de communicatie modelleren en automatiseren.
![Happy flow phases of DEMO transaction pattern](https://github.com/bimloket/visi/blob/c0fad203da77771c021ab281af497c01a4af0512/WIKI%20docs/DEMO_Standaard_Transactiepatroon_kort.jpg)

Daarnaast bestaan er 4 opties om van de happy flow af te wijken.
![Exceptions from happy flow phases of DEMO transaction pattern](https://github.com/bimloket/visi/blob/d1a153b02672aa80dc1655060df0cb2ffc541080/WIKI%20docs/DEMO_Geen_happy_flow.jpg)

En bestaat er voor iedere happy flow status een Revoke fase, waarop altijd gereageerd moet worden met een Accept of Refuse. NB: In deze toepassing van het DST zijn de Allow en Refuse berichten altijd hetzelfde, ongeacht voor welke Revoke ze worden gebruikt.
![Revokes from happy flow phases of DEMO transaction pattern](https://github.com/bimloket/visi/blob/master/WIKI%20docs/revoke%20patterns.png)
 

Omdat in het DST altijd alle fases als optie beschikaar zijn is de eerste stap in het omzetten van een VISI raamwerk naar een DST compatible raamwerk het aanmaken van zogeheten “dummy berichten”. Dat zijn de 8 basis fases van het DST, dus alles behalve de revokes. In het raamwerk kun je de “state” van deze dummy berichten op “passive” te zetten, daarmee kun je aangeven dat deze fases impliciet zijn en overgeslagen dienen te worden. Hierbij is het handig om ze een herkenbare naam en id te geven, bijvoorbeeld “NO_REQUEST” en “NO_STOP”. Deze dummy berichten zullen gebruikt worden om de ontbrekende fases in het DST op te vullen. Voor de revokes is het niet nodig om dummy berichten te maken omdat deze altijd als optie beschikbaar zijn en dus niet specifiek gemodelleerd zullen worden.

![Passive (implicit) phases of DEMO transaction pattern](https://github.com/bimloket/visi/blob/4faa4f5fa70cc93bda0c133dfaa25473786a1a84/WIKI%20docs/DEMO_passive_flow.jpg)

Na het aanmaken van de 8 dummy berichten kun je de VISI transactie gaan analyseren om te bepalen hoe vaak het DST voorkomt. In een reguliere VISI transactie is het namelijk mogelijk om oneindig is veel berichten te gebruiken maar het DST kent alleen de 14 voorgeschreven fases. Dit kan dus als gevolg hebben dat een VISI transactie opgedeeld zal worden in meerdere DST transacties.

Het identificeren van de bestaande VISI berichten naar 1 van de fases uit het DST is een kwestie van inzicht en kan tot discussie leiden. Bijvoorbeeld het melden van een contractwijziging kan gezien worden als een State, maar ook als een Request. In het uitgewerkte voorbeeld is gekozen om dit de modelleren als een Request. Deze keuze is gemaakt omdat dit het eerste bericht in de transactie is en omdat je kunt beargumenteren dat er nog geen (impliciet) Request is gedaan. 

NB: Je zou ook kunnen beargumenteren dat een contractwijziging een Revoke Request is, maar aangezien het opbouwen van het contract niet in het gebruikte raamwerk zit, bestaat het originele Request niet en kun je dus ook niet beginnen met een Revoke Request. 

NB: Bij het aanleveren van vooraf (contractueel) afgesproken documenten kun je bijvoorbeeld wel beargumenteren dat er vooraf (in het contract) een duidelijk Request heeft plaatsgevonden. Wanneer het opbouwen van een contract niet in het gebruikte voorbeeld raamwerk zit zou het eerste bericht van een andere VISI transactie, bijvoorbeeld het aanleveren van een document ter acceptatie, wel gezien kunnen worden als een State.

NB: Aangezien de argumentatie omtrent het benoemen van fases in processen kan verschillen tussen raamwerkbouwers is het mogelijk dat hetzelfde proces op verschillende manieren gemodelleerd zal worden. Hier kan de standaard niets aan veranderen, hoogstens kunnen er voorbeelden en templates worden gegeven als leidraad.

Wanneer de berichten geïdentificeerd zijn als fases in het DST kun je onderscheiden welke fases bij elkaar horen in dezelfde DST transactie. Door bijvoorbeeld de naamgeving van het bericht aan te passen naar “T_01_Request_melding_van_een_wijziging” kun je dit ook zichtbaar maken in het raamwerk. Wanneer er ontbrekende fases zijn kun je deze opvullen met de dummy berichten. Hiervoor gebruik je telkens dezelfde berichten.

Het kan gebeuren dat er VISI berichten zijn die meerdere DST fases combineren in 1 bericht. In dat geval splits je het bericht op in meerdere berichten zodat ze in hun eigen DST transactie gemodelleerd kunnen worden. 

![Multiple DEMO phases in one VISI message](https://github.com/bimloket/visi/blob/0bb2162822942eb413d690cff220f4617a43b7d7/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_02.jpg)

Andersom kan het ook zo zijn dat er meerdere VISI berichten zijn die over dezelfde DST fase gaan. Vaak gaat het dan om een verschil in de inhoud van het bericht, waarbij het resultaat hetzelfde is. Bijvoorbeeld of een betaling via cash of pinautomaat plaatsvindt. Het resultaat is hetzelfde, namelijk er wordt betaald, maar de informatie die benodigd is kan verschillen. 

![Same DEMO phase in multiple VISI messages](https://github.com/bimloket/visi/blob/0bb2162822942eb413d690cff220f4617a43b7d7/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_03_probleem_dubbele_state_fase.jpg)

NB: Aangezien we in VISI geen feitenbank kennen en alle informatie in het bericht zit- heeft een verschil in benodigde informatie als gevolg dat er verschillende berichten gebruikt moeten worden- in het cash bericht zit geen “pincode” veld. Je krijgt dan dus verschillende berichten voor dezelfde 
State. Daarnaast kan het ook voorkomen dat er andere berichten of afhankelijke transacties gestart worden op basis van de gekozen manier. Bijvoorbeeld als je kiest voor cash betaling kan er wisselgeld terug worden gegeven- dat zou dan weer een extra bericht (transactie?) opleveren.

Subtransacties (afhankelijke transacties) kunnen op dezelfde manier als hoofdtransactie gemodelleerd worden met het DST. Vaak zullen deze uit 1 enkel DST bestaan, vaak met ontbrekende fases. De in- en uitgang van de subtransactie zal soms bepalen welke mogelijkheden er bestaan. Bijvoorbeeld een oordeelverzoek dat in de hoofdtransactie terugkomt in een State bericht kan worden genegeerd (bijvoorbeeld een oordeel geven tot niet acceptatie en toch accepteren). Een ander voorbeeld is een mandaatverzoek waarbij na het niet gegeven mandaat (State) bericht met het terugkeren in de hoofdtransactie alleen een Decline of Reject gekozen kan worden.

Bestaande opties in de systematiek wat betreft mit-condities en het wel of niet kunnen doorgaan met de hoofdtransactie als er een subtransactie open staat blijven bestaan.

Een uitgewerkt praktijkvoorbeeld van deze methode is te vinden in [Bijlage B Translate VISI to DST example](https://github.com/bimloket/visi/wiki/Bijlage-B---Translate-VISI-to-DST-example).
