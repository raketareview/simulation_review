https://github.com/krieshka228/Simulation_Java  
[Кириешка]

Есть над чем поработать.

## НЕДОСТАТКИ ИГРОВОГО ПРОЦЕССА

1. Я ничего не нажимал, а оно само остановилось
```
Ход: 26
Нажмите enter для паузы или запуска симуляции.

Process finished with exit code 0
```

2. Нельзя сделать один ход. Можно только поставить на паузу бесконечную симуляцию и снять её с паузы.

3. Распечатка карты работает неправильно.

## ХОРОШО

+ 👍 Есть пауза/пуск во время работы
+ 👍 Спрайты существ не хранятся в самих существах
+ 👍 Координаты существ не хранятся в самих существах (мне так больше нравится)
+ 👍 Прикольные эмодзи
```
🔲🔲🔲🔲🔲🌿🌿🌳🌳🐺
🗿🌿🌳🌳🔲🐺🔲🔲🔲🔲
🔲🔲🌳🐺🗿🔲🔲🐺🔲🔲
🔲🔲🗿🔲🔲🔲🔲🗿🐺🔲
🔲🔲🌳🔲🔲🔲🌳🔲🔲🔲
🗿🐺🔲🌳🐺🗿🔲🔲🗿🔲
🔲🔲🐺🔲🔲🔲🔲🔲🐺🌳
🔲🔲🔲🐺🌳🗿🗿🌿🔲🔲
🔲🔲🔲🔲🔲🔲🐺🔲🔲🔲
🔲🔲🔲🗿🐺🔲🔲🔲🔲🌿
```

## ЗАМЕЧАНИЯ

**1. Нейминг**

- Пакеты нужно называть стилем alllowercase
```java
package Actions

//ПРАВИЛЬНО:
package actions
```

- Стандартные названия для ширины и высоты - это  ширина и высота
```java
public class WorldMap {
  public final int xMax;
  public final int yMax;
 //..
}

//ПРАВИЛЬНО:
public class WorldMap {
  public final int width;
  public final int height;
 //..
}
```

- Не используй в названиях методов слово "try".

"try" это зарезервированное слово, оставь его для try-catch
```java
Entity tryGetEntity(Position position)
```

Метод не должен "пытаться", он должен делать.  
Если метод по какой-то причине не может выполнить свой контракт, он должен кинуть исключение.

- Не используй в названиях переменных слово "new".

"new" это зарезервированное слово, оставь его для процесса создания объектов
```java
Entity newEntity = EntityFactory.create(type);

//ПРАВИЛЬНО:
Entity entity = EntityFactory.create(type);
```

- Общайся с клиентом на уровне абстракций клиента, а не на уровне терминов подробностей своей внутренней реализации.

Имена методов должны отражать понятия предметной области (например, пустая ли клетка на карте), а не способ хранения данных внутри класса (проверка на null)
```java
class WorldMap {
  //...

  boolean isPosNull(Position pos) {...}
} 


//ПРАВИЛЬНО:
class WorldMap {
  //...

  boolean isEmpty(Position pos) {...}
} 
```

- Названия методов должны быть глаголами.  

"BFS" это название алгоритма, существительное
```java
public class PathFinder {
  //...

  public List<Position> bfs(WorldMap map, Position start, Position end) {...}
}

//ПРАВИЛЬНО:
public class BfsPathFinder {
  //...

  public List<Position> find(WorldMap map, Position start, Position end) {...}
}
```

- Придерживайся единообразия: `Renderer` и `render`
```java
Renderer.drawMap()

//ПРАВИЛЬНО:
WordMapRenderer.render()
```

- Однобуквенное "e" принято только для обозначения exceptions
```java
for (var e : entities) {...}

//ПРАВИЛЬНО:
for (var entity : entities) {...}
```

*Oracle Java code conventions, part."Naming conventions"*  
*Мартин, "Чистый код", гл.2*  
*Ютуб, Немчинский "Как называть переменные, методы и классы?"*

**2. Исключения**

- Не бросай исключения в космос. 

Метод main - последняя точка в программе, после которой исключение аварийно закрывает работу программы.  
Если ты знаешь, что в программе могут возникнуть исключения, то обработай их внутри программы
```java
public static void main(String args[]) throws IOException
```
В крайнем случае хотя бы просто перехвати в `main()`, напечатай сообщение "Критическая ошибка, работа программы будет прекращена" и корректно закрой программу.

Сообщение без конкретики- не самый лучший вариант.  
Но это лучше, чем если программа вылетит с красными эксепшенами и непонятными сообщениями.

### Пакет config

