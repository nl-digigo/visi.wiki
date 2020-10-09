<div class="wikidoc">
<p>De figuren van onderstaande scenario's zijn opgesteld in Microsoft Visio 2003. Het bronbestand is:
<a href="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenarios_vsd.zip">
Scenarios_vsd.zip</a></p>
<h2>VISI-raamwerk</h2>
<p><span style="font-size:10pt">Het raamwerk bevat vier transactietypen:</span></p>
<p>- t1_OpnameBestelling;<br>
- t2_VraagOberAanKok;<br>
- t3_OpdrachtKok;<br>
- t4_VraagKokAanKeukenhulp.</p>
<p>En vier rollen: Klant, Ober, Kok en Keukenhulp.</p>
<p><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Raamwerkmetkeukenhulp.jpg" alt=""></p>
<p>&nbsp;</p>
<h2>&nbsp;</h2>
<h2>Scenario 1</h2>
<p><strong><strong>Doel:</strong></strong></p>
<p>Testen op de functionaliteit voor <br>
a) het starten van een transactie<br>
b) het beantwoorden van een bericht<br>
c) het gebruik van verschillende soorten gegevensvelden</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_1.gif" alt=""><br>
</strong></p>
<p><strong>Beschrijving:</strong></p>
<ul>
<li>Ober A vraagt aan Klant K of hij/zij de kaart wil zien. </li><li>Bij het invullen van de vraag of de klant de kaart wil zien, worden alle verschillende Base Type velden aangeboden.
</li><li>Test of de volgende velden als volgt werken:
<ul>
<li>Boolean
<ul>
<li>Hier moet een vinkjes veldje&nbsp; of 0 - 1 of true-false of waar-onwaar staan (verplicht)
</li></ul>
</li><li>Date / Datum
<ul>
<li>Een datum moet ingevoerd worden (verplicht) </li></ul>
</li><li>Datetime / Datum en tijd
<ul>
<li>Datum en tijd moeten ingevuld worden (verplicht) </li></ul>
</li><li>Time / Tijd
<ul>
<li>Een tijdstip moet ingevoerd worden (verplicht) </li></ul>
</li><li>Decimal / Decimaal
<ul>
<li>Een getal, al dan niet met decimale waarden moet ingevoerd worden (verplicht)
</li></ul>
</li><li>Integer / Geheel getal
<ul>
<li>Een geheel getal moet ingevoerd worden (verplicht) </li></ul>
</li><li>Keuzelijst
<ul>
<li>Een van de waarden &quot;Keuze 1&quot;, &quot;Keuze 2&quot; of &quot;Keuze 3&quot; moet ingevoerd worden (verplicht)
</li></ul>
</li><li>String / Vrije tekst
<ul>
<li>Willekeurige tekens kunnen ingevoerd worden (niet verplicht) </li></ul>
</li></ul>
</li><li>Klant K beantwoordt de vraag met Nee.&nbsp; </li></ul>
<p><br>
Einde</p>


