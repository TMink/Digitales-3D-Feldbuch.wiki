## Three.js
* Genutzte Sprache: JavaScript/Typescript
* Laden von Modellen über integrierten OBJLoader
* Mesh wird automatisch aus Point Clouds generiert
* Statt MTL wird Material des Meshs seperat erstellt und erlaubt neben dem hinzufügen einer texture auch Verknüpfung mit integrierten Funktionen -> Materialen bestimmen die Zugehörigkeit zu einer Gruppe, welche durch Funktionen verändert werden kann
* Gute Dokumentation im Internet vorhanden
* Darstellung über WebGL
### Material
* Transparenz
  * .transparent
* Sichtbarkeit/Deckkraft
  * .visibility/.opacity
* Funktion zum Schneiden mit einer Fläche
  * .clippingShadows
* Schatten
  * .shadowSite
  * .clipShadows
* Wechsel zwischen Texturen und Farbe
  * .colorWrite
* Zuweisung eines Namens zur besseren Unterscheidung
  * .name
* GPU freigeben
  * .dispose
### Geometries
* 
### Loader/Exporter
* OBJLoader
* MTLLoader
* TextureLoader
### Math
* Frustum
* Vector 2/3/4
### Renderers
* WebGLRenderer
### Controls
* OrbitControls
* TrackballControls
### Light
* PointLight
* DirectionalLight
* AmbientLight
### GUI
* 