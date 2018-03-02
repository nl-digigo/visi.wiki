Deze bijlage bevat een aantal voorstellen voor het valideren van raamwerken die DEMO gebaseerd zijn. Er zijn 2 sets met regels, 1 set met regels waarbij wordt uitgegaan van passive berichten en 1 set met regels waarbij er geen passive berichten zijn omdat deze berichten niet in het raamwerk aanwezig zijn.

## uitgangspunten: 
* een MITT bevat geen (startbericht), een of meer MITTPrevious
* check alle MITT's

## 1. Met passive berichten
* bekijk per MITT iedere MITTPrevious regel
* controleer of alle typen van de MITT (request, decline etc) aanwezig zijn
* kijk of alle volgende regels waar zijn
* Als de MITT = Request en MITTPrevious = Decline
* Als de MITT = Decline en MITTPrevious = Request
* Als de MITT = Quit en MITTPrevious = Decline
* Als de MITT = Promise en MITTPrevious = Request
* Als de MITT = State en MITTPrevious = Promise
* Als de MITT = Reject en MITTPrevious = State
* Als de MITT = Stop en MITTPrevious = Reject
* Als de MITT = Accept en MITTPrevious = State

### regels om de Passive MITT's te controleren:
* Als de MITT = Quit dan moet de MITT van Decline Passive zijn
* Als de MITT = Request en de Request heeft geen MITTPrevious binnen hetzelfde TransactieType dan moet de de MITT van Decline Passive zijn
* Als de MITT = Decline en MITTPrevious = Request en de Request heeft geen MITTPrevious binnen hetzelfde TransactieType dan moet de de MITT van Request Passive zijn

* Als de MITT = Stop dan moet de MITT van Request Passive zijn
* Als de MITT = State en de State als MITTPrevious niet Promise dan moet de de MITT van Reject Passive zijn
* Als de MITT = Reject en MITTPrevious = State en de State heeft als MITTPrevious niet Promise dan moet de de MITT van Reject Passive zijn

## 2. Zonder Passive berichten
* bekijk per MITT iedere MITTPrevious regel
* controleer of er een MITT van het type State aanwezig is
* kijk of alle volgende regels waar zijn
* Als de MITT = Request en (MITTPrevious = Niets of MITTPrevious = Decline)
* Als de MITT = Decline en MITTPrevious = Request
* Als de MITT = Quit en MITTPrevious = Decline
* Als de MITT = Promise en (MITTPrevious = Niets of MITTPrevious = Request)
* Als de MITT = State en (MITTPrevious = Niets of MITTPrevious = Request)
* Als de MITT = State en MITTPrevious = Promise
* Als de MITT = Reject en MITTPrevious = State
* Als de MITT = Stop en MITTPrevious = Reject
* Als de MITT = Accept en MITTPrevious = State