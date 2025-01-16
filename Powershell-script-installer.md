Er zijn verschillende manieren om python code, dus ook Labcontrol, uit te laten voeren. Een paar opties:
* Een Raspberry pi, verbonden met alle labapparatuur voert labcontrol uit
* Via Brightspace of Github, wordt een Docker gestart waarin Labcontrol wordt uitgevoerd.
* De student voert labcontrol lokaal uit. 
In onderstaande wordt uitgegaan van het besturingssysteem Windows 11.

De derde optie heeft op dit moment de voorkeur, omdat de student fysiek de verbinding met de apparatuur moet maken.
Daarnaast is er in semester 2 van studiejaar 2023-2024 geëxperimenteerd met het draaien van Labcontrol binnen Visual Studio Code. Resultaat van dat experiment is dat het correct verkrijgen en installeren van alle software vaak mis gaat met alle gedoe van dien. Studenten kiezen vaak voor verkeerde optie zoals een directory met een spatie in de naam. Daarom het streven naar een installer die alle pakketten installeert zonder invoer van de student. Op dit moment is de neiging om een powershell script voor deze taak te gebruiken. Om e.e.a. te vereenvoudiging geldt de aannames:
1. De doel PC heeft geen Python omgeving. Een installer moet dus in staat zijn om, op de laptop van een student, een Python installer te downloaden en vervolgens uitvoeren, waarbij het vooral de bedoeling is dat de student geen enkele mogelijkheid heeft om zaken in te stellen. Liefst zie je van het installatie proces helemaal niets!
2. De doel PC draait Windows 11.

# Stap 1: een powerscript dat een Python installer download en uitvoert.
De eerste stap was het bij elkaar Googlen van een script dat een bestand van een URL download en vervolgens stil en zonder user input uitvoert.
Het script werkt, maar het hangt van de configuratie van Windows af of je een Powerscript bestand kan laten uitvoeren door er in de verkenner op te dubbel klikken. Standaard wordt een .ps1 in Notepad geopend. Omdat veel studenten volslagen onbekend zijn met het fenonmeen shell, is de voorkeur om een oplossing te vinden die wel gestart kan worden door dubbelklikken.

# Stap 2: een installer bestaande uit een .bat en een .ps1 bestand.
Googlen leverde het volgende advies op: roep het .ps1 bestand aan via een shell commando in .bat file. Op deze wijze zou de powershell omgeving kunnen opstarten met argumenten (zoals policy switches). Tijdens deze poging werden er geen argumenten mee gegeven aan powershell.
Door het testen van deze installer op een PC zonder Python werd duidelijk dat de .bat file geblokkeerd wordt door Windows, omdat het bestand als download wordt gezien. Dit is vervelend, maar kan betrekkelijk eenvoudig gefixt worden.

# Stap 3: het powershell script voert een aantal Python commando's uit na installatie
Om labcontrol te kunnen draaien is er een Python omgeving nodig. Bedoeling was dat het powerscript dit zou uitvoeren. Deze wens bracht een probleem aan het licht op de niet vooraf geconfigureerde PC: Windows 11 weigert dat deel van het script uitvoeren. Reden: het script zelf is niet digitaal ondertekend en daarom mag het niet uitgevoerd worden. Beetje vreemd: het uitvoeren van de Python installer mocht wel, geen enkel probleem. Waarschijnlijk omdat de python installer wel digitaal is ondertekend, maar dat is een gokje. 

# Downloaden en installeren van Python
In de installer map zitten een aantal .ps1 bestanden die a) een installer van python van een internetlocatie downloaden en b) de installer uitvoert. De installer vraagt van het systeem de Downloads locatie van de uitvoerende user op. Dit script werkt in een een powershell, maar je kunt het script niet uitvoeren door er dubbel op te klikken. Daarvoor is er het bestand runinstaller.bat.

Tijdens test van de installer.bat en bijpassende powershell script viel het volgende op.
Hoewel dit prima werkt, moet een student na downloaden van beide files 'deblokkeren'. Dat is vervelend.


