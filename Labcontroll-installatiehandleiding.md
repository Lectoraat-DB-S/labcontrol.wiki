# De installatiehandleiding (concept!) is:
1. Je krijgt van de practicumbegeleiding een downloadlink naar het bestand labcontrol.exe.
2. Download het bestand labcontrol.exe naar jouw computer.
3. Verplaats labcontrol.exe naar de root van jouw HDD. Zeer waarschijnlijk is dat ”c:\”.
4. Dubbelklik op labcontrol.exe. Hierdoor wordt de installer gestart, waarbij er als eerste een subdirectory “labcontrol” wordt aangemaakt. In deze map wordt alle software gezet en worden alle relevante snelkoppelingen aangemaakt. Deze directory wordt hierbij ROOTDIR_LABCONTROL genoemd.
4. Nadat de installer alles heeft ingepakt, open de zojuist aangemaakte map. Anders gezegd: open ROOTDIR_LABCONTROL via de File Explorer.
5. Start Jupyter Notebook, door op de snelkoppeling te klikken. Er verschijnt een CMD shell, waarin een Jupyter Notebook Server instantie wordt opgestart. Daarnaast wordt er een webpagina geopend, waarin het startscherm van Jupyter Notebook wordt getoond.
6. Open het bestand getStarted.ipynb. **Let op: niet openen via Windows FileExplorer!! Alleen openen via het Jupyter Notebook startscherm.**
7. Lees de uitleg en instructie goed door. Voer het codeblok onderaan de pagina uit.
8. Nadat de driver volledig is geïnstalleerd, kun je dit notebook sluiten. De computer is labcontrol ready!

# Achtergrond info
De basis is WinPython, die ik heb uitgebreid door er een VISA installer en de relevante labcontrol python scripts eraan toe te voegen. Het mooie van WinPython: het is een zelfstandige, losdraaiende Python distro voor Windows. Registreren binnen Windows hoeft niet: pleur de WinPython directory ergens op je computer en runnen maar. Ben je er klaar mee, verwijder je de directory en je bent ervan af, zonder dat je blijft zitten met een nog zwaarder vervuilde WinReg. WinPython heeft naast plotting zo’n beetje alle leuke wiskundige en data-analytische pakketten aan boord met daarbij ook Jupyter. 