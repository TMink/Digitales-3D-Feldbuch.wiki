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