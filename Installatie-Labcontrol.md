Deze handleiding gaat uit van iemand die labcontrol 'out of the box' wil gaan gebruiken. Hiermee wordt bedoeld dat de gebruiker:

1. Weinig of geen ervaring heeft met programmeren in het algemeen, dus relatief onbekend is met Python.
2. Geen functionaliteit aan de code wil gaan toevoegen.
3. Geen nieuwe apparatuur wel toevoegen in Labcontrol.
4. Liefst de in Labcontrol aanwezige meetrecepten één op één gebruikt zonder ze aan te willen passen.
Voor dit type gebruik is een 'minimale installatie' op Windows voldoende.

# Ontwikkeling van een installatie script

Ruim twee jaar ontwikkelen van Labcontrol heeft een interessant inzicht opgeleverd: het lastigste deel van de ontwikkeling is de vraag: hoe komt labcontrol op een student laptop. Nooit gedacht dat dit zo lastig is, maar dat is het wel. De eerste poging was een geschreven stap voor stap installatiehandleiding. Maar dat werkt niet. Er zijn te veel stappen nodig en het is moeilijk om de handleiding zo te schrijven dat studenten exact, letterlijk en zonder eigen interpretaties, de handleiding precies uitvoeren. Daarom begonnen met het maken van een installer. Inno Setup kan veel, maar is lastig. Batch van dos is toch wel te oud aan het worden en integreert niet meer lekker met Windows 10 of 11. Daarom gekozen voor de optie Powershell.
## interessante linkjes
Zie https://lazyadmin.nl/powershell/download-file-powershell/ Downloaden met powershell
uitvoeren file met powershell: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process?view=powershell-7.5
https://medium.com/@tomas.madajevas/retrieving-executables-output-in-powershell-68e91bdee721

https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.standardoutput?view=net-9.0

https://learn.microsoft.com/en-us/answers/questions/1334905/c-process-how-to-execute-powershell-command-with-a

https://medium.com/@aleksej.gudkov/inno-setup-example-creating-a-simple-installer-73aa59941feb

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-expression?view=powershell-7.5

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables?view=powershell-7.5

In onderstaande link staat iets te lezen over een socket verbinding vanuit Powershell
https://jen-hsuan-hsieh.gitbook.io/powershell-programming-and-relative-experience/chapter6-socket-programming
Nog eentje hierover, die meldt dat redirecting vanuit powershell naar iets anders dan een file, een pain in the ass is.
https://sushihangover.blogspot.com/2012/01/powershell-piping-standard-output-to.html
En ene meneer Gruber heeft er ook iets over geschreven: https://jackgruber.github.io/2018-05-11-ps-get-process-output/
En nog een kort artikel over sockets en powershell: https://rmauro.dev/socket-client-over-powershell/

Over downloaden van bestanden van een sharepoint: https://learn.microsoft.com/en-us/answers/questions/788342/powershell-script-to-download-specific-folders-fro
En hier nog een sharepoint downloader: https://github.com/tuxramos/PowerShell/blob/main/downloadSharepointFolder.ps1


Een inno setup tut, met name interessant vanwege de signing:  https://www.youtube.com/watch?v=4s4rP9GYH0o
En dit filmpje is ook interessant: https://www.youtube.com/watch?v=ME9IFR1OP98
een introduction over inno setup (blog) : https://medium.com/@aleksej.gudkov/inno-setup-example-creating-a-simple-installer-73aa59941feb

Nog wat CS spul:
https://learn.microsoft.com/en-us/dotnet/standard/io/how-to-write-text-to-a-file

## redirecting in Powershell
Redirecting in powershell is niet moeilijk, maar het is wel een beetje gezeik om zowel output naar de stdout te hebben én tegelijkertijd die output te dumpen in een file. Waarschijnlijk moet je een functie maken die iets dumpt in een file.

## more advanced powershell shit
https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-7.5


# Minimale installatie van Labcontrol 
Installeer de onderstaande pakketten altijd a) op lokale schijfruimte (in de cloud) en b) in een map met een **korte naam zonder spaties** of andere rare tekens: 
1. Winpython (link TBD)
2. Een VISA omgeving, bij voorkeur de VISA implementatie van Rohde & Schwartz (link tbd) en 
3. De Labcontrol Python besturingspackages en aanvullende Jupyter Notebook scripts (link tbd).

Een toelichting van deze 3 pakketten volgt hieronder.

## Winpython

bla bla

## VISA

meer bla.

## Labcontrol scripts
beetje bla




# Achtergrond info
De basis is WinPython, die ik heb uitgebreid door er een VISA installer en de relevante labcontrol python scripts eraan toe te voegen. Het mooie van WinPython: het is een zelfstandige, losdraaiende Python distro voor Windows. Registreren binnen Windows hoeft niet: pleur de WinPython directory ergens op je computer en runnen maar. Ben je er klaar mee, verwijder je de directory en je bent ervan af, zonder dat je blijft zitten met een nog zwaarder vervuilde WinReg. WinPython heeft naast plotting zo’n beetje alle leuke wiskundige en data-analytische pakketten aan boord met daarbij ook Jupyter. 


  