<h2>Scenario 3a</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor het starten van een bepaald type (sub)transactie, terugkeren naar de (hoofd)transactie, en weer starten van hetzelfde type (sub)transactie.</p>
<p><strong>Figuur:</strong></p>
<p><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_3a_-_serie.gif" alt=""></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K plaatst een bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking.
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een niet akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een niet akkoord. Ober A kan het niet akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok Y. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok Y geeft Ober A een akkoord. Kok Y kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok Y niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 3b</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor het starten van een bepaald type (sub)transactie, terugkeren naar de (hoofd)transactie, meerdere berichten in de hoofdtransactie, en weer starten van hetzelfde type (sub)transactie.</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_3b_-_serie.gif" alt=""><br>
</strong></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K plaatst een bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking.
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een niet akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een niet akkoord. Ober A kan het niet akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Klant K stelt Ober A een vraag. <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K
<em>niet</em> aanpassen.) <br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok Y. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok Y geeft Ober A een akkoord. Kok Y kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok Y niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 4a</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor ElementConditions.</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_4a_-_no_loop.gif" alt=""><br>
</strong></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K stelt een vraag aan Ober A. <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K
<em>niet</em> aanpassen.) <br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 4b</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor ElementConditions.</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_4b_-_loop.gif" alt=""><br>
</strong></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K stelt een vraag aan Ober A. <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K
<em>niet</em> aanpassen.) <br>
Klant K stelt een tweede vraag aan Ober A. (In de vraagstelling kan Klant K een nieuwe vraag invullen, omdat in het raamwerk de ElementCondition Empty heeft!!!) 
<br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K
<em>niet</em> aanpassen.) <br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 4c</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor ElementConditions.</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_4c_-_loop.gif" alt=""><br>
</strong></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K stelt een vraag aan Ober A. <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K
<em>niet</em> aanpassen.) <br>
Klant K stelt een tweede vraag aan Ober A. (In de vraagstelling kan Klant K een nieuwe vraag invullen, omdat in het raamwerk de ElementCondition Empty heeft!!!) 
<br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K
<em>niet</em> aanpassen.) <br>
Klant K stelt een derde vraag aan Ober A. (In de vraagstelling kan Klant K de vraag
<em>niet</em> invullen, omdat in het raamwerk de ElementCondition <em>geen</em> waarde voor condition heeft!!!)
<br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K
<em>niet</em> aanpassen.) <br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 5a</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor ElementConditions &amp; openSecondaryTransactionsAllowed.</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_5a_-_serie.gif" alt=""><br>
</strong></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K stelt een vraag aan Ober A. <br>
Ober A stelt een vraag aan Kok Z. (In de vraagstelling kan Ober A de vraag <em>niet</em> aanpassen.)
<br>
Kok Z beantwoordt de vraag van Ober A. (In de beantwoording kan Kok Z de vraag van Ober A
<em>niet</em> aanpassen.) <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Z
<em>niet</em> aanpassen.) <br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 5b</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor ElementConditions &amp; openSecondaryTransactionsAllowed.</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_5b_-_parallel_-_no_loop.gif" alt=""><br>
</strong></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K stelt een vraag aan Ober A. <br>
Ober A stelt een vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag <em>
niet</em> aanpassen.) <br>
Kok Y beantwoordt de vraag van Ober A. (In de beantwoording kan Kok Y de vraag van Ober A
<em>niet</em> aanpassen.) <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Y
<em>niet</em> aanpassen.) <br>
Nadat Ober A naar Klant K heeft gecommuniceerd geeft Kok Z alsnog een antwoord aan Ober A. Ober A kan met de ontvangen melding van Kok Z
<em>helemaal niets</em>, dus niet communiceren richting Kok Z of Klant K. <br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 5c</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor ElementConditions &amp; openSecondaryTransactionsAllowed.</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_5c_-_parallel_-_loop.gif" alt=""><br>
</strong></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K stelt een vraag aan Ober A. <br>
Ober A stelt een vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag <em>
niet</em> aanpassen.) <br>
Kok Y beantwoordt de vraag van Ober A. (In de beantwoording kan Kok Y de vraag van Ober A
<em>niet</em> aanpassen.) <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Y
<em>niet</em> aanpassen.) <br>
Klant K stelt een tweede vraag aan Ober A. (In de vraagstelling kan Klant K een nieuwe vraag invullen, omdat in het raamwerk de ElementCondition Empty heeft!!!) 
<br>
Ober A stelt een tweede vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag
<em>niet</em> aanpassen.) <br>
Kok Z beantwoordt de eerste vraag van Ober A. Ober A kan met de ontvangen melding van Kok Z
<em>helemaal niets</em>, dus niet communiceren richting Kok Z of Klant K. <br>
Kok Z beantwoordt de tweede vraag van Ober A. (In de beantwoording kan Kok Z de vraag van Ober A
<em>niet</em> aanpassen.) <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Z
<em>niet</em> aanpassen.) <br>
Nadat Ober A naar Klant K heeft gecommuniceerd geeft Kok Y alsnog een antwoord aan Ober A op de tweede vraag. Ober A kan met de ontvangen melding van Kok Y
<em>helemaal niets</em>, dus niet communiceren richting Kok Y of Klant K. <br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 5d</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor ElementConditions &amp; openSecondaryTransactionsAllowed.</p>
<p><strong>Figuur:</strong></p>
<p><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_5d_-_parallel_-_loop.gif" alt=""></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K stelt een vraag aan Ober A. <br>
Ober A stelt een vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag <em>
niet</em> aanpassen.) <br>
De beantwoording van Kok Y en Z laat op zich wachten. Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A de vraag van Klant K
<em>niet</em> aanpassen.) <br>
Klant K stelt een tweede vraag aan Ober A. (In de vraagstelling kan Klant K een nieuwe vraag invullen, omdat in het raamwerk de ElementCondition Empty heeft!!!) 
<br>
Ober A stelt een tweede vraag aan Kok Y en Z. (In de vraagstelling kan Ober A de vraag
<em>niet</em> aanpassen.) <br>
Kok Y beantwoordt de eerste vraag van Ober A. Ober A kan met de ontvangen melding van Kok Y
<em>helemaal niets</em>, dus niet communiceren richting Kok Y of Klant K. <br>
Kok Z beantwoordt de eerste vraag van Ober A. Ober A kan met de ontvangen melding van Kok Z
<em>helemaal niets</em>, dus niet communiceren richting Kok Z of Klant K. <br>
Kok Y beantwoordt de tweede vraag van Ober A. (In de beantwoording kan Kok Y de vraag van Ober A
<em>niet</em> aanpassen.) <br>
Ober A beantwoordt de vraag van Klant K. (In de beantwoording kan Ober A het antwoord van Kok Y
<em>niet</em> aanpassen.) <br>
Nadat Ober A naar Klant K heeft gecommuniceerd geeft Kok Z alsnog een antwoord aan Ober A op de tweede vraag. Ober A kan met de ontvangen melding van Kok Z
<em>helemaal niets</em>, dus niet communiceren richting Kok Z of Klant K. <br>
Klant K plaatst een compleet nieuwe bestelling bij Ober A bestaande uit een tabel met per rij de naam van een gerecht en eventueel een bijbehorende opmerking. (Klant K kan de gehele tabel invullen.)
<br>
Ober A plaatst dezelfde bestelling bij Kok X. Ober A kan de bestelling van Klant K niet aanpassen, en ook niet aanvullen.
<br>
Kok X geeft Ober A een akkoord. Kok X kan de bestelling van Ober A niet aanpassen, en ook niet aanvullen.
<br>
Ober A geeft Klant K een akkoord. Ober A kan het akkoord van Kok X niet aanpassen, en ook niet aanvullen.
<br>
Einde.</p>
<h2>Scenario 6a</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor een (hoofd)transactie met twee lagen van (sub)transacties.</p>
<p><strong>Figuur:</strong></p>
<p><strong><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_6A_drie_lagen_diep.jpg" alt="" width="1060" height="682"><br>
</strong></p>
<p><strong>Beschrijving:</strong><br>
Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft. Ober A kan het menukaarttype
<em>niet</em> wijzigen. Klant K krijgt de gevraagde menukaart. <br>
Klant K stelt een vraag aan Ober A. <br>
Ober A stelt een vraag aan Kok Y. (In de vraagstelling kan Ober A de vraag <em>niet</em> aanpassen.)
<br>
Kok Y stelt en vraag aan twee keukenhulpen (Keukenhulp N en Keukenhulp O) <br>
Keukenhulp N geeft antwoord aan Kok Y. <br>
Keukenhulp O geeft antwoord aan Kok Y. <br>
Kok Y geeft antwoord aan Ober A als hij een antwoorden van Keukenhulp N en/of O heeft gekregen.
<br>
Ober A geeft vervolgens antwoord aan Klant K. <br>
Klant K is tevreden over het antwoord en plaats zijn/haar bestelling bij Ober A. <br>
Ober A plaats de bestelling bij Kok X <br>
Kok X vraagt Keukenhulp P of hij/zij het recept kan opzoeken. <br>
Keukenhulp P zoekt het recept op en geeft antwoord aan Kok X <br>
Kok X heeft nu het recept en kan akkoord geven aan Ober A <br>
Ober A bevestigt de bestelling aan Klant K <br>

