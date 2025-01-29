# De installatiehandleiding (concept!) is:
1. Je krijgt van de practicumbegeleiding een downloadlink naar het bestand labcontrol.exe.
2. Download het bestand labcontrol.exe naar jouw computer.
3. Verplaats labcontrol.exe naar de root van jouw HDD. Zeer waarschijnlijk is dat ”c:\”.
4. Dubbelklik op labcontrol.exe. De installer maakt als eerste een subdirectory “labcontrol” aan. Daarin wordt alle benodigde software gezet en relevante snelkoppelingen aangemaakt. Deze directory wordt vanaf nu kortweg root genoemd. Let op: het uitpakken van de software door de installer kan een poosje duren!
4. Wacht tot installer klaar is met installeren. Open nu de zojuist aangemaakte root map met de Windows Verkenner.
5. Start Jupyter Notebook, doet dat via de snelkoppeling in de root map. Er verschijnt een CMD shell, waarin een Jupyter Notebook Server instantie wordt opgestart. Er wordt ook een webpagina geopend, waarin het startscherm van Jupyter Notebook wordt getoond.
6. Open het bestand getStarted.ipynb, door er op te dubbelklikken. Dit bestand is een jupyter notebook dat je helpt de installatie af te ronden. 
7. Labcontrol leunt op National Instrument's VISA driver. Het opstarten van de installer voor deze driver gaat via een Jupyter Notebook pagina. Open het bestand getStarted.ipynb. **Let op: niet openen via Windows Verkenner!! Alleen openen via het Jupyter Notebook startscherm!!!**
7. Lees de uitleg en instructie goed door. Voer het codeblok onderaan de pagina uit.
8. Nadat de driver volledig is geïnstalleerd, kun je dit notebook sluiten. De computer is labcontrol ready!

# Achtergrond info
De basis is WinPython, die ik heb uitgebreid door er een VISA installer en de relevante labcontrol python scripts eraan toe te voegen. Het mooie van WinPython: het is een zelfstandige, losdraaiende Python distro voor Windows. Registreren binnen Windows hoeft niet: pleur de WinPython directory ergens op je computer en runnen maar. Ben je er klaar mee, verwijder je de directory en je bent ervan af, zonder dat je blijft zitten met een nog zwaarder vervuilde WinReg. WinPython heeft naast plotting zo’n beetje alle leuke wiskundige en data-analytische pakketten aan boord met daarbij ook Jupyter. 