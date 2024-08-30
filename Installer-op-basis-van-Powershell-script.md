Er zijn verschillende manieren om python code, dus ook Labcontrol, uit te laten voeren. Een paar opties:
* Een Raspberry pi, verbonden met alle labapparatuur voert labcontrol uit
* Via Brightspace of Github, wordt een Docker gestart waarin Labcontrol wordt uitgevoerd.
* De student voert labcontrol lokaal uit. 
In onderstaande wordt uitgegaan van het besturingssysteem Windows 11.

De derde optie heeft op dit moment de voorkeur, omdat de student fysiek de verbinding met de apparatuur moet maken.
Daarnaast is er in semester 2 van studiejaar 2023-2024 geëxperimenteerd met het draaien van Labcontrol binnen Visual Studio Code. Resultaat van dat experiment is dat het correct verkrijgen en installeren van alle software vaak mis gaat met alle gedoe van dien. Studenten kiezen vaak voor verkeerde optie zoals een directory met een spatie in de naam. Daarom het streven naar een installer die alle pakketten installeert zonder invoer van de student. Op dit moment is de neiging om een powershell script voor deze taak te gebruiken. Om e.e.a. te vereenvoudiging geldt de aanname dat de doel PC geen Python omgeving heeft. Een installer moet dus in staat zijn om, op de laptop van een student, een Python installer te downloaden en vervolgens uitvoeren, waarbij het vooral de bedoeling is dat de student geen enkele mogelijkheid heeft om zaken in te stellen. Liefst zie je van het installatie proces helemaal niets!

Poging 1: 

# Downloaden en installeren van Python
In de installer map zitten een aantal .ps1 bestanden die a) een installer van python van een internetlocatie downloaden en b) de installer uitvoert. De installer vraagt van het systeem de Downloads locatie van de uitvoerende user op. Dit script werkt in een een powershell, maar je kunt het script niet uitvoeren door er dubbel op te klikken. Daarvoor is er het bestand runinstaller.bat.

Tijdens test van de installer.bat en bijpassende powershell script viel het volgende op.
Hoewel dit prima werkt, moet een student na downloaden van beide files 'deblokkeren'. Dat is vervelend.


