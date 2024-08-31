
Tenminste 2 versies van Powershell blijken in omloop te zijn:
1. Microsoft Powershell, versie 5.1
2. Powershell, versie 7.x. Deze versie van powershell kun je starten met het commando pwsh.
Zie [documentatie](https://learn.microsoft.com/nl-nl/powershell/scripting/whats-new/differences-from-windows-powershell?view=powershell-7.4) van Microsoft over de verschillen tussen deze twee.

Microsoft Powershell is het oudst van de twee. Daarom dat de beste variant,omdat onbekend is welke versie van Windows een willekeurige student op zijn laptop draait.

## Microsoft Powershell opties
Omdat (zeer waarschijnlijk) het standaard Windows gedrag bij dubbelklikken het openen van een .ps1 in Notepad is, moet een .bat bestand een powershell opstarten en het gewenste .ps1 bestand uitvoeren. Dat blijkt na downloaden op een willekeurige computer niet goed te werken: het script wordt deels geblokkeerd: downloaden en installeren van een (digitaal ondertekende) Python installer is geen enkel probleem, maar het scriptmatig opstarten van de zojuist geïnstalleerde Python is verboden. Knap vervelend! Meer personen blijken hier last van te hebben, zie deze [link](https://stackoverflow.com/questions/73814620/how-do-i-get-my-own-powershell-script-to-run-keep-getting-an-error). Conclusie: omdat het script de status 'downloaded from evil Internet' heeft, mag er vrij weinig. Op deze [site](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1) vind je alle switches die je powershell mee kan geven. Uitleg over het beleid wat er wel of niet mag worden uitgevoerd door powershell vind je [hier](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-5.1)