<strong>Te testen varianten (voorstel Michon Maas):</strong>
<br>
<strong>Variant 1 (initiatie met interne transactie binnen één partij)</strong> <br>
Initiatie proces vanuit interne transactie. Dit kan worden bereikt door een specifieke verdeling van rollen tussen verschillende leveranciers/partijen. <br>

Invulling rollen: <br>
Rol Ober A ingevuld door leverancier X <br>
Rol klant K ingevuld door leverancier X <br>
Rol Kok Y ingevuld door leverancier X <br>
Rol Keukenhulp N en O ingevuld door leverancier Y <br>

<strong>Variant 2 (initiatie met interne transactie op raakvlak partij)</strong> <br>
Initiatie proces vanuit raakvlak tussen leveranciers/partijen. <br> 

Invulling rollen: <br>
rol Ober A ingevuld door leverancier X <br>
Rol klant K ingevuld door leverancier Y <br>
Rol Kok Y ingevuld door leverancier Y <br>
Rol Keukenhulp N en O ingevuld door leverancier Y <br>

<strong>Variant 3 (initiatie met interne transactie over drie partijen)</strong> <br>
Proces met meerdere gekoppelde transacties over drie leveranciers/partijen. <br>

Invulling rollen: <br>
rol Ober A ingevuld door leverancier X <br>
Rol klant K ingevuld door leverancier Y <br>
Rol Kok Y ingevuld door leverancier Y <br>
Rol Keukenhulp N en O ingevuld door leverancier Z <br></p>

