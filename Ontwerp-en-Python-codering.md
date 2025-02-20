# Intro
Deze pagina bevat aantekeningen over het ontwerp/structurering van code binnen Labcontrol

# BaseOscilloscope
[Hier](https://github.com/Lectoraat-DB-S/labcontrol/blob/development/design/Labcontrol_classdiagram.drawio.pdf) staat het klassendiagram dat de opbouw van een standaard oscilloscoop weergeeft.
De basis methodes per klasse moeten nog worden uitgewerkt, net als de combinatie van die methodes z.d.d. er een meting met een willekeurige oscilloscoop kan worden uitgevoerd.

## Factory-like implementatie in Python

V.w.b. de implementatie in Python had ik nog steeds de voorkeur om iets van factory-achtig patroon te kunnen gebruiken. Eerste pogingen waren mislukt, maar via een pagina dat de classmethod in Python uitlegt (zie [link](https://pynative.com/python-class-method/)) en een ander artikel dat uitlegt wanneer je `__new__` zou moeten gebruiken i.p.v. `__init__` (zie [link](https://mathspp.com/blog/customising-object-creation-with-__new__)), heb ik een stukje code kunnen schrijven waarbij a) BaseScope een abonneer-functie aanbiedt b) een subclass zich hiermee kan registreren c) dat de `__new__ `functie van BaseScope een lijst met geabonneerde objecten afloopt, waarbij d) de subclass via een overridden methode kijkt of de aangeboden VISA url een match is. Zo ja, dan retourneert deze functie een object van de subclass en dus niet van de BaseScope klasse. 

In code ziet het zo uit:
1. Een scope-klasse moet zich registreren bij BaseScope:

```Python
BaseScope.register(FakeScopie)
```

2. Je probeert een scope object aan te maken, waarbij een lege param list betekent dat je voor USB gaat:
```Python
scoopje = BaseScope()
```
3. Tijdens creatie van BaseScope, wordt `__new__` aangeroepen. Deze loopt de lijst met aangemelde (sub) Scope klassen af:

```Python
rm = visa.ResourceManager()
devUrls = rm.list_resources()
for scope in cls.scopeList:
  dev = scope.getDevice(devUrls)
```
Bovenstaande bestaat op het moment alleen nog in een dummy implementatie. Er is een klasse FakeScopie aangemaakt, waarvan de methode getDevice() niks anders doet dan een nieuw FakeScope object te retourneren. Niet nuttig, maar zoals hieronder te zien is, één die wel lijkt te werken:
![afbeelding](https://github.com/user-attachments/assets/9f4c5a85-adc4-496c-b48a-63519ee896f1)

Te zien is dat variabele scope een referentie bevat naar FakeScopie en niet slechts naar een BaseScope object. Daarom is het te verwachten dat je op deze manier nieuw gemaakt BaseScope subclasse (bijvoorbeeld voor Owon, Hantek, Rigol etc) op eenvoudige wijze in labcontrol 'kan hangen'. Het enige punt is of de registratie van nieuwe subklassen ook soort van automatisch gaat. Misschien kan dat door gebruik te maken het `__init__.py` bestand, dat in elke map van de src boom te vinden is.

## Auto registratie van klassen
Een kleine zoektocht op Internet over hoe je klassen automatisch kan registreren op het moment van definitie van die klasse of aanroepen ervan, leverde heel snel een interessante info. Zo wordt [hier](https://stackoverflow.com/questions/5189232/how-to-auto-register-a-class-when-its-defined) een aantal opties beschreven. De meest interessantste optie is een verbeterde manier om subclasses te registreren die sinds Python 3.6 geboden wordt, zie uitleg [hier](https://peps.python.org/pep-0487/#subclass-registration)

Bij voorkeur zou de Python code bij creatie van een object via de constructor van de BaseOscilloscope klas het object van de klasse van het daadwerkelijke aangesloten apparaat moet retourneren. Dat lijkt te kunnen. Zie dit artikel: https://mathspp.com/blog/customising-object-creation-with-__new__ 
Maar ander optie is om een zgn. class_method te gebruiken als een soort factory, zodat er een object van het juiste type wordt geretourneerd. Die truuk wordt hier uitgelegd; https://pynative.com/python-class-method/
Hier is een ander artikel over het verschil tussen new en init, legt ook uit welke eerst wordt aangeroepen.: https://builtin.com/data-science/new-python

Andere site over metaclasses: https://www.geeksforgeeks.org/python-metaclass-__new__-method/

