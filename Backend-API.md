## Projects

**GET** all projects

`http://localhost:3000/projects`

___

**GET** project by **ID**

`http://localhost:3000/projects/*id*`

___

**DELETE** project by **ID**

`http://localhost:3000/projects/*id*`

___

**POST** new project

`http://localhost:3000/projects`


```
x-www-form-urlencoded

{ name:         Xanten
  description:  Dies ist eine Beschreibung der Ausgrabung in Xanten. }
```
___
**PUT** project with **ID**

`http://localhost:3000/projects/*id*`

```
x-www-form-urlencoded

{ _rev:         1-57ee853ed60576aa53a3d0256f8a2199
  name:         Xanten
  description:  Dies ist eine Beschreibung der Ausgrabung in Xanten. }
```


## Excavations

**GET** all excavations

`http://localhost:3000/excavations`

___

**GET** excavation by **ID**

`http://localhost:3000/excavations/*id*`

___

**DELETE** excavation by **ID**

`http://localhost:3000/excavations/*id*`

___

**POST** new excavation

`http://localhost:3000/excavations`


```
x-www-form-urlencoded

{ name:         Xanten
  description:  Dies ist eine Beschreibung der Ausgrabung in Xanten.
  organization: Archeologischen Institut Koeln
  client:       Technologische Hochschule Koeln
  location:     Xante, Duetschland
  length:       20 Tage
  focus:        Interessante Funde }
```
___
**PUT** excavation with **ID**

`http://localhost:3000/excavations/*id*`

```
x-www-form-urlencoded

{ _rev:         1-57ee853ed60576aa53a3d0256f8a2199
  name:         Xanten
  description:  Dies ist eine Beschreibung der Ausgrabung in Xanten.
  organization: Archeologischen Institut Koeln
  client:       Technologische Hochschule Koeln
  location:     Xanten, Duetschland
  length:       20 Tage
  focus:        Interessante Funde }
```


## Cuts

**GET** all cuts

`http://localhost:3000/cuts`

___

**GET** cut by **ID**

`http://localhost:3000/cuts/*id*`

___

**DELETE** cut by **ID**

`http://localhost:3000/cuts/*id*`

___

**POST** new cut 

`http://localhost:3000/cuts`


```
x-www-form-urlencoded

{ excavation_id: da3ff21160653893cf76f99a1f01e1a0
  name:          Beispielschnit
  description:   Bester Beispielschnitt
  startlevel:    22
  endlevel:      20 }
```
___
**PUT** cut with **ID**

`http://localhost:3000/cuts/*id*`

```
x-www-form-urlencoded

{ _rev:          1-57ee853ed60576aa53a3d0256f8a2199
  excavation_id: da3ff21160653893cf76f99a1f01e1a0
  name:          Beispielschnit
  description:   Bester Beispielschnitt
  startlevel:    22
  endlevel:      20 }
```
