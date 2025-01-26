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
Vervolgens het commando start "" /wait "ni-488.2_25.0_online.exe" --passive --accept-eulas --prevent-reboot uitgeprobeerd. Dat is hetzelfde, maar dan wordt er wel een GUI opgestart, waar je verder geen enkele interactie mee kunt hebben. Dat is beter. Dus dat gaan we gebruiken.




start "" /wait "ni-488.2_25.0_online.exe" --passive --accept-eulas --prevent-reboot

## NI software

