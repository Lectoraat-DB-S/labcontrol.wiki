# Intro
Deze pagina bevat aantekeningen over het ontwerp/structurering van code binnen Labcontrol

# BaseOscilloscope
[Hier](https://github.com/Lectoraat-DB-S/labcontrol/blob/development/design/Labcontrol_classdiagram.drawio.pdf) staat het klassendiagram dat de opbouw van een standaard oscilloscoop weergeeft.
De basis methodes per klasse moeten nog worden uitgewerkt, net als de combinatie van die methodes z.d.d. er een meting met een willekeurige oscilloscoop kan worden uitgevoerd.

V.w.b. de implementatie in Python had ik nog steeds de voorkeur om iets van factory-achtig patroon te kunnen gebruiken. Eerste pogingen waren mislukt, maar via een pagina dat de classmethod in Python uitlegt (zie [link](https://pynative.com/python-class-method/)) en een ander artikel dat uitlegt wanneer je __new__ zou moeten gebruiken i.p.v. __init__ (zie [link](https://mathspp.com/blog/customising-object-creation-with-__new__)), heb ik een stukje code kunnen schrijven waarbij a) BaseScope een abonneer-functie aanbiedt b) een subclass zich hiermee kan registreren c) dat de __new__ functie van BaseScope een lijst met geabonneerde objecten afloopt, waarbij d) de subclass via een overridden methode kijkt of de aangeboden VISA url een match is. Zo ja dan retourneert deze functie een object van de subclass, dus niet van de BaseScope klasse. 

Bij voorkeur zou de Python code bij creatie van een object via de constructor van de BaseOscilloscope klas het object van de klasse van het daadwerkelijke aangesloten apparaat moet retourneren. Dat lijkt te kunnen. Zie dit artikel: https://mathspp.com/blog/customising-object-creation-with-__new__ 
Maar ander optie is om een zgn. class_method te gebruiken als een soort factory, zodat er een object van het juiste type wordt geretourneerd. Die truuk wordt hier uitgelegd; https://pynative.com/python-class-method/
Hier is een ander artikel over het verschil tussen new en init, legt ook uit welke eerst wordt aangeroepen.: https://builtin.com/data-science/new-python

Andere site over metaclasses: https://www.geeksforgeeks.org/python-metaclass-__new__-method/

