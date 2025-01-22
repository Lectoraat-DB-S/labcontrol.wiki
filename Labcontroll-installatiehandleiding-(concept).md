Zouden jullie het huidige installatieproces van labcontrol voor mij willen uittesten? Ik denk dat ik het installatieproces enorm veel simpeler heb gemaakt: alle software zit nu in één self extracting exe (SFX). Of ik hiermee op de goede weg zit, kan alleen de praktijk uitwijzen. Vandaar mijn verzoek. Het SFX bestand vind je op de sharenet van ElektrotechniekPraktijkruimtes. Hierbij een directe link naar het bestand   labcontrol.exe. 

Achtergrond info
De basis is WinPython, die ik heb uitgebreid door er een VISA installer en de relevante labcontrol python scripts eraan toe te voegen. Het mooie van WinPython: het is een zelfstandige, losdraaiende Python distro voor Windows. Registreren binnen Windows hoeft niet: pleur de WinPython directory ergens op je computer en runnen maar. Ben je er klaar mee, verwijder je de directory en je bent ervan af, zonder dat je blijft zitten met een nog zwaarder vervuilde WinReg. WinPython heeft naast plotting zo’n beetje alle leuke wiskundige en data-analytische pakketten aan boord met daarbij ook Jupyter. 

De installatiehandleiding voor de studenten (concept) is:
1.	Download labcontrol.exe 
2.	Verplaats labcontrol naar een gewenste plek op de HDD. Let op: geen spaties in de mapnaam. Suggestie: zet de sfx in de root, dus ”c:\”.
3.	Pak de sfx uit, wat behoorlijk wat tijd kost. Het uitpakken kun je starten door te dubbelklikken op labcontrol.exe. De SFX maakt zelf een directory “labcontrol” aan en zet daar relevante shortcuts en software in. Deze directory wordt hierbij ROOTDIR_LABCONTROL genoemd.
4.	Open deze directory en ga naar de map “VISAdrv”
5.	Dubbelklik op “ni-visa_24.8_online.exe” om de VISA driver voor Windows te installeren. Kies voor de default instellingen. Wacht tot installatie van de VISA driver helemaal afgerond is.

Starten van labcontrol, via Jupyter Notebook

1.	Open de rootdirectory van labcontrol (ROOTDIR_LABCONTROL) en gebruik de snelkoppeling “Jupyter Notebook.exe” om Jupyter Notebook op te starten. Let op: deze snelkoppeling zorgt voor configuratie van een omgeving waarin Notebook goed werkt.  Via een andere manier Jupyter Notebook starten zorgt voor problemen, waardoor labcontrol niet (goed) werkt.
2.	Er verschijnt een cmd-shell (dos-box) waarin een Jupyter Notebook instantie wordt gestart. Nadat Jupyter Notebook is gestart, wordt, in een webbrowser, de Jupyter Notebook startpagina getoond
3.	Open het bestand Untitled.ipynb.
4.	Sluit een Siglent oscilloscoop aan.
5.	Voer de instructies van dit notebook uit door de codeblokken na elkaar uit te laten voeren.

In de hoop dat jullie zo gek zijn om mij hierin te willen helpen, hoor graag wat er wel of niet goed gaat.

Bart.
