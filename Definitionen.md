## Projekt
Das Projekt ist die übergeordnete Einheit, der alle anderen Objekte zugeordnet werden können.
* **Bezeichnung** Kurze Bezeichnung
* **Beschreibung** Textuelle Beschreibung

## Grabung
Zu einem Projekt können mehrere Grabungen gehören, die an verschiedenen Orten bzw. Zeitpunkten durchgeführt wurden.
* **Bezeichnung** Kurze Bezeichnung
* **Beschreibung** Textuelle Beschreibung
* **Beauftragte Organisation** Durchführende Organisation
* **Auftraggeber** Auftraggebende Organisation
* **Ort** Ort an dem die Grabungen durchgeführt werden
* **Grabungsfokus** Beschreibung der Ziele

## Schnitt
Auf Grabungen werden die Arbeiten in abgegrenzten Bereichen durchgeführt, die als Schnitte bezeichnet werden.
* **Schnittname** Kurze Bezeichnung
* **Beschreibung** Text zur Beschreibung
* **Startniveau** Höhenwert zu Beginn der Arbeiten
* **Endniveau** Höhenwert nach Abschluss der Arbeiten

## Kontaktperson
Stakeholder, mit Kontaktinformationen über die sie erreicht werden können. Beispielsweise können Schnittleiter/innen zugeordnet werden.
* **Name** Name der Person
* **Rolle** Rolle in der Grabung
* **Email** Email der Person
* **Telefonnummer** Telefonnummer der Person

## Kalenderdatum
Kalenderdaten halten wichtige Zeitpunkte für die Objekte fest.
* **Titel** Textuelle Bezeichnung
* **Datum** Kalenderdatum

## Fund
Die Befunddokumentation wurde um verschiedene Attribute erweitert. Die Attribute werden in der folgenden Liste erläutert.
* **Fundnummer** Eindeutiger Identifikator des Fundes
* **Beschreibung** Längere Beschreibung des Fund mit Anmerkungen des Bearbeiters
* **Typen** Typ des Fundes (zum Beispiel Teller, Becher, Münze, etc.)
* **Material** Material aus dem der Fund besteht
* **Erhaltungszustand** Zustand des Fundes
* **Erzeuger** Person, Organisation oder Gruppe, die den Fund hergestellt hat
* **Inschriften und Merkmale** Inschriften, Stempel oder sonstige identifizierbare Merkmale auf dem Fund
* **Literatur** Verweise auf Kataloge, in denen der Fund erscheint, oder Publikationen, in der ähnliche Funde zu finden sind

## Verbundener Fund
Funde können miteinander verbunden werden.
* **Verbindungsart** Art der Beziehung zwischen Funden
* **Fundnummer** Fundnummer des verbundenen Fundes

## Befund
Der generische Befund enthält nur unspezifische Angaben und Assoziationen zu anderen Objekten
* **Befundnummer** Eindeutiger Identifikator des Befundes
* **Kurzansprache** Kurze Bezeichnung des Befundes
* **Beschreibung** Textuelle Beschreibung des Befundes
* **Lokalisierung in Sondage** Bezeichnet die Lage des Befunds in Relation zu dem Schnitt und anderen Befunden in der Grabung.
* **Interpretation** Vorläufige Deutung
* **Befundtyp** Stratigrafische Einheit, Baulicher Bestand oder Überreste
  *  **Stratigraphische Einheit**
     * **Ausdehnung** Dimensionen und Form des Schnittes in Freitextform
     * **Konsistenz Schichtinneres** Konsistenz der Erde innerhalb der Schicht
     * **Konsistenz Schichtäußeres** Konsistenz der Erde von außerhalb der Schicht
     * **Niveau** Höhenwerte der Einheit
  *  **Überreste** Überreste bezeichnen menschliche Überreste, die bei Grabungen entdeckt werden.
     * **Alter** Altter des Skeletts
     * **Geschlecht** Geschlecht des Skeletts
     * **Pathologie** Besondere Merkmale und Auffälligkeiten des Skeletts
     * **Erhaltene Knochen** Auflistung der erhaltenen Knochen
     * **Bestattungsart** Art der Bestattung
     * **Grabtyp** Typ des Grabes
     * **Grabkonstruktion** Beschreibung eventueller Konstruktionen innerhalb des Grabes
  * **Baulicher Bestand** Der bauliche Bestand bezeichnet vergrabene Gebäude. Hauptsächlich werden hiermit Mauer- oder Fundamentreste dokumentiert.
     * **Bauart** Beschreibt Art der Mauer
     * **Mauerwerk** Arten von verwendeten Materialen
     * **Struktur** Bauart
     * **Stilmerkmale** Architektonische und Stylistische Merkmale Merkmale und Elemente von erkennbaren Stilen und Architekturtypen
     * **Material** Art der verwendeten Materialien (Arten von Steinen und Ziegeln)
     * **Steingröße** Größe der Steine
     * **Steinmaterial** Material an Steinen
     * **Steinbearbeitung** Ob und wie die Steine bearbeitet wurden
     * **Spolien** Zweitnutzung von Steinen
     * **Ziegelart** Art der Ziegel
     * **Ziegelgröße** Größe der Ziegel
     * **Herstellungsmerkmale Ziegel** Zeichen oder Merkmale auf Ziegeln
     * **Bindung** Art der Bindung
     * **Zusammensetzung** Zusammensetzung der Bindung
     * **Korngröße** Größe von Bindungskörnern (in cm)
     * **Bindungskonsistenz** Konsistenz der Bindung
     * **Fugenbild** Merkmale der Fugen
     * **Fugendimensionen** Dimensionen der Fugen
     * **Oberflächengestaltung** Oberfläche des Verputzes
     * **Stärke** Dicke des Verputzeses
     * **Ausdehnung** Ausdehnung und Verlauf des Verputzes
     * **Zusammensetzung** Zusammensetzung des Verputzes
     * **Verputzkonsistenz** Konsistenz des Verputzes
     * **Zuschlagstoffe** Zuschlagstoffe im Verputz
     * **Mehrlagigkeit** Lagen des Verputzes

