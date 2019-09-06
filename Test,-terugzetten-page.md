Testscenario's
michonmaas edited this page on 10 May · 9 revisions
De figuren van onderstaande scenario's zijn opgesteld in Microsoft Visio 2003. Het bronbestand is: Scenarios_vsd.zip

VISI-raamwerk
Het raamwerk bevat vier transactietypen:

- t1_OpnameBestelling;
- t2_VraagOberAanKok;
- t3_OpdrachtKok;
- t4_VraagKokAanKeukenhulp.

En vier rollen: Klant, Ober, Kok en Keukenhulp.



 

 
Scenario 1
Doel:

Testen op de functionaliteit voor
a) het starten van een transactie
b) het beantwoorden van een bericht
c) het gebruik van verschillende soorten gegevensvelden

Figuur:



Beschrijving:

Ober A vraagt aan Klant K of hij/zij de kaart wil zien.
Bij het invullen van de vraag of de klant de kaart wil zien, worden alle verschillende Base Type velden aangeboden.
Test of de volgende velden als volgt werken:
Boolean
Hier moet een vinkjes veldje  of 0 - 1 of true-false of waar-onwaar staan (verplicht)
Date / Datum
Een datum moet ingevoerd worden (verplicht)
Datetime / Datum en tijd
Datum en tijd moeten ingevuld worden (verplicht)
Time / Tijd
Een tijdstip moet ingevoerd worden (verplicht)
Decimal / Decimaal
Een getal, al dan niet met decimale waarden moet ingevoerd worden (verplicht)
Integer / Geheel getal
Een geheel getal moet ingevoerd worden (verplicht)
Keuzelijst
Een van de waarden "Keuze 1", "Keuze 2" of "Keuze 3" moet ingevoerd worden (verplicht)
String / Vrije tekst
Willekeurige tekens kunnen ingevoerd worden (niet verplicht)
Klant K beantwoordt de vraag met Nee. 

Einde

Scenario 3a
Doel:

Testen op de functionaliteit voor het starten van een bepaald type (sub)transactie, terugkeren naar de (hoofd)transactie, en weer starten van hetzelfde type (sub)transactie.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K plaatst een bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking.
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een niet akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een niet akkoord. Ober A kan het niet akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok Y. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok Y geeft Ober A een akkoord. Kok Y kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok Y niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 3b
Doel:

Testen op de functionaliteit voor het starten van een bepaald type (sub)transactie, terugkeren naar de (hoofd)transactie, meerdere berichten in de hoofdtransactie, en weer starten van hetzelfde type (sub)transactie.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K plaatst een bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking.
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een niet akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een niet akkoord. Ober A kan het niet akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Klant K stelt Ober A een vraag.
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K niet aanpassen.)
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok Y. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok Y geeft Ober A een akkoord. Kok Y kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok Y niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 4a
Doel:

Testen op de functionaliteit voor ElementConditions.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K stelt een vraag aan Ober A.
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K niet aanpassen.)
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 4b
Doel:

Testen op de functionaliteit voor ElementConditions.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K stelt een vraag aan Ober A.
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K niet aanpassen.)
Klant K stelt een tweede vraag aan Ober A. (In de vraagstelling kan Klant K een nieuwe vraag invullen, omdat in het raamwerk de ElementCondition Empty heeft!!!)
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K niet aanpassen.)
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 4c
Doel:

Testen op de functionaliteit voor ElementConditions.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K stelt een vraag aan Ober A.
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K niet aanpassen.)
Klant K stelt een tweede vraag aan Ober A. (In de vraagstelling kan Klant K een nieuwe vraag invullen, omdat in het raamwerk de ElementCondition Empty heeft!!!)
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K niet aanpassen.)
Klant K stelt een derde vraag aan Ober A. (In de vraagstelling kan Klant K de vraag niet invullen, omdat in het raamwerk de ElementCondition geen waarde voor condition heeft!!!)
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K niet aanpassen.)
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 5a
Doel:

