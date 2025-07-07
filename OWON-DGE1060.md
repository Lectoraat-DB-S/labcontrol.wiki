De Chinese firma OWON maakt zeer goed betaalbare labapparatuur die degelijk ogen en ook zo voelen. Zo heb ik via AliExpress voor 70 euri een DGE1060, een functiegenerator (één kanaal) met ca 60 MHz bandbreedte en met een enorme verzameling voorgeprogrammeerde signalen. Hoewel dat door OWON niet duidelijk wordt aangegeven, was er het vermoeden dat deze generator (serie) ook via SCPI bestuurd zou kunnen worden.

# Besturing via pyvisa

De generator is benaderbaar via pyvisa-py, dus via resourcemanager("@py"). Dat werkt prima, maar niet zo lekker met andere apparaten, omdat die alleen met pyvisa te vinden zijn. Beide VISA implementaties naast elkaar draaien, levert gedoe op.

# Besturing via pyusb

Dat is uiteindelijk gelukt. Hoewel ik de stappen niet in detail heb opgeschreven, is de belangrijkste stap waarna de generator wel benaderbaar was, het installeren van de "WinUSB" driver voor Windows met het tooltje Zadig. Daarnaast moet je ervoor zorgen dat je de Python runtime dwingt om libusb1 te gebruiken en de omgeving keihard naar de locatie van de .dll te wijzen. In Python code ziet dat er als volgt uit:
`backend  =  usb.backend.libusb1.get_backend(find_library=lambda x: "C:\\pyenv\\labcontrol\\Scripts\\libusb-1.0.dll")` 