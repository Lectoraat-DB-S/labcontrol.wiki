Voor het schrijven van de code van Labcontrol zijn een aantal keuzes gemaakt:
1. Windows 11. Niet echt een keuze. Alle Windesheim medewerkers hebben een laptop met daarop (native) Windows. Punt. Studenten hebben, op enkele uitzonderingen na, allemaal een laptop met daarop een Windows Vista, 10 of 11 draaien. Dus was en is Windows het allereerste uitgangspunt.
2. USB. Niet elk meetapparaat heeft een netwerkaansluiting, maar wel altijd een USB aansluiting. Bijkomend voordeel: een USB device hoeft doorgaans niet geconfigureerd te worden, een netwerk device wel (subnet etc). 
3. NI-VISA. De VISA implementatie van National Instruments (NI) was oorspronkelijk de eerste keuze, omdat NI al bekend was vanwege eerdere ervaringen met LABVIEW.

# VISA
Enige info over Virtual Instrument Software Architecture (VISA). Het eerste dat ik tegenkwam tijdens het coderen van labcontrol.

## Wat is VISA
Virtual instrument software architecture (VISA) was en is nog steeds het fundamentele uitgangspunt in de ontwikkeling van labcontrol. VISA is dé 'application programming interface' (API) van veel Test & Measurement (T&M) producenten. De VISA standaard specificeert communicatie tussen computer en apparaat, niet alleen over de specifieke T&M bussen als GPIB en VXI, maar beschrijft ook protocollen over PC intefaces zoals TCP/IP (via VXI-11 specificatie) en USB (middels USBTMC). VISA wordt tegenwoordig beheerd door [IVI Foundation](http://www.ivifoundation.org/).
Op IVI Foundation site is veel documentatie te vinden, waaruit blijkt dat de grote T&M bedrijven veelal een eigen VISA driver ter beschikking hebben. Dit zou een goede alternatief kunnen zijn voor de installatie van de standaard NI-VISA drivers software, waarmee je direct ook een enorme berg aan 'bloatware' op jouw computer installeert. Helaas zijn die drivers vaak (alleen) beschikbaar op de NI site die niet echt uitblinkt in gebruiksvriendelijkheid, zeker niet in de sectie 'third party drivers'.

## VISA en instrument control
De ontwikkeling van labcontrol zit in de fase dat meerdere processen interacteren met één instrument. De Python aansturing kan daar nu niet meer omgaan, met het risico dat acquisities verstoord worden met als resultaat corrupte data. Het is op dit moment het gebrek van de code, niet van VISA. Een VISA compliant apparaat moet met aanvragen meerdere clients tegelijkertijd om kunnen gaan. VISA biedt hiervoor de mogelijkheid om o.a. de status van een apparaat te wissen en uit te lezen. Deze interface zal tzt bestudeerd,uitgezocht en gebruikt moeten worden in de labcontrol code.

Interessante links betreffende dit onderwerp:
1.  [Using Instrument Status Register](https://www.ni.com/en/support/documentation/supplemental/06/using-instrument-status-registers-and-service-requests-in-labvie.html)
2. [PyVISA docs](https://www.pyvisa.com/docs)
2. [Event Handling - PyVisa](https://pyvisa.readthedocs.io/en/latest/introduction/event_handling.html)
3. [StackOverflow discussie: wachten tijdens calls](https://stackoverflow.com/questions/30725746/is-it-normal-to-wait-for-some-time-between-operations-under-the-visa-protocol)
4. [VISA Timeout Considerations](https://coppermountaintech.com/help-r/visa-timeout-considerations.html)
5. [Synchronizing Instruments - KeySight](https://www.keysight.com/us/en/lib/resources/training-materials/synchronizing-instrument-io-with-opc-srq-and-polling.html)
6. [VXI & Python LAN control Siglent apparatuur](https://telonic.co.uk/programming-example-using-vxi11-lxi-and-python-for-lan-control-without-sockets/)

Ad 1. Redelijk duidelijk artikel van NI met uitgebreide uitleg over hoe de de status van een meetinstrument kan uitlezen. Hierbij een korte samenvatting. Het artikel begint met de stelling dat voor de meeste gevallen geldt dat synchrone communicatie met 'message based instruments' voldoende is. De aanname is dat de in de meeste gevallen een eenmalig enkelvoudige meting/acquisitie dusdanig snel is, dat je vanuit de besturing gezien een vrijwel onmiddellijke reactie van het apparaat kan verwachten. Enige geavanceerde controle over het apparaat is dan niet nodig.

Mocht dat niet meer gelden (het artikel noemt een voorbeeld) dan geeft NI de volgende programmatische opties gebaseerd op door IEEE.488.2 geboden functionaliteit:
1. Zet de VISA timeout property op een hoge waarde.
2. Query synchronisatie door het continu uitlezen van het Status Byte Register. In PyVisa kan dit via de functie (methode) read_stb van de Messagebased Resource class
3. Query synchronisatie door het gebruiken van zgn. 'Service Requests'.
4. Command synchronisatie door het gebruiken van 'Service Requests'
5. Reageren op events die kunnen optreden, ook dit gaat via 'Service Requests'
6. Opvragen van en reageren op instrument specifieke events.

 

## VISA Links

[Intro to SCPI & PyVisa](https://goughlui.com/2021/03/28/tutorial-introduction-to-scpi-automation-of-test-equipment-with-pyvisa/)
[PyVISA Docs](https://www.pyvisa.com/docs/scpi-commands-python)


https://documentation.help/VISA.NET/

Hele interessante website over instrument control icm Python:
https://sweep-me.net/python_projects

## NI-VISA: bloatware en langzaam
Tijdens de uitvoering van een Python meetscript (AC sweep), leek het erop dat NI-VISA enorm traag is. De test werd uitgevoerd onder de volgende condities:
* Een "kaal en vers geïnstalleerde" Windows 11 laptop, waarbij de laptop ruim geheugen en processorkracht heeft en daarom niet de bottleneck kon zijn geweest.
* Een verse installatie van de NI-VISA suite en Python (3.13.3).

Het ging hier om de uitvoering van AC sweep procedure in Python. Tijdens de uitvoering bleek ineens dat het opvragen van een enkele waveform van een Tektronix TDS2002C oscilloscoop een aantal seconden kostte. Een hele teleurstelling: uitvoering van fijnmazige  AC sweep zou zo uren gaan duren en daarmee de bruikbaarheid van labcontrol  onderuithalend. Dit vroeg een nader onderzoek, waarbij ik de volgende vragen en uitgangspunten al had: 

1. Is er een andere, compactere implementatie van VISA? Met andere woorden: kan ik van NI-VISA af? NI installeert  onzinnige tools op de compunter met een footprint van vele vele bytes. Het installatieproces is vervelend en lijkt de opgegeven voorkeuren vierkant te negeren. Eerlijk gezegd was de irritatie de oorzaak om NI als eerste op mijn verdachtenlijstje te zetten.
2. Hoe Kan ik de communicatie tussen apparaat en computer analyseren


Er zijn een aantal opties bedacht om te proberen de hierboven beschreven situatie te verbeteren:

1. Het updaten van de usbdriver in Windows. Hier heb ik wat ervaring mee opgedaan tijdens het schrijven van de code voor OWON functiegenerator. Dit OWON apparaat lijkt de IVI standaard niet te volgen, omdat in apparaat beheer de OWON verschijnt als een USBTMC apparaat. Daarom wil de OWON SCPI via USB praten en dat blijk via de usb1.0 driver van Windows 11 niet te werken. Na onderzoek bleek usb1.0 de oudste variant te zijn met de minste mogelijkheden. Usb1.1 is moderner en ken een aantal implementaties waaronder WinUSB. Of Winusb ook zorgt voor een sneller VISA over USB verbinding is onbekend, althans ik kon dat niet op Internet vinden en ChatGPT gaf daarover ook geen uitsluitsel geven. 
2. wel of geen read/write termination of andere termination proberen => geen effect
3. een kortere timeout =>dat lijkt wel iets effect te hebben, maar het gegeven dat scripts voortijdig crashen wegens een timeout, is een te groot nadeel.

# TEKVISA
Tektronix blijkt een eigen implementatie te hebben van VISA: [TEKVISA](https://www.tek.com/en/search?keywords=tekvisa&facets=_templatename%3dsoftware%26parsedsoftwaretype%3dDriver&sort=desc). Daarbij blijkt er ook Python package te zijn die of via TEKVISA of NIVISA en anders via pyvisa-py alle instrumenten aangesloten op een computer probeert weer te geven: [tm-devices](https://tm-devices.readthedocs.io/latest/).

# Rohde & Schwartz
De derde implementatie die ik al doende per ongeluk tegenkwam, is de VISA implementatie van R&S. Deze implementatie werd besproken in een youtube filmpje, waarbij NI VISA tegenover R&S VISA werd gezet. Conclusie: als je een beetje weet wat je doet, is de R&S implementatie veruit beter, want die is compact, degelijk en snel. NI is lomp groot en je krijgt allemaal zooi op de computer waar je niet om gevraagd hebt. Helaas heb ik de de link niet bewaard.

https://www.rohde-schwarz.com/cz/driver-pages/remote-control/3-visa-and-tools_231388.html
https://www.rohde-schwarz.com/au/driver-pages/remote-control/why-visa_231254.html

en 

https://www.rohde-schwarz.com/cz/applications/r-s-visa-application-note_56280-148812.html



## Toch communicatie maar geen NI noch TEK?

1. Zie https://robertgawron.blogspot.com/2018/09/collecting-and-processing-data-from.html Deze meneer heeft ook code geschreven zie: https://github.com/RobertGawron/IonizationChamber/tree/master

## Andere interessante ontdekkingen

1. https://pylablib.readthedocs.io/en/latest/index.html
2. https://github.com/pymeasure/pymeasure en ook: https://pymeasure-viks.readthedocs.io/_/downloads/en/stable/pdf/
3. https://www.tek.com/en/documents/technical-brief/enhance-productivity-with-hsi
4. leuk filmpje van Element14 https://www.youtube.com/watch?v=1HQxnz3P9P4

# IVI
https://www.keysight.com/us/en/assets/7018-07362/application-notes/5991-0603.pdf

## PyVisa en lowlevel
https://sites.science.oregonstate.edu/~hetheriw/whiki/ph415_s15/tasks/dsp/files/pci6221/python/CallingVISADLL.py

https://github.com/pyvisa/pyvisa/issues/741

https://towardsdatascience.com/run-your-python-code-up-to-80x-faster-using-the-cython-library/

# USB & seriële VISA
Op het vlak van seriële communicatie met instrumenten kent VISA een aantal mogelijkheden: 
1. ASRL: een seriële RS232 achtige verbinding, al dan niet over een "USB virtual comport"
2. USB INSTR: VISA's manier om de door IVI beheerde TMC standaard over USB aan te geven. Deze standaard wordt ook wel USBTMC genoemd, wat de afkorting is voor USB Test & Measurement Class.
3. USB RAW: deze wordt gebruikt wanneer een instrument geen USBTMC implementeert, maar wel kan communiceren over USB. Zie deze [link](https://documentation.help/NI-VISA/UsingNIVISAtoCommunicatewithYourUSBDevice.html) voor informatie.

## USBTMC 
De USB-TMC (Test & Measurement Class) is een protocol bedoeld om een gestandaardiseerde interface te bieden naar meetapparatuur via USB. Eén van de doelen is het bieden over GPIB achtige protocolling over USB. Er blijken Python implementaties te zijn van USBTMC. Interessant, want naast het omzeilen van NI-VISA middels een driver van de fabrikant van het instrument, zou USBTMC een ander alternatief kunnen zijn. Hopelijk (veel) sneller, maar bij gelijke functionaliteit, scheelt het op zijn minst enorm veel bloatware die NI op een (Windows) PC drukt.

## USBTMC & Python
Omdat Labcontrol in Python is geschreven, ligt het voor de hand een klein zoektocht naar 'native Python USBTMC implementatie' op het Internet te doen. Dit leverde twee interessante links op:

1. [python-usbtmc](https://github.com/python-ivi/python-usbtmc)
2. [universal_usbtmc](https://github.com/pklaus/universal_usbtmc)

### Python-USBTMC
https://github.com/python-ivi/python-usbtmc. Dit lijkt een serieus en stabiel stukje software te zijn. De 'Python USBTMC Readme' van deze github, zie [link](https://github.com/python-ivi/python-usbtmc?tab=readme-ov-file#python-usbtmc-readme) geeft als eerste een link naar een [wiki info pagina](https://alexforencich.com/wiki/en/python-usbtmc/start) over Python USBTMC waarop weer een referentie staat naar de [pypi project pagina](https://pypi.org/project/python-usbtmc/). De readme bevat een ook een [paragraaf](https://github.com/python-ivi/python-usbtmc?tab=readme-ov-file#windows-setup) voor installatie op Windows. Voor installatie op Windows zijn twee zaken nodig: 1. [pyusb](http://sourceforge.net/projects/pyusb/) of de [pyusb wiki](https://sourceforge.net/p/pyusb/wiki/Home/) en 2. [libusb-win32](http://www.libusb.org/wiki/libusb-win32). De link naar libusb-win32 werkt niet. Op diverse fora staat genoemd dat deze verplaatst is naar [libusb.info](https://libusb.info/). Op deze site vind je een [link](https://github.com/libusb/libusb/wiki/Windows) naar het gebruik van libusb onder Windows, met heldere informatie. De libusb site meldt ook dat de oude site (.org) uit de lucht is. Via de hierboven genoemde pyusb link kom je, net als via libusb.info, wel op de juiste sites voor libusb-win32, waaronder de [github site](https://github.com/mcuee/libusb-win32) van libusb-win32. Deze github noemt kort en duidelijk het doel van deze driver: 'libusb-win32 is a port of the libusb-0.1 API for Windows with some additional asynchronous transfer support. The library allows user space applications to access many USB device on Windows.' Overigens lijkt Microsoft zelf ook een driver te hebben in de vorm van WinUSB, zie ook elders op deze pagina.

Analyse van de Python usbtmc code zie [hier](https://github.com/python-ivi/python-usbtmc/blob/master/usbtmc/usbtmc.py), levert een aantal interessante observaties op:
1. er zijn functies voor het zoeken van een instrument (`find_device()` en `list_resources()`)
2. Blijkbaar wordt een geldig VISA instrument ID zoals:

* USB::1234::5678::INSTR
* USB::1234::5678::SERIAL::INSTR
* USB0::0x1234::0x5678::INSTR
* USB0::0x1234::0x5678::SERIAL::INSTR 
gevormd door een aaneenschakeling van `("USB::%d::%d::INSTR" % (idVendor, idProduct))` en `("USB::%d::%d::%s::INSTR" % (idVendor, idProduct, iSerial))`

### Universal-usbtmc
[universal_usbtmc](https://github.com/pklaus/universal_usbtmc) is grotendeels gebasseerd op python-usbtmc. Dit project zou het geklooi met alle verschillende opties rondom instrument control moeten oplossen. Dit project heeft net als voorgaande ook een [pypi project pagina](https://pypi.org/project/universal_usbtmc/)


## USB RAW: libusb
1. https://libusb.info/
2. https://sourceforge.net/projects/libusb/
3. github.com/libusb/libusb/wiki


https://github.com/dqtick/TekTronix-TDS2024C-usbtmc-com_cntrl-

https://github.com/MarkHedleyJones/pyLabInstruments

https://www.eevblog.com/forum/testgear/download-speed-from-rigol-ds1054z-or-similar-oscilloscope-to-a-pc/25/

## USB en Windows
De documentatie van en over USBTMC en libusb laat zien dat de software oorspronkelijk voor Linux/Unix gebasseerde systemen is geschreven. Dus werkt het (sneller/beter/makkelijker) op Linux of MacOS, omdat e.e.a. al in het besturingssysteem zit. Voor Windows lijkt dat anders. Hoe precies is de vraag, want er zijn veel projectjes en andere URL's te vinden op Internet. Wat wel bekend is, dat Microsoft een eigen 'WinUSB' driver systeem heeft. zie hiervoor:
1. https://en.wikipedia.org/wiki/WinUSB
2. https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/winusb-installation
3. https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/automatic-installation-of-winusb

Voor het makkelijk installeren van WinUSB op een Windows systeem kan het tooltje 'Zadig' gebruikt worden, zie: https://zadig.akeo.ie
. 


#OWON DGE1060

De Chinese firma OWON maakt zeer goed betaalbare labapparatuur die degelijk ogen en ook zo voelen. Zo heb ik via AliExpress voor 70 euri een DGE1060, een functiegenerator (één kanaal) met ca 60 MHz bandbreedte en met een enorme verzameling voorgeprogrammeerde signalen. Hoewel dat door OWON niet duidelijk wordt aangegeven, was er het vermoeden dat deze generator (serie) ook via SCPI bestuurd zou kunnen worden.

# Besturing via pyvisa

De generator is benaderbaar via pyvisa-py, dus via resourcemanager("@py"). Dat werkt prima, maar niet zo lekker met andere apparaten, omdat die alleen met pyvisa te vinden zijn. Beide VISA implementaties naast elkaar draaien, levert gedoe op.

# Besturing via pyusb

Om pyusb te gebruiken moet de libusb.dll geladen worden. Dat ziet er in Python als volgt uit:

`backend  =  usb.backend.libusb1.get_backend(find_library=lambda x: "C:\\pyenv\\labcontrol\\Scripts\\libusb-1.0.dll")`

Naast bovenstaande code gelden er nog twee voorwaarden, afleidbaar uit de code:

1. Je moet aan een libusb.dll bestand zien te komen, die bedoeld is voor Windows.
2. Je moet Python vertellen waar deze dll te vinden is. 

Uiteindelijk is het gelukt om de OWON via pyusb te benaderen. Een belangrijke stap is het installeren van de "WinUSB" driver voor Windows met het tooltje Zadig. Het installeren van de WinUSB driver met Zadig was genoeg, de Python code heb ik daarvoor niet aangepast.

# SCPI stuff

https://github.com/j123b567/scpi-parser

# INSTRUMENTATIE
## TDS2002C
### Communicatie TDS2002C USB gaat wel heel langzaam
Probleem: opvragen van 2 waveforms met Python en VISA (NI-VISA of TEKVISA) kost ca 3.87 seconden. De TDS2002C verstuurt 2500 samples per waveform.
Dus bijna 4 seconden voor 5k 8bits samples is echt wel veel. 

Onderzoek:
1. Op https://forums.ni.com/t5/Instrument-Control-GPIB-Serial/Varying-Query-Time-for-TDS-2024-B/td-p/2135968 (uit 2012) staat dat er mogelijk een probleem is met de USB implementatie van de gebruikte TDS2024B scope. Er is navraag gedaan bij Tektronix maar geen duidelijk reactie. Er staat ook dat de CURVE? query 'synchronisatie problemen' veroorzaakt. Het is niet duidelijk wat of waar. 
2. Op ander forum staat dat je de GPIB commando's *OPC en *RESET moet analyseren.
3. Op https://github.com/crasic/Bud_GPIB/blob/master/drivers/TDS_540.py staat een GPIB implementatie voor de TDS540, een iets hogere model scoop dan een TDS2002C. Het interessante van deze implementatie is het gebruik van read_raw i.p.v. read_binary_values of zoiets.
4. op https://github.com/tektronix/Programmatic-Control-Examples/blob/master/Examples/Oscilloscopes/BenchScopes/src/SimplePlotExample/tbs_simple_plot.py staat een voorbeeld via serieel, met allerlei reset commando's ertussen en error checking

Aanpak:
1. Analyse met TekVisa tooling
2. Siglent proberen

Resulaten:
1. TekVisa heeft een instrument manager en een call monitor. Via de instrument manager kun je berichten naar de TDS sturen. Conclusie: *IDN? en curve? query zijn met de Instrument Manager veel sneller dan met Python. Via de Call manager kun je zien welke berichen de Tektronix Instrument Manager naar de scoop stuurt. Misschien kan ik die berichten nog analyseren in hoop dat ik daarmee sneller kan communiceren.


## TekVisa metingen

Als eerste *IDN?:
<img width="1355" height="945" alt="afbeelding" src="https://github.com/user-attachments/assets/c563be61-8b5f-41de-a39e-f123e48b2007" />

Als tweede CURVE?
<img width="1449" height="840" alt="afbeelding" src="https://github.com/user-attachments/assets/7e1f6ab7-3213-4574-8d7e-9e7f1d5c3d2d" />
 
En bij bovenstaande curve query hieronder de output van de call monitor:L
<img width="1332" height="459" alt="afbeelding" src="https://github.com/user-attachments/assets/b856d879-d3b2-4cec-b1cb-e5441d3e323c" />

N.a.v. van de info uit de call manager heb ik in Python geprobeerd de queries te voorzien van '\n' en '\r\n'. Dat werkt absoluut niet: direct een timeout van de oscilloscoop.

### Nader onderzoek naar oorzaken trage communicatie USB TDS2002C
# Tektronix TDS2002C Experimenten
Tijdens testen van een AC sweep script in Python, bleek dat het opvragen van twee 'Waveforms' van een TDS2002C erg lang te duren: 3.5 tot bijna 4.7 seconden. dat is ruim 1.75 sec per waveform! De vraag was ligt dit aan NI-VISA, aan de TDS2002C, aan de laptop performance, aan Python of aan PyVisa. Vanwege geklooi met de NI MyRIO DAQ, was de gok dat het waarschijnlijk aan NI-VISA lag.

## Een TDS2002C i.c.m. een laptop met TekVISA erop
Aanpak:
* een herstelpunt onder Windows 11 gemaakt
* NI-VISA eraf, TekVISA erop.
* na opstarten, opnieuw uitvoeren van het AC sweep script

Constatering: weinig verschil, misschien iets sneller, maar nog steeds zo'n 3.5 seconden. Dat is frustrerend. NI-VISA toch niet het probleem? TekVISA ook al even brak?

### Waveformpreamble niet opvragen
Dat scheelt: ca 1.8 seconden, bijna 2x zo snel. Vreemd. Zoveel data is een preamble ook niet. Kan ook betekenen dat er ergens bij een query telkens een wachttijd volgt. Gek.

### Tektronix Instrument Manager gebruiken.
Via de systemtray open je de tooling van Tektronix:
<img width="803" height="612" alt="afbeelding" src="https://github.com/user-attachments/assets/23455fc7-d270-4049-b274-f17ffb80e1d0" />

Via het knopje 'Talker/Listener' kom je in scherm waarmee je SCPI commando's naar apparaat van keuze kunt sturen, waarbij het scherm direct de belangrijkst communicatie info naar en van het apparaat weergeeft. Uitgebreidere info krijg je als je via de systemtray de 'Call Monitor' opstart:
<img width="1484" height="436" alt="afbeelding" src="https://github.com/user-attachments/assets/c457acc8-34d1-4cf3-8848-ae1ed285f28e" />

Dit geeft interessante informatie, want:
1. Een waveformpreamble opvragen is inderdaad 'duur': de read duurt 1.38 seconden.
2. Het schrijven naar de TDS2002C is snel: 0.2 à 0.3 ms, behalve dan het schrijven van het preamble commando (30 ms)
3. Het lezen van de (binaire) waveform data gaat snel: 0.165 s
Het lijkt erop dat TekVISA (en NI-VISA) qua tijd niet de grootste bottlenek is. Dat moet eerder of Python of PyVisa zijn. Gok is de laatste.

Overigens is het interessant om de verschillen tussen de communicatie te zien vanuit PyVisa of vanuit Tek's Talker. Eerst die vanuit Tek:
<img width="1127" height="345" alt="afbeelding" src="https://github.com/user-attachments/assets/43a99549-32b4-44f5-9b60-9e6ad07b30ef" />

hieronder de output bij query van een preamble:

<img width="1901" height="70" alt="afbeelding" src="https://github.com/user-attachments/assets/f4b01b0f-18eb-4bf7-983b-4c44f83707dd" />


En hieronder die vanuit PyVisa:
<img width="1431" height="258" alt="afbeelding" src="https://github.com/user-attachments/assets/abb25ca7-8f63-4ab7-ae14-40bf49d394c3" />

<img width="1248" height="161" alt="afbeelding" src="https://github.com/user-attachments/assets/450c3fc2-c5e0-493f-80c6-2b784bea3442" />

<img width="1479" height="311" alt="afbeelding" src="https://github.com/user-attachments/assets/18c6461c-f0bf-4fac-91c7-f55730b8204d" />

### Read termination uitzetten.
Via deze [link](https://github.com/pyvisa/pyvisa/issues/741) de poging gedaan om de read termination uit te zetten.
Tijdens het aanmaken van de TekScope object wordt i.p.v:
```
mydev.read_termination = '\n'
mydev.write_termination = '\n'
```
Het volgende uitgevoerd:
```
mydev.encoding = 'latin_1'
mydev.read_termination = None 
mydev.write_termination = None 
```
Dat heeft al wat iets effect: een waveform query kost nu 1.5397040843963623 seconden, een kleine winst tegen de 1.75 seconden eerder.

### Een zichtbare trace niet opnieuw zichtbaar maken
Voor de zekerheid had ik bij het capturen van een kanaal de code opgenomen voor het zichtbaar maken van de trace op het scherm, omdat capturen van een niet zichtbare trace een foutmelding op levert. In de Tek Call monitor viel op dat de waveform preamble query in dat geval duidelijk langer duurder. Waarom? Geen idee, maar het was de reden om die ene regel code uit de capture methode te halen.

Dat heeft een heel aardig effect: 1 waveform capture kost nu: 1.0539557933807373 sec


### Capturing zonder query van de waveform preamble.
Eveneens voor de zekerheid wordt bij elke query de preamble opgehaald, want dan heb je altijd de laatste configuratie uit de oscilloscoop. Maar die aanpak is wel duur met 0.8 sec volgens de call monitor. Niet bij elke capture hoeft de instelling van de scoop te zijn veranderd. Daarnaast zou je op basis van de meting vooraf een instelling van de scoop kunnen forceren. Waarom dan die instelling opvragen. Die weet je dan toch, het is alleen wat meer geklier in de code. Als test gooi ik het opvragen van de preamble uit de capture.

Dit levert opnieuw een leuke versnelling op: 1 maal capture (zonder preamble) kost nu nog 0.21351289749145508 sec. Dat scheelt enorm.

## Wel of niet expect_termination=False in read_binary_values
Met de toevoeging wordt de instructie om een waveform van de TdS op te vragen:

`bin_wave = self.visaInstr.query_binary_values('curve?\n', datatype='b', expect_termination=False, container=np.array)`
Dat heeft als resultaat:
`1 maal een capture kost: 0.22129535675048828`

En die waarde blijft aardig stabiel. Zonder de toevoeging, dus met instructie:
`bin_wave = self.visaInstr.query_binary_values('curve?\n', datatype='b', container=np.array)`
Kost het:
1 maal een capture kost: 0.21689510345458984

Dat maakt dus nauwelijks verschil. Logisch, want end-termination check was al uitgezet.

### HEADER ON or HEADER OFF
Zie de TDS programmer manual: Header en Verbose. beide kunnen uit. Header OFF: dan krijg je alleen de data, dus moet iets sneller zijn. Verbose OFF: dan retourneert de scope alleen korte namen. Zal ook iets sneller zijn....
Na testen blijkt dat de Header al uit stond bij deze TDS. Verbose on/off, maakt niet uit.

### Even vergelijken: de siglent SDS1202x-e proberen

Dat gaat een stuk sneller:
1 maal een capture kost: 0.016802549362182617 sec, waarbij de geheugendiepte op 7K was ingesteld. Echt veel sneller dan de TDS!

### TDS2002C hack

het lijkt alsof het mogelijk is de 2002C te upgraden, zie https://www.eevblog.com/forum/testgear/tds-1000-2000-3000-bw-hack/

#OWON DGE1060

De Chinese firma OWON maakt zeer goed betaalbare labapparatuur die degelijk ogen en ook zo voelen. Zo heb ik via AliExpress voor 70 euri een DGE1060, een functiegenerator (één kanaal) met ca 60 MHz bandbreedte en met een enorme verzameling voorgeprogrammeerde signalen. Hoewel dat door OWON niet duidelijk wordt aangegeven, was er het vermoeden dat deze generator (serie) ook via SCPI bestuurd zou kunnen worden.

# Besturing via pyvisa

De generator is benaderbaar via pyvisa-py, dus via resourcemanager("@py"). Dat werkt prima, maar niet zo lekker met andere apparaten, omdat die alleen met pyvisa te vinden zijn. Beide VISA implementaties naast elkaar draaien, levert gedoe op.

# Besturing via pyusb

Om pyusb te gebruiken moet de libusb.dll geladen worden. Dat ziet er in Python als volgt uit:

`backend  =  usb.backend.libusb1.get_backend(find_library=lambda x: "C:\\pyenv\\labcontrol\\Scripts\\libusb-1.0.dll")`

Naast bovenstaande code gelden er nog twee voorwaarden, afleidbaar uit de code:

1. Je moet aan een libusb.dll bestand zien te komen, die bedoeld is voor Windows.
2. Je moet Python vertellen waar deze dll te vinden is. 

Uiteindelijk is het gelukt om de OWON via pyusb te benaderen. Een belangrijke stap is het installeren van de "WinUSB" driver voor Windows met het tooltje Zadig. Het installeren van de WinUSB driver met Zadig was genoeg, de Python code heb ik daarvoor niet aangepast.

# HANTEK 6022BL

Hantek biedt een aantal low cost USB oscilloscopen aan. De 6022BL is daar één van en kost bij AliExpress ca 70 euro (maart 2025). Voor die 70 euro heb je een leuke hobby oscilloscoop met 2 kanalen met 20 Mhz bandbreedte (zo men beweert) en een logic analyzer van 16 kanalen. Leuk dingetje voor een leuke prijs. Maar voor die conclusie moet je niet de standaard drivers en Windows applicatie van Hantek zelf gebruiken, dat is niet veel. In de eerste plaats omdat je direct zit dat de nullijn van het scoopje wel heel onrustig is, maar ook omdat de Hantek applicatie er echt niet uitziet en gewoon niet lekker in het gebruik is.
 
Gelukkig kun je voor deze scoop via sigrok, een 'open hardware community', alternatieve (opensource) drivers, een mooie Window applicatie en Python aansturing vinden. Deze software helpt je open source drivers op de hantek zetten. Dat is heel mooi, want deze Hantek ondersteunt 'out of the box' geen Python. Deze pagina bestaat uit twee delen: het eerste deel is een complete instructie voor Windows 11, die is gebaseerd op verschillende bronnen, die vermeld staan in deel 2. 

# Hantek Windows 11 installatie
Als je de relevante info uit de diverse bronnen weet te peuteren en uit weet te voeren, gaat het lukken om de Hantek scope met Python te besturen. Het is mij, na wat geklier, uiteindelijk ook geluk. Daarom vind je in deze paragraaf, als samenvatting, de stap voor stap instructie voor installatie op een Windows 11 laptop. LET OP: de besturing gaat op deze wijze NIET via VISA. Dat is duidelijk nog wel de wens voor de toekomst.

## Installeer Python en maak een virtual environment aan.
**LET OP. Voor mensen die Python code schrijven in Visual Studio Code en denken via de ingebouwde terminal te kunnen installeren: dat dacht ik ook. Maar dat ging subtiel mis. De terminal in Visual mist bepaalde rechten waardoor onderstaand installatie proces gaat mislukken. Voor wie dit geldt: open een cmd shell en doe het handmatig!**

Voor diegenen die nog geen Python en virtual environment (venv) op hun machine hebben:
1. Als je dat nog niet hebt gedaan: installeer een recente Python versie op jouw systeem.
2. Als je dat nog niet hebt gedaan: maak een Python virtual environment (venv) aan. LET OP: bij voorkeur korte paden gebruiken en vermijd spaties!
<details>

<summary>Laat mij zien hoe ik een venv moet maken</summary>

* Open een cmd scherm (een shell) en ga naar de root, voer het volgende commando uit: `cd c:\`
* Maak nu onder de root een map pyenv aan, door het uitvoeren van het volgende commando: `mkdir pyenv`
* Navigeer naar deze map: `cd pyenv`
* Maak een venv met de naam labcontrol aan: `python -m venv labcontrol`
* Activeer deze omgeving: `c:\pyenv\labcontrol\Scripts\activate`

</details>



## Installeren juiste Hantek Windows driver
1. Maak een kloon van deze repo.
2. De meegeleverde Hantek Windows driver is niet geschikt. Om met Python de Hantek te kunnen besturen moet je de Openhantek Windows Driver gebruiken. Die vind je in deze repo in de map `\firmware\hantek\OpenHantek_Windriver` of hier (todo: link)
3. Open de map van de OpenHantek Driver via de File Explorer, selecteer het `OpenHantek.inf` bestand, klik rechter muisknop en kies voor "installeren". Doe dit ook als je (per ongeluk) de meegeleverde Hantek driver al had geïnstalleerd.

## Installeer de juiste usb bibliotheek voor Python.
4. In de map \firmware\Hantek\libusb staat het bestand `libusb-1.0.dll`.  
6. Kopieer het bestand `libusb-1.0.dll`naar de map waar python.exe staat.
Opmerking: de libusb-1.0.dll komt uit een sourceforge libusb archief. Dit archief (een .7z bestand) kun je [hier](https://sourceforge.net/projects/libusb/files/libusb-1.0/libusb-1.0.28/) downloaden. Pak het bestand uit en dan vind je het dll bestand in de \libusb-1.0.28\MinGW64\dll map.
<details>
<summary>Laat mij zien hoe</summary>

* Ga naar de directory waar jij jouw Python virtual environment hebt aangemaakt. Bijvoorbeeld `c:\pyenv\labcontrol\scripts\`
* Kopieer het bestand `libusb-1.0.dll`naar deze map.

</details>

## Installatie van de Python HantekAPI
Dit is de laatste stap om met Python de Hantek te kunnen besturen. Hiervoor moet je de volgende stappen uitvoeren:
1. Zorg dat jouw Python Virtual Environment (venv) geactiveerd is: `c:\pyenv\labcontrol\Scripts\activate`
2. `git clone https://github.com/Ho-Ro/Hantek6022API`
3. `cd Hantek6022API`
4. `pip install .` Vergeet de punt hier niet!
Deze repo heeft map met voorbeelden die je kunt uitproberen. Bij mij werkt het!
Opmerking: op Sigrok en op andere plekken is duidelijk te lezen dat de Hantek scope de firmware niet vasthoudt.
De Python code in de Hantek6022API laadt elke keer de juiste firmware in de Hantek voor dat er gecommuniceerd wordt.

# Integratie van Hantek 6022 in Labcontrol
De Hantek 6022 heeft alleen een eigen protocol over USB, geen VISA. De huidige aanpak is om met een minimale server, een VISA Socket interface te faken.  De namaak SCPI commando's worden door de server vertaald naar HANTEK usb commando's.
Daarvoor is enig begrip van de Hantek6022API wel handig. Dat begrip is gebaseerd op de Python voorbeelden van deze repo. Het lastigste voorbeeld is de streaming in python. Deze staat in het bestand `realtime_qt.py`. Deze paragraaf probeert een analy 


***

# Bronnen

## Sigrok
Bovenaan de homepagina van [Sigrok](https://sigrok.org/wiki/Main_Page) staat duidelijk omschreven wat het doel is: "The sigrok project aims at creating a portable, cross-platform, Free/Libre/Open-Source signal analysis software suite that supports various device types". De Hantek pagina van sigrok vind je [hier](https://sigrok.org/wiki/Hantek_6022BE)

## OpenHantek
Sigrok levert de firmware voor de Hantek, waarmee je een eigen applicatie bovenop kan bouwen. Maar je kan ook via Github zo'n applicatie dowloaden. (OpenHantek)[https://github.com/OpenHantek] is zo'n implementatie. Op deze [repo](https://github.com/OpenHantek/OpenHantek6022) vind je een implementatie voor de 6022. De info die je nodig hebt om de open hardware drivers in te laden staat [hier](https://github.com/OpenHantek/OpenHantek6022?tab=readme-ov-file#usb-access). De benodige .inf vind je in deze repo, maar die wordt niet geupdate!

## Hantek6022API
Om te zorgen dat je de aangepaste Hantek driver kunt inzetten met Python besturing, moet je op de [Hantek6022API](https://github.com/Ho-Ro/Hantek6022API) repo kijken. Hoewel alle software in principe voor Linux is gemaakt, werkt het dus ook op Windows 11. De instructie om dit voor elkaar te krijgen vind je [hier](https://github.com/Ho-Ro/Hantek6022API?tab=readme-ov-file#it-may-even-work-under-windows). 

    






