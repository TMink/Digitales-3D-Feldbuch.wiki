## Tagesplanung
Am 31.10. wurde ein Prototyp angefertigt, welcher die Funktionalitäten und Entitäten des zu erstellenden Systems umfassen sollte. Dazu wurden in der Gruppe die Aufgaben für den Tag besprochen und verschiedene Rollen vergeben. Wie bereits bei m Design Sprint erzeugten Prototyp wurde dieser ebenso in Figma erstellt. Die eigentliche Arbeit am Design des Prototyps übernahmen hierbei Julian und Oliver. Tobias sammelte die jeweiligen Informationen aus den gegebenen Materialien zusammen und prüfte die jeweiligen Anforderungen, die zu erfüllen galten. Die Dokumentation des Tages wurde von Aileen vorgenommen. 

## Start des neuen Prototyps mit der Übernahme bestehender Screens
In Vorarbeit wurden die bestehenden Ergebnisse aus den vorherigen Projekten gesichtet. Der Fokus lag für die Gestaltung des Prototyps hierbei auf der Verwendung der Ergebnisse der Masterarbeit von Lukas Büscher mit dem Titel „Konzeption, Implementierung und Evaluation eines Softwaresystems zur Dokumentation von archäologischen Grabungen“ aus dem Jahr 2020. Zu übernehmen galten die einzelnen Funktionen und Entitäten mit ihren jeweiligen Eigenschaften, sowie bestehende Designs und Farbschemas. Für die Arbeit am Prototyp wurden verschiedene Designvorlagen aus der Masterarbeit kopiert und als Vorlage verwendet. Im Zuge dessen wurde zudem geplant, welche Screens verwirklicht werden sollten. Als Ausgangspunkt galt zunächst der Screen, welcher die Übersicht der Funde darstellt. Um die Arbeit an den weiteren Screens zu erleichtern, wurden einzelne Designelemente gruppiert. 


![Fundübersicht](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/%C3%9Cbersicht%20der%20Funde.png?raw=true)

![Neuen Fund erstellen](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Neuen%20Fund%20erstellen.png?raw=true)


Um das Design der Screens in der Masterarbeit an die gewählte Darstellung am iPad12 Pro anzupassen, wurde eine scrollbare Darstellung gewählt, durch die alle notwendigen Informationen auf einem Screen sichtbar bleiben. Parallel zur Abriet am Prototypen wurden [wichtige Informationen](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/wiki/Informationen) zur Gestaltung und zur Erleichterung der weiteren Arbeit entsprechend schriftlich festgehalten. Fehlende Informationen, welche im bisherigen Design nicht vorhanden waren, wurden entsprechen Abgleich des jeweiligen Datenmodells ergänzt.

## Erstellung von Schnitt-, Befund-. Proben- und Info-Übersichten
In Anpassung an den bereits bestehenden Screen mit der Fundübersicht und der Erstellung eines neuen Fundes wurden Übersicht Screens für Befunde, Schnitte, Informationen und Proben erstellt. Zudem wurden im gleichen Design wie für den Fund Screens für die Erstellung neuer Befunde, Schnitte, Infos und Proben erstellt. Für die einzelnen Screens wurden dabei die jeweiligen Daten aus den entsprechenden Datenmodellen übernommen. Die einzelnen Übersichten sind zudem ausklappbar gestaltet, sodass die jeweiligen Infos zu Schnitten, Funden und Befunden dargestellt werden können. 


### Befund
Zum Erstellen eines Befunds kann in der entsprechenden Übersicht eine Befundnummer, eine Beschreibung, die Kurzansprache, Lokalisierung, Interpretation, Befundtyp, Zugehörige Schnitte und zugehörige Funde angegeben werden. Neben diesen allgemeinen Daten können entsprechend typspezifische Daten, Einschlüsse und verbundene  Befunde ausgewählt werden 

![Befundübersicht](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/%C3%9Cbersicht%20der%20Befunde.png?raw=true)

![Neuen Befund erstellen](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Neuen%20Befund%20erstellen.png?raw=true)

![Befund Details](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Befund%20Details%20(Baulicher%20Bestand).png?raw=true)

### Schnitt
Zum Erstellen eines Schnitts kann der Schnittname, eine Beschreibung, das Startniveau und das Endniveau angegeben werden. 

![Schnittübersicht](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Schnitte.png?raw=true)

![Neuen Schnitt erstellen](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Neuen%20Schnitt%20erstellen.png?raw=true)

![Schnittdetails](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Schnittdetails.png?raw=true)


### Proben
Zum Erstellen einer Probe können Probennummer, Typ und Beschreibung angegeben werden. 

![Probenübersicht](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Proben.png?raw=true)

![Neue Probe erstellen](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Neue%20Probe%20erstellen.png?raw=true)

### Info
Die Info-Übersicht bietet eine Übersicht über die Grabung. Dabei werden Bezeichnung, Beschreibung, die beauftragte Organisation und Auftraggeber, sowie Ort und Grabungsfokus dargestellt.

![Infos](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Info.png?raw=true)

## Einbindung eines 3D-Modells
Ziel war es des Weiteren, die Möglichkeit zum Anzeigen eines 3D-Modells in das System einzubinden. Da dazu bisher keine Umsetzung vorgegeben war, wurde ein Button zum Anzeigen eines entsprechenden Modells in einer Schnittseite erzeugt. Nach Auswahl eines Schnitts kann dann über den Button das dazu passende 3D-Modell aufgerufen werden. Diese beispielhafte Möglichkeit soll mit dem Product Owner und den Ansprechpartnern im archäologischen Institut besprochen werden. 

![Menü](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Schnitte-1.png?raw=true)

![3D-Bereich 1](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Schnittdetails%20-%203D-Ansicht-1.png?raw=true)

![3D-Bereich 2](https://github.com/TMink/Digitales-3D-Feldbuch-Projekt-1-/blob/main/DesignSprint/Fotos/Prototyp2/Schnittdetails%20-%203D-Ansicht-2.png?raw=true)



## Weitere Überlegungen
* Extrabereich zum Anzeigen eines separaten „3D-Bereich“
* Liste zum Aufrufen bestehender 3D-Modelle 
* leerer 3D-Raum mit aufgelisteten Modellen an der Seite die in den Bereich gezogen werden können 
* im 3D-Bereich verschiedene Filter welche Schnitte, Funde, etc. angezeigt werden sollen 
* über Menü im 3D-Bereich Auswahlmöglichkeit, woran gearbeitet werden soll 


## Offene Fragen
Im Laufe des Tages haben sich verschiedene Fragen ergeben, welche als Ausgangspunkt für die Nutzerinterviews genutzt werden können und mit dem Product Owner besprochen werden sollen: 
* Sollen wir uns auf Tablet Layout beschränken oder auch eine Handy Darstellung bereitstellen?
* Wie soll mit inkonsistenten Angaben umgegangen werden? Auf welchen Daten soll der Fokus liegen? 
* Welche Daten sollen im Reiter „Proben“ angegeben werden? (3D-Modelle?)
* Welche Optionen sollen angezeigt werden wenn auf den Menü Button (4 Striche) geklickt wird?
* Zu welcher Überkategorie werden die Proben zugeordnet? 
* Wie soll die Interaktion über die einzelnen Entitäten funktionieren bzw. in welchem Kontext sollen 3D-Modelle angezeigt werden?
* Was genau ist ein Schnitt? (Unklare Definitionen in den einzelnen Dokumenten)
* An welcher Stelle ist eine 3D-Ansicht am sinnvollsten? (Teil des Schnitts?)
* Wird ein Befund mit einer Shapefile eingezeichnet? 
