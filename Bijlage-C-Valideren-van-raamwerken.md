Deze bijlage bevat een aantal voorstellen voor het valideren van raamwerken die DEMO gebaseerd zijn. Er zijn 2 sets met regels, 1 set met regels waarbij wordt uitgegaan van een raamwerk met passive berichten en 1 set met regels voor raamwerken waarin er geen passive berichten zijn, omdat deze berichten niet in het raamwerk aanwezig zijn.

## uitgangspunten: 
* een MITT bevat geen (startbericht), een of meer MITT.previous
* check alle MITT's

## 1. Met passive berichten
* controleer of per TransactionType of alle statussen (Request, Decline, etc) aanwezig zijn
* controleer per MessageInTransactionType (MITT) of iedere MITT.previous een correcte waarde heeft
* * doe dit door te controleren of beide voorwaarden per regel waar zijn of beide voorwaarden per regel onwaar zijn
* * MITT = Request en MITT.previous = Decline
* * MITT = Decline en MITT.previous = Request
* * MITT = Quit en MITT.previous = Decline
* * MITT = Promise en MITT.previous = Request
* * MITT = State en MITT.previous = Promise
* * MITT = Reject en MITT.previous = State
* * MITT = Stop en MITT.previous = Reject
* * MITT = Accept en MITT.previous = State

### regels om de Passive MITT's te controleren:
* Er moet altijd minimaal 1 Active bericht zijn

* Als de MITT = Request passive is en de Request heeft geen MITTPrevious binnen hetzelfde TransactieType dan moet de de MITT van Decline Passive zijn en de MITT van de Quit moet Passive zijn
* Als de MITT = Decline Passive is en MITTPrevious = Request en de Request heeft geen MITTPrevious binnen hetzelfde TransactieType dan moet de de MITT van Request Passive zijn

* Als de MITT = State Passive is en de State als MITTPrevious niet Promise dan moet de de MITT van Reject Passive zijn en de MITT van de Stop moet Passive zijn
* Als de MITT = Reject Passive is en MITTPrevious = State en de State heeft als MITTPrevious niet Promise dan moet de de MITT van Reject Passive zijn
![Verkort transactiepatroon met passive berichten](https://github.com/bimloket/visi/blob/master/WIKI%20docs/Verkort_transactiepatroon_met_passive_berichten.png?raw=true)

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

![Alleen actieve berichten](https://raw.githubusercontent.com/bimloket/visi/6c8164ade647d5742a88f574f9ede2f7c90af3fa/WIKI%20docs/Verkort%20transactiepatroon%20zonder%20passive%20berichten.png)