<p>Einde</p>
<h2>Scenario 7a</h2>
<p><strong>Doel:</strong></p>
<p>Met dit scenario wordt de juiste werking van de &ldquo;volgordelijkheid van berichten&rdquo; (sendBefore en sendAfter)&nbsp; functionaliteit getest.</p>
<ul>
<li>De ober stuurt een bestelling naar de kok(T3).
<ul>
<li>Hier mag maar 1 van de aanwezige koks gekozen worden. </li><li>De ober mag hierna niet nog een bestelling naar de kok sturen </li></ul>
</li><li>De kok stuurt een vraag aan de keukenhulp (T4). Dit kan op basis van de vraag van de ober (T2), of de bestelling van de ober (T3).
</li><li>De keukenhulp stuurt een antwoord in T4. De kok moet nu kunnen kiezen uit de volgende opties:
<ul>
<li>Als het op basis van een vraag van de ober(T2) was kan hij kiezen uit:
<ul>
<li>Het antwoord doorsturen naar de ober in T2 </li><li>Een nieuwe vraag stellen in T4 </li><li>Melden dat het antwoord niet gebruikt wordt in T4. </li></ul>
</li><li>Als het op basis van een bestelling van de ober was, kan hij kiezen uit:
<ul>
<li>Een akkoord of niet akkoord bericht naar de ober in T3 </li><li>Een nieuwe vraag stellen in T4 </li><li>Melden dat het antwoord niet gebruikt wordt in T4 </li></ul>
</li></ul>
</li><li>Zodra de kok een antwoord naar de ober verzonden heeft in T2 of T3:
<ul>
<li>Kan de kok geen nieuwe vraag meer naar de keukenhulp sturen in T4 </li><li>Kan hij iedere keer nog maar 1 afsluitend bericht naar de keukenhulp sturen in T4. Dit bericht correspondeert met het bericht dat naar de ober ging in T2 of T3.
</li></ul>
</li></ul>
<h2>Scenario 8</h2>
<p><strong>Doel:</strong></p>
<p>Met dit scenario wordt de juiste werking van het Defini&euml;ren van het aantal rijen in een tabel functionaliteit getest. (minOccurs/maxOccurs op child CE)</p>
<ul>
<li>Alleen transactie (T1)
<ul>
<li>Ober stuurt de vraag aan de klant of hij de menukaart wil zien </li><li>Klant antwoordt &ldquo;Ja&rdquo; </li><li>Ober stuurt het bericht &ldquo;Menukaart&rdquo;
<ul>
<li>Bij de de tabel &ldquo;Menukaart&rdquo; testen dat er niet meer dan 3 ingevuld mogen worden en dat hij leeg verzonden kan worden.
</li></ul>
</li><li>Klant antwoordt met &ldquo;Bestelling&rdquo;
<ul>
<li>Bij de tabel &ldquo;Inhoud van de bestelling&rdquo; testen dat er 1 of meer regels ingevuld moeten worden en dat leeg verzenden niet moet kunnen.
</li><li>Bij de tabel &ldquo;Inhoud drankbestelling&rdquo; testen dat er verplicht 1 regel ingevuld moeten worden en dat leeg of meer dan 1 regel niet mag.
</li></ul>
</li></ul>
</li></ul>

