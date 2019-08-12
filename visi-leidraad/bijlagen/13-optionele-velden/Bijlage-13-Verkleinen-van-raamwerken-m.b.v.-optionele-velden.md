# Verkleinen van raamwerken m.b.v. optionele velden

Doel is raamwerken (xml en xsd) compacter te maken. Dit is gunstig voor VISI gebruikers, omdat een omvangrijk en inefficiënt raamwerk leidt tot vertraging in de afhandeling van VISI-berichten en het gebruik van VISI-software. Een compacter en efficiënter raamwerk resulteert in vergrootte schaalbaarheid en snelheid van VISI-software. Bijkomend voordeel is de leesbaarheid van raamwerken en VISI-berichten vergroot wordt.

In de praktijk verandert er weinig:

* In VISI Standaard versie 1.2 kunnen veel verplichte eigenschappen uiteindelijk toch leeg
gelaten worden, omdat het een eigenschap van type string betreft (bijvoorbeeld
<interfaceType></interfaceType>).
* In VISI Standaard versie 1.2 is een groot aantal eigenschappen optioneel (bijvoorbeeld
basePoint, category, helpInfo, language : OPTIONAL STRING;). Deze optionele eigenschappen
kunnen wel gebruikt worden.
* In VISI Standaard versie 1.3 kan het aantal optionele eigenschappen uitgebreid worden.[1](#voetnoten)

Het is belangrijk om onderscheid te maken tussen VISI Standaard Part 1 en Part 2 (de lagen 2 en 5). Part 1 behelst de inhoud van het VISI-raamwerk. Part 2 betreft de inhoud van de VISI-berichten en - projectspecifiek bericht.

## Part 1 (_2.exp): VISI-raamwerk

| Type                     | Optioneel te maken eigenschappen |
| ------------------------ | -------------------------------- |
| Alle elementen           | userLaMu                         |
|                          | dateLaMu                         |
|                          | state                            |
|                          | startDate                        |
|                          | endDate                          |
|                          |                                  |
| SimpleElementType        | interfaceType                    |
|                          |                                  |
| MessageInTransactionType | requiredNotify                   |
|                          | received                         |
|                          | send                             |
|                          | group                            |


## Part 2 (_5.exp): VISI-berichten en -projectspecifiek bericht

| Type                         | Optioneel te maken eigenschappen |
| ---------------------------- | -------------------------------- |
| Alle elementen               | userLaMu                         |
|                              | dateLaMu                         |
|                              | state                            |
|                              |                                  |
| AppendixTemplate             | documentIdentification           |
|                              | documentVersion                  |
|                              | documentReference                |
|                              | startDate                        |
|                              | endDate                          |
|                              | appendixGroup                    |
|                              |                                  |
| MessageTemplate              | dateRead                         |
| MessageInTransactionTemplate | dateSend                         |
|                              | dateRead                         |
|                              |                                  |
| AppendixGroup                | group                            |

## Testresultaat

### Raamwerk voor

* 600 KB
* Fragment m.b.t leesbaarheid

```xml
<ComplexElementType id="CeDocumentAttributen">
    <description>Documentgegevens</description>
    <startDate>2008-10-08</startDate>
    <endDate>2008-10-08</endDate>
    <state>-</state>
    <dateLaMu>2009-11-10</dateLaMu>
    <userLaMu>ALFAmail</userLaMu>
    <language>onbekend</language>
    <category>-</category>
    <helpInfo>Gegevens van een document</helpInfo>
    <simpleElements>
        <SimpleElementTypeRef idref="documentNaam" />
        <SimpleElementTypeRef idref="documentKenmerk" />
        <SimpleElementTypeRef idref="versieNummer" />
        <SimpleElementTypeRef idref="documentSoort" />
        <SimpleElementTypeRef idref="disciplineType" />
    </simpleElements>
</ComplexElementType>

<MessageInTransactionType id="MITT1_Verzoek_advies_korting">
    <requiredNotify>0</requiredNotify>
    <dateLaMu>2009-11-10</dateLaMu>
    <userLaMu>ALFAmail</userLaMu>
    <received>0</received>
    <send>0</send>
    <state>active</state>
    <initiatorToExecutor>true</initiatorToExecutor>
    <message>
        <MessageTypeRef idref="Verzoek_advies_korting" />
    </message>
    <transaction>
        <TransactionTypeRef idref="T8_04_Verzoek_Advies_ADV" />
    </transaction>
    <transactionPhase>
        <TransactionPhaseTypeRef idref="verzocht" />
    </transactionPhase>
    <group>
        <GroupTypeRef idref="standaardGroep" />
    </group>
</MessageInTransactionType>
```

### Raamwerk na

* 380 KB (37% minder)
* Fragment m.b.t. leesbaarheid

```xml
<ComplexElementType id="CeDocumentAttributen">
    <description>Documentgegevens</description>
    <simpleElements>
        <SimpleElementTypeRef idref="documentNaam" />
        <SimpleElementTypeRef idref="documentKenmerk" />
        <SimpleElementTypeRef idref="versieNummer" />
        <SimpleElementTypeRef idref="documentSoort" />
        <SimpleElementTypeRef idref="disciplineType" />
    </simpleElements>
</ComplexElementType>

<MessageInTransactionType id="MITT1_Verzoek_advies_korting">
    <initiatorToExecutor>true</initiatorToExecutor>
    <message>
        <MessageTypeRef idref="Aanbod_weekrapport" />
    </message>
    <transaction>
        <TransactionTypeRef idref="T2_06_Weekrapporten_PLB-AN" />
    </transaction>
</MessageInTransactionType>
```

## Voetnoten

1. Deze wijziging is pas laat aan versie 1.3 toegevoegd. Helaas te laat om ook meegenomen te kunnen worden in de DIS ballot van IDM-2 (ISO 29481-2). Dit betekent dat VISI 1.3 en IDM-2 op dit punt nu verschillen. Software implementaties zullen hier dus rekening mee moeten houden.
