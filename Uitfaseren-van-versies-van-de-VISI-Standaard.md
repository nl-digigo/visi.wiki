## Bindende richtlijn
De beheerorganisatie van de VISI Standaard ondersteunt de actuele en twee voorgaande versies van de VISI Standaard met een maximum periode van vijf jaar. De keuze voor het ondersteunen van drie versies gedurende een periode van vijf jaar is ingegeven door de feiten a) dat de maximale release frequentie van een nieuwe versie eenmaal per jaar is, maar b) het ook voorkomt dat er gedurende meerdere jaren geen nieuwe versie vrijgegeven wordt.

Voor lopende projecten kunnen stakeholders (gebruikers, consultants en software leveranciers) er voor kiezen een versie van de VISI Standaard ouder dan 5 jaar te blijven gebruiken, maar deze versie wordt **niet** ondersteund door de beheerorganisatie.

Voor nieuwe projecten is er geen keuze. Nieuwe projecten moeten gestart worden met de actuele (of een van de twee voorgaande versies) van de VISI Standaard met een maximum periode van vijf jaar terug.


## Achtergrond
VISI is een open standaard die voorkomt op de ["Pas-toe-of-leg-uit-lijst"](https://www.forumstandaardisatie.nl/open-standaarden/lijst/verplicht) van het Forum voor Standaardisatie (FvS). Een van de beheereisen van FvS is backwards compatibility, en tijdens intake door FvS van de VISI Standaard is het onderwerp backwards compatibility toegevoegd aan de documentatie. In de [wijzigingenlijst](https://github.com/bimloket/visi/wiki/2.-De-belangrijkste-wijzigingen-in-de-VISI-systematiek) bij versie 1.4 wordt backwards compatibility als volgt gedefinieerd: 
Onder het "backwards compatible" zijn van een nieuwe VISI-standaard wordt verstaan, dat de werking van de nieuwe VISI-standaard (en/of een raamwerk volgens deze standaard) minimaal dezelfde werking heeft als de vorige versie van de VISI-standaard (en/of een raamwerk volgens deze standaard).
Met andere worden indien er functionaliteit verloren gaat, of indien gedrag wijzigt, is er geen backwards compatibility.

## Praktijksituaties
In deze notitie wordt eerst beschreven wat dit voor stakeholders betekent, en vervolgens hoe met het uitfaseren van oude versies omgegaan kan worden. Voor actieve projecten betreft dit een advies.

Om de VISI Standaard in de praktijk toe te passen zijn twee onderdelen cruciaal, te weten 1) het raamwerk en 2) de software. Voor beiden geldt dat ze voldoen / gecertificeerd zijn voor een bepaalde versie van de standaard.

Wat de impact is van een nieuwe versie (en het uitfaseren van een versie), wordt uitgewerkt aan de hand van drie situaties waarbij een organisatie gebruikt maakt van een combinatie van raamwerk en software, waarbij:
1.	raamwerk en software een oude en dezelfde versie betreffen;
2.	raamwerk en software een oude en dezelfde versie betreffen, en de organisatie de nieuwste versie van de software gaat toepassen;
3.	raamwerk en software een oude en dezelfde versie betreffen, en de organisatie de nieuwste versie van het raamwerk (conform de actuele versie van de VISI-standaard) gaat toepassen.

### 1. Geen upgrade - raamwerk en software volgens een oude versie van de VISI Standaard
Indien de toegepaste versie van VISI Standaard niet ondersteund wordt door de beheerorganisatie, mogen er **geen nieuwe** projecten gestart met het raamwerk en software, maar is situatie 2 of 3 van toepassing.
Wel is het mogelijk om bestaande, actieve projecten te continueren met raamwerk en software, maar dan zonder ondersteuning van beheerorganisatie.

Indien de toegepaste versie van VISI Standaard ondersteund wordt door de beheerorganisatie, mogen er nieuwe projecten gestart en bestaande projecten gecontinueerd worden met het raamwerk en software. Er zijn geen acties noodzakelijk.