<h2>Scenario 9</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de functionaliteit voor het verplicht bijvoegen van een bijlage voor een berichttype (appendixMandatory).</p>
<p><strong>Figuur:</strong></p>
<p><img src="https://github.com/bimloket/visi/blob/master/WIKI%20docs/Testscenario's_Scenario_9_-_bijlage_verplicht.gif" alt="Scenario 9 - bijlage verplicht" width="800" height="164"></p>
<p><strong>Beschrijving:</strong></p>
<p>Ober A vraagt aan Klant K of hij/zij de kaart wil zien. Klant K beantwoordt de vraag met Ja, en geeft aan welke kaart hij/zij wil zien.
<br>
Ober A biedt de menukaart aan die Klant K gevraagd heeft, ZONDER bijlage.</p>
<p>Ober A kan de menukaart NIET aanbieden aan Klant K, omdat hij een bijlage is vergeten toe te voegen.</p>
<p>Vervolgens biedt Ober A de menukaart aan die Klant K gevraagd heeft, MET bijlage.</p>
<p>Ober A kan de menukaart aanbieden aan Klant K, omdat hij een bijlage heeft toegevoegd.</p>
<p>Klant K ontvangt menukaart met bijlage.</p>
<p>Einde.</p>
<h2>Scenario 10</h2>
<p><strong>Doel:</strong></p>
<p>Testen op de Element conditions in tabellen (Ce normaal / CE parent / CE Child).&nbsp; Sys 1.6 en hoger</p>
<p>&nbsp;</p>
<p><strong>Beschrijving:</strong></p>
<ul>
<li>De ober biedt de menukaart aan </li><li>Klant zegt &ldquo;ja&rdquo; </li><li>Ober vult het menukaart bericht als volgt:
<ul>
<li>Menukaart (bovenste tabel, controleer dat deze naam &ldquo;Menukaart &rdquo; van het CE leesbaar is).
<ul>
<li>Vul 2 regels in, alle cellen moeten waarden bevatten. </li></ul>
</li><li>Dagmenu (middelste tabel, controleer dat deze naam &ldquo;Dagmenu&rdquo; van het CE leesbaar is).
<ul>
<li>Vul 2 regels in, alle cellen moeten waarden bevatten. </li></ul>
</li><li>Drankenkaart (onderste tabel tabel, controleer dat deze naam &ldquo;Drankenkaart&rdquo; van het CE leesbaar is).
<ul>
<li>Vul 2 regels in, alle cellen moeten waarden bevatten. </li></ul>
</li></ul>
</li><li>Klant reageert met het bericht &ldquo;vraag&rdquo;
<ul>
<li>In de &ldquo;Menukaart&rdquo; tabel controleer je:
<ul>
<li>Of de naam van het CE &ldquo;Menukaart&ldquo; zichtbaar is </li><li>De waarden in de kolom Omschrijving en Prijs moeten aan te passen zijn, eerste kolom is niet aanpasbaar. [Naam default fixed / Omschr.&nbsp; se free in deze parent ce (5)/Prijs se free in child ce (3)]
</li><li>Er kunnen <strong>geen</strong> regels verwijderd of toegevoegd worden </li><li>Maak de onderste cel &ldquo;Omschrijving&rdquo; leeg ter voorbereiding op de volgende contole.
</li></ul>
</li><li>In de &ldquo;Dagmenu&rdquo; tabel controleer je:
<ul>
<li>Of de naam van het CE &ldquo;Dagmenu&rdquo; zichtbaar is </li><li>Alleen de kolom Naam is nog gevuld en is aanpasbaar. De andere 2 kolommen zijn leeg. [Parent CE dagmenu EMPTY (4)/Naam se FREE in mitt, parent, child, se(15)/Prijs&nbsp; free in child (3)]
</li><li>Er kunnen <strong>wel</strong> regels verwijderd of toegevoegd worden </li></ul>
</li><li>In de &ldquo;Drankenkaart&rdquo; tabel controleer je:
<ul>
<li>Of de naam van het CE &ldquo;Drankenkaart&rdquo; zichtbaar is </li><li>De kolommen naam en omschrijving zijn aanpasbaar, de kolom prijs is niet aanpasbaar [FREE op parent en child CE (6) / fixed op parent ce, child CE en SE prijs (7)]
</li><li>Er kunnen <strong>geen</strong> regels verwijderd of toegevoegd worden. </li></ul>
</li><li>Verstuur het bericht </li></ul>
</li><li>Ober reageert met het bericht &ldquo;Antwoord&rdquo;
<ul>
<li>Contoleer:
<ul>
<li>er kunnen <strong>geen</strong> regels verwijderd of toegevoegd worden [FREE op child en parent in verkeerde volgorde dus geen geldige conditie. Inhoud van de menukaart moet parent zijn en menukaart moet child zijn om deze conditie werkend te hebben. (nvt)]
</li></ul>
</li></ul>
</li></ul>
<h2>Scenario 11</h2>
<p><strong>Doel:</strong></p>
<p>Testen op niet-ascii tekens in a) omschrijving van elementen (SimpleElementType, ComplexElementType, MessageType, TransactionType) en b) enumeratie (UserDefiniedTYpe).</p>
<p><strong>Beschrijving:</strong></p>
<p>Ober A start een nieuwe transactie en verstuurd een bericht naar Klant K. In het bericht vult Ober A voor element "Enumeration / Keuzelijst" de waarde "eaiou with circumflexes: êâîôû" in.</p>
<p><strong>Resultaat:</strong></p>
<p>Aan Ober A worden in het bericht elementen getoond met &gt; en &amp; en ‎€ in de omschrijving. Het element Enumeration / Keuzelijst toont een lijst met onder andere êâîôûëäïöü&lt;&quot;µ@ç€.</p>
<p>Klant K ontvangt een bericht met voor element "Enumeration / Keuzelijst" de waarde "eaiou with circumflexes: êâîôû"</p>
<p>Einde.</p>

