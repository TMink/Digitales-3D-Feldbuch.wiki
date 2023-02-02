# Three.js
* Genutzte Sprache: JavaScript/Typescript
* Laden von Modellen über integrierten OBJLoader
* Mesh wird automatisch aus Point Clouds generiert
* Statt MTL wird Material des Meshs seperat erstellt und erlaubt neben dem hinzufügen einer texture auch Verknüpfung mit integrierten Funktionen -> Materialen bestimmen die Zugehörigkeit zu einer Gruppe, welche durch Funktionen verändert werden kann
* Gute Dokumentation im Internet vorhanden
* Darstellung über WebGL
### Material
* Transparenz (.transparent)
* Sichtbarkeit/Deckkraft (.visibility/.opacity)
* Funktion zum Schneiden einer Fläche (.clippingShadows)
* Schatten (.shadowSite/ .clipShdows)
* Wechsel zwischen Texturen und Farbe (.colorWrite)
* Zuweisung eines Namens zu besseren Unterscheidung (.name)
* GPU freigeben (.dispose)
### Geometries
* Platzhalter für Funde (Box, Plane, etc.)
### Loader/Exporter
* Laden von Wavefront Objecten (OBJLoader/MTLLoader)
* Laden von Texturen (TextureLoader)
### Renderers
* WebGLRenderer
### Controls
* OrbitControls
* TrackballControls
### Light
* PointLight
* DirectionalLight
* AmbientLight

***

# Vue.js
* Leistungsstarkes und einfaches Framework für die Entwicklung von Webanwendungen
* Einfache und intuitive API
* Anwendungen können in kleine, wiederverwendbare Komponenten unterteilt werden – bessere Wartbarkeit und Wiederverwendbarkeit -> gut für die Erweiterung oder Änderung der Anwendung
* Einfaches Datenanbindungssystem, womit Daten in Echtzeit in der Benutzeroberfläche angezeigt werden können 
* Vue verwendet Reaktionssystem, das automatisch Datenänderungen erkennt und die Benutzeroberfläche aktualisiert –> gut für die Verarbeitung und Reaktion auf Benutzeraktionen 
* Vue kann mit Cordova integriert werden, womit native Apps für mobile Geräte zu entwickelt werden können -> Nutzbarkeit des Feldbuchs auf verschiedenen Endgeräten
* Über Package-Manager (npm) können Vue.js und Three.js als Abhängigkeiten eingebunden werden
* Es kann neuer Vue-Komponenten-Typ angelegt werden, der Three.js verwendet – Erzeugung von 3D-Umgebung in die 3D-Objekte eingefügt werden können 
* Der erzeugten Szene mit Kamera und Renderer wird über OBJLoader 3D-Objekt hinzugefügt – Renderer kann die Szene in einem HTML-Canvas-Element gerendert werden
* Render-Funktion kann an das Vue.js-Lifecycle angebunden werden, damit die Szene bei jeder Änderung neu gerendert wird 
* Ereignisse und Datenanbindungen können in Vue.js verarbeitet werden, um die 3D.Objekte in der Szene zu steuern 
