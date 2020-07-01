# Begrepp
* Fastighetsautomation
  Energioptimering av fastigheter
  Klimatoptimering. Tillexempel reglerad ventilation utifrån temperatur och koldioxidhalt Värmereglering via radiatorer el eller vattenstyrda
  Optimerad belysning, både för människorna och ur energisynpunkt. Tex närvarostyrda lågenergilampor, solskydd. Konstanthållning av ljusstyrka
  Optimerad vattenförsörjning. Det skall vara samma tryck oberoende av våning Varmvattnet skall vara så varmt att legionärsbakterierna dör men inte för högt för då ökar energiförlusterna.
  En generell och bra beskrivning av fastighetsautomation hittar man på: 
<iframe width="560" height="315" src="https://www.youtube.com/embed/jgRKqUkkHXg" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

  Portlås / kameror, hissar, inbrottslarm, brandlarm, boka tvättstugan på nätet menar man oftast inte när man pratar om fastighetsautomation.

* Fläktar
* Spjäll för styrning av luftflöden
* Cirkulationspump för styrning av varmvatten
* Shuntventil som reglerar utgående temperatur på varmvattnet
* Enheter för varvtalsstyrning av motorer (frekvensomriktare) som kan driva motorer till fläktar och cirkulationspumpar
* Värmeväxlare: Motflödes, medflödes, korsflödes, växelflödes och roterande Exempel på användnings område
* Värmebatteri / kylbatteri i ett luftbehandlingsaggregat
* Anslutning till fjärrvärmesystem via värmeväxlare
* Vattenradiatorer för uppvärmning
* FTX-system - flyttar värmeenergin i frånluften till tilluften i en ventilationsanläggning. Ett så kallat FTX-System där F står för frånluft, T för tilluft och X för värmeväxling
* Luftfuktare
* Filter som tar bort partiklar i luften och kan övervakas med tryckfallsmätning
* Solceller där elen ansluts till elnätet vid överskottsproduktion Värmepumpar: Luft – luft, luft – vatten, bergvärme – vatten och så vidare
* Mätdon och givare för Temperatur, vatten- och luftflöde, koldioxid, vatten och energilförbrukning (rinnande toalett 500 l/dygn)
* Olika typer av vakter (temperatur, tryck, nivå, flöde mm). En vakt känner av ett förutbestämt värde
* Brand, inbrott, vindhastighet, solinstrålning, ljusstyrka Närvarodetektor
* Pådragssdon som
* Blandarventiler / shuntventil
* Spjäll, jalusier, effektreglering (el)
* Exempel med jalusi
* Blir solinstrålningen för stark fälls jalusin ned. Blåser det för mycket fälls jalusin upp även om solintensiteten är hög. En jalusi är ett stort vindfång och blåser lätt sönder.
* Ställdon: Till exempel en motor som styr spjället, jalusin, blandaren. Det kan även vara en pneumatisk kolv
* Mekaniska delar som:
Ventilationskanaler, vattenledningsrör
* DUC: Styrsystem som mäter, reglerar och styr ställ- och pådragsdonen. Kallas för reglercentral (DUC) i en fastighet och PLC på en industri. DUC är en förkortning av dataundercentral. 
* Mät- och styrsignaler i ett system för fastighetsautomation: kan vara digitala, analoga som 0 – 10 volt eller en kombination av dessa. I analoga system skickas mätvärden som till exempel spänning 0 – 10 volt eller ström 4 – 20 mA
* Fältbuss: Ett överordnat system övervakar och styr ett anta I/O-enheter där en busskabel går från I/O-enhet till I/O-enhet vilket sparar kabellängd. I ett traditionellt system går det kablar från varje I/O-enhet till överordnad dator.
* SCADA: Samlar ihop hela systemets data och kan presentera nutidsvärden, larm, historik, trender med mera grafiskt.
* PLC: Programmable logic controller, programmerbar styrenhet som hanterar I/O:s, har sitt ursprung från industriella processer.
* I/O: Fysiska in- och utgångar, till ingångar ansluts t.ex. larm, olika typer av givare och signaler som skall in in processen. Till utgångar ansluts signaler som skall styras t.ex pumpar, fläktar, belysningsstyrningar och ventilställdon.
* DDC: Direct Digital Controller, programmerbar styrenhet som hanterar I/O:s, framtagen för fastighetsautomation. DUC: Digital Under Central, samma som DDC.
* DHC: Dator Huvud Central, överordnat system som samlar information från olika styrenheter och presenterar informationen på ett användarvänligt sätt i form av driftbilder, larmlistor och trendloggar.
* SCADA: Supervisory Control And Data Acquisition, överordnat system som samlar information från olika styrenheter och presenterar informationen på ett användarvänligt sätt i form av driftbilder, larmlistor och trendloggar. Merparten av SCADA-systemen är ursprungligen framtagna för industriell användning.
Modbus: Ett kommunikationsprotokoll som möjliggör kommunikation mellan olika styrenheter. Modbus finns i både seriellt(RTU) och nätverks-baserat(IP) utförande, ursprungligen framtaget för industriell användning. Bacnet: Ett kommunikationsprotokoll som möjliggör kommunikation mellan olika styrenheter. BACNetfinns i både seriellt(MS/TP) och nätverks-baserat(IP) utförande, ursprungligen framtaget för användning inom fastighetsautomation.
* M-bus: Ett kommunikationsprotokoll framtaget speciellt för kommunikation med mätare av olika typer, t.ex. el- mätare, vattenmätare och energimätare.
Operatörspanel: Skärm, oftast monterad i apparatskåpsfront för manövrering av styrsystemet. I operatörspanelen hanteras driftbilder, larm och trendloggar. Man kan ändra börvärden, manövrera utgångar m.m. Konfigureringen ligger i operatörspanelen.
* OP: Förkortning på operatörspanel
* HMI: Human Machine Interface, samma som operatörspanel.
* Panel-PC: En PC med integrerad touch-skärm monterad i apparatskåpsfront. Till skillnad från en operatörspanel så ligger konfigurationen i PLC:n och inte i själva operatörspanelen.
* Web-server: När man talar om web-server inom fastighetsautomation talar man oftast om den web-baserade delen av styrsystemet. Web-servern möjliggör åtkomst utifrån till anläggningen.
Börvärde: Ett börvärde är ett önskat värde som systemet reglerar efter, t.ex. ett rumstemperaturbörvärde. Trendlogg: En loggning av ett eller en grupp av historiska värden som visas i ett diagram eller lista.
* Driftdator: Oftast en benämning på DHC eller SCADA
* Web-klient: Möjliggör webbåtkomst med en standard webb-läsare via internet eller nätverket.
* OPC: OLE for process control, mjukvara som möjliggör kommunikation mellan olika styrenheter och SCADA- system. En OPC server kommunicerar via ett kommunikationsprotokoll, t.ex. Modbus, BACNet.
