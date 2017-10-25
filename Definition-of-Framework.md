## 3.1 Inleiding

In dit hoofdstuk wordt beschreven hoe een DEMO constructiemodel gemodeleerd kan worden in een VISI 1.6 raamwerk. Een belangrijk verschil tussen deze oplegger en de standaard VISI raamwerken is dat iedere transactie exact hetzelfde patroon volgt en dus ook steeds dezelfde volgorde van berichten bevat.

In [3.2](https://github.com/bimloket/visi/wiki/Definition-of-Framework#32-demo-patroon-vastleggen-in-een-visi-raamwerk) wordt beschreven hoe het standaard DEMO transactiepatroon wordt vastgelegd in een VISI raamwerk. Het complete transactiepatroon (inclusief REVOKE's) kan ook op gelijke wijze worden vastgelegd maar om het modeleren van raamwerken eenvoudiger te maken is er voor gekozen om deze herroepingen als losse transacties vast te leggen in een raamwerk. Dit is beschreven in paragraaf 3.3

## 3.2. DEMO patroon vastleggen in een VISI raamwerk

Binnen VISI worden berichten om en om door Initiator en Executor verzonden. Een deelnemer in een transactie zal dus nooit 2x achter elkaar een bericht verzenden. In de systematiek is dit vastgelegd door bij ieder bericht binnen een transactie (MITT) een waarde InitiatorToExecutor op True of False te zetten.
 
Een DEMO transactie heeft altijd een vast patroon. Daarbij valt op dat zowel de PROMISE als de STATE worden gedaan door de executor. Door bij zowel MITT van de Promise als bij de MITT van de STATE de waarde InitiatorToExecutor op False te zetten kan het DEMO transactie partroon binnen de huidige VISI systematiek worden vastgelegd. Dit kan in theorie al met de eerste versie van de systematiek maar in dit document wordt steeds uitgegaan van systematiek 1.6

![Default transaction pattern](https://camo.githubusercontent.com/6837ea4dc091c850253d73f61d787bf399efb46e/68747470733a2f2f7777772e636f6465706c65782e636f6d2f446f776e6c6f61642f4174746163686d656e74446f776e6c6f61642e617368783f50726f6a6563744e616d653d7669736926576f726b4974656d49643d343738392646696c654174746163686d656e7449643d34303238)

In het getoonde figuur valt op dat er 2x een REQUEST bericht aanwezig is. De reden hiervoor is dat binnen de VISI systematiek een eerste bericht herkend wordt als een bericht dat geen voorafgaand bericht heeft. Omdat er een loop zit tussen REQUEST en DECLINE zou slechts 1 REQUEST bericht onvoldoende zijn omdat er dan immers geen startbericht herkend kan worden.
Een alternatief hiervoor zou zijn om te werken met een INITIALIZE bericht dat een entry point in de transactie  aan zou geven maar verder niet gebruikt zou worden. Om zo dicht als mogelijk bij de huidige sytematiek te blijven is hier niet voor gekozen. Mogelijk dat dit wel in een latere versie gebruikt kan worden

N.B. Also sub transactions use the default pattern, and have two MITTs to represent the starting messagetype (1. MITT without previous from its parent transaction and a property firstMessage=true, 2. MITT with previous DECLINE from sub transaction).

## 3.3. DEMO Herroepingen vastleggen in een VISI raamwerk
Door het concept van om en om berichten verzenden los te laten kunnen ook herroepingen gemodeleerd worden in een VISI raamwerk. Het complete tranactiepatroon dat daarmee wordt gerealiseerd maakt het bouwen van raamwerken echter onoverzichtelijk en zeer arbeidsintensief. In deze oplegger is er daarom gekozen om de 4 herroepingspatronen als losse transacties te modeleren en aan software bouwers een richtlijn te verstrekken hoe met deze losse transacties om te gaan.
De 4 herroepingen zijn REVOKE REQUEST, REVOKE PROMISE, REVOKE STATE en REVOKE ACCEPT. Deze dienen als volgt gemodeleerd te worden in een raamwerk.

#plaatje 4 herroepingen

Richtlijn voor raamwerkbouwers:
Indien de raamwerkbouwer deze herroepingen niet wil toestaan dan kan er voor gekozen worden ze niet op te nemen in het raamwerk. Herroepingen moeten dan buiten VISI om plaatsvinden.

Richtlijnen voor softwarebouwers:
Indien één of meerdere herroepingen in een raamwerk gemodeleerd zijn dan dient de software deze herroepingen op het juiste moment aan de gebruiker aan te bieden. Dit betekent dat een REVOKE REQUEST alleen bij een REQUEST bericht, etc, zal worden aangeboden. De REVOKE transactie wordt vervolgens als een subtransactie gekoppeld aan het bericht waarbij de REVOKE transactie is aangeroepen. Dus als een REVOKE STATE (Tr) wordt aangeroepen bij een STATE bericht in T1 dan wordt het STATE bericht de parent van Tr. Dit wordt vastgelegd in door in de PREVIOUS van de MITT van het REVOKE bericht te verwijzen naar de MITT van het bericht waarin de REVOKE is aangeroepen. Dus in bovenstaand voorbeeld staat in de MITT van het REVOKE bericht als PREVIOUS het MittID| van het STATE bericht van transactie Tr.
We kunnen in dit geval geen gebruik maken van OpenSecundaryTransactionsAllowed = "True" om af te dwingen dat de REVOKE transactie Tr wordt afgehandeld voordat  T1 verder gaat. Om deze reden moet de softwarebouwer de software zo maken dat eerst de REVOKE Tr wordt afgehandeld voordat T1 verder gaat.
Samengevat:
- REVOKE alleen aanroepen vanaf het bijbehorende bericht (REVOKE RQUEST bij REQEST, etc)
- REVOKE transacties worden subtransacties van de transacties waaruit ze zijn aangeroepen
- REVOKE (sub)transacties worden eerst afgehandeld voordat de aanroepende transactie verder gaat.



## 3.2.1.  VISI basis

In VISI basis bestaat een raamwerk alleen uit transactiesoorten tussen opdrachtgever en opdrachtnemer. Er kunnen meerdere transactiesoorten zijn. Tussen transactiesoorten zijn geen afhankelijkheden.

De initiator- en executorrol kunnen zowel bij de opdrachtgever als de opdrachtnemer belegd zijn.

Bij een transactie kan aangegeven worden aan welke andere actorrollen het resultaat van de transactie ook bekend wordt gemaakt. Dit betekent dat het aanvaarde transactieresultaat aan de vervullers van de betreffende transactiesoort middels een bericht wordt gezonden. Op een dergelijk bericht kan niet gereageerd worden.

Van elke transactiesoort kan een onbepaald aantal instanties voorkomen.

Er kunnen meerdere opdrachtnemenden zijn.

Iedere actorrol wordt aan 1 of meer functionarissen toegekend met hun naam. Iedere functionaris kan geen, een of meerdere actorrollen vervullen.

Het complete transactiepatroon van DEMO  (Figuur 3) wordt ondersteund. Dat betekent dat er een bericht is voor elk wit vierkantje en de transactie komt daardoor in een toestand die door de witte rondjes wordt weergegeven. Welke actorrol welk bericht kan sturen als de transactie een bepaalde status heeft, wordt afgeleid uit het patroon van  Figuur 3.

Elke actie volgens het complete transactiepatroon wordt uitgevoerd door het zenden van een digitaal bericht. Bij elke actie kan een reden opgegeven worden. Bij de acties die leiden tot een discussietoestand (dc, rj, rv rq, rv pm, rv st, rv ac) is de reden verplicht.

Elke transactie heeft de initiële status, zodat direct het verzoek-bericht door de initiator verzonden kan worden.

Elke instantie van een transactiesoort is altijd in een van de 20 toestanden uit het complete transactiepatroon. Het VISI-raamwerk als systeem beschouwd is daarom een finite state machine.

Discussies worden buiten VISI gevoerd, alleen het resultaat wordt via VISI gecommuniceerd, dat wil zeggen dat ieder bericht een bedoeling heeft volgens het complete transactiepatroon uit  Figuur 3.

Per transactiesoort moet opgegeven kunnen worden welke acties impliciet zijn. Met impliciet wordt bedoeld dat als na een verzoek de belofte altijd gedaan wordt, dan is de belofte impliciet gedaan. De transactie is daarmee in de impliciete status gekomen en het betreffende bericht is verzonden.

### 3.2.1.1. Wijzigingen 

DEMO, de theorie waarop VISI is gebaseerd, heeft voor wijzigingen de mogelijkheid van herroepen (herroepen verzoek, herroepen belofte, herroepen verklaring en herroepen aanvaarding). In de realiteit waarin VISI basis wordt gebruikt, is sprake van een opdrachtgevende en een opdrachtnemende die een bepaalde levering contractueel hebben afgesproken. Dan is er 1 instantie contractlevering. Een contract kan geen over een complexe levering (bv. de levering van een groot GWW-werk). In de praktijk van vandaag lopen vele wijzigingen op verschillende onderdelen van het contract, parallel aan elkaar. Deze allemaal behandelen als herroepingen van het contract wordt als niet-werkbaar beschouwd.

Voor wijzigingen zijn twee aparte transactietypes gedefinieerd:

•	Wijziging geïnitieerd door opdrachtgevende 

•	Wijziging geïnitieerd door opdrachtnemende 

Beide transactietypes worden normaal volgens de DEMO-theorie behandeld. De praktijksituatie waarbij de opdrachtnemende een voorgestelde wijziging eerst meldt, vervolgens na toestemming een technische uitwerking maakt en daarna na toestemming een prijsopgaaf, wordt uitgewerkt door de toestemming tot technische uitwerking en vervolgens tot prijsopgaaf door middel van een afwijzing met als reden ‘toestemming tot technische uitwerking’ resp. ‘toestemming tot prijsopgaaf’ gerealiseerd.

De totale leveringsomvang bestaat uit de levering volgens het contract plus de levering van alle wijzigingen die in de toestand beloofd of verder hebben.

### 3.2.1.2.	Toestand van een transactie
Als er een actie plaats vindt door het zenden van een bericht, krijgt de transactie bij de zender de voorlopige toestand die met de actie bereikt gaat worden. De ontvanger van een bericht bevestigt de ontvangst aan de verzender en geeft de transactie de toestand die met het bericht bereikt wordt. Als de ontvangstbevestiging wordt ontvangen, wordt de toestand bij de zender definitief. Als de ontvangstbevestiging is verwerkt door de zender, heeft de transactie bij beide partijen weer dezelfde toestand.

Een discussietoestand van een transactie moet eerst afgehandeld worden voordat andere berichten voor deze transactie behandeld worden. Andere berichten worden altijd geweigerd. In  Tabel 3 wordt een overzicht gegeven welke acties mogelijk zijn bij een bepaalde toestand van een transactie.

### 3.2.1.3.	Kruisende berichten en volgorde van gebeurtenissen

Omdat de twee via VISI met elkaar communicerende partijen zich elk op een andere locatie en in een ander netwerk bevinden, waar in principe de tijden niet gesynchroniseerd zijn, wordt hier expliciet beschreven hoe kruisende berichten worden vastgesteld en de transactie een eenduidige toestand behoudt. Beschreven wordt wat er moet gebeuren als twee berichten elkaar kruisen, zonder dat de andere partij op de hoogte is dat de ander ook een bericht verstuurt. De theorie gaat er van uit dat beide actoren in een transactie direct en tegelijk op de hoogte zijn van een actie van een van tweeën. Daarom krijgt een transactie als de ene actor een bericht zendt, die transactie bij de zender een voorlopige status die hoort bij het verzonden bericht. Pas als de ontvangstbevestiging van de ander wordt ontvangen, krijgt de transactie de bedoelde toestand. Bij ontvangst van een bericht wordt eerst de toestand gezet en direct daarna wordt de ontvangstbevestiging verstuurd. Zolang een transactie een voorlopige toestand heeft, worden alle berichten, behalve de ontvangstbevestiging, geweigerd. Bij kruisende berichten heeft bij beide partijen de transactie een voorlopige toestand en worden beide kruisende berichten door de respectieve ontvangers geweigerd. Dit wordt aan de zender gemeld met als reden dat berichten elkaar gekruist hebben. De volgorde van berichten in het standaardpatroon ligt eenduidig vast, dus de volgorde van berichten is duidelijk. Kruisende berichten kunnen daarom alleen voorkomen als minstens een van de kruisende berichten een herroeping betreft. Om deze reden is het van een van de actoren de bedoeling dat er een discussietoestand ontstaat. Het is daarom aan te bevelen dat de actoren eerst contact met elkaar opnemen alvorens de actie opnieuw uit te voeren. Dit om te voorkomen dat er meerdere keren sprake is van kruisende berichten.

## 3.2.2.	VISI uitgebreid 

### 3.2.3.1.	Aanvullende eisen 

In de uitgebreide versie van VISI (VISI uitgebreid) geldt VISI basis, behalve het eerste punt.

Daarnaast gelden de volgende regels:

VISI uitgebreid ondersteunt transactiebomen. Dit betekent dat een transactie (afgeleide transactie) gestart kan worden vanuit een van de basis toestanden van een andere transactie (hoofdtransactie). Bij de betreffende toestand van de hoofdtransactie wordt aangegeven welke transactie gestart wordt en of 0, 1 of meer instanties gestart kunnen worden. Als alle afhankelijke transacties in een eindtoestand zijn, kan de hoofdtransactie vervolgd worden. Aangegeven wordt bij de hoofdtransactie op welke basis toestand de wachtconditie geldt.

De constructie van een zelf startende transactie zoals in  Figuur 6 is beschreven wordt ondersteund. Deze constructie valt altijd geheel binnen een organisatie.

Een objectenboom (ook wel bill of material, bom, genoemd) moet als zodanig gedefinieerd kunnen worden. Een objectenboom moet een onbeperkt aantal niveaus diep gedefinieerd kunnen worden. De objectenboom moet tijdens het gebruik van het raamwerk uitgebreid kunnen worden. Òf de opdrachtgever òf de opdrachtnemer kan de objectenboom uitbreiden. In de objectenboom moet per tak het laagste niveau aangegeven kunnen worden wat voor een bepaald raamwerk nog van belang is.

Er is een 1:1-relatie tussen objectenboom en transactieboom, dat wil zeggen dat er voor elk object uit de objectenboom een transactie voorkomt. De ‘diepste’ tak van de objectenboom bepaalt het aantal niveaus dat de transactieboom heeft.

### 3.2.2.2.	Wijzigingen 

In het geval de objectenboom is gedefinieerd wordt een wijziging geïmplementeerd als een herroeping (rv rq, rv pm, rv st of rv ac) van de transactie van het betreffende object.

Als de objectenboom niet is gedefinieerd, wordt het mechanisme zoals beschreven in paragraaf  3.2.1.1  Wijzigingen gebruikt.

### 3.2.3.3.	Werking van herroeping in een transactieboom 

Een herroeping van een transactie betreft de herroepen transactie en alle daarvan afhankelijke transacties. In het hoofdstuk over DEMO (Hoofdstuk  2, DEMO theorie) is per toestand die herroepen wordt, beschreven wat het herroepen inhoudt.

De herroeping van een transactie die de toestand ‘aanvaard’ heeft en die afhankelijke transacties heeft, verloopt als volgt.

Herroeping van het verzoek als de transactie ‘aanvaard’ is Als de initiator het verzoek van een dergelijke transactie herroept en de executor staat de herroeping toe, wordt de transactie ‘teruggedraaid’ tot de toestand ‘verklaard’ (zie hoofdstuk  2 DEMO theorie), vervolgens worden alle afhankelijke transacties teruggedraaid tot de initiële toestand en wordt vervolgens de herroepen transactie ook teruggedraaid tot de initiële status, waarna de initiator een aangepast verzoek doet. Vervolgens kunnen de afhankelijke transacties weer verzocht enz. worden.

Herroeping van de aanvaarding als de transactie ‘aanvaard’ is Als de initiator de aanvaarding herroept, wordt de transactie teruggedraaid tot de toestand ‘verklaard’. Vervolgens zullen een of een aantal afhankelijke transacties teruggedraaid worden tot ‘beloofd’, waarna de afhankelijke transacties met een aangepast resultaat worden ‘aanvaard’. Daarna wordt de transactie weer opnieuw ‘verklaard’ en wordt vervolgens aanvaard door de initiator.

Herroeping van de verklaring als de transactie ‘aanvaard’ is Als de executor de verklaring herroept en de initiator staat dat toe, is de uitwerking als beschreven onder de vorige alinea.

Herroeping van de belofte als de transactie al ‘aanvaard’ is Als de executor zijn belofte wil herroepen, moeten alle eventuele afhankelijke transacties teruggedraaid worden naar de initiële toestand. Dan kan de belofte herroepen worden en als de initiator dat toestaat, wordt de transactie teruggedraaid naar de initiële toestand en doet de initiator het aangepaste verzoek dat in de discussietoestand ‘afgewezen’ is overeengekomen tussen intiator en executor.

### 3.2.3.4.	Delegatie en mandatering 

Delegatie en mandatering zijn begrippen over bevoegdheidsverdeling en -toedeling die bij wet zijn geregeld en zijn dus juridisch gedefinieerde begrippen. Daarnaast wordt mandaat ook in het niet-juridische spraakgebruik gebruikt. Zoals ‘Hoever strekt zijn mandaat om in het kader van project X financiële verplichtingen aan te gaan?’.

Onder delegatie wordt verstaan: het overdragen door een bestuursorgaan van zijn bevoegdheid tot het nemen van besluiten aan een ander die deze onder eigen verantwoordelijkheid uitoefent (artikel 10:13 Awb2). Delegatie heeft tot gevolg dat de gedelegeerde de bevoegdheid in eigen naam gaat uitoefenen. De bevoegdheidsoverdracht gaat zo ver dat het oorspronkelijk bevoegde zijn bevoegdheid verliest (artikel 10:17 Awb).

Onder mandaat wordt verstaan: de bevoegdheid om in naam van een bestuursorgaan besluiten te nemen (artikel 10:1 Awb). Anders dan bij delegatie blijft de bevoegdheid dus bij de mandaatverlener (of: mandans). In aanvulling hierop bepaalt artikel 10:2 Awb dat de mandaatontvanger (of: mandataris) de besluiten neemt namens de mandaatverlener. De mandaatverlener blijft aldus verantwoordelijk en juridisch aanspreekbaar voor de genomen besluiten. Het besluit geldt als een besluit alsof het door het bestuursorgaan zelf is genomen.

DEMO heeft het alleen over verantwoordelijkheid en niet over welke functionaris bekleed is met die verantwoordelijkheid. Als bij verantwoordelijkheid voor (de executie van) een transactie sprake is van delegatie, wordt alleen degene aan wie de bevoegdheid is gedelegeerd de executor van die transactie. Als bij de verantwoordelijkheid (voor de executie van) een transactie sprake is van mandatering, worden zowel degene die het mandaat verleent als degene die het mandaat ontvangt, executoren van de betreffende transactie. Bij mandatering moet dus per instantie van de transactie gekozen worden wie de executorrol vervult.

In geval van niet-juridische mandatering moet bij de transactie de grens van het mandaat aangegeven worden. Bij transacties met een mandaat, moet minimaal 1 executor met volledig mandaat zijn benoemd en er kunnen 0 tot n executoren met beperkt mandaat zijn benoemd.