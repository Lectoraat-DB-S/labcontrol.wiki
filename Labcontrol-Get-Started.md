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

**Alternatief**. In de map 'Installers' van deze repo staan beide installers: versie `ni-visa_24.8_online.exe` van VISA en versie Winpython64-3.12.4.1.exe van WinPython. Beiden gedownload op 16-1-2025.

## Installatie voorschrift

1. Installeer VISA: start de installer en kies verder alle standaard opties die eventueel worden aangeboden . Wacht tot installer gereed is.
2. Installer WinPyhon: dubbelklik op de installer. Een popup verschijnt. Vul in `c:\`. 
![afbeelding](https://github.com/user-attachments/assets/e1c949a1-375b-4267-88f1-073413504eaa)

Klik op Extract. De installer creëert vervolgens een nieuwe subdirectory, zoiets als "WPy64-31241". Het uitpakken duurt even. In de door de installer aangemaakte directory vind je alle shortcuts naar de benodigde software, met name Jupyter Notebook.

## Configuratie WinPython
WinPython is volgens de makers : 'a free open-source portable distribution of the [Python programming language](https://www.python.org/) for Windows 10/11 and scientific and educational usage.' WinPython is complete set Python, gericht om wetenschappers,  (big) data-scientists en het onderwijs direct 'out-of-the-box' tooling te bieden voor o.a. databewerking en plotting.