## UTM Messpunkt
Der UTM Messpunkt existiert hauptsächlich um die im digitalen Feldbuch gespeicherten Daten mit den, von Tachymetern eingesessenen Daten, zu Verknüpfen.
* **Tachymeter ID** Die im Tachymeter verwendete ID um die Daten zu verknüpfen
* **Kommentar** Beschreibung des Messpunktes (Fundort, Eckpunkt etc.)
* **Ostwert**
* **Nordwert**
* **Höhenwert**

## Abmessung
Eine Abmessung beschreibt Längen, Breiten oder Höhen von Befunden. Auch Abmessungen wie Durchmesser von Funden können beschrieben werden.
* **Bezeichnung** Beschreibt die gemessene Dimension (Durchmesser, Höhe, Breite etc.)
* **Genauigkeit** Kommentar zur Messgenauigkeit, oder ob eventuell ein Schätzwert oder Ähnliches vorliegt.
* **Von** Minimum des Messwertes
* **Bis** Maximum des Messwertes
* **Einheit** Einheit in der gemessen wurde (mm, cm, m etc.)

## Farbe
Die Munsell Farbkodierung wird verwendet, um unabhängig von Lichtverhältnissen die Farbe von Objekten zu dokumentieren. Sie besteht aus den drei Werten Hue Value und Chroma. Um die Farben ungefähr auf Bildschirmen darzustellen können entsprechende RGB Werte erzeugt werden.
* **Bezeichnung** Textuelle Bezeichnung der Farbe
* **Hue** Lightness
* **Value** Saturation
* **Chroma** Farbwert
* **Hex-Farbwert** Hex-Kodierung des Farbwerts

## Einschluss
Als Einschlüsse werden Vorkommen von Materialen in Befunden bezeichnet.
* **Bezeichnung** Material oder Art des Einschluss
* **Prozentsatz** Geschätzte Mengenangabe des Einschlusses relativ zum Befund

## Datierung
Zeitliche Einordnung von Objekten
* **Genauigkeit** Kurzer Kommentar, ob es Ungenauigkeiten bei der Datierung gibt
* **Grobdatierung von** Älteste Epoche der Grobdatierung
* **Grobdatierung bis** Jüngste Epoche der Grobdatierung
* **Feindatierung von** Ältestes Jahr der Feindatierung
* **Feindatierung von Ära** Ära des ältesten Jahres (v. Chr. / n. Chr.)
* **Feindatierung bis** Jüngstes Jahr der Feindatierung
* **Feindatierung bis Ära** Ära des jüngsten Jahres (v. Chr. / n. Chr.)

## Bild
Zugefügte Bilder
* **Nummer** Eindeutiger Indikator
* **Bezeichnung** Textuelle Beschreibung
* **Datei** Kodierte Bilddatei

## Zusatzattribut
Element, um die Erweiterbarkeit zu implementieren
* **Name** Name des Attributs
* **Wert** Wert des Attributs

## Probe
* **Probennummer** ID der Probe
* **Typ** Art der Probe
* **Beschreibung** Textuelle Beschreibung der Probe