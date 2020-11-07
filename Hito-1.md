# Zion Escape - Hito 1

La presente página describe los requisitos necesarios para el satisfactorio cumplimiento del **Hito 1** del Trabajo Final del curso de **Programación II** (CC67), a cargo del profesor **Ricardo Eugenio Gonzales Valenzuela**.

## Integrantes del equipo

- Diego Albitres Blondet - (U202015652 - [GitHub](https://github.com/dalbitresb12))
- Ángel Omar Meneses Torres - (U202010349 - [GitHub](https://github.com/amenes12))
- Yamile del Rocio Izaguirre Braul - (U202016866 - [GitHub](https://github.com/IzaYam))
- Franco Galindo Alvarez - (U202010807 - [GitHub](https://github.com/FrowsyFrog))

## Plan de Actividades

El Plan de Actividades ha sido diseñado utilizando la herramienta GitHub Projects y es [visible públicamente](https://github.com/dalbitresb12/zion-escape/projects/2) en el repositorio.

### Distribución del Trabajo

Para la realización del trabajo, el equipo definió las actividades generales necesarias para completar el proyecto en el [Plan de Actividades](https://github.com/dalbitresb12/zion-escape/projects/2). De esta manera, cada integrante del equipo podrá observar las tareas pendientes por cumplir y proceder a la **creación de una rama** (_branch_) en el repositorio. En esta rama, el integrante procederá a aplicar los cambios necesarios al código para terminar la tarea que decidió asignarse. Asimismo, creará un _Pull Request_ (PR) como borrador (_draft_ o <abbr title="Work In Progress">_WIP_</abbr>), el cual será marcado para revisión por los demás integrantes del equipo **una vez sea completado**.

En el caso se produzca algún error (_bug_) mientras un integrante desarrolla alguna característica del juego, esta deberá ser reportada a través de un _Issue_ en el repositorio, el cual deberá seguir la plantilla designada. Después de ser reportado, cualquier integrante del equipo podrá observar los errores que se hayan reportado utilizando el [_Issue Tracker_](https://github.com/dalbitresb12/zion-escape/projects/1) definido utilizando GitHub Projects.

## Diagrama de Clases

El diagrama de clases fue diseñado utilizando la herramienta [YUML](https://yuml.me/dalbitresb12/preview/progra-diagrama) _(sujeto a cambios durante la implementación del programa)_:

<details>
<summary>Click para ver imagen</summary>

![Diagrama](https://yuml.me/dalbitresb12/progra-diagrama.jpg)

</details>

<details>
<summary>Click para ver código</summary>

```
[Sprite|-img:Bitmap;-col:short;-row:short;-nCols:short;-nRows:short;-drawingArea:Rectangle|+SetPosition(point:Point):void;+GetPosition():Point;+SetCol(index:short):void;+SetRow(index:short):void;+Draw(world:Graphics):void;-GetCropArea():Rectangle]
[Sprite]^[Entity]

[Entity|#name:String;#x:int;#y:int;#movable:bool;#health:float;#damagePoints:float|+Entity(name:String,pos:Point,movable:bool,health:float,damagePoints:float);+~Entity();+IsMovable():bool;+GetHealth():float;+SetHealth(health:float):void;+GetDamagePoints():float;+Collision(object:Entity):bool;+Move(dx:short,dy:short):virtual void]
[Entity]^[Player]
[Entity]^[NPC]
[Entity]^[Obstacle]

[BitmapManager|-images:Dictionary\<String
Bitmap\>|+BitmapManager();+~BitmapManager();+GetImage(path:String);+HasImage(path:String);-LoadImage():Bitmap]

[NPC]^[Corrupt]
[NPC]^[Assassin]
[NPC]^[Ally]

[Map|-seed:int;-scenes:List\<Scene\>]
[Map]++1-1..*>[Scene]

[Scene|-background:Bitmap;-obstacles:List\<Obstacle\>;-enemies:List\<NPC\>]
[Scene]++1-1..*>[Obstacle]
[Scene]++1-1..*>[NPC]

[Game|-manager:BitmapManager;-player:Player;-allies:List\<Ally\>;-map:Map]
[Game]++1-1>[BitmapManager]
[Game]++1-1>[Player]
[Game]++1-1..*>[Ally]
[Game]++1-1>[Map]
```
</details>

## Recursos

La selección de recursos se realizó durante reuniones grupales en las cuales se encontraron diversos recursos que podrían ser utilizados para el proyecto. Para la presentación del **Hito 1**, se decidió tomar una de las opciones que habíamos encontrado para cada personaje y objeto del mundo, los cuales fueron añadidos al repositorio bajo la carpeta [`/ZionEscape/assets`](https://github.com/dalbitresb12/zion-escape/tree/main/ZionEscape/assets).

### _Sprites_

_Para ver los sprites utilizados, haga click [aquí](https://github.com/dalbitresb12/zion-escape/wiki/Sprites)._

Los _sprites_ utilizados provienen de diversas fuentes, entre las cuales encontramos:

- [Mythril Age Volume 1](https://mythril-age.itch.io/mythril-age-sprites-volume-1)
- [Pokemon Sprite 1](https://www.spriters-resource.com/resources/sheets/24/26778.png)
- [Pokemon Sprite 2](https://www.spriters-resource.com/resources/sheets/25/26955.png)

### Música

Debido a que se está evaluando la creación de un _soundtrack_ oficial para el proyecto, se ha seleccionado los siguientes recursos musicales **de manera temporal**:

- [Generic RPG Pack](https://bakudas.itch.io/generic-rpg-pack)
- [Music Loop Bundle](https://tallbeard.itch.io/music-loop-bundle)

### Efectos de Sonido

El equipo encontró el siguiente recurso, el cual contiene una gran cantidad de efectos de sonido que se podrían incluir en el juego: [Super Dialogue Audio Pack](https://bckr.itch.io/sdap).

### Escenarios

Los escenarios escogidos fueron tomados del siguiente recurso en DevianArt: [Binding of Isaac Rebirth Tiles](https://www.deviantart.com/wanyo/art/Binding-of-Isaac-Rebirth-Tiles-610590075).