Om zelf aan de slag met Labcontrol te kunnen gaan, moeten **tenminste** de volgende softwarepakketten op de laptop/PC staan:
* VISA.
* Python.
* Pythonscripts uit deze repo.   

Deze lijst maakt het mogelijk om scripts uit te kunnen voeren. Aanpassen van scripts kan met behulp van een (zelf geïnstalleerde) text-editor. Voor betere Python ondersteuning kan men beter een IDE (Integrated Development Environment) naar keuze installeren.

**_Belangrijk_**: GEEN SPATIES IN MAP NAMEN!! Tijdens het testen van Labcontrol onder studenten, bleek dat spaties in namen van mappen de werking van  scripts konden verstoren, met hele vage resultaten tot gevolg. Uiteindelijk fixte het verplaatsen van het script naar een map zonder spatieshet probleem. Daarom het dringende advies: nergens spaties opnemen, ook al beweert Microsoft dat spaties geen enkel probleem (kunnen) zijn. Dat zijn ze wel. 

<details>
<summary>Toelichting test labcontrol met studenten</summary>

Tijdens semester 2 van studiejaar 2023-2024 heb ik labcontrol uitgeprobeerd onder een groot aantal studenten van de minor Elektronica.
Het belangrijkste leerpunt van die test: installatie groot probleem. Die had ik niet zien aankomen, een enorme verrassing dus. De mogelijke  oorzaken zijn: 
1. Te veel pakketten. Studenten moesten zelf vier verschillende software pakketten downloaden en installeren. Dat is te veel of te onduidelijk. 
2. Slordigheid. Studenten voerden de stap voor stap handleiding niet foutloos uit. Soms door gebrek aan "Windows ervaring", soms door onzorgvuldigheid of ongeduldigheid of om een andere redenen. 
3. Windows. Naast de versie 10 of 11 die studenten draaien op zeer verschillende hardware, kent Windows vele subversies. Elk zo met zijn een eigen verrassende en frustrerende nukjes en onbegrijpelijke reacties.

</details>


# Most Easy Install
Door de ervaringen met studenten, zoek ik naar de simpelste manier van installeren. Hoe simpeler, hoe minder kans op fouten. Het vinden van een zo eenvoudige manier is een zoektocht. Deze paragraaf geeft de huidige tussenstop weer van de doorreis...

## uitgangspunten
* Mogelijkheid om fysieke meetapparatuur te benaderen.
* Een minimaal aantal pakketten om te installeren.
* Een eenvoudige manier om labcontrol te starten en apparatuur te kunnen benbaderen
* Een eenvoudige manier om meetresultaten te kunnen presenteren.

## De denkwijze: Jupyter Notebook
Leo van der Ploeg kwam met de suggestie Google Colab te onderzoeken. Colab biedt een kant en klare cloudbased omgeving voor dataverwerking. Colab draait in een sandbox omgeving, waardoor toegang tot fysieke randapparatuur een probleem is. Google geeft als oplossing hiervoor het draaien van een lokale Jupyter Notebook instanties of Docker image, waarmee Colab verbonden kan worden. Leo adviseerde Jupyter.

Jupyter Notebook geeft, via Python, de student de mogelijkheid om connectie te maken met fysieke hardware. Daarnaast is Jypyter Notebook een elegante interactieve manier: een tekstverwerker met de kracht van Matlab. 

## Minimale benodigde pakketten
Naast de Python scripts van deze repo, moeten er 2 pakketten worden gedownload:
1. VISA driversuite. Klik [hier](https://www.ni.com/en/support/downloads/drivers/download.ni-visa.html). Om de NI-VISA te kunnen downloaden, moet je inloggen.
2. WinPython. Klik [hier](https://winpython.github.io/).

**Alternatief**. In de map 'Installers' van deze repo staan beide installers: versie `ni-visa_24.8_online.exe` van VISA en versie `Winpython64-3.12.4.1.exe` van WinPython. Beiden gedownload op 16-1-2025. Let op: dit zijn niet de nieuwste versies! Daarvoor wordt verwezen naar de links hierboven.

## Installatie voorschrift

1. Installeer VISA: start de installer en kies verder alle standaard opties die eventueel worden aangeboden . Wacht tot installer gereed is.
2. Installer WinPyhon: dubbelklik op de installer. Een popup verschijnt. Vul in `c:\`. 
![afbeelding](https://github.com/user-attachments/assets/e1c949a1-375b-4267-88f1-073413504eaa)

Klik op Extract. De installer creëert vervolgens een nieuwe subdirectory, zoiets als "WPy64-31241". Het uitpakken duurt even. In de door de installer aangemaakte directory vind je alle shortcuts naar de benodigde software, met name Jupyter Notebook.

## Configuratie WinPython
WinPython is volgens de makers : 'a free open-source portable distribution of the [Python programming language](https://www.python.org/) for Windows 10/11 and scientific and educational usage.' WinPython is Python met een hele set aan leuke bibliotheken voor geïnstalleerd, zodat wetenschappers,  (big) data-scientists en studenten 'out-of-the-box' naar hartelust hun data kunnen manipuleren, modellen kunnen trainen en het resultaat op enorm veel manieren kunnen plotten. Erg handig!
![afbeelding](https://github.com/user-attachments/assets/47ea39e2-2893-4bf9-b422-816a45d2ba5d)
### Pyvisa
WinPython mist maar één ding: een koppeling vanuit Python naar de NI-VISA driver. Die moet zelf binnen Python geïnstalleerd worden:
* Open de map waarin WinPython is geïnstalleerd en dubbelklik op de `WinPython Command Prompt.exe` shortcut<details><summary>Laat me zien hoe!</summary>Uitgaande `Winpython64-3.12.4.1.exe` i.c.m. de juiste uitpak directory (c:\), staat WinPython in de map `c:\WPy64-31241`, zoals te zien is in onderstaande afbeelding ![afbeelding](https://github.com/user-attachments/assets/f9699ff6-c06c-420c-8ca7-a0db380fc465)Er verschijnt een cmd venster(ook wel 'shell' of dos-box genoemd)</details>.
* Tik het commanda `pip install pyvisa` in en druk op `<Enter>` <details><summary>Laat me zien hoe!</summary>
![afbeelding](https://github.com/user-attachments/assets/3d9a0f61-fae9-48e8-a13c-e795db7f8e1c)
</details>.

Hiermee is jouw computer klaar voor het gebruiken van labcontrol!








