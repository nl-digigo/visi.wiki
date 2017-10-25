# DEMO happy flow vastleggen in een VISI raamwerk

Binnen VISI worden berichten om en om door Initiator en Executor verzonden. Een deelnemer in een transactie zal dus nooit 2x achter elkaar een bericht verzenden. In de systematiek is dit vastgelegd door bij ieder bericht binnen een transactie (MITT) een waarde InitiatorToExecutor op True of False te zetten.
 
Een DEMO transactie heeft altijd een vast patroon. Daarbij valt op dat zowel de PROMISE als de STATE worden gedaan door de executor. Door bij zowel MITT van de Promise als bij de MITT van de STATE de waarde InitiatorToExecutor op False te zetten kan het DEMO transactie partroon binnen de huidige VISI systematiek worden vastgelegd. Dit kan in theorie al met de eerste versie van de systematiek maar in dit document wordt steeds uitgegaan van systematiek 1.6

![Default transaction pattern](https://camo.githubusercontent.com/6837ea4dc091c850253d73f61d787bf399efb46e/68747470733a2f2f7777772e636f6465706c65782e636f6d2f446f776e6c6f61642f4174746163686d656e74446f776e6c6f61642e617368783f50726f6a6563744e616d653d7669736926576f726b4974656d49643d343738392646696c654174746163686d656e7449643d34303238)

In het getoonde figuur valt op dat er 2x een REQUEST bericht aanwezig is. De reden hiervoor is dat binnen de VISI systematiek een eerste bericht herkend wordt als een bericht dat geen voorafgaand bericht heeft. Omdat er een loop zit tussen REQUEST en DECLINE zou slechts 1 REQUEST bericht onvoldoende zijn omdat er dan immers geen startbericht herkend kan worden.
Een alternatief hiervoor zou zijn om te werken met een INITIALIZE bericht dat een entry point in de transactie  aan zou geven maar verder niet gebruikt zou worden. Om zo dicht als mogelijk bij de huidige sytematiek te blijven is hier niet voor gekozen. Mogelijk dat dit wel in een latere versie gebruikt kan worden

N.B. Also sub transactions use the default pattern, and have two MITTs to represent the starting messagetype (1. MITT without previous from its parent transaction and a property firstMessage=true, 2. MITT with previous DECLINE from sub transaction).

### Verplichte transactiefases
The use of TransactionPhase for MITT is mandatory, and has predefined values (REQUESTED, PROMISED, STATED, ACCEPTED, QUITTED, DECLINED, REJECTED, STOPPED).

<TransactionPhaseType id="TPT_DEMO_STATE_ACCEPTED">
	<description>ACCEPTED</description>
</TransactionPhaseType>
<TransactionPhaseType id="TPT_DEMO_STATE_DECLINED">
	<description>DECLINED</description>
</TransactionPhaseType>
