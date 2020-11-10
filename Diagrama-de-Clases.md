El diagrama de clases fue diseñado utilizando la herramienta [YUML](https://yuml.me/dalbitresb12/preview/progra-diagrama) _(sujeto a cambios durante la implementación del programa)_:

<details>
<summary>Click para ver imagen</summary>

![Diagrama](https://yuml.me/dalbitresb12/progra-diagrama.jpg)

</details>

<details>
<summary>Click para ver código</summary>

```
[Sprite|-img:Bitmap;-col:short;-row:short;-nCols:short;-nRows:short;-animatable:bool;#drawingArea:Rectangle|+Sprite(nCols:short,nRows:short;animatable:bool);+SetPosition(point:Point):void;+GetPosition():Point;+GetAnimatable(): bool;+SetCol(index:short):void;+SetRow(index:short):void;+Draw(world:Graphics):void;-GetCropArea():Rectangle]
[Sprite]^[Entity]

[Entity|#name:String;#movable:bool;#health:float;#damagePoints:float|+Entity(name:String,pos:Point,movable:bool,health:float,damagePoints:float,nCols:short,nRows:short;animatable:bool);+~Entity();+IsMovable():bool;+GetHealth():float;+SetHealth(health:float):void;+GetDamagePoints():float;+Collision(object:Entity):bool;+Move(dx:short,dy:short):virtual void]
[Entity]^[Player]
[Entity]^[NPC]
[Entity]^[Obstacle]

[BitmapManager|-images:Dictionary\<String, Bitmap\>|+BitmapManager();+~BitmapManager();+HasImage(path:String):bool;+HasImage(bmp:Bitmap):bool;+PreloadImage(path:String):void;+ReleaseImage(path:String):void;+GetImage(path:String):Bitmap;+GetImage(uri:Uri):Bitmap;-LoadImage():Bitmap]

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