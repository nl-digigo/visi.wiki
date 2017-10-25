## 3.1 Inleiding

In dit hoofdstuk wordt beschreven hoe een DEMO constructiemodel gemodeleerd kan worden in een VISI 1.6 raamwerk. Een belangrijk verschil tussen deze oplegger en de standaard VISI raamwerken is dat iedere transactie exact hetzelfde patroon volgt en dus ook steeds dezelfde volgorde van berichten bevat.

In [DEMO-happy-flow](https://github.com/bimloket/visi/wiki/DEMO-happy-flow-vastleggen-in-een-VISI-raamwerk) wordt beschreven hoe het standaard DEMO transactiepatroon wordt vastgelegd in een VISI raamwerk. Het complete transactiepatroon (inclusief REVOKE's) kan ook op gelijke wijze worden vastgelegd maar om het modeleren van raamwerken eenvoudiger te maken is er voor gekozen om deze herroepingen als losse transacties vast te leggen in een raamwerk. Dit is beschreven in paragraaf 3.3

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