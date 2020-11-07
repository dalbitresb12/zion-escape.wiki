El diagrama de clases fue diseñado utilizando la herramienta [YUML](https://yuml.me/dalbitresb12/preview/progra-diagrama) _(sujeto a cambios durante la implementación del programa)_:

<details>
<summary>Click para ver imagen</summary>

![Diagrama](https://yuml.me/dalbitresb12/progra-diagrama.jpg)

</details>

<details>
<summary>Click para ver código</summary>

```
[Sprite|-img:Bitmap;-col:short;-row:short;-nCols:short;-nRows:short;-drawingArea:Rectangle|+setPosition(point:Point):void;+getPosition():Point;+setCol(index:short):void;+setRow(index:short):void;+draw(world:Graphics):void;-getCropArea():Rectangle]
[Sprite]^[Entity]

[Entity|#name:String;#x:int;#y:int;#movable:bool;#health:float;#damagePoints:float|+Entity(name:String,pos:Point,movable:bool,health:float,damagePoints:float);+~Entity();+isMovable():bool;+getHealth():float;+setHealth(health:float):void;+getDamagePoints():float;+collision(object:Entity):bool;+move(dx:short,dy:short):virtual void]
[Entity]^[Player]
[Entity]^[NPC]
[Entity]^[Obstacle]

[BitmapManager|-imgs:Dictionary\<String, Bitmap\>|+BitmapManager();+~BitmapManager();+getImage(path:String);-loadImage():Bitmap]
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