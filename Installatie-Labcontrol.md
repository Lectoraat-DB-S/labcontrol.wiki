Deze handleiding gaat uit van iemand die labcontrol 'out of the box' wil gaan gebruiken. Hiermee wordt bedoeld dat de gebruiker:

1. Weinig of geen ervaring heeft met programmeren in het algemeen, dus relatief onbekend is met Python.
2. Geen functionaliteit aan de code wil gaan toevoegen.
3. Geen nieuwe apparatuur wel toevoegen in Labcontrol.
4. Liefst de in Labcontrol aanwezige meetrecepten één op één gebruikt zonder ze aan te willen passen.
Voor dit type gebruik is een 'minimale installatie' op Windows voldoende.

# Ontwikkeling van een installatie script

Zie https://lazyadmin.nl/powershell/download-file-powershell/ Downloaden met powershell
uitvoeren file met powershell: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process?view=powershell-7.5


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


  