**3. class SimulationConfig**

Константный класс.

- Соблюдай требования константных и утилитных классов.

Константные классы, так же как и утилитные классы, должны быть `final` и иметь приватный конструктор.  
Не должно быть возможности унаследоваться от утилиты или сделать ее экземпляр.
  
*Блох, "Java. Эффективное программирование", изд.3, гл.2.4*

### Пакет models

**4. record Position**

+ 👍 Нет ничего лишнего, это хорошо. Record для координаты - идеально
```java
public record Position(int x, int y) {
}
```

**5. class WorldMap**

- Нарушение SRP, методы чужих ответственностей. 

Карта должна только хранить существ и обеспечить базовые операции с ними:  
Вставить, вернуть существо по координате, вернуть координату по существу, удалить существо, вернуть список всех хранимых существ.  
И методы, которые напрямую не управляют размещением существ, но необходимы для этого функционала:  
Сказать ширину/высоту карты и т.д.

Если какой-то метод не нужен для обеспечения хранения существ в карте, 
значит он не принадлежит к ответственности карты, а принадлежит к чужой ответственности.  

Здесь методы чужих ответственностей:  
🔸 Вернуть список пустых позиций  
🔸 Создание существ через фабрику  

Наверное, для проекта в целом полезно иметь метод, который создает список пустых позиций в карте.  
Но этот процесс не имеет никакого отношения к единой ответственности карты - хранению существ в себе.  
Для организации хранения/удаления/выдачи существ, карте не нужно создавать список всех своих пустых позиций.

Методы чужих ответственностей должны находиться в тех классах, в интересах которых они работают.  
Если один и тот же метод используют разные классы, то метод нужно вынести в отдельный класс, например, "WorldMapUtils".

- Никогда не возвращай null
```java
private Map<Position, Entity> entityesByPosition = new HashMap<>();

public Entity tryGetEntity(Position position) {
  return entityesByPosition.get(position);  <-- вернет null если в entityesByPosition нет position 
}

public Position tryGetPosEntity(Entity entity) {
  //...
  return null;
}
```
Возврат null повышает риск возникновения NullPointerException в программе.

*Мартин, "Чистый код", гл.7.7-8*  
*Ютуб, Немчинский "Почему нельзя возвращать NULL?"*

- Избыточно
```java
public List<Entity> getEntityes() {
  List<Entity> entities = new ArrayList<>();
  for (var set : entityesByPosition.entrySet()) {
    entities.add(set.getValue());
  }
  return entities;
}

//ПРАВИЛЬНо:
public List<Entity> getEntities() {
  return new ArrayList(entityesByPosition.values());
}
```

- При всех операциях с участием координаты (добавить, выдать, удалить и т.д.) нужно проверять координату на корректность.

Сейчас в карту можно вставить существо на координату, выходящую за размер карты.  
Если координата некорректна (находится вне пределов карты), нужно бросать исключение:
```java
public void setPos(Entity entity, Position newPos) {
  var pos = tryGetPosEntity(entity);
  entityesByPosition.remove(pos);
  entityesByPosition.put(newPos, entity);
}

//ПРАВИЛЬНО:
public void setPos(Entity entity, Position newPos) {
  validate(newPos);  <-- Если координата вне пределов карты, бросает исключение  
  //...
}
```

Ближайшая аналогия: стандартные хранилища типа `List` и массивов.  
При попытке обратиться к ним по несуществующему индексу, то бросается исключение.

+ 👍 Норм метод
```java
public <T extends Entity> List<T> getEntityOfType(Class<T> clazz)
```

- Нарушение SRP. Карта должна только хранить существ, а не создавать их самостоятельно
```java
public void addEntity(Position position, EntityType type) {
  Entity newEntity = EntityFactory.create(type);
  //...
}
```

**6. enum EntityType**

- Дополнительная внешняя типизация.

Не нужно использовать дополнительную типизацию для определения принадлежности объекта к разным типам существ
```java
public enum EntityType {
  HERBIVORE,  PREDATOR, ...;
}
```
Используй стандартные способы определения принадлежности объектов к типам: `instanceof`, `getClass()`.

**7. enum EntitySprite**

Спрайты существ.

- Неправильное использование enum.

