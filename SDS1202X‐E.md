Dit is een pagina over de Siglent SDS1202X-E oscilloscoop.

# Verschillende versies firmware
Er zijn over de jaren heen verschillende versies van de firmware, waarbij er commando's verdwijnen, veranderen of erbij komen. Niet elke handleiding lijkt even "degelijk". Lastig, want soms werkt iets niet in SCPI dat komt dan omdat het is afgeschaft.

# Gaten in de SCPI afhandeling
Heel irritant is dat Siglent niet alle IEEE statussen teruggeeft via SCPI, ook dat staat weer in de ene manual duidelijker dan de ander. CHat gaat hij vaak de fout mee in. De IEEE statussen wil ik graag gebruiken voor betere synchronisatie tussen computer en scoop. Dat wordt wat lastiger.

Daarnaast lijken sommige SCPI commando's niet af: heel irritant is dat je via SCPI de math functionaliteit aan kan zetten, maar niet uit kan zetten via SCPI. Dat kan alleen via de fysieke knopjes of via Easyscope.

# VXI11
EasyScope communiceert via VXI11 met de SDS1202X-E. In de repo (link nog hier inzetten) staan een aantal Wireshark registraties van communicatie tussen de laptop en de scoop.

# Links
https://www.siglenteu.com/application-note/programming-example-using-vxi11-lxi-and-python-for-lan-control-without-sockets/?pdf=6623

https://github.com/4x1md/sds1004x_bode

[Sun RPC dev guide](https://docs.oracle.com/cd/E53394_01/pdf/E54804.pdf)

[Agilent uitleg VXI11](https://blogs.sch.gr/gxry/files/2022/07/AN1465-28.pdf)

[Sigrok SDS1202x-e](https://sigrok.org/wiki/Siglent_SDS1000X_series)

[een pagina van een zekere Joel](https://airwebreathe.org.uk/doku.php?id=start)
[Sigrok IEEE488 proto decoder](https://sigrok.org/wiki/Protocol_decoder:Ieee488)

[Timeout bij SDS2000](https://github.com/python-ivi/python-vxi11/issues/18)
