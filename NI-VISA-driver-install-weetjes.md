Na enig onderzoek dacht ik dat de instructie om Ni-VISA driver automatisch en stil te installeren was:
ni-visa_24.8_online.exe /q /AcceptLicenses yes

Gebaseerd op onderstaande links:
* https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YIUlCAO&l=nl-NL
* https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YHpYCAW&l=nl-NL
* https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YH1ECAW&l=nl-NL
* https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000YI78CAG&l=nl-NL

Maar dat klopt blijkbaar niet. Uitgaande dat voor NI-VISA driver install hetzelfde geldt als voor Labview, legt deze[link](https://forums.ni.com/t5/LabVIEW/LabView-silent-install-not-working/m-p/4371110#M1284704) uit, dat tegenwoordig een 'Package Manager-based installer' gebruikt wordt. Daarmee zijn de command-line parameters ook veranderd. Voor informatie hierover zie:
 https://www.ni.com/docs/en-US/bundle/package-manager/page/automate-installer.html

Het nadeel van de huidige werkwijze, het downloaden en installeren van NI-VISA, is dat je een pakket van heel veel MB's binnen de deur haalt, terwijl je daarvan eigenlijk heel weinig van gebruikt. 