Енамы нужно использовать как "константы на стероидах", в них не должно быть сложной логики.  
[Документация](https://docs.oracle.com/javase/8/docs/technotes/guides/language/enums.html) на enum сообщает:
```java
Итак, когда следует использовать перечисления (enums)? Всякий раз, когда вам нужен фиксированный набор констант.
```

От этого енама нам нужен не фиксированный набор констант, а получение с помощью метода спрайта существа по его типу
```java
public static EntitySprite getSymbol(EntityType type) {...}
```

Если нужен класс с развитым поведением, то сделай класс с развитым поведением. Например, фабрику спрайтов.

**8. class EntityFactory**

- Соблюдай требования утилитных классов.

Это утилитный класс, он содержит только статические методы.  
Утилитные классы, как и классы констант, должны быть `final` и иметь приватный конструктор.  
Не должно быть возможности унаследоваться от утилиты или сделать ее экземпляр.

*Блох, "Java. Эффективное программирование", изд.3, гл.2.4*

- Константный класс в программе используется неправильно.

Классы напрямую читает данные из общего для всего проекта константного класса.  
А должен только получать необходимые данные из константного класса в свой конструктор
```java
public class EntityFactory {
  public static Entity create(EntityType type) {
    return switch (type) {
      case HERBIVORE -> new Herbivore(SimulationConfig.HP_HERBIVORE, SimulationConfig.MOVE_SPEED_HERBIVORE);
      //...
    };
  }
}
```
Это делает класс не универсальным и зависимым от константного класса.  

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

**9. abstract class Entity**

- Дополнительная внешняя типизация, дублирование стандартных способов определения принадлежности объектов к типам 
```java
public abstract class Entity {
  public abstract EntityType getType();
}
```

Для того, чтобы определять принадлежность объекта к типу, достаточно стандартных средств: `instanceof`, `getClass()`.

+ 👍 Вот таким должен быть идеальный Entity и его простые неходячие наследники в этом проекте:
```java
public abstract class Entity {
  //да, тут совсем пусто
}

public class Tree extends Entity {
}
```

**10. Общее для всех потомков Entity**

- Неправильное использование константных классов.

**11. abstract class Creature extends Entity**

- Не нужно хранить путь в виде поля класса
```java
public abstract class Creature extends Entity {
  private int hp;
  private int moveSpeed;
  private List<Position> path;
  //...

  public void makeMove(WorldMap map) {
    var path = getPath();
    //...
  }
}

//ПРАВИЛЬНО:
public abstract class Creature extends Entity {
  private int hp;
  private int moveSpeed;
  //...

  public void makeMove(WorldMap map) {
    List<Position> path = pathFinder.find(...);
    // пройти по пути path и съесть цель
  }
}
```

### Пакет Actions

**11. interface Action**

+ 👍 Норм
```java
public interface Action {
  void execute();
}
```

**12. class InitActions implements Action**

- Нейминг.

Ты неправильно понял этот пункт ТЗ:
```java
initActions - действия, совершаемые перед стартом симуляции. 
Пример - расставить объекты и существ на карте

turnActions - действия, совершаемые каждый ход. 
Примеры - передвижение существ, добавить травы или травоядных, если их осталось слишком мало
```

Имелось ввиду название массивов действий, а не названий самих классов
```java
class InitActions implements Action
class TurnActions implements Action

//ПРАВИЛЬНО:
class SpawnActions implements Action
class MoveActions implements Action
```

- Зависимость модели отпредставления
```java
System.out.println(k);
```

**13. class TurnActions implements Action**

- Нарушение SRP.

Огромное количество сложного кода - класс делает лишнее, перетягивает на себя чужую ответственность по *реализации* перемещения существ на карте.

Этот класс должен просто пинать креатур, чтобы они побежали. Примерно так:
```java
class MoveAction реализует Action {

  @Override
  public void execute(Карта карта) {
    List<Creature> creatures = ...
    for(Creature creature : creatures) {
      creature.makeMove(карта);  //даёт пинка чтобы креатура побежала
    }
  }
}
```

### Пакет utils

- В этом пакете нет ни одной утилиты.

**14. class PathFinder**

- Поиск первой по алгоритму BFS первой вершины, которая соответствует заданным условиям.  

Сейчас поиск ищет путь от координаты старта до координаты цели
```java
public List<Position> bfs(WorldMap map, Position start, Position end)
```

Идея поиска в ширину (BFS) состоит в том, что начиная с точки старта алгоритм перебирает все вершины (координаты) и находит вершину, которая соответствует заданным условиям.

ЛИБО в качестве заданного условия может быть  конкретная координата.  
Например, координата заранее найденной цели - сейчас у тебя сделано именно так.

ЛИБО в качестве заданного условия может быть нахождение в вершине существа нужного типа.

В "Симуляции" использовать BFS  для поиска пути между координатой старта и координатой финиша - это избыточно и не оптимально
```java
public List<Position> bfs(
    WorldMap map, 
    Position start,  <--- Координата старта 
    Position end)    <--- Координата финиша
```
В этом случае приходится предварительно искать на карте все цели, выбирать ближайшую, а затем передавать её координату в поиск пути.  
При этом может возникнуть ситуация, когда к ближайшей цели не удастся проложить путь, потому что она окружена препятствиями. 

**В "Симуляции" лучше искать путь между точкой старта и точкой, где сидит еда.**

То есть, при обходе координат нужно проверять существ, которые находятся на этой координате.  
Если существо на координате соответствует критерию еды - значит мы нашли цель и выполнили поиск.
Такой алгоритм здесь будет проще, быстрее и не будет выполнять лишнюю работу.

Например:
```java
public List<Position> find(WorldMap map, Position start, Class<? extends Entity> target)
```

Пример такого подхода: поиск продавца манго в книге "Грокаем алгоритмы", гл.6.

- Антипаттерн "Стрела".

Не должно быть больше 2-3 уровней вложенности.  
Если больше, это антипаттерн "Стрела", такой код очень труден для понимания
```java
while (!deque.isEmpty()) {
  for (var neighb : getNeighbors(node)) {
    if (isValidPos(neighb, map) && isEmptyCellOrTarget(neighb, map, end)) {
      for (int i = 0; i < path.size(); i++) {
        //наконечник стрелы
      }
    }
  }
}
```
"Стрела" означает, что метод делает несколько дел сразу и его нужно разделить на несколько вспомогательных.
```java
"Если вам нужно более трех уровней вложенности, вы все равно запутались, так что исправьте программу" - Линус Торвальдс
```

**15. class Renderer**

- Распечатка работает неправильно
```java
static void main() {
  WorldMap worldMap = new WorldMap(6, 6);
  Position position = new Position(0, 4);
  worldMap.setPos(new Tree(), position);

  Renderer renderer = new Renderer(worldMap);
  renderer.drawMap();
}

//РЕЗУЛЬТАТ: 
🔲🔲🔲🔲🌳🔲
🔲🔲🔲🔲🔲🔲
🔲🔲🔲🔲🔲🔲
🔲🔲🔲🔲🔲🔲
🔲🔲🔲🔲🔲🔲
🔲🔲🔲🔲🔲🔲 
```

- Нарушение SRP.

Рендерер карты должен только нарисовать карту.  
Печатать сопроводительную информацию, например, правила игры, должен кто-то другой
```java
System.out.println();
System.out.println(TEXT_FOR_COUNTER + Simulation.counter);
System.out.println(TEXT_FOR_PAUSE);
```

- Названия индексов.

Стандартные имена индексов в цикле - i,j и это нормально.  
Но иногда лучше использовать более подходящие к случаю имена
```java
for (int i = 0; i < map.xMax; i++) {
  for (int j = 0; j < map.yMax; j++) {
    Position position = new Position(i, j);

//ЛУЧШЕ:
for (int y = 0; y < map.xMax; y++) {
  for (int x = 0; x < map.yMax; x++) {
    Position position = new Position(y, x);
```

### Пакет core

**16. class Simulation implements Runnable**

- Нарушение DI.

Симуляция должна принимать необходимые зависимости в конструктор.  
Тут - как минимум принимать экземпляр карты:
```java
public Simulation() {
  map = new WorldMap(SimulationConfig.MAP_XMAX, SimulationConfig.MAP_YMAX);
  renderer = new Renderer(map);
  //...
}

//ПРАВИЛЬНО:
public Simulation(WorldMap worldMap, ...) {
  this.worldMap = worldMap;  <-- Заранее не знает размеры карты, поэтому принимает её в конструктор
  this.renderer = new Renderer(worldMap);  <-- Знает всё для создания рендерера, поэтому создает его сам согласно GRASP Creator 
  //...
}
```

- Action'ы используются неправильно- они здесь объявляются индивидуально
```java
private InitActions initActions;
private TurnActions turnActions;
```

Экшены нужно объявлять не индивидуально, а группой и дальше использовать через полиморфизм.  
Примерно так:
```java
public class Simulation {
  private final List<Action> initActions = List.of(new UnoAction());
  private final List<Action> turnActions = List.of(new DosAction(), new TresAction(), new MoveAction());
  //...

  public Simulation(...) {
    //...
    executeActions(initActions);  //выполнение экшенов на старте
  }

  public void nextTurn() {
    //...
    executeActions(turnActions);  //выполнение экшенов на каждом ходе
  }

  private void executeActions(List<Action> actions) {
    for(Action action : actions) {
      action.execute(карта);
    }
  }

 //...
}
```
Даже если сейчас есть только один init-экшен и один turn-экшен, все равно их нужно хранить группой - например, в листе.  
Это позволит при необходимости быстро добавить в эти группы новые actions, которые так же будут использоваться через полиморфизм.

- Не забывай ставить переопределение - это очень полезная привычка
```java
public class Simulation implements Runnable {
  //...

  public void run() {...} 
} 

//ПРАВИЛЬНО:
public class Simulation implements Runnable { 
  //...

  @Override
  public void run() {...} <-- Реализует Runnable.run()
} 
```

- Неправильное использование потоков в проекте.

Внутри класса `Simulation` не должно быть никакой работы с потоками
```java
public class Simulation implements Runnable {
  //...

  public void run() {...} <-- Симуляция является потоком
} 
```

Этот класс не должен управлять потоками.  
Наоборот, какие-то потоки должны управлять этим классом и дергать за его публичные методы, которые указаны в ТЗ:
```java
Simulation #
Главный класс приложения, включает в себя:
...
nextTurn() - просимулировать и отрендерить один ход
startSimulation() - запустить бесконечный цикл симуляции и рендеринга
pauseSimulation() - приостановить бесконечный цикл симуляции и рендеринга
```

Это должен быть такой класс, который можно будет не только запускать из потоков.  
Но и запустить без потоков просто в бесконечном цикле и он должен бесконечно работать:
```java
public class Main {
  public static void main(String[] args) {
    GameMap gameMap = new GameMap(10, 10);
    //...
    Simulation simulation = new Simulation(gameMap, ...);
    simulation.startSimulation(); //бесконечная симуляция без потоков 
  }
}
```

Для этого класс должен выглядеть примерно так:
```java
public class Simulation {
  //...

  public Simulation(...) {
    //выполняет все initActions
  }

  public void nextTurn() {
    //выполняет все turnActions
    //печатает карту
    //печатает сопроводительную информацию: n.хода и прочее
  }

  public void startSimulation() {
    isRunning = true;
    while(isRunning) {
      nextTurn();
      sleep();
    }
  }

  private void sleep() {
    try {
      Thread.sleep(SLEEP_TIME);
    } catch (InterruptedException e) {...}
  }

  public void pauseSimulation() {
    //останавливает бесконечный цикл
  }
}
```

Когда мы добавляем в программу потоки, то поток должен принимать команды от юзера и дергать `Simulation` за ее методы:   
`nextTurn()`, `startSimulation()` и `pauseSimulation()`.

**Для тренировки можно сделать два Main'a в проекте.**

Один простой Main должен просто запустить симуляцию в бесконечном цикле без возможности управлять её работой через команды пауза/пуск.  
Примерно так:
```java
public class MainWithoutThreads {
  public static void main(String[] args) {
    GameMap gameMap = new GameMap(10, 10);
    //...
    Simulation simulation = new Simulation(gameMap, ...);
    simulation.startSimulation(); //бесконечная симуляция без потоков, без команд  пауза/пуск
  }
}
```

По запуску второго Main'a симуляция должна работать в многопоточном режиме - с возможностью делать паузу/пуск.   
Примерно так:
```java
public class MainWithThreads {
  public static void main(String[] args) {
    GameMap gameMap = new GameMap(10, 10);
    //...
    Simulation simulation = new Simulation(gameMap, ...);

    SimulationManager manager = new SimulationManager(simulation);  //работает с потоками, дергает симуляцию за методы пауза/пуск 

    manager.start(); //симуляция с потоками и командами пауза/пуск
  }
}
```

- Стрела
```java
while (running) {
  if (paused) {
    synchronized (pauseLock) {
      try {
        //...
      }
    }
  }
}
```

## ВЫВОД

Программа сделана частично: нельзя сделать один ход.

Переделай использование потоков в проекте.

Подробнее разберись с Action'ами, посмотри ролики на ютубе про паттерн "Command", чтобы получить о нем общее представление.

Делай только указанный в ТЗ функционал.  
Дополнительные усложнения, при недостаточном умении строить архитектуру программы, приносят больше вреда, чем пользы.

Убери использование константного класса-конфига, ты всё равно его используешь неправильно.  
А разбираться с тем, как его использовать правильно - это нерациональная трата времени.

Посмотри ролики Немчинского про SOLID, по одному ролику на каждый принцип
```
"SOLID принципы: SRP"
"SOLID принципы: OCP"
"SOLID принципы: LSP"
etc.
```

Эталонная версия Симуляции с объяснениями есть у Сергея в расширенных материалах.

n.183(396)  
#ревью #симуляция  