### 2. Raamwerk upgraden - raamwerk volgens de actuele versie van de VISI Standaard
Het raamwerk upgraden naar de actuele versie van de VISI Standaard heeft als gevolg dat de software ook geupgrade moet worden naar de gecertificeerde versie. Nieuwe projecten starten met het geupgrade raamwerk en gecertificeerde software.

Bij het uitkomen van een nieuwe versie van de VISI Standaard worden implementatierichtlijnen gegeven wat er moet gebeuren in bestaande projecten om over te stappen (upgraden) naar een raamwerk conform de actuele versie van de VISI Standaard.

Het geval dat een bestaand project een niet ondersteunde versie van de VISI Standaard toepast, moet nader uitgewerkt worden. Vragen die voor deze situatie gelden zijn: Moeten en / of kunnen berichten geupgrade worden naar de actuele versie? Of moet een VISI-archief (bestandsexport) aangemaakt worden? Een verstuurd bericht (met attachments), de confirmation en het bijbehorende raamwerk moeten in het originele formaat bewaard en gearchiveerd worden. Het converteren van deze verstuurde informatie naar een ondersteunde versie van de VISI Standaard is niet zonder meer mogelijk en te garanderen zonder informatieverlies. Vanwege audit-trail en rechtsgeldigheid moet de informatie in het originele formaat overlegd worden. Het archiveren van een bestaand project - die een niet ondersteunde versie van de VISI Standaard toepast - zorgt voor een backup van de originele data. Daarnaast staat het vrij om voor andere doeleinde de data te converteren naar een ander formaat. Denk aan het converteren van xml naar html voor de leesbaarheid. Echter de backup van de originele data is leidend bij geschillen.

### 3. Software upgraden - software volgens de actuele versie van de VISI Standaard
Indien de software naast de actuele versie ook de twee voorgaande versies (met een maximum periode van vijf jaar) ondersteunt, is upgrade van software voldoende - mits het raamwerk conform een ondersteunde versie van de VISI Standaard is.

Indien het raamwerk niet conform een ondersteunde versie van de VISI Standaard is, dient het raamwerk geupgrade te worden (zie situatie 2) om nieuwe projecten mee te starten.

Indien de toegepaste versie van VISI Standaard ondersteund wordt door de beheerorganisatie, mogen er nieuwe projecten gestart en bestaande projecten gecontinueerd worden met het raamwerk en software. Er zijn geen acties noodzakelijk.

## Certificering en beheer
Een software leverancier wordt gecertificeerd voor een (1) versie van de VISI-standaard. Voor nieuwe software leveranciers zal dit de actuele versie zijn. Voor de twee voorgaande versies is deze software dan niet gecertificeerd.

Van de drie beschreven situaties is 1) niet van belang voor de beheersorganisatie. Situatie 2 geeft de gewenste situatie weer, waarop het beheer van de VISI Standaard is ingericht. Situatie 3 levert geen probleem op.

Het toestaan van oude versies is vanuit beheeroogpunt nodig om te zorgen dat gebruikers een overgangsperiode hebben, en niet gedwongen worden om direct over te stappen naar de actuele versie van de VISI Standaard.

## Implementatie
Bij het opstarten van nieuwe projecten dienen raamwerk en software te passen binnen een van de ondersteunde versies van de standaard.

De door de beheerorganisatie niet meer ondersteunde versies van de VISI Standaard blijven geldig. De beheerorganisatie ondersteunt alleen de actuele en de twee direct daaraan voorafgaande versies. Software leveranciers kunnen er voor kiezen oudere versies te ondersteunen.

Het is belangrijk dat de beheerorganisaties stakeholders stimuleert over te gaan naar de actuele versie. De periode van vijf jaar dat versies ondersteund worden, is ruim genoeg om bestaande raamwerk en software te upgraden.

Bestaande projecten upgraden is een verhaal apart. Er worden implementatierichtlijnen meegegeven bij het verschijnen van iedere nieuwe versie van de VISI Standaard. Deze implementatierichtlijnen beschrijven wat gedaan moet worden met de bestaande projecten ten aanzien van raamwerk en project specifiek bericht.