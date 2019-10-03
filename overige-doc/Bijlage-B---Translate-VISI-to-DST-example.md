# Voorbeeld: Omzetten UAV2012 Wijzigingen transactie naar DEMO standaard transactiepatroon

Originele VISI transacties:

TR_01 Aanleveren: melding van een wijziging - van OG_1 (blauw, initiator) naar ON_1 (rood, executor)
TR_02 Oordeelverzoek: offerte wijziging - van OG_1 (blauw, initiator) naar OG_2 (rood, executor)
TR_03 Adviesverzoek: (offerte) wijziging - van OG_2 (blauw, initiator) naar OG_3 (rood, executor)

![Original VISI transaction pattern](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_origineel.jpg)

Identificeren van DEMO fases in de VISI transactie:

![DEMO phases identified in original VISI pattern](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties.jpg)

Opmerkingen bij het identificeren van DST fases in bestaande UAV2012 wijzigingen transacties:
-	De hoofdtransactie bestaat uit meerdere DEMO transacties
-	Subtransacties zoals oordeelverzoeken of adviesverzoeken bestaan in VISI raamwerken vaak uit minder fases (bijv alleen request en state), in dit voorbeeld wordt er vanuit het oordeel nog geen route in de hoofdtransactie voor gedefinieerd. Bijv bij een mandaat zou je kunnen zien dat er vanuit de subtransactie al aangegeven wordt in welk bericht je in de hoofdtransactie uit komt- nu kun je het oordeel naast je neer leggen.
-	Niet alle fases komen voor als bericht (bijv geen promise, geen stop in “DEMO_TR_01”)
-	Sommige fases komen vaker voor per transactie (bijv “DEMO_TR_03_STATE”), omdat de inhoud van het bericht kan verschillen (betaalbaarstelling per termijn of als losse opdracht)
-	Betaalbaarstelling kan op 3 verschillende manieren, meteen het totaal, gedeeltelijk en na de gedeeltes een eindtermijn. Dit zijn nu 3 verschillende transacties omdat het resultaat anders is, ook omdat je anders niet meerdere requests met andere inhoud kan doen. Maar eigenlijk lijken deze transacties heel erg op elkaar. Wanneer splits je transacties uit? Als het product/resultaat anders is. Is een ander bedrag een ander resultaat? Is een andere manier van boekhoudkundig verwerken een ander resultaat? (op termijn op als losse opdracht)
-	De “DEMO_TR_03_04_05_QUIT - Intrekken: wijziging door ON” is 1 bericht in het VISI raamwerk, in een DEMO raamwerk zouden dit er 3 zijn, 1 per DEMO transactie
-	Naamgeving van berichten zou beter moeten aansluiten bij het resultaat/product van de DEMO transactie- bijv “DEMO_TR_03_04_05_QUIT - Intrekken: wijziging door ON”, zou moeten zijn “Intrekken: betaalbaarstelling door ON”.

DEMO transactie 01 (DEMO_TR_01_Wijziging_geakkoordeerd)

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 01](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_01.jpg)

DEMO transactie 01 inclusief passive (dummy) berichten

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 01 + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_01_DEMO.jpg)

DEMO transactie 03 (DEMO_TR_03_Betaalbaarstelling_totaal_afgegeven)

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 03](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_03.jpg)

DEMO transactie 03 inclusief passive (dummy) berichten

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 03 + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_03_DEMO.jpg)

DEMO transactie 03a inclusief passive (dummy) berichten- uitgesplitst in a en b omdat er verschillende State opties zijn, waarbij de inhoud van het bericht kan verschillen ook al is het resultaat hetzelfde

DEMO_TR_03a_Betaalbaarstelling_totaal_op_termijn

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 03a + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_03a_DEMO.jpg)

DEMO transactie 03b inclusief passive (dummy) berichten- uitgesplitst in a en b omdat er verschillende State opties zijn, waarbij de inhoud van het bericht kan verschillen ook al is het resultaat hetzelfde

DEMO_TR_03b_Betaalbaarstelling_totaal_losse_opdracht

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 03b + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_03b_DEMO.jpg)

DEMO transactie 04 (DEMO_TR_04_Betaalbaarstelling_gedeeltelijk_afgegeven)

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 04](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_04.jpg)

DEMO transactie 04 inclusief passive (dummy) berichten

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 04 + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_04_DEMO.jpg)

DEMO transactie 04a inclusief passive (dummy) berichten- uitgesplitst in a en b omdat er verschillende State opties zijn, waarbij de inhoud van het bericht kan verschillen ook al is het resultaat hetzelfde

DEMO_TR_04a_Betaalbaarstelling_gedeeltelijk_op_termijn

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 04a + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_04a_DEMO.jpg)

DEMO transactie 04b inclusief passive (dummy) berichten- uitgesplitst in a en b omdat er verschillende State opties zijn, waarbij de inhoud van het bericht kan verschillen ook al is het resultaat hetzelfde

DEMO_TR_04b_Betaalbaarstelling_gedeeltelijk_losse_opdracht

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 04b + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_04b_DEMO.jpg)

DEMO transactie 05 (DEMO_TR_05_Betaalbaarstelling_eindtermijn_afgegeven)

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 05](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_05.jpg)

DEMO transactie 05 inclusief passive (dummy) berichten

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 05 + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_05_DEMO.jpg)

DEMO transactie 05a inclusief passive (dummy) berichten- uitgesplitst in a en b omdat er verschillende State opties zijn, waarbij de inhoud van het bericht kan verschillen ook al is het resultaat hetzelfde

DEMO_TR_05a_Betaalbaarstelling_eindtermijn_op_termijn

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 05a + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_05a_DEMO.jpg)

DEMO transactie 05b inclusief passive (dummy) berichten- uitgesplitst in a en b omdat er verschillende State opties zijn, waarbij de inhoud van het bericht kan verschillen ook al is het resultaat hetzelfde

DEMO_TR_05b_Betaalbaarstelling_eindtermijn_losse_opdracht

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 05b + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_05b_DEMO.jpg)

DEMO transactie 06 (DEMO_TR_06_Oordeel_consequenties_gegeven)

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 06](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_06.jpg)

DEMO transactie 06 inclusief passive (dummy) berichten

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 06 + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_06_DEMO.jpg)

DEMO transactie 07 (DEMO_TR_07_Advies_consequenties_gegeven)

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 07](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_07.jpg)

DEMO transactie 07 inclusief passive (dummy) berichten

![Splitting up the VISI transaction in seperate DEMO transactions, DEMO TR 07 + passive](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_TR_07_DEMO.jpg)

Totaal scenario van alle uitgesplitste DEMO compatible transacties met dummy berichten

![Complete scenario of VISI transactions translated to DEMO standard transactions](https://github.com/bimloket/visi/blob/b7d92e1a3dfc09abfb6beccfb4bcc053a570e9d5/WIKI%20docs/Wijziging_transactie_UAV2012_met_DEMO_transacties_opgesplitst.jpg)

Opmerkingen bij het uitsplitsen van de VISI transactie in DEMO transacties:
-	“DEMO_TR_02_Wijziging_uitgevoerd” zit niet in het scenario omdat een bericht anders dubbel voorkomt in het scenario (“DEMO_TR_01_ACCEPT - DEMO_TR_02_REQUEST - Goedkeuring: (financiele) consequenties wijziging / start uitvoering”)
-	Het bericht “DEMO_TR_03_04_05_QUIT - Intrekken: wijziging door ON” komt nu 3 keer voor om de DEMO transacties compleet te maken

Opmerkingen bij het DEMO compatible maken van de opgesplitste DEMO/VISI transacties:
-	Revoke “DEMO_TR_01_REVOKE REQUEST - Intrekken: wijziging” is uit de transactie gehaald omdat revokes automatisch beschikbaar zijn
-	“DEMO_TR_01_ACCEPT - DEMO_TR_02_REQUEST - Goedkeuring: (financiele) consequenties wijziging / start uitvoering” is hernoemd tot “DEMO_TR_01_ACCEPT - Goedkeuring: (financiele) consequenties wijziging”
-	Je kunt in het model van “DEMO_TR_01” niet meer meteen van request naar state gaan, hier zit nu een promise tussen- de software slaat dit bericht over omdat het op passive staat (waardoor de gebruiker dus wel gewoon van request naar state kan gaan)
-	Bij “DEMO_TR_03_Betaalbaarstelling_totaal_afgegeven” heb je nu 2 keer een request bericht zodat dit overeen komt met het standaard transactiepatroon in VISI- 1 request als startbericht, 1 request als muteerbaar bericht
-	Het probleem van dubbele states komt vaker voor, bijv als je bij de pizzeria wil betalen kun je met cash betalen of met pin- dit zijn 2 verschillende manieren waarbij er verschillende informatie gewenst is van de betaler. Bij cash geen informatie, bij pin heeft de betaler een pincode nodig. 
-	Door het splitsen van de transacties moet je condities zetten op subtransacties die je maar 1 keer mag starten. Vanuit de VISI transactie kunnen sommige berichten maar 1 keer omdat dat zo in de flow van de transactie is opgenomen, maar subtransacties kun je zo vaak starten als je wil. Dus bijv verzoek betaalbaarstelling totaal moet je maar 1 keer kunnen starten.
 