Testen op de functionaliteit voor ElementConditions & openSecondaryTransactionsAllowed.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K stelt een vraag aan Ober A.
Ober A stelt een vraag aan Kok Z. (In de vraagstelling kan Ober A de vraag niet aanpassen.)
Kok Z beantwoordt de vraag van Ober A. (In de beantwoording kan Kok Z de vraag van Ober A niet aanpassen.)
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Z niet aanpassen.)
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 5b
Doel:

Testen op de functionaliteit voor ElementConditions & openSecondaryTransactionsAllowed.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K stelt een vraag aan Ober A.
Ober A stelt een vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag niet aanpassen.)
Kok Y beantwoordt de vraag van Ober A. (In de beantwoording kan Kok Y de vraag van Ober A niet aanpassen.)
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Y niet aanpassen.)
Nadat Ober A naar Klant K heeft gecommuniceerd geeft Kok Z alsnog een antwoord aan Ober A. Ober A kan met de ontvangen melding van Kok Z helemaal niets, dus niet communiceren richting Kok Z of Klant K.
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 5c
Doel:

Testen op de functionaliteit voor ElementConditions & openSecondaryTransactionsAllowed.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K stelt een vraag aan Ober A.
Ober A stelt een vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag niet aanpassen.)
Kok Y beantwoordt de vraag van Ober A. (In de beantwoording kan Kok Y de vraag van Ober A niet aanpassen.)
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Y niet aanpassen.)
Klant K stelt een tweede vraag aan Ober A. (In de vraagstelling kan Klant K een nieuwe vraag invullen, omdat in het raamwerk de ElementCondition Empty heeft!!!)
Ober A stelt een tweede vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag niet aanpassen.)
Kok Z beantwoordt de eerste vraag van Ober A. Ober A kan met de ontvangen melding van Kok Z helemaal niets, dus niet communiceren richting Kok Z of Klant K.
Kok Z beantwoordt de tweede vraag van Ober A. (In de beantwoording kan Kok Z de vraag van Ober A niet aanpassen.)
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Z niet aanpassen.)
Nadat Ober A naar Klant K heeft gecommuniceerd geeft Kok Y alsnog een antwoord aan Ober A op de tweede vraag. Ober A kan met de ontvangen melding van Kok Y helemaal niets, dus niet communiceren richting Kok Y of Klant K.
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 5d
Doel:

Testen op de functionaliteit voor ElementConditions & openSecondaryTransactionsAllowed.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K stelt een vraag aan Ober A.
Ober A stelt een vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag niet aanpassen.)
De beantwoording van Kok Y en Z laat op zich wachten. Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K niet aanpassen.)
Klant K stelt een tweede vraag aan Ober A. (In de vraagstelling kan Klant K een nieuwe vraag invullen, omdat in het raamwerk de ElementCondition Empty heeft!!!)
Ober A stelt een tweede vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag niet aanpassen.)
Kok Y beantwoordt de eerste vraag van Ober A. Ober A kan met de ontvangen melding van Kok Y helemaal niets, dus niet communiceren richting Kok Y of Klant K.
Kok Z beantwoordt de eerste vraag van Ober A. Ober A kan met de ontvangen melding van Kok Z helemaal niets, dus niet communiceren richting Kok Z of Klant K.
Kok Y beantwoordt de tweede vraag van Ober A. (In de beantwoording kan Kok Y de vraag van Ober A niet aanpassen.)
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Y niet aanpassen.)
Nadat Ober A naar Klant K heeft gecommuniceerd geeft Kok Z alsnog een antwoord aan Ober A op de tweede vraag. Ober A kan met de ontvangen melding van Kok Z helemaal niets, dus niet communiceren richting Kok Z of Klant K.
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
Einde.

Scenario 6a
Doel:

Testen op de functionaliteit voor een (hoofd)transactie met twee lagen van (sub)transacties.

Figuur:



Beschrijving:
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype niet wijzigen. Klant K krijgt de gevraagde menukaart.
Klant K stelt een vraag aan Ober A.
Ober A stelt een vraag aan Kok Y. (In de vraagstelling kan Ober A de vraag niet aanpassen.)
Kok Y stelt en vraag aan twee keukenhulpen (Keukenhulp N en Keukenhulp O)
Keukenhulp N geeft antwoord aan Kok Y.
Keukenhulp O geeft antwoord aan Kok Y.
Kok Y geeft antwoord aan Ober A als hij een antwoorden van Keukenhulp N en/of O heeft gekregen.
Ober A geeft vervolgens antwoord aan Klant K.
Klant K is tevreden over het antwoord en plaats zijn/haar bestelling bij Ober A.
Ober A plaats de bestelling bij Kok X
Kok X vraagt Keukenhulp P of hij/zij het recept kan opzoeken.
Keukenhulp P zoekt het recept op en geeft antwoord aan Kok X
Kok X heeft nu het recept en kan akkoord geven aan Ober A
Ober A bevestigt de bestelling aan Klant K
Te testen varianten (voorstel Michon Maas):
Variant 1 (initiatie met interne transactie binnen één partij)
Initiatie proces vanuit interne transactie. Dit kan worden bereikt door een specifieke verdeling van rollen tussen verschillende leveranciers/partijen.

Invulling rollen:
Rol Ober A ingevuld door leverancier X
Rol klant K ingevuld door leverancier X
Rol Kok Y ingevuld door leverancier X
Rol Keukenhulp N en O ingevuld door leverancier Y

Variant 2 (initiatie met interne transactie op raakvlak partij)
Initiatie proces vanuit raakvlak tussen leveranciers/partijen.

Invulling rollen:
rol Ober A ingevuld door leverancier X
Rol klant K ingevuld door leverancier Y
Rol Kok Y ingevuld door leverancier Y
Rol Keukenhulp N en O ingevuld door leverancier Y

Variant 3 (initiatie met interne transactie over drie partijen)
Proces met meerdere gekoppelde transacties over drie leveranciers/partijen.

Invulling rollen:
rol Ober A ingevuld door leverancier X
Rol klant K ingevuld door leverancier Y
Rol Kok Y ingevuld door leverancier Y
Rol Keukenhulp N en O ingevuld door leverancier Z

Einde

Scenario 7a
Doel:

Met dit scenario wordt de juiste werking van de “volgordelijkheid van berichten” (sendBefore en sendAfter)  functionaliteit getest.

De ober stuurt een bestelling naar de kok(T3).
Hier mag maar 1 van de aanwezige koks gekozen worden.
De ober mag hierna niet nog een bestelling naar de kok sturen
De kok stuurt een vraag aan de keukenhulp (T4). Dit kan op basis van de vraag van de ober (T2), of de bestelling van de ober (T3).
De keukenhulp stuurt een antwoord in T4. De kok moet nu kunnen kiezen uit de volgende opties:
Als het op basis van een vraag van de ober(T2) was kan hij kiezen uit:
Het antwoord doorsturen naar de ober in T2
Een nieuwe vraag stellen in T4
Melden dat het antwoord niet gebruikt wordt in T4.
Als het op basis van een bestelling van de ober was, kan hij kiezen uit:
Een akkoord of niet akkoord bericht naar de ober in T3
Een nieuwe vraag stellen in T4
Melden dat het antwoord niet gebruikt wordt in T4
Zodra de kok een antwoord naar de ober verzonden heeft in T2 of T3:
Kan de kok geen nieuwe vraag meer naar de keukenhulp sturen in T4
Kan hij iedere keer nog maar 1 afsluitend bericht naar de keukenhulp sturen in T4. Dit bericht correspondeert met het bericht dat naar de ober ging in T2 of T3.
Scenario 8
Doel:

Met dit scenario wordt de juiste werking van het Definiëren van het aantal rijen in een tabel functionaliteit getest. (minOccurs/maxOccurs op child CE)

Alleen transactie (T1)
Ober stuurt de vraag aan de klant of hij de menukaart wil zien
Klant antwoordt “Ja”
Ober stuurt het bericht “Menukaart”
Bij de de tabel “Menukaart” testen dat er niet meer dan 3 ingevuld mogen worden en dat hij leeg verzonden kan worden.
Klant antwoordt met “Bestelling”
Bij de tabel “Inhoud van de bestelling” testen dat er 1 of meer regels ingevuld moeten worden en dat leeg verzenden niet moet kunnen.
Bij de tabel “Inhoud drankbestelling” testen dat er verplicht 1 regel ingevuld moeten worden en dat leeg of meer dan 1 regel niet mag.
Scenario HTTPS test
Het projectspecifiek bericht wordt voorzien van een SOAP Server met http.

Verwacht resultaat:
Het projectspecifiek bericht wordt niet ingelezen/geweigerd.

Sample Data:
Het projectspecifiek bericht "projectspecifiekberichttotenmetbericht_6.xml".

 

Scenario Grote bijlagen
Bij een bericht wordt een zip bestand van 10gb gevoegd. Dit bericht wordt via soap naar een andere server verzonden.

Verwacht resulataat:
Het bericht met de bijlage wordt correct verzonden, de bijlage is op de andere server uit te pakken en de uit de zip gehaalde bestanden zijn leesbaar.

Sample Data:
Ter plekke kan een zip bestand worden aangemaakt.

 

Scenario 9
Doel:

Testen op de functionaliteit voor het verplicht bijvoegen van een bijlage voor een berichttype (appendixMandatory).

Figuur:

Scenario 9 - bijlage verplicht

Beschrijving:

Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
Ober A biedt de menukaart aan die Klant K gevraagd heeft, ZONDER bijlage.

Ober A kan de menukaart NIET aanbieden aan Klant K, omdat hij een bijlage is vergeten toe te voegen.

Vervolgens biedt Ober A de menukaart aan die Klant K gevraagd heeft, MET bijlage.

Ober A kan de menukaart aanbieden aan Klant K, omdat hij een bijlage heeft toegevoegd.

Klant K ontvangt menukaart met bijlage.

Einde.

Scenario 10
Doel:

Testen op de Element conditions in tabellen (Ce normaal / CE parent / CE Child).  Sys 1.6 en hoger

 

Beschrijving:

De ober biedt de menukaart aan
Klant zegt “ja”
Ober vult het menukaart bericht als volgt:
Menukaart (bovenste tabel, controleer dat deze naam “Menukaart ” van het CE leesbaar is).
Vul 2 regels in, alle cellen moeten waarden bevatten.
Dagmenu (middelste tabel, controleer dat deze naam “Dagmenu” van het CE leesbaar is).
Vul 2 regels in, alle cellen moeten waarden bevatten.
Drankenkaart (onderste tabel tabel, controleer dat deze naam “Drankenkaart” van het CE leesbaar is).
Vul 2 regels in, alle cellen moeten waarden bevatten.
Klant reageert met het bericht “vraag”
In de “Menukaart” tabel controleer je:
Of de naam van het CE “Menukaart“ zichtbaar is
De waarden in de kolom Omschrijving en Prijs moeten aan te passen zijn, eerste kolom is niet aanpasbaar. [Naam default fixed / Omschr.  se free in deze parent ce (5)/Prijs se free in child ce (3)]
Er kunnen geen regels verwijderd of toegevoegd worden
Maak de onderste cel “Omschrijving” leeg ter voorbereiding op de volgende contole.
In de “Dagmenu” tabel controleer je:
Of de naam van het CE “Dagmenu” zichtbaar is
Alleen de kolom Naam is nog gevuld en is aanpasbaar. De andere 2 kolommen zijn leeg. [Parent CE dagmenu EMPTY (4)/Naam se FREE in mitt, parent, child, se(15)/Prijs  free in child (3)]
Er kunnen wel regels verwijderd of toegevoegd worden
In de “Drankenkaart” tabel controleer je:
Of de naam van het CE “Drankenkaart” zichtbaar is
De kolommen naam en omschrijving zijn aanpasbaar, de kolom prijs is niet aanpasbaar [FREE op parent en child CE (6) / fixed op parent ce, child CE en SE prijs (7)]
Er kunnen geen regels verwijderd of toegevoegd worden.
Verstuur het bericht
Ober reageert met het bericht “Antwoord”
Contoleer:
er kunnen geen regels verwijderd of toegevoegd worden [FREE op child en parent in verkeerde volgorde dus geen geldige conditie. Inhoud van de menukaart moet parent zijn en menukaart moet child zijn om deze conditie werkend te hebben. (nvt)]
Einde.