<h2>Scenario Inlezen van gearchiveerd VISI project</h2>
<p><strong>Doel:</strong></p>
<p>Testen op het inlezen van een bestand dat voldoet aan <a href="https://github.com/bimloket/visi/wiki/Bijlage-11-Richtlijn-voor-het-archiveren-van-VISI--projecten">de richtlijn voor het archiveren van VISI projecten</a></p>
<p><strong>Beschrijving:</strong></p>
<p>Het bestand wordt zonder handmatige voorbewerking ingelezen in de applicatie. Het staat vrij hoe dit ingelezen wordt en door wie.</p>
<p>Met een nabewerking worden openstaande transacties worden geadresseerd aan...</p>
<p>Wat te doen met soap servers? Deze moeten eigenlijk aangepast worden om de communicatie verder te kunnen laten lopen.</p>
<p><strong>Resultaat:</strong></p>
<p>Het systeem heeft alle informatie uit het bestand ingelezen, te weten: a) transacties, berichten, bijlagen, b) raamwerken, c) projectspecifieke berichten.</p>
<p>Het systeem kan openstaande transacties verder.</p>
<p><strong>Test Data:</strong></p>
<p>Bestanden zijn op te vragen bij Elisabeth Kloren.</p>
<h2>Scenario Archiveren van VISI project</h2>
<p><strong>Doel:</strong></p>
<p>Testen op het aanmaken van een bestand dat voldoet aan <a href="https://github.com/bimloket/visi/wiki/Bijlage-11-Richtlijn-voor-het-archiveren-van-VISI--projecten">de richtlijn voor het archiveren van VISI projecten</a></p>
<p><strong>Beschrijving:</strong></p>
<p>Een project wordt gearchiveerd (vanuit de applicatie). Het staat vrij hoe dit "archief" aangemaakt wordt en door wie.</p>
<p>Het project moet over de volgende eigenschappen beschikken:</p>
<p>Transactie met een onderwerp langer van 256 karakters.</p>
<p>Transactie met in het onderwerp niet alfa-numerieke karakters.</p>
<p>Bijlage met een naam langer van 256 karakters.</p>
<p><strong>Resultaat:</strong></p>
<p>Het systeem heeft informatie uit het project uitgeschreven, te weten: alle a) transacties, berichten, bijlagen, b) raamwerken, c) projectspecifieke berichten. De structurering van de data is conform de richtlijn.</p>
<p>Speciale aandacht verdienen niet-ascii tekens in het onderwerp van een transactie, die niet toegestaan zijn in namen van een Microsoft Windows directory (bijvoorbeeld /\: ). Deze karakters moeten in de directory benamingen terugkomen als spaties.</p>
<h2>Scenario HTTPS</h2>
<p><strong>Doel:</strong></p>
<p>Testen op het afdwingen van beveiligde communicatie</p>
<p><strong>Beschrijving:</strong></p>
<p>1. Van een bestaand project wordt het projectspecifiek bericht aangepast. Het adres van de soap server wordt gewijzigd van https:// in http://.</p>
<p>2. Het aangepaste projectspecifiek bericht wordt ingelezen in de applicatie.</p>
<p><strong>Verwachte resultaat:</strong></p>
<p>De applicatie weigert het projectspecifieke bericht, en de xml-bestand wordt niet ingelezen / geactiveerd.</p>
<p><strong>Test Data:</strong></p>
<p>Het projectspecifiek bericht &quot;projectspecifiekberichttotenmetbericht_6.xml&quot;.</p>
<h2>Scenario Bijlagen &gt;2GB</h2>
<p><strong>Doel:</strong></p>
<p>Testen op het verzenden en ontvangen van bijlagen groter dan 2GB en kleiner dan 10GB</p>
<p><strong>Beschrijving:</strong></p>
<p>1. Bij een nieuw bericht wordt een zip-bestand van 9,9 GB gevoegd. In het zip-bestand zit minimaal een pdf.</p>
<p>2. Het bericht wordt verstuurd en gaat via het soap protocol naar een externe server.</p>
<p>3. Het bericht wordt ontvangen op de externe server. En het bericht bevat het zip-bestand als de bijlage.</p>
<p><strong>Verwachte resultaat:</strong></p>
<p>De bijlage is een zip-bestand en op de externe server uit te pakken. De bestandsgrootte op verzendende en ontvangende server zijn gelijk (in bytes). Het uit de zip gehaalde pdf-bestand heeft op beide servers dezelfde grootte (in bytes). Tevens is het pdf-bestand te openen op de ontvangende server met een applicatie, en is de inhoud overeenkomstig met het pdf-bestand op de verzendende server.</p>
<p><strong>Test Data:</strong></p>
<p>Voorafgaand aan het uitvoeren van het testscenario kan een zip-bestand worden samengesteld met minimaal 1 pdf-bestand.</p>

</div>
<div class="ClearBoth"></div>