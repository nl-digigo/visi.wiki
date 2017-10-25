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

### 3.2.1 Verplichte transactiefases
The use of TransactionPhase for MITT is mandatory, and has predefined values (REQUESTED, PROMISED, STATED, ACCEPTED, QUITTED, DECLINED, REJECTED, STOPPED).

<TransactionPhaseType id="TPT_DEMO_STATE_ACCEPTED">
	<description>ACCEPTED</description>
</TransactionPhaseType>
<TransactionPhaseType id="TPT_DEMO_STATE_DECLINED">
	<description>DECLINED</description>
</TransactionPhaseType>

## 3.3. DEMO Herroepingen vastleggen in een VISI raamwerk
Door het concept van om en om berichten verzenden los te laten kunnen ook herroepingen gemodeleerd worden in een VISI raamwerk. Het complete tranactiepatroon dat daarmee wordt gerealiseerd maakt het bouwen van raamwerken echter onoverzichtelijk en zeer arbeidsintensief. In deze oplegger is er daarom gekozen om de 4 herroepingspatronen als losse transacties te modeleren en aan software bouwers een richtlijn te verstrekken hoe met deze losse transacties om te gaan.
De 4 herroepingen zijn REVOKE REQUEST, REVOKE PROMISE, REVOKE STATE en REVOKE ACCEPT. Deze dienen als volgt gemodeleerd te worden in een raamwerk.

![Revoke patterns](https://github.com/bimloket/visi/blob/master/WIKI%20docs/revoke%20patterns.png)

**Richtlijn voor raamwerkbouwers:**
In het basis raamwerk voor DEMO met VISI zijn voorbeelden van de REVOKE transacties vastgelegd conform DEMO 3. Het is de bedoeling deze ongewijzigd te laten. De REVOKE berichten hebben steeds dezelfde berichtinhoud (CE's en SE's). De berichten hebben de volgende messagetypes (MT_Revoke_Accept, MT_Revoke_Promise, MT_Revoke_Request, MT_Revoke_State, MT_Allow, MT_Refuse). Alleen deze messagetype zullen door de software worden herkend.
Indien de raamwerkbouwer deze herroepingen niet wil toestaan dan kan er voor gekozen worden ze niet op te nemen in het raamwerk. Herroepingen moeten dan buiten VISI om plaatsvinden.

**Richtlijnen voor softwarebouwers:**
Indien één of meerdere herroepingen in een raamwerk gemodeleerd zijn dan dient de software deze herroepingen op het juiste moment aan de gebruiker aan te bieden. Dit betekent dat een REVOKE REQUEST alleen bij een REQUEST bericht, etc, zal worden aangeboden. De REVOKE transactie wordt vervolgens als een subtransactie gekoppeld aan het bericht waarbij de REVOKE transactie is aangeroepen. Dus als een REVOKE STATE (Tr) wordt aangeroepen bij een STATE bericht in T1 dan wordt het STATE bericht de parent van Tr. Dit wordt vastgelegd door in de property initiatingmessageID van het REVOKE bericht te verwijzen naar de MITT van het bericht waarin de REVOKE is aangeroepen. Dus in bovenstaand voorbeeld staat in de MITT van het REVOKE bericht als initiatingmessageID het MittID| van het STATE bericht van transactie Tr.
We kunnen in dit geval geen gebruik maken van OpenSecundaryTransactionsAllowed = "True" om af te dwingen dat de REVOKE transactie Tr wordt afgehandeld voordat  T1 verder gaat. Om deze reden moet de softwarebouwer de software zo maken dat eerst de REVOKE Tr wordt afgehandeld voordat T1 verder gaat.
Omdat REVOKE transacties als losse transacties zijn gemodeleerd zijn er geen 'lijntjes' van MT_Allow of MT_Refuse berichten naar de transactie T1. Het vervolgbericht in T1 dat na een ALLOW of REFUSE aan de gebruiker wordt aangeboden kan als volgt worden bepaald.

Bij ontvangst van een bericht MT_Allow, kijk in de ontvangen transactie naar het voorgaande bericht om te bepalen of het een revoke van een request, promise, state of accept is. Er zijn nu 5 mogelijkheden:
1. revoke request -> allow, de transactie gaat met het bericht met transactiefase 'Quit'
2. revoke promise -> allow, de transactie gaat met het bericht met transactiefase 'Decline'
3. revoke state -> allow, de transactie gaat verder met het bericht met transactiefase 'Promise'
4. revoke accept -> allow, de transactie gaat verder met het bericht met transactiefase 'State'
5. revoke -> refuse, de transactie gaat verder waar ze was voordat het revoke bericht werd verzonden

Samengevat:
- REVOKE berichten hebben vaste messagetypes (MT_Revoke_Accept, MT_Revoke_Promise, MT_Revoke_Request, MT_Revoke_State, MT_Allow, MT_Refuse)
- REVOKE alleen aanroepen vanaf het bijbehorende bericht (REVOKE RQUEST bij REQEST, etc)
- REVOKE transacties worden subtransacties van de transacties waaruit ze zijn aangeroepen. Dit wordt vastgelegd met de property initiatingmessageID 
- REVOKE (sub)transacties worden eerst afgehandeld voordat de aanroepende transactie verder gaat.
- REVOKE (sub)transacties gelden altijd voor alle transacties indien ze in het raamwerk aanwezig zijn.
_ REVOKE (sub)transacties worden op de hierboven vastgelegde wijze afgehandeld.