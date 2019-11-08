# Procedure uitfaseren oude versies van de VISI Open Standaard TC130607-02
## Inleiding
VISI is een open standaard die voorkomt op de pas toe of leg uit lijst van het Forum voor Standaardisatie (FvS). Een van de beheereisen van FvS is backwards compatibility. In de beheerstructuur van VISI is expliciet vermeld dat voor VISI geen backwards compatibility geldt en dat bewust al dan niet voor het backwards compatible zijn van een nieuwe versie besloten moet worden. In dit document wordt eerst beschreven wat dit voor VISI gebruikers betekent en vervolgens hoe het uitfaseren van oude versies geregeld is om te zorgen dat gebruikers van continuïteit verzekerd zijn en dat de beheerlast voor leveranciers van VISI-software redelijk blijft.
## Betekenis van het begrip ‘backwards compatible’
In de [Wijzigingenlijst bij versie 1.4](https://github.com/bimloket/visi/wiki/2.-De-belangrijkste-wijzigingen-in-de-VISI-systematiek) wordt backwards compatibility als volgt gedefinieerd: 
Onder het "backwards compatible" zijn van een nieuwe VISI-standaard wordt verstaan, dat de werking van de nieuwe VISI-standaard (en/of een raamwerk volgens deze standaard) minimaal dezelfde werking heeft als de vorige versie van de VISI-standaard (en/of een raamwerk volgens deze standaard).
Met andere worden indien er functionaliteit verloren gaat, of indien gedrag gewijzigd wordt, is er geen backwards compatibility.
Bij VISI-software zijn twee onderdelen belangrijk, te weten het raamwerk en de engine. Voor beiden geldt dat ze opgezet resp. ontwikkeld zijn volgens een versie van de standaard.
Wat backwards compatible zijn voor VISI betekent, werken we uit aan de hand van drie use cases:
1.	De gebruiker gebruikt een combinatie van een raamwerk met een engine en beide betreffen een oude (en dezelfde) versie;
2.	Een gebruiker wil de nieuwste versie van de engine gebruiken en moet daarvoor een bestaand raamwerk upgraden naar deze nieuwste versie van de VISI-standaard;
3.	De gebruiker werkt met een oude versie van de engine en alle raamwerken zijn volgens de nieuwe versie van de VISI-standaard
### Combinatie van raamwerk en engine volgens een oude versie van de VISI-standaard
Hier is backwards compatible geen issue: deze raamwerken blijven gewoon draaien met diezelfde versie van de VISI-software.
### Bestaand raamwerk upgraden naar een raamwerk volgens de nieuwste versie van de VISI-standaard
Bij het uitkomen van een nieuwe versie van de VISI-standaard worden implementatierichtlijnen gegeven wat er moet gebeuren in bestaande projecten die met VISI werken om over te gaan (upgraden) naar de nieuwste versie van VISI. In ieder geval geldt dat een upgrade begint met het maken van het VISI-archief (bestandsexport) voor de projecten die met een oude versie van VISI werken.
### Nieuw raamwerk op een engine volgens een oude versie van de VISI-standaard
Dit betreft een gebruiker die de oude versie houdt en nieuwe raamwerken volgens de oude versie inricht.
Voor het bedienen van klanten voor use case 1 ontstaan geen hogere beheerlasten die beheerst moeten worden door het uitfaseren van oude versies.
De klanten van use case 2 zijn de gedroomde klanten: zij upgraden tijdig naar de nieuwste versie, dus daar ontstaan cases van het operationeel zijn van oude versies van de VISI-standaard.
Om te zorgen dat gebruik gemaakt wordt van de nieuwste versie van de VISI-standaard met de nieuwste features, zijn situaties volgens use case 3 ongewenst.
Uit de beschrijving van de drie use cases met hun consequenties volgt dat afspraken over uitfaseren van oude versies alleen voor use case 3 van belang zijn.
In de volgende paragraaf beschrijven we hoe het ondersteunen van versies is uitgewerkt.
## Uitfaseren van oude versies
Allereerst merken we op dat een nieuwe leverancier van VISI-software dat doet op de versie van de VISI-standaard die op het moment van toetreden geldig is.
Van de drie beschreven use cases is 1) niet van belang voor de beheersorganisatie. Use case 2) geeft de happy flow weer, waarop het beheer is ingericht. Use case 3) is vanuit beheeroogpunt ongewenst maar levert in principe geen probleem op, mits de organisatie er voor zorgt dat organisaties die nog op een oude versie van VISI draaien, geen gebruik maken van de nieuwe features. Het toestaan van oude versies is vanuit beheeroogpunt alleen om te zorgen dat gebruikers een acceptabele overgangsperiode hebben.
De Beheerorganisatie van VISI ondersteunt de huidige en twee voorgaande versies van VISI met een maximum periode van vijf jaar om de oude versies te blijven ondersteunen. Deze keuze is er enerzijds op gebaseerd dat de hoogste frequentie van implementeren van een nieuwe versie eenmaal per jaar is, maar het kan ook voorkomen dat er gedurende meerdere jaren geen nieuwe versie wordt geïmplementeerd omdat er onvoldoende waarde toevoegende verbeteringen zijn die de inspanningen, nodig om een nieuwe versie life te krijgen, rechtvaardigen. Anderzijds moet er ook een prikkel zijn voor gebruikers om de nieuwste versie te implementeren.
## Implementatierichtlijnen voor de beheerder en voor leveranciers van software
Bij het opstarten van nieuwe projecten dienen raamwerk en engine te passen binnen een van de ondersteunde versies van de standaard.
De door de beheerder niet meer ondersteunde versies van de standaard blijven geldig. De beheerorganisatie ondersteunt alleen de huidige en de twee direct daaraan voorafgaande versies. Leveranciers kunnen er voor kiezen oudere versies te blijven ondersteunen.
Het is echter belangrijk dat de beheerder organisaties stimuleert over te gaan naar de actuele versie, gezien de uitgebreidere functionaliteit ten opzichte van oude versies. De periode van 5 jaar dat oude versies ondersteund moeten worden, zijn ruim genoeg om bestaande projecten te migreren. Projecten upgraden is altijd een handmatige activiteit. Er worden implementatierichtlijnen meegegeven bij het verschijnen van een nieuwe versie die beschrijven wat gedaan moet worden om de bestaande projecten over te zetten.
