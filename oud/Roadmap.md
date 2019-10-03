### Roadmap

Een roadmap zou er in kunnen voorzien dat deze oplegger wordt losgekoppeld van de VISI-Systematiek en als een eerste versie van een nieuwe DEMO-Implementatie-Systematiek verder ontwikkeld kan worden. De volgende stappen zouden vervolgens genomen kunnen worden:

- Andere oplossing voor Passive berichten (bijv weglaten, alleen explicit state berichten opnemen in raamwerk en via de opvolging van transaction phases weet je welk bericht wanneer moet voorkomen)
- Andere oplossing voor MITT's (bijv weglaten, met transaction_id en transaction_phase verbinding maken met andere transacties/ subtransacties maken) - hiervoor moet de transactionphase op de messagetype ingesteld kunnen worden (ipv mit)
- Vastleggen van het gebruik van een standaard property reactietermijn
- Viewerfunctie op basis van rol