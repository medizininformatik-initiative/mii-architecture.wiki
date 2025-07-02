# Gesamtarchitektur der Medizininformatik-Initiative (MII)
## Einleitung

Die MII entwickelt und implementiert seit 2018 eine nationale Forschungsdateninfrastruktur für den Austausch von Gesundheitsdaten in Deutschland, vgl. Abbildung 1. Diese Infrastruktur ermöglicht es Forschenden (rosa) über das Forschungsdatenportal für Gesundheit (FDPG) () Gesundheitsdaten für Forschungsprojekte zu beantragen. Die Datenintegrationszentren der Universitätskliniken erschließen die klinischen Gesundheitsdaten und stellen diese in einem interoperablen Austauschformat (FHIR, MII Kerndatensatz) bereit. Zur Bereitstellung der Daten wird eine gemeinsame Infrastruktur auf der Basis des Data Sharing Framework (DSF) genutzt. Projektspezifisch übernehmen Datenmanagement- und Treuhandstellen dabei wichtige Aufgaben, wie z.B. die Prüfung des Einwilligungsstatus, die Pseudonymisierung sowie Zusammenführung von Daten unterschiedlicher Standorte.

<img src="https://github.com/user-attachments/assets/57fe0f36-49d1-4154-bbaf-82b6912b7dbb" width="30%">

_Abbildung 1: Übersicht Gesamtarchitektur_


In der MII Taskforce übergreifende Schnittstellen werden Informationen zur MII Data Sharing Architetktur (FDPG, DSF, usw.) gesammelt und in ein Architekturmodell "MII Gesamtarchitektur" überführt.

Weiterführende Beschreibungen der MII Gesamtarchitektur befinden sich im Dokument [MII-Gesamtinfrastrukturbeschreibung_v1.1](https://tmfev.sharepoint.com/:w:/r/sites/tmf/mi-i/bergreifende%20Schnittstellen/06_Ergebnisse-Dokumente/Gesamtinfrastruktur/MII-Gesamtinfrastrukturbeschreibung_v1.1(in%20Bearbeitung).docx?d=w79a29f770f8c4b71a1aca9c8d7f37f0e&csf=1&web=1&e=iT3m86).

## Modellierung

Für die Modellierung der MII Gesamtarchitektur wird die Software "3LGM²-Tool" verwendet:

* Homepage: [https://www.3lgm2.de/](https://www.3lgm2.de/)
* Download-Link: [https://www.3lgm2.de/Downloads/3LGM2_Baukasten/danke.jsp](https://www.3lgm2.de/Downloads/3LGM2_Baukasten/danke.jsp)

3LGM² steht dabei für 3-Layer-Graph-based Metamodel. Es handelt sich dabei um eine Methodik zur Modellierung von Informationssystem-Architekturen im Gesundheitswesen. Die Modellierung erfolgt auf 3 Ebenen:

1. Fachliche Ebene (FE): (Unternehmens-) Aufgaben, Objekttypen
1. Logische Werkzeugebene (LWE): Anwendungssysteme, Schnittstellen, Kommunikationsverbindungen, Datenbanken
1. Physische Werkzeugebene (PWE): Hardware, wie Server, Netzwerkkomponenten, etc.

Weiterführende Informationen zur Methodik gibt es auf [https://www.3lgm2.de/](https://www.3lgm2.de/).

## Übersicht
Das Architekturmodell enthält die folgenden Teilmodelle:
* [00.1 Overview](/medizininformatik-initiative/mii-architecture/wiki/TM:-00.1-Overview)
* [00.2 Overview - Detailed](/medizininformatik-initiative/mii-architecture/wiki/TM:-00.2-Overview-‐-Detailed)
* [00.3 Overview - NUM [ToDo]](/medizininformatik-initiative/mii-architecture/wiki/TM:-00.3-Overview-‐-NUM-%5BToDo%5D)
* [01.1 Data Integration Center (DIC)](/medizininformatik-initiative/mii-architecture/wiki/TM:-01.1-Data-Integration-Center-(DIC))
* [01.1b Data Integration Center (DIC) - DIC detailed](/medizininformatik-initiative/mii-architecture/wiki/TM:-01.1b-Data-Integration-Center-(DIC)-%E2%80%90-DIC-detailed)
* [02.1 FDPG](/medizininformatik-initiative/mii-architecture/wiki/TM:-02.1-FDPG)
* [02.2b FDPG - Feasibility DSF](/medizininformatik-initiative/mii-architecture/wiki/TM:-02.2b-FDPG-‐-Feasibility-DSF)
* 02.3 FDPG - Antragsportal und Projektverwaltung
* 02.4a FDPG - DIC Dashboard [ToDo]
* [02.4c FDPG - KDS Report DSF](/medizininformatik-initiative/mii-architecture/wiki/TM:-02.4c-FDPG-‐-KDS-Report-DSF)
* [03.1 Datenmanagementstelle](/medizininformatik-initiative/mii-architecture/wiki/TM:-03.1-Datenmanagementstelle)
* [04.1 federated Thrusted Third Party (fTTP)](/medizininformatik-initiative/mii-architecture/wiki/TM:-04.1-federated-Thrusted-Third-Party-(fTTP))
* [05.1 Middleware](/medizininformatik-initiative/mii-architecture/wiki/TM:-05.1-Middleware)
* [06.1 Test infrastructure](/medizininformatik-initiative/mii-architecture/wiki/TM:-06.1-Test-infrastructure)
* [07.1 Analyse(n) Zentral [ToDo]](/medizininformatik-initiative/mii-architecture/wiki/TM:-07.1-Analyse(n)-Zentral-%5BToDo%5D)

* [07.2 Analyse(n) Verteilt [ToDo]](/medizininformatik-initiative/mii-architecture/wiki/TM:-07.2-Analyse(n)-Verteilt-%5BToDo%5D)
* [99.02.2a FDPG - Feasibility AKTIN (archived)](/medizininformatik-initiative/mii-architecture/wiki/TM:-99.02.2a-FDPG-%E2%80%90-Feasibility-AKTIN-(archived))
* [99.02.4b FDPG - KDS Report AKTIN (archived)](/medizininformatik-initiative/mii-architecture/wiki/TM:-99.02.4b-FDPG-%E2%80%90-KDS-Report-AKTIN-(archived))


