El diagrama de clases fue diseñado utilizando la herramienta [YUML](https://yuml.me/dalbitresb12/preview/progra-diagrama) _(sujeto a cambios durante la implementación del programa)_:

<details>
<summary>Click para ver imagen</summary>

![Diagrama](https://yuml.me/progra2/TFupdate.jpg)

</details>

<details>
<summary>Click para ver código</summary>

```
[Ally|+Ally(pos: Point); +~Ally(); +ShouldDie(): bool; +SetSpriteDirection(direction: Direction):void; CheckIfType(npc:NPC):static bool; +ConvertFromNPC(npc:NPC): static Ally]

[Assassin|+Assassin(pos: Point); +~Assassin(); +SetSpriteDirection(direction: Direction):void; +StopAnimation(): void; +SetCooldown(value:short): void; +GetCooldown(): short]

[Corrupt|+Corrupt(pos: Point); +~Corrupt(); +ConvertToAlly(): void; +SetSpriteDirection(direction: Direction): void]

[Entity|#entityType: EntityType; #movable: bool; #healthPoints: float; #damagePoints: float; #velocity: unsigned short|+Entity(entityType: EntityType
pos: Point
velocity: unsigned short
healthPoints: float
damagePoints: float); +~Entity(); +GetEntityType(): EntityType; +IsMovable(): bool; +GetHealth(): float; +SetHealth(healthPoints: float): float; +GetDamagePoints(): float; +HasCollision(object: Entity*): bool; +HasCollision(rect: Rectangle): bool; +Move(direction: Direction, walkableLayer: GraphicsPath*): virtual void; +Move(direction: Direction): virtual void; +Move(deltaX: int
deltaY: int): virtual void; +Move(key: Keys): virtual void; +Move(key:Keys, walkableLayer: GraphicsPath*): virtual void; +GetDirectionFromKey(key: Keys): static Direction; +GetDirectionFromDelta(deltaX: int
deltaY: int): static List\<int\>]

[Game|-map: Map*; -mapGrid: Grid*; -player: Player*| +Game(); Init(ClientSize: Size): void; HasInitialized(): bool; +~Game(); +IsGenerated(): bool; +GetMapSeed(): int; +DrawMapGizmos(world: Graphics*): void; +MapGeneration(): void; +Paint(world: Graphics*): void; +KeyDown(e: KeyEventArgs*): void; +KeyUp(e: KeyEventArgs*): void; +MovementTick(tickInterval: int): void; +AnimationTick(): void; +ResetPathfinders(): void;-GetSceneWalkableLayer(scene: Scene*): static GraphicsPath*; -GetWalkableLayer(scene: Scene*): static GraphicsPath*; -InitGrid(ClientSize: Size): void; -InitNPCs(): void]

[Grid|+walkableLayer: GraphicsPath*; -gridWorldSize: Point; -grid: array\<Node
2\>; -nodeRadius: PointF; -nodeDiameter: PointF; -gridSize: Point|+Grid(walkableLayer: GraphicsPath*,
gridWorldSize: Point,
nodeRadius: PointF); +~Grid(); -CreateGrid(walkableLayer: GraphicsPath*): void; +UpdateNotes(walkableLayer: GraphicsPath*): void; +GetNeighbours(node: Node*): List\<Node\>; +GetNodeFromWorldPoint(worldPos: Point): Node; +DrawGizmos(world: Graphics*): void; +DrawGizmos(world: Graphics*
color: Color): void; +DrawNodeOutline(world: Graphics*
worldPos: Point): void]

[Map|-currentScene: Scene; -rnd: Random; -furthestScene: Point; -seed: const int; -maxScenes: int; -isGenerating: bool; -generated: bool; -depthCount: const MinMax\<Node\>; | +Map(); +Map(seed: int); +Map(min: int
max: int); +Map(min: int
max: int
seed: int); +~Map(); +StartGeneration(): void; +DrawCurrent(world: Graphics): void; +DrawGizmos(world: Graphics*): void; +ChangeScene(direction: Direction): bool; +GetCurrentScene(): Scene; +IsGenerated(): bool; + IsGenerating(): bool; +GetSeed(): int; -GenerateScene(scene:Scene, points: Dictionary\<Point,int\>, depth: int&): void; -DrawSceneGizmos(world: Graphics, scene:Scene, drawNodes: List\<int\>): void; -GeneratorCondition(doors: DoorLocations, doorNeeded: Direction, depth: int, minDepth: int): static bool]

[Node|-worldPos: Point; -gridPos: Point; -walkable: bool; -gCost: int; -hCost: int; -parent: Node| +Node(worldPos: Point
gridPos: Point
walkable: bool); +~Node(); +GetFCost(): int]

[NPC|-pathEnded: bool; +path: List\<Node\>| +NPC(entityType: EntityType, pos: Point
velocity: unsigned short
healthPoints: float
damagePoints: float); +~NPC(); +HasEndedPath(): bool; +GetDelta(): Point; +Move(deltaX: int, deltaY: int): void]

[Pathfinder|-Pathfinder(); -~Pathfinder(); +FindPath(grid: Grid
startPos: Point
targetPos: Point
npc: NPC): static void; +RetracePath(startNode: Node
targetNode: Node): static List\<Node\>; +GetDistance(a: Node
b: Node): static int; +GetDistance(a: Point, b: Point): static int]

[Player|-movementKeys: array\<Keys\>; -keysPressed: List\<Keys\>|+Player(pos: Point); +Player(image: Bitmap
nCols: short
nRows: short
pos: Point); +~Player(); +SetSpriteDirection(direction: Direction): void;+KeyDown(e: KeyEventArgs): void; +KeyUp(e: KeyEventArgs): void; +MoveUsingKeysList(walkableLayer: GraphicsPath): bool; -IsValidKey(key: Keys): bool]

[Scene|-background: Bitmap; -doors: List\<Direction\>; -neighbours: Dictionary\<Direction, Scene\>;-spawners: Dictionary\<Direction, SceneSpawner\>| +Scene(doorLocations: DoorLocations,
post: Point); +~Scene(); +SetBackground(image: BackgroundImage): void; +Draw(world: Graphics): void; +Draw(world: Graphics, position: Point): void; +CreateSpawners(points: Dictionary\<Point, int\>, rnd: Random, parentScene: Scene, parentDirection: Direction): void; +CreateSpawners(points: Dictionary\<Point, int\>, rnd: Random): void; +DeleteSpawner(direction: Direction): void; +AddNeighbour(direction: Direction, scene: Scene): void; +GetNeighbours(): Dictionary\<Direction, Scene\>; +SetDoorValue(direction: Direction, value: bool): void; +GetDoorValue(direction: Direction): bool; +GetDoorLocations(): DoorLocations; +GetPos(): Point; +GetBackgroundSize(): Size; +GetSpawners(): Dictionary\<Direction, SceneSpawner\>; -InitDoorsList(locations: DoorLocations): void; -CreateSpawner(points: Dictionary\<Point, int\>, direction: Direction): void; -AddSpawner(direction: Direction, spawner: SceneSpawner): void; ShuffleDoors(rnd: Random): void]
[Sprite|-image: Bitmap; -size: Size; -col: short; -row: short; -nCols: short; -nRows: short; animatable: bool; #drawingArea: Rectangle| +Sprite(animatable: bool); +Sprite(image: Bitmap
nCols: short
nRows: short
animtable: bool); +~Sprite(); +SetImage(image: Bitmap
nCols: short
nRows: short): void; +GetSize(): Size; +SetPosition(x: int, y:int): void; +SetPosition(pos: Point): void; +GetPosition(): Point; +StartAnimation(): void; +StopAnimation(): virtual void; +SetAnimtable(animatable: bool): void; +IsAnimatable(): bool; +GetCol(): short; +SetCol(index: short): void; +ShiftCol(): void; +GetRow(): short; +SetRow(index: short): void; +SetSpriteDirection(direction: Direction): virtual void; +Draw(world: Graphics): void; +GetCropArea(): Rectangle]

[NPC]^-.-[Ally]
[NPC]^-.-[Assassin]
[NPC]^-.-[Corrupt]
[Entity]^-.-[NPC]
[Entity]^-.-[Player]
[Sprite]^-.-[Entity]
[Game]<>1-1>[Map]
[Game]<>1-1>[Player]
[Grid]<>1-1..*>[Node]
[Map]<>1-1..*>[Scene]
[Map]-.->[Scene]
[Scene]<>1-1..*>[SceneSpawner]
[Node]<>1-1>[Node]
[Pathfinder]-.->[Grid]
[Pathfinder]-.->[NPC]
[Pathfinder]-.->[Node]

```
</details>