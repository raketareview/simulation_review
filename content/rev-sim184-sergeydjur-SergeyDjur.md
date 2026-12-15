https://github.com/SergeyDjur/Simulation  
[Сергей Джур]

Есть над чем поработать.

## ХОРОШО

+ 👍 Есть пауза/пуск во время работы
+ 👍 Спрайты существ не хранятся в самих существах
+ 👍 Координаты в существах хранятся начиная с Creature
+ 👍 Несколько main-классов: запуск симуляции без потоков и с потоками
+ 👍 Симпатичный рендеринг  
![pic](https://github.com/raketareview/simulation_review/blob/master/content/resources/rev-sim184/img0.png) 

## ЗАМЕЧАНИЯ

**1. Нейминг**

- Названия пакетов нужно писать стилем alllowercase 
```java
package main.gameMap;

//ПРАВИЛЬНО:
package main.gamemap;
```

- Метод не устанавливает ентити, он добавляет его в группу уже существующих
```java
void setUpEntity(Coordinates coordinates, Entity entity)

//ПРАВИЛЬНО:
void putEntity(...), void addEntity(...)
```
"Set" (setup) - это установка значения уже существующего элемента.  
"Put" и "add" - это добавление нового объекта в группу таких же объектов.

- Ширину и высоту называй шириной и высотой
```java
public class GameMap {
  private final int row;
  private final int column;
  //...
}

//ПРАВИЛЬНО:
public class GameMap {
  private final int width;
  private final int height;
  //...
}
```

- Избыточное уточнение.

Метод просто считает в карте количество существ нужного типа.  
Остаток это или, наоборот, результат прироста, метод знать не может, да это и неважно
```java
int calculateRestEntity(GameMap gameMap, Class<? extends Entity> targetType)

//ПРАВИЛЬНО:
int countEntities(GameMap gameMap, Class<? extends Entity> targetType)
```

- Константы нужно писать UPPER_SNAKE
```java
public static final String rabbitEmoji = "\uD83D\uDC07";

//ПРАВИЛЬНО:
public static final String RABBIT_EMOJI = "\uD83D\uDC07";
```

- Это не константа
```java
protected int HP;

//ПРАВИЛЬНО:
protected int hp;
```

- Аббревиатуры пиши по общим правилам
```java
class BFSPathFinder

//ЛУЧШЕ:
class BfsPathFinder
```
Сравни : `HTTPURL` и `HttpUrl`.  
*Блох "Java. Эффективное программирование", изд.3, гл.9.12.*

- Избыточный контекст. 

Мы и так понимаем, что метод поиска в классе поиска пути ищет именно путь, а не что-то иное
```java
public class BFSPathFinder {
  public static List<Coordinates> findPath(...) 
}

//ПРАВИЛЬНО:
public class BfsPathFinder {
  public static List<Coordinates> find(...) 
}
```

- Слово "amount" в английском языке используется с неисчисляемыми существительными.

Неисчисляемое существительное - это существительное, которое в данном значении нельзя посчитать поштучно (amount of water).  
Для исчисляемых (например шагов) лучше подходит "count" или просто множественное число
```java
int amountSteps = Math.min(this.speed, path.size());

//ПРАВИЛЬНО:
int steps, int stepCount
```
В проекте есть и другие названия, где "amount" используется неправильно. 

- Если берёшь урон, то бери урон
```java
takeDamage(int powerAttack)

//ПРАВИЛЬНО:
takeDamage(int damage)
```

*Oracle Java code conventions, part."Naming conventions"*  
*Мартин, "Чистый код", гл.2*  
*Ютуб, Немчинский "Как называть переменные, методы и классы?"*

**2. Exceptions**

- Делай информативные сообщения
```java
default -> throw new RuntimeException("unknown entity type");

//ПРАВИЛЬНО:
default -> throw new RuntimeException("unknown entity type: " + entityType);
```

- Не бросай базовый exception. 

Конкретизируй ситуацию - бросай то исключение, которое подходит под этот конкретный случай
```java
default -> throw new RuntimeException("unknown entity type");
```
*Хорстманн "Java. Библиотека профессионала", т.1, гл.11*
```java
"Не ограничивайтесь генерацией RuntimeException. 
Найдите подходящий подкласс или создайте собственный." - Хорстманн
```

**3. Форматирование**

- Избыточно.

Если подставляемое значение находится ТОЛЬКО с краю, то не используй форматированный вывод
```java
System.out.printf("amount of turns %d%n", turnsAmount);

//ПРАВИЛЬНО:
System.out.println("amount of turns " + turnsAmount);
```

**4. record Coordinates**

+ 👍 Нет ничего лишнего, это хорошо. Record для координаты - идеально
```java
public record Coordinates(int row, int column) {
}
```

**5. class GameMap**

+ 👍 При всех операциях с координатой она проверяется на корректность. Это хорошо
```java
public Entity getEntity(Coordinates coordinates) {
  GameMapUtils.validate(this, coordinates);  <--- Если координата не находится в пределах карты - кинет исключение
  return entities.get(coordinates);
}
```

- Никогда не возвращай null
```java
private final Map<Coordinates, Entity> entities = new HashMap<>();

public Entity getEntity(Coordinates coordinates) {
  GameMapUtils.validate(this, coordinates);
  return entities.get(coordinates);  <-- вернет null если в entities нет coordinates   
}
```
Возврат null повышает риск возникновения NullPointerException в программе.

*Мартин, "Чистый код", гл.7.7-8*  
*Ютуб, Немчинский "Почему нельзя возвращать NULL?"*

- Нарушение SRP. 

Нарушение SRP - это не только тогда, когда класс делает что-то лишнее.  
Если класс отдаёт часть своих функций другому классу, то этим он тоже нарушает SRP.

У карты забрали часть её ответственности.  
Валидировать координату на предмет вхождения её в карту - суверенная прерогатива самой карты
```java
public Entity getEntity(Coordinates coordinates) {
  GameMapUtils.validate(this, coordinates);  <--- Если координата не находится в пределах карты - кинет исключение
  return entities.get(coordinates);
}

//ПРАВИЛЬНО:
public Entity getEntity(Coordinates coordinates) {
  validate(coordinates);  <--- Если координата не находится в пределах карты - кинет исключение
  return entities.get(coordinates);
}

private void validate(Coordinates coordinates) {...}
```
Причём этот метод, по моему мнению, должен быть приватным.  
При работе с координатами, клиенты должны у карты только спрашивать её размеры, а не валидировать координаты самостоятельно.

+ 👍 Хорошо, что возвращается копия мапы, а не оригинал.  
Тем самым соблюдается инкапсуляция и защищается внутреннее устройство класса
```java
public Map<Coordinates, Entity> getEntities() {
  return new HashMap<>(entities);
}
```

- Нельзя удалять существ, которых нет.

Если координата находится внутри карты, но в этой ячейке пусто, то при удалении существа нужно кидать исключение.  
Попытка по координате удалить из карты существо, которого там нет, это баг алгоритма - его нужно выявить и устранить 
```java
public void removeEntity(Coordinates coordinates) {
  GameMapUtils.validate(this, coordinates);
  entities.remove(coordinates);
}
```

+ 👍 C точки зрения SRP класс хороший. Имеющиеся замечания - незначительные.

**6. class GameMapUtils**

+ 👍 Утилитный класс с методами, которые относятся к работе с картой, но непосредственно не нужны карте для выполнения своей единой ответственности по хранению в себе существ.

- Забыл сделать этот утилитный класс final'ом.  
*Блох, "Java. Эффективное программирование", изд.3, гл.2.4*

- Поля, в том числе константы, должны стоять выше методов.

- Нарушение SRP:
  - `void makeMove(...)` - часть ответственности ходячих существ 
  - `void validate(...)` - часть ответственности карты 

**7. Пакет utils**

- В этом пакете 8 утилит (или классов, которые ты относишь к утилитам).

БОЛЬШОЕ количество утилит в проекте МОЖЕТ означать тенденцию к скатыванию в процедурный стиль.  
Потому что утилиты это нечто близкое к использованию классов в процедурном стиле - в качестве контейнеров для функций.

Это не значит, что в ООП-программе не может быть утилит, очень даже может.  
Главное понимать, правильно или не правильно ты вместо обычного класса в этом конкретном случае хочешь использовать утилитный класс.

- Не все классы в пакете являются утилитами.

Например, `class SimulationSettings` это не утилита, а просто класс констант.

- Классы в пакете системно нарушают правило расположения элементов внутри класса:  
Поля, в том числе константы, должны стоять выше методов, в том числе конструкторов.

- Непонятно, по какому принципу в этом пакете сгруппированы классы.

Например, константный класс `UserCommands` логичнее бы смотрелся в одном пакете с классами, в интересах которых он существует: `UserInput` и `UserMenu`.

**7. class RandomCoordinatesGenerator**

Генерит случайную координату внутри карты.  
Лишний класс, его метод нужно перенести в утилиту карты.

**8. class BFSPathFinder**

+ 👍 Сигнатура метода поиска ок. Сразу понятно, как пользоваться классом
```java
public static List<Coordinates> findPath(GameMap gameMap, Coordinates currentPosition, Class<? extends Entity> targetEntity)
```

+ 👍 В целом всё ок.

**9. enum EntityType**

- Дополнительная внешняя типизация

Енам существует для дополнительной внешней типизации классов
```java
public enum EntityType {
  RABBIT, FOX, GRASS, ROCK, TREE
}
```
Не используй дополнительную типизацию классов, потому что это дублирует стандартные способы.  
Используй стандартные способы определения принадлежности объектов к типам: `instanceof`, `getClass()`.

**8. abstract class Entity и его простые наследники Tree/Rock/Grass**

+ 👍 Простые неходячие наследники без состояния и поведения - идеально
```java
public abstract class Entity {
}

public class Tree extends Entity {
}
```

**9. abstract class Creature extends Entity**

+ 👍 Координата хранится только начиная с уровня `Creature`, это хорошо.

В принципе, я вообще не вижу необходимости хранить в существах координату, потому что это дублирует хранение координат в Карте.

Но если всё же хранить координату в существах, то делать это нужно как у тебя - начиная с уровня `Creature`.  
Потому что знать свою координату нужно только тем существам, которые ходят. 

- Константный класс в программе используется неправильно.

Другие классы, в том числе этот, напрямую читают данные из константного класса.  
Это делает классы не универсальными и зависимыми от константного класса.

Классы должны только получать необходимые данные из константного класса в свой конструктор:
```java
public abstract class Creature extends Entity {
  //...

  public Creature(Coordinates coordinates, ...) {
    this.coordinates = coordinates;
    this.HP = EntitySettings.HEALTH;
     //...
  }
}

//ПРАВИЛЬНО:
public abstract class Creature extends Entity {
  //...

  public Creature(Coordinates coordinates, int hp, ...) {
    this.coordinates = coordinates;
    this.hp = hp;
     //...
  }
}
```
  
Читать напрямую данные из константного класса нужно на уровне формирования зависимостей. Например, в `Main`.  
Условный пример:
```java
public class Settings {
  public static final int ROOMS = 5;
}

//❌️ ПЛОХО:
public static void main(String[] args) {
  House house = new House();
  //oth code
}

public class House {
  private final int rooms;

  public House() {
    this.rooms = Settings.ROOMS;
  }

  public int getRooms() {
    return rooms;
  }
}

//✅ ХОРОШО:
public static void main(String[] args) {
  House house = new House(Settings.ROOMS);
  //oth code
}

public class House {
  private final int rooms;

  public House(int rooms) {
    this.rooms = rooms;
  }

  public int getRooms() {
    return rooms;
  }
}
```

Ещё один допустимый здесь способ - просто перенести константы из `EntitySettings` в те классы, где эти константы используются.  
Например: `HEALTH` → `class Creature`, `FOX_SPEED` → `class Fox`. 

- Нарушение единой ответственности метода.

Метод поедания существа должен просто поедать существо. А не искать его на карте и поедать
```java
protected abstract void interact(GameMap gameMap, Coordinates currentPosition, Coordinates targetPosition);

//ПРАВИЛЬНО:
protected abstract void interact(Entity entity);
```

+ 👍 В целом, кроме неправильного использования констант, класс норм.

**10. Наследники Creature**

- Промежуточные уровни иерархии: `Herbivore` и `Predator`.

UML:
```java
[Creature]
    △
    |
    +-- [Herbivore] ◁--- [Rabbit]
    |
    +-- [Predator] ◁--- [Fox]  
```

Зачем между `Rabbit` и `Creature`, `Fox` и `Creature` есть промежуточные уровни `Herbivore` и `Predator`? 

Это точка расширения для добавления других травоядных и хищников? Ок, ничего не имею против.  

Но тогда, ЕСЛИ все хищники едят всех травоядных (эта информация хранится на уровне хищника)
```java
public abstract class Predator extends Creature {
  protected static final Class<? extends Entity> FOOD = Herbivore.class; <-- Все хищники (лиса, волк, тигр) едят всех травоядных (козу, кролика, барана) 
  //...

  public Predator(...) {
    super(coordinates, FOOD, speed);
    //...
  }
}
```

ТО и метод поедания должен быть реализован на уровне `Predator`, а не на уровне `Fox`:
```java
public class Fox extends Predator {
  public Fox(Coordinates coordinates) {
    super(coordinates, EntitySettings.FOX_SPEED, EntitySettings.FOX_POWER_ATTACK);
  }

  @Override
  protected void interact(GameMap gameMap, Coordinates currentPosition, Coordinates targetPosition) { <-- Перенести метод на уровень Predator
    //6 строк логики поедания 
  }
}
```

**11. interface Action**

- На уровне базы должны быть те методы и поля, которые нужны всем имплементациям
```java
public interface Action {
  void execute(GameMap gameMap, EntityFactory entityFactory);
}

//ПРАВИЛЬНО:
public interface Action {
  void execute(GameMap gameMap);
}
```

Поле `entityFactory` нужно не всем реализациям интерфейса `Action`.  
А только тем из них, которые заселяют карту существами.

Поэтому экземпляр фабрики нужно хранить на том уровне иерархии экшенов, где эта фабрика используется.

**12. class MoveAllCreaturesAction implements Action**

- Входной аргумент, который не используется в алгоритме метода *этого* класса
```java
public class MoveAllCreaturesAction implements Action {
  @Override
  public void execute(GameMap gameMap, EntityFactory entityFactory) {...}
}

//ПРАВИЛЬНО:
public class MoveAllCreaturesAction implements Action {
  @Override
  public void execute(GameMap gameMap) {...}
}
```

- Избыточно
```java
if (entity instanceof Creature) {
  ((Creature) entity).makeMove(gameMap);
}

//ПРАВИЛЬНО:
if (entity instanceof Creature creature) {
  creature.makeMove(gameMap);
}
```

**13. class RemoveDeadEntitiesAction implements Action**

- Этот метод логичнее бы смотрелся в самой креатуре
```java
public class RemoveDeadEntitiesAction implements Action {
  @Override
  public void execute(GameMap gameMap, EntityFactory entityFactory) {
    //...
    if (isDead(hp)) {
      gameMap.removeEntity(creature.getCoordinates());
    }
  }

  private boolean isDead(int hp) {
    return hp <= EntitySettings.MIN_HEALTH;
  }
}

//ПРАВИЛЬНО:
public class RemoveDeadEntitiesAction implements Action {
  @Override
  public void execute(GameMap gameMap, EntityFactory entityFactory) {
    //...
    if (creature.isDead()) {
      gameMap.removeEntity(creature.getCoordinates());
    }
  }
}
```
В логике реальной жизни действительно мёртвый негр не может ни играть в баскетбол, ни отвечать на заданные ему вопросы.  
Но в логике программирования спросить у объекта его состояние (например, жив он или мёртв) - это нормально.

**14. Группа классов-спавнеров и классов-респавнеров**

- Нарушение DRY.

Опосредованное дублирование кода между классами.  
Классы делают одно и то же - заселяют карту существами заданного типа.  
Различие алгоритмов этих классов состоит только в типе существа, которое заселяется на карту
```java
public class SpawnRocksAction implements Action {

  @Override
  public void execute(GameMap gameMap, EntityFactory entityFactory) {
    int maxAmountRocks = GameMapUtils.calculateMaxAmountEntity(gameMap, SimulationSettings.MAX_ROCKS_DENSITY);

    for (int placed = 0; placed < maxAmountRocks; placed++) {
      Coordinates rockPosition = RandomCoordinatesGenerator.generate(gameMap);
      Entity rock = entityFactory.create(EntityType.ROCK, rockPosition);
      gameMap.setUpEntity(rockPosition, rock);
    }
  }
}

public class SpawnTreesAction implements Action {
  @Override
  public void execute(GameMap gameMap, EntityFactory entityFactory) {
    int maxAmountTrees = GameMapUtils.calculateMaxAmountEntity(gameMap, SimulationSettings.MAX_TREES_DENSITY);

    for (int placed = 0; placed < maxAmountTrees; placed++) {
      Coordinates treePosition = RandomCoordinatesGenerator.generate(gameMap);
      Entity tree = entityFactory.create(EntityType.TREE, treePosition);
      gameMap.setUpEntity(treePosition, tree);
    }
  }
}
```

Чеклист ТЗ:
```java
Проблемы и ошибки в коде:

- Иерархия классов Action’s
  - Дублирование кода
```

Вместо отдельного класса на каждый вид существ, можно сделать универсальный класс.  
Он будет принимать в конструктор количество создаваемых существ и способ их создания.  

Способ создания можно передавать через стандартный Java интерфейс `Function`
```java
public class SpawnAction extends Action {
  private final Function<Coordinate, Entity> entityCreator;
  private final int count;

  public SpawnAction(Function<Coordinate, Entity> entityCreator, int count) {...}

  @Override
  public void execute(Карта карта) {
    //...
    Entity entity = entityCreator.apply(coordinate);
    карта.put(entity, coordinate);
    //...
  }
}
```

Использование:
```java
SpawnAction treeSpawnAction = new SpawnAction((c) -> new Tree(), TREE_COUNT);
SpawnAction birdSpawnAction = new SpawnAction((c) -> new Bird(c), BIRD_COUNT);
treeSpawnAction.execute(карта); 
birdSpawnAction.execute(карта);
```

Если с фабрикой, то:
```java
SpawnAction treeSpawnAction = new SpawnAction((c) -> entityFactory.get(Tree.class, c), TREE_COUNT);
SpawnAction birdSpawnAction = new SpawnAction((c) -> entityFactory.get(Bird.class, c), BIRD_COUNT);
treeSpawnAction.execute(карта); 
birdSpawnAction.execute(карта);
```

Тема: стандартные функциональные интерфейсы Java.

**15. class EntityRenderer**

- Нейминг. 

Это не рендерер - этот класс ничего не рисует и не собирает какие-то сложные визуальные модели
```java
public class EntityRenderer {
  public String render(Entity entity) {
    if (entity instanceof Rabbit) {
      return EntityEmoji.rabbitEmoji;
    }
    //...
    return EntityEmoji.emptySpaceEmoji;
  }
}

//ПРАВИЛЬНО:
class SpriteProvider {
  public String get(Entity entity) {...}
}
```

- Обращение к константному классу.

Само по себе то, что этот класс обращается напрямую к константному классу `EntityEmoji`, в этом случае не является чем-то плохим
```java
public class EntityRenderer {
  public String render(Entity entity) {
    if (entity instanceof Rabbit) {
      return EntityEmoji.rabbitEmoji;  <-- Константный класс хранит константы только для EntityRenderer
    }
    //...
  }
}
```

Потому что константный класс, к которому обращается `EntityRenderer`, содержит константы только для `EntityRenderer`.  
В этом состоит принципиальная разница между `EntityEmoji` + `EntityRenderer` и `EntitySettings` + `Creature`. 
В последнем случае, константный класс `EntitySettings` хранит константы не только для `Creature`, но и для других классов.

Но в случае с `EntityEmoji` + `EntityRenderer` возникает вопрос - а зачем вообще нужно делать отдельный класс с константами?
Я не знаю, для чего сейчас нужно такое разделение.  
Почему бы просто не хранить спрайты-константы в `EntityRenderer`? 

Я бы спрайты-константы вынес в `EntityRenderer`, это было бы логичнее и удобнее.  
Сейчас разделение `EntityEmoji` + `EntityRenderer` выглядит необоснованным дроблением.

Если твоя мотивация состоит в том, чтобы отделить хранение спрайтов от логики их выдачи, то можно оставить и так.  
Но тогда `EntityEmoji` и `EntityRenderer` по-любому должны находиться в одном пакете, а не быть разбросаны по разным.

**16. class GameMapConsoleRenderer**

- Нарушение GRASP Creator.

Класс имеет всю необходимую информацию для того, чтобы самостоятельно создать экземпляр хранилища спрайтов 
```java
public class GameMapConsoleRenderer {
  public void render(GameMap gameMap, EntityRenderer entityRenderer) {...}
}

//ПРАВИЛЬНО:
public class GameMapConsoleRenderer {
  private final EntityRenderer entityRenderer = new EntityRenderer();

  public void render(GameMap gameMap) {...}
}
```

Если же передача экземпляра `EntityRenderer` в `GameMapConsoleRenderer.render(...)` - это намёк на потенциальный полиморфизм,
то `EntityRenderer` должен быть или интерфейсом, или абстрактным классом.

- Избыточный нейминг
```java
for (int rowValue = 0; rowValue < gameMap.getRow(); rowValue++) {
  for (int columnValue = 0; columnValue < gameMap.getColumn(); columnValue++) {
    Coordinates gameMapPosition = new Coordinates(rowValue, columnValue);

//ПРАВИЛЬНО:
for (int row = 0; row < gameMap.getHeight(); row++) {
  for (int column = 0; column < gameMap.getWidth(); column++) {
    Coordinates coordinates = new Coordinates(row, column);
```

**17. class GameMapFactory**

- Полтергейст.

Фабрики вводят тогда, когда объект нужно создавать по какой-то сложной логике.  
Эта фабрика просто повторяет работу конструктора объекта, который создает.  
Выглядит это как антипаттерн "Полтергейст"
```java
public class GameMapFactory {
  public GameMap create(int row, int column) {
    if (row < 0 || column < 0) {
      throw new IllegalArgumentException("row value or column value must be more than zero");
    }
    return new GameMap(row, column);
  }
}
```

Да, здесь есть некая дополнительная логика по валидации размеров карты.  
Но если ты хочешь валидировать размеры карты при её создании, то эта логика должна находиться в самой карте.

Мотивация тут простая: штатный способ создания карты (в данном случае через публичный конструктор карты) должен обеспечивать корректное создание карты.  
И не должен позволять создавать объект с некорректными параметрами.  

Валидация размеров карты должна выполняться или в конструкторе самой карты.  
Или в ЕЁ фабричном методе, например:
```java
public class GameMap {
  //...

  private GameMap(int width, int height) {...}

  public static GameMap of(int width, int height) {
    //провалидировать width и height - бросить исключение, если они некорректны
    return new GameMap(width, height);
  }
```

**18. class UserInput**

- Нейминг.

Название не соответствует тому, что делает класс.  
Он класса с таким названием мы ожидаем получение от юзера и ВОЗВРАТ неких данных.

Но метод этого класса ничего не возвращает
```java
public void readCommand() {...}
```

Этот класс получает от юзера команду и выполняет её. Это либо меню, либо менеджер.

+ 👍 Функционал этого класса-запускатора вполне норм.  
Его задача - получить от юзера команду и дёрнуть за соответствующий метод контроллера симуляции.

- Адский ад
```java
private boolean isWrongCommand(String command) {
  return !command.equalsIgnoreCase(UserCommands.PAUSE_COMMAND) && !command.equalsIgnoreCase(UserCommands.NEXT_TURN_COMMAND) && !command.equalsIgnoreCase(UserCommands.RUN_COMMAND) && !command.equalsIgnoreCase(UserCommands.QUIT_COMMAND);
}
```

Я бы ввел вспомогательные методы:
```java
private boolean isCorrectCommand(String command) {
  return isPause(command) || isNextTurn(command) || ... ;
}

private boolean isPause(String command) {
  return command.equalsIgnoreCase(UserCommands.PAUSE_COMMAND); 
}
```

- Хотя, метод `isWrongCommand(...)` тут вообще не нужен
```java
public void readCommand() {
  //...
  if (command.equalsIgnoreCase(UserCommands.PAUSE_COMMAND)) {
    simulationController.setOnPause();
  }
  if (command.equalsIgnoreCase(UserCommands.RUN_COMMAND)) {
    simulationController.resume();
  }

  if (isWrongCommand(command)) {
    System.out.println("unknown command");
  }
}

//ПРАВИЛЬНО:
public void readCommand() {
  //...
  if (command.equalsIgnoreCase(UserCommands.PAUSE_COMMAND)) {
    simulationController.setOnPause();
  } else if (command.equalsIgnoreCase(UserCommands.RUN_COMMAND)) {
    simulationController.resume();
  } else {
    System.out.println("unknown command");
  }
}
```

- Необоснованное дробление. 

Стоит объединить этот класс с `UserMenu`. Потому что это две части одной и той же сущности.

**19. class Simulation**

- Нарушение GRASP Creator.

У класса `Simulation` есть вся необходимая информация, чтобы создавать эти зависимости самостоятельно, а не получать их в конструктор
```java
public Simulation(GameMap gameMap, EntityFactory entityFactory, EntityRenderer entityRenderer, GameMapConsoleRenderer gameMapConsoleRenderer) {
  this.gameMap = gameMap;
  this.entityFactory = entityFactory;
  this.entityRenderer = entityRenderer;
  this.gameMapConsoleRenderer = gameMapConsoleRenderer;
  //...
}

//ПРАВИЛЬНО:
public Simulation(GameMap gameMap) {
  this.gameMap = gameMap;
  this.entityFactory = new EntityFactory();
  this.entityRenderer = new EntityRenderer();
  this.gameMapConsoleRenderer = new GameMapConsoleRenderer;
  //...
}
```

Если бы `Simulation` не обладал необходимой информацией для создания какого-то объекта, тогда конечно должен был бы эту зависимость принимать в конструктор.  
Например:
```java
public class Simulation {
  //...

  public Simulation(GameMap gameMap, GameMapRenderer gameMapRenderer) {
    this.gameMap = gameMap;
    this.gameMapRenderer = gameMapRenderer; <-- Simulation не знает, какая реализация рендерера нужна, поэтому принимает эту зависимость в конструктор
    //...
  }
}

public interface GameMapRenderer {
  void render(GameMap gameMap);    
}

public class EmojiGameMapRenderer implements GameMapRenderer {
  //распечатывает карту в виде ЭМОДЗИ
}

public class TextGameMapRenderer implements GameMapRenderer {
  //распечатывает карту в виде ТЕКСТА
}
```

- Непонятно, почему `turnActions` инициализируется при объявлении поля, а `initActions` - в конструкторе. Лучше делать это единообразно
```java
public class Simulation {
  //...
  private final List<Action> initActions;
  private final List<Action> turnActions = List.of(new MoveAllCreaturesAction(), new RemoveDeadEntitiesAction(), new RespawnGrassAction(), new RespawnRabbitsAction());

  public Simulation(GameMap gameMap, EntityFactory entityFactory, EntityRenderer entityRenderer, GameMapConsoleRenderer gameMapConsoleRenderer) {
    //...
    this.initActions = List.of(new SpawnRabbitsAction(), new SpawnGrassAction(), new SpawnFoxesAction(), new SpawnRocksAction(), new SpawnTreesAction());
  }
```
Инициализируй оба эти списка или при объявлении поля, или в конструкторе. 

+ 👍 Нарушение ТЗ, которое скорее пошло на пользу.

Нет указанного для этого класса метода - `pauseSimulation()` 
```java
Simulation #
Главный класс приложения, включает в себя:
nextTurn() - просимулировать и отрендерить один ход
startSimulation() - запустить бесконечный цикл симуляции и рендеринга
pauseSimulation() - приостановить бесконечный цикл симуляции и рендеринга
```

Но в данной реализации это скорее хорошо.  
Потому что исходном виде, без использования потоков, в классе `Simulation` действительно невозможно использовать паузу.
Паузу можно использовать только с потоками.

А так, как в проекте есть два мейна, один с потоками, а другой без, то отсутствие метода `pauseSimulation()` в `Simulation` выглядит оправданным.
Метод паузы вынесен в другой класс, который отвечает за использование `Simulation` с потоками - в `SimulationController`.

**20. class SimulationController**

- Нейминг.

Класс `SimulationController` использует в своей работе класс `Simulation`
```java
public class SimulationController {
  private final Simulation simulation;
  //...
}
```
Выглядит это так, будто `SimulationController` это контроллер, а просто `Simulation` - это модель.  
На самом деле оба эти класса - контроллеры.

"Контроллер" в понятиях ООП (прежде всего в архитектуре MVC) это не тот, который что-то контролирует.  
Контроллер это класс, который в своей работе использует и модели и представления.

Здесь `GameMap` - модель, `GameMapRender` - представление, `SimulationController` и `Simulation` - контроллеры.

Можно, конечно, сказать, что раз твоя программа не заявлена, как MVC, то и термины в ней ты можешь использовать в более широком смысле. 
Но лучше так не делать и всегда корректно использовать термины `model`, `view`, `controller`, `service`, `util`, `helper` etc.

+ 👍 В целом норм.

**21. class MainWithoutThreads, MainWithThreads**

+ 👍 Два мейна, один запускает симуляцию с потоками, другой - без.  
Хорошая тренировка для понимания того, как правильно использовать потоки.

+ 👍 В целом норм.

## АРХИТЕКТУРА

Есть тенденция к избыточному дроблению классов.

Например, рендерер карты, как единая сущность, фактически разделён на три части: `EntityEmoji`, `EntityRenderer`, `GameMapConsoleRenderer`.  
Хотя такое разделение *в данном случае* не даёт никаких очевидных преимуществ.

Если все эти три класса объединить в один, то код станет проще и понятнее, а возможности программы никак не изменятся.

Рендерер можно разделить на несколько частей, если при этом в проекте появится какая-то гибкость.  
Например:
```java
public class GameMapRenderer {
  private final SpriteProvider spriteProvider;  <-- это поле - интерфейс

  public GameMapRenderer(SpriteProvider spriteProvider) {...}
  
  public void render(GameMap gameMap) {...}
}

public interface SpriteProvider {
  String get(Entity Entity);    
}

public class EmojiSpriteProvider implements SpriteProvider {
  //Хранит спрайты существ в виде эмодзи  
  //возвращает спрайты 
}
```
Тоже три класса/интерфейса, как у тебя, тот же функционал.  
Но появляется точка расширения - не изменяя код остальных классов, можно добавлять в проект новые реализации: `TextSpriteProvider`, `ColorTextSpriteProvider` etc.  
И тогда такое разделение ответственности рендереринга на несколько классов/интерфейсов становится оправданным.

## ВЫВОД

В целом, важных замечаний меньше, чем обычно.

Не увлекайся использованием утилитных классов в ООП-программах.  
Не дроби классы без осознанной необходимости. 

Почитай про стандартные функциональные интерфейсы JAVA: `Function`, `Supplier`, `Consumer` etc.  
Ты явно эту тему пропустил, но она очень важна - на этих интерфейсах много чего строится.  
Здесь использование таких интерфейсов позволит избавиться от дублирования кода в спавнерах/респавнерах.

Мне понравилось, что ты сделал два разный Main-класса: для запуска симуляции с потоками и без.  
Тем самым ты получил хорошую практику работы с потоками и стал лучше понимать, почему в `Simulation` должен быть тот или иной функционал.

n.184(397)  
#ревью #симуляция 