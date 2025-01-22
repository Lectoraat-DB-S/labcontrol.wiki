# De installatiehandleiding voor de studenten (concept) is:
1. Download labcontrol.exe via deze <<link>>.
2. Verplaats labcontrol naar een gewenste plek op de HDD. Let op: geen spaties in de mapnaam. Suggestie: zet de sfx in de root, dus ”c:\”.
3.Pak de sfx uit, wat behoorlijk wat tijd kost. Het uitpakken kun je starten door te dubbelklikken op labcontrol.exe. De SFX maakt zelf een subdirectory “WPy64-31241” aan. Hierin worden alle relevante shortcuts en software ingezet. Deze directory wordt hierbij ROOTDIR_LABCONTROL genoemd.
4. Nadat de installer alles heeft ingepakt, open de zojuist aangemaakt ROOTDIR_LABCONTROL
5. Start Jupyter Notebook, door op de snelkoppeling te klikken.
6. Open, via het Jupyter Notebook startscherm, het bestand getStarted.ipynb
7. Lees de uitleg en instructie goed door. Voer het codeblok onderaan de pagina uit.
8. Nadat de driver volledig is geïnstalleerd, kun je dit notebook sluiten. De computer is labcontrol ready!

# Achtergrond info
De basis is WinPython, die ik heb uitgebreid door er een VISA installer en de relevante labcontrol python scripts eraan toe te voegen. Het mooie van WinPython: het is een zelfstandige, losdraaiende Python distro voor Windows. Registreren binnen Windows hoeft niet: pleur de WinPython directory ergens op je computer en runnen maar. Ben je er klaar mee, verwijder je de directory en je bent ervan af, zonder dat je blijft zitten met een nog zwaarder vervuilde WinReg. WinPython heeft naast plotting zo’n beetje alle leuke wiskundige en data-analytische pakketten aan boord met daarbij ook Jupyter. 