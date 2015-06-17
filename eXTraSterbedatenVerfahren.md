# Sterbedatenaustausch Ausland zwischen DSRV und DPRS mit eXTra #

# Abkürzungen #
  * DSRV: Datenstelle der Rentenversicherung
  * DPRS: Deutsche Post Renten Service

# Kommunikationspartner #
  * eXTra-Client: DPRS
  * eXTra-Server: DSRV

# Phasen #

![extra-nachrichtenaustausch-sendeholbetrieb.jpg](images/extra-nachrichtenaustausch-sendeholbetrieb.jpg)

  1. Senden Fachverfahren Sterbedatenabgleich (Request - Response)
  1. Abrufen Verarbeitungsergebnisse Fachverfahren Sterbedatenabgleich (Request - Response)
  1. Bestätigung Verarbeitungsergebnisse Fachverfahren Sterbedatenabgleich (Request - Response)

Eine Detailierte Beschreibung ist in dem Dokument **_Anl-3-Spektrum-Szenarien-eXTra-in-Betrieb\_20110619.pdf_** beschrieben.
Das Dokument ist unter http://www.extra-standard.de/upload/pdf/Anl-3-Spektrum_Szenarien_eXTra-in-Betrieb_20110619.pdf verfügbar.




# XSD: Profilierung des eXTra-Schemas #

Auf Basis der eXTra XSD-Schema-Dateien werden die Profilierungsdateien erstellt. Hier liegen die XSD-Schema-Dateien von eXTra 1.3:
[XSD-Schemadateien eXTra 1.3](https://github.com/extra-standard/extra-standard/tree/master/java/components/extra-schema/src/main/resources/xsd)

# XML: Beispieldateien #
  * [Phase 1](https://github.com/extra-standard/extra-standard/tree/master/java/procedures/extra-sterbedaten-ausland/src/main/docs/phase1)
  * [Phase 2](https://github.com/extra-standard/extra-standard/tree/master/java/procedures/extra-sterbedaten-ausland/src/main/docs/phase2)
  * [Phase 3](https://github.com/extra-standard/extra-standard/tree/master/java/procedures/extra-sterbedaten-ausland/src/main/docs/phase3)