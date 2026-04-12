Deze pagina gaat over het werkend krijgen van Labcontrol op een (willekeurige) Windows (11) computer. Achteraf gezien geen kleinigheid maar één van de grootste problemen waar ik tegenaan liep.

# Windows beheer zaken
Windows 11 levert een aantal tooltjes mee voor beheer. Eén van die tooltjes is `DISM`. Met `DISM` kun je drivers voor Windows die een .inf bestand hebben, installeren. Deze (command line) tool kan ook informatie opvragen over een driver, zodat je kan achterhalen of de betreffende driver geïnstalleerd is. `DISM` is mogelijk een optie voor het automatiseren van de installatie van drivers voor Hantek6022. Een tool waarmee je ook drivers op Windows kan installeren heet `PnPUtil`

# Command-line control installer
Doel: stil installeren van de NI-VISA, zodat iemand die met labcontrol wil (of moet) werken, niets hoeft te doen tijdens het installeren van de driver. Dus heb je ook niet een hangende installer, omdat je ergens op 'ja' had moeten klikken. 

## Hoe dat niet moet
Na enig onderzoek dacht ik dat de instructie om Ni-VISA driver automatisch en stil te installeren was:
ni-visa_24.8_online.exe /q /AcceptLicenses yes

Gebaseerd op onderstaande links:
* https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YIUlCAO&l=nl-NL
* https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YHpYCAW&l=nl-NL
* https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YH1ECAW&l=nl-NL
* https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YI78CAG&l=nl-NL

## Hoe het blijkbaar wel moet
Maar dat klopt blijkbaar niet. Uitgaande dat voor NI-VISA driver install hetzelfde geldt als voor Labview, legt deze[link](https://forums.ni.com/t5/LabVIEW/LabView-silent-install-not-working/m-p/4371110#M1284704) uit, dat tegenwoordig een 'Package Manager-based installer' gebruikt wordt. Daarmee zijn de command-line parameters ook veranderd. Voor informatie hierover zie:
 https://www.ni.com/docs/en-US/bundle/package-manager/page/automate-installer.html

Het nadeel van de huidige werkwijze, het downloaden en installeren van NI-VISA, is dat je een pakket van heel veel MB's binnen de deur haalt, terwijl je daarvan eigenlijk heel weinig van gebruikt. De vraag: kan dat niet anders, ligt voor de hand. Na een korte zoektocht op de NI site, had ik de volgende driver opties had gevonden:
* https://sine.ni.com/apps/utf8/niid_web_display.model_page?p_model_id=2126
* https://www.ni.com/en/support/downloads/drivers/download.ni-device-drivers.html#327643
* https://www.ni.com/en/support/downloads/drivers/download.gpib-serial-converter-software.html#338006
* https://www.ni.com/en/support/downloads/drivers/download.ni-linux-device-drivers.html#548386
* https://www.ni.com/en/support/downloads/drivers/download.ni-488-2.html#559044
* https://www.ni.com/en/support/downloads/drivers/download.instrument-i-o-assistant.html#348056

De NI device driver download is een zip met een volume van 14Gb!
Op 26 januari 2025 heb ik geëxperimenteerd met commandline installeren. Er blijken twee modus te zijn:
* passive
* silent

### Silently eerst
Met het commando start "" /wait "ni-488.2_25.0_online.exe" --quiet--accept-eulas --prevent-reboot,  heb ik de ni-488.2_25.0_online installer helemaal silently kunnen installeren. Deze info klopt blijkbaar wel. Installeren was succesvol maar dat duurde nogal even en tijdens de installatie kreeg je geen enkele feedback, wat niet handig is.

### Dan passively proberen.
Vervolgens het commando `start "" /wait "ni-488.2_25.0_online.exe" --passive --accept-eulas --prevent-reboot` uitgeprobeerd. Dat is hetzelfde, maar dan wordt er wel een GUI opgestart, waar je verder geen enkele interactie mee kunt hebben. Dat is beter. Dus dat gaan we gebruiken.
De NI-488.2 installer is voldoende om in Python en via USB en py-VISA de apparatuur vinden (door gebruik te maken van de ResourceManager). 

## NI software installers
Installers van National Instruments zijn irritant, omdat je op basis van de naam van de installer denkt dat je alleen de drivers voor GPIP IEEE 488 installeert. Niets is minder waar. In onderstaand scherm zie je de indrukwekkende lijst software die in één keer op jouw computer gezet wordt:
![afbeelding](https://github.com/user-attachments/assets/103d94f8-e4f4-457c-969c-0d81d511c32b)
Voor het gebruik van labcontrol heb je de server van NI echt niet nodig. Die kan er wel af. Dat mag en kan ook via deze interface, maar liever had je al die software sowieso niet op je PC willen hebben. Als je de installer gewoon opstart, kan je via de GUI wel een aantal pakketten aan of uit zetten. Daar moet wel bij vermeld worden dat de omschrijvingen niet direct relateren aan bovenstaand plaatje. 


# Blokkering opheffen
Wanneer je de installer (labcontrol.exe) wilt uitvoeren, is de kans groot dat je geconfronteerd wordt onderstaand scherm:
<img src="https://github.com/user-attachments/assets/19957f11-656b-4084-bcf4-0575152f7a50" width="248">

Omdat de installer van een externe locatie naar jouw laptop gedownload wordt, is de kans is groot dat Windows weigert die installer uit te voeren. Windows wantrouwt per definitie uitvoerbare code die van buiten komt. Gelukkig kun je deze blokkering eenvoudig verwijderen:
* rechtsklikken op het bestand waarvan je de blokkering wilt verwijderen (Tip: houd shift ingedrukt tijdens het klikken)
* kies voor 'Eigenschappen'. Als die niet in de lijst staat, kies je voor meer opties.
* Zet een vinkje in vierkantje bij 'Blokkering opheffen'.

Hieronder zie je voorbeeld op een met de browser gedownloade executable:
1. Shift + rechtermuisklik op het bestand waarvan de blokkering verwijderd moet worden. Kies voor de optie 'Eigenschappen'

<img src="https://github.com/user-attachments/assets/8e4e99bd-3e30-4967-9ff7-900b86454e42" width="300">

2. Een popup verschijnt waarin diverse eigenschappen van het bestand worden weergegeven. Onder in het venster kun is te zien dat het vinkje mist: Windows vertrouwt dit bestand niet, omdat het van buiten de computer komt. Uitvoering wordt geblokt.

<img src="https://github.com/user-attachments/assets/32f251ba-c506-4b17-8764-335477d18e31" width="300">

3. Hef de blokkering op, door het vinkje te zetten middels klikken op het vierkantje. Klik op toepassen en dan op OK.
 
<img src="https://github.com/user-attachments/assets/721ef910-efdb-4a23-a032-3ea386005aa8" width="300">