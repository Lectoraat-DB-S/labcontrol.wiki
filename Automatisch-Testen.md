'Automated Testing' is een techniek om software te testen (te valideren) op correcte functionaliteit, zie [hier](https://www.techtarget.com/searchsoftwarequality/definition/automated-software-testing) en dit [artikel](https://www.toptal.com/python/an-introduction-to-mocking-in-python) voor uitleg hierover.
Deze tak van sport is enorm gegroeid dankzij 'Agile' en 'DevOps' methodieken, wat je ook weer terug kun zien in 'Continuous Delivery' (CD) & 'Continious Integration' (CI). Doel: het software(test)proces sneller maken, door het testen zoveel mogelijk te automatiseren. Zodra ontwikkelaars nieuwe functionaliteit in de software hebben geschreven en in de repository hebben ingecheckt, controleert CI de nieuwe code op fouten en gevaren en CD controleert of de software wel goed werkt, automatisch! Zie: [bron](https://www.geeksforgeeks.org/automation-testing-software-testing/).

# Unittest: de ingebouwde Python optie
Na een zeer kort onderzoek op Internet trek als voorzichtig conclusie: het eerste om eens uit te proberen is de ingebouwde module unittest. Handig, installeren is niet nodig. [bron](https://docs.python.org/3/library/unittest.html).
Een ander, mogelijk groot voordeel van unittest is het bieden van 'mocking'. Een 'mock' of een 'mock-up' is hulpsoftware dat  fysieke interfaces als het ware 'faket', zodat je kan testen, zonder de normaal benodigde hardware of netwerkconnecties.
Daarnaast blijkt er een interessante, overkoepelende aanstuursoftware te zijn voor unittest: coverage.py. Zie [link](https://coverage.readthedocs.io/en/7.7.1/)

#Niet mokken maar mocken
De unittest module heeft interessante submodules: Mock. Een goed blog over het gebruik van Mock kun je [hier](https://medium.com/@moraneus/the-art-of-mocking-in-python-a-comprehensive-guide-8b619529458f) lezen.

## Een mock-up voor VISA
Pyvisa-sim, de simulator van Python uitvoering van VISA, werkt helaas niet echt lekker: je moet behoorlijk editen in de 'happy flow' van de code om pyvisa-sim werkend te krijgen. Dat past niet in het denken over gestructureerd software schrijven. Gelukkig blijkt er, in aansluiting over bovenstaande opmerkingen over mock-ups een pyvisa mock-up implementatie te bestaan: 

![afbeelding](https://github.com/user-attachments/assets/1056ddf6-87f4-483d-bc02-3e036897626f)

Op de github pagina van deze mock staat een korte uitleg. Veel belovend: in plaats van een obscure yml file kun je heldere code scfhrijven, zoals hieronder. Dit lijkt beter dan pyvisa. De vraag is of dit wel goed werkt.

![afbeelding](https://github.com/user-attachments/assets/b06cdafe-0c3f-42d5-8860-22a25414fcee)

Zie [link](https://github.com/microsoft/pyvisa-mock)  



# OverzichtAutomatisch Testen met Python
Hieronder volgt een korte, niet specifiek gestructureerd en absoluut niet uitputtend, overzicht van aantal opties:

## Testen in Visual Studio Code
Zie [hier](https://code.visualstudio.com/docs/python/testing) voor een beschrijving.

## Geeks for Geeks

[link](https://www.geeksforgeeks.org/automated-software-testing-with-python/):
1. [LambdaTest](https://www.lambdatest.com/). AI platform, maakt mogelijk om andere testplatformen te integreren.
2. Unittest i.c.m. [Nose2](https://nose2.readthedocs.io/en/latest/)
 

