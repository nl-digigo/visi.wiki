In dit hoofdstuk worden het gegevensmodel van VISI beschreven (metamodel). Het metamodel beschrijft de begrippen en relaties waaruit VISI zelf bestaat, dit zijn dus de begrippen zoals transactie, rol, bericht, intentie enz. 

We beschrijven hier niet de begrippen uit concrete raamwerken omdat die met behulp van VISI gebouwd worden voor elke gewenste situatie. Wel worden in de bijlage referentieraamwerken beschreven. Het metagegevensmodel wordt als een entiteitenmodel met een beschrijving gegeven. 

In Figuur 12 wordt het gegevensmodel van VISI gegeven. VISI kent transactietypes en rollen. Elk bericht(type) heeft precies 1 intentie. Per transactietype komen alle intenties voor die horen bij acties zoals weergegeven in Tabel 3. 

Er is geen entiteit roltype, terwijl dat wel voor de hand zou liggen. De reden is dat er twee roltypes zijn, nl. initiator en executor en dat elk transactietype altijd een initiator en een executor heeft. Daarom zijn de roltypes gemodelleerd als relaties tussen rol en transactietype. 

Er is geen onderscheid in entiteit intentietype resp. intentie, omdat het begrip hetzelfde is voor berichttype als voor bericht.  

Een transactie(type) kan afhankelijke transactie(type)s hebben, dit wordt weergegeven met de relatie is (mogelijk) ouder van. 

Als een raamwerk toegepast gaat worden, worden de personen met de rol(len) die zij gaan vervullen, gedefinieerd. Een persoon hoort altijd bij een organisatie. De transacties die uitgevoerd gaan worden, zijn instanties van een van de transactietypes. Per instantie van een transactie wordt een persoon die de rol van initiator bij het transactietype kan hebben, als initiator benoemd en een  persoon, die de rol van executor bij het transactietype kan hebben, als executor benoemd. De persoon met de rol van initiator is zender van berichten die horen bij initiatoracties uit het complete transactiepatroon en is ontvanger van berichten die verzonden zijn door de persoon met de executorrol in deze transactie. Iedere keer als de initiator of executor van een transactie een bericht gaat verzenden, wordt een instantie van bericht met de betreffende intentie aangemaakt en verzonden. 
