https://github.com/klasavch1k/simulation  
[Андрей]

Есть над чем поработать.  
Функционал не полностью соответствует ТЗ.

## НЕДОСТАТКИ РЕАЛИЗАЦИИ

1. Программа не запускается
```java
Caused by: java.lang.IllegalStateException: simulation.properties not found
	at simulation.config.SimulationConfig.<clinit>(SimulationConfig.java:17)
	... 6 more
```

2. В программе не реализована работа с потоками и выполнение старт/стоп во время работы симуляции.  
Хотя это требование есть в ТЗ.

## ХОРОШО

+ 👍 Спрайты существ не хранятся в самих существах
+ 👍 Дополнительный функционал: травоядные избегают хищников

## ЗАМЕЧАНИЯ

**1. Нейминг**

- Название вводит в заблуждение. 

`Threat` слишком похоже на `Thread`, а это - название стандартного Core класса.  
Чтобы не вводить в заблуждение, название нужно заменить синонимом 
Если нет намерения путать 
```java
private Optional<Predator> findThreat(WorldMap worldMap)
```

- Название путает.

Не называй метод "run" если он не переопределяет `Runnable.run()` - название этого метода ассоциируется с этим стандартным интерфейсом и применением потоков.  
Здесь этот метод не имеет отношения к `Runnable.run()`
```java
public class Simulation {
  //...

  public void run(SimulationMode simulationMode) {...}
  //...
}

//ПРАВИЛЬНО:
start(), go(), execute(), perform() 
```

- Название путает, в этой переменной не всегда будет `Entity`
```java
Optional<Entity> entity = worldMap.getEntity(coordinate);

//ПРАВИЛЬНО:
Optional<Entity> optionalEntity = worldMap.getEntity(coordinate);
```

*Oracle Java code conventions, part."Naming conventions"*  
*Мартин, "Чистый код", гл.2*  
*Ютуб, Немчинский "Как называть переменные, методы и классы?"*

**2. record Coordinate**

+ 👍 Нет ничего лишнего, это хорошо. Record для координаты- идеально
```java
public record Coordinate(int x, int y) {
}
```

**3. class WorldMap**

+ 👍 Содержит только нужные для выполнения функций карты поля, ничего лишнего
```java
private final int width;
private final int height;
private final Map<Coordinate, Entity> entities = new HashMap<>();
```

- Нарушение SRP, божественный класс, методы чужих ответственностей. 

Карта должна только хранить существа и обеспечить базовые операции с ними:  
Вставить, вернуть существо по координате, вернуть координату по существу, удалить существо, вернуть список всех хранимых существ.  
И методы, которые напрямую не управляют размещением существ, но необходимы для этого функционала:  
Сказать ширину/высоту карты и т.д.

Если какой-то метод не нужен для обеспечения хранения существ в карте, 
значит он не принадлежит к ответственности карты, а принадлежит к чужой ответственности.  

Здесь методы чужих ответственностей:  
🔸 Определяет, что нет существ рядом  
🔸 Возвращает список существ определенного типа рядом  
🔸 Возвращает список любых существ определенного  
🔸 Считает количество существ определенного типа  
🔸 Определяет, что в карте есть существа определенного типа  
etc.

Здесь очень много методов, которые нарушают SRP, это антипаттерн "Божественный класс".

Наверное, для проекта в целом полезно иметь метод, который считает в карте количество существ определенного типа.  
Но этот процесс не имеет никакого отношения к единой ответственности карты- хранению существ в себе.  

Для организации хранения/удаления/выдачи существ, карте не нужно внутри себя считать количество травы.
Сколько бы их там ни было травы, это никак не повлияет на выполнения картой своих обязанностей.

Считать траву здесь нужно для генератора карты, чтобы генератор мог выполнить свои обязанности.
А значит, сам генератор должен считать количество травы в карте - это часть его ответственности.  
Для этого ему достаточно получить из карты список всех существ и посчитать в этом списке количество травы.

Вспомним, что гласит SRP:
```
Каждый класс должен иметь одну и только одну причину для изменения
```
Правила возобновления (респавна) травы на карте - это дополнительная причина для изменения класса карты.

Методы чужих ответственностей должны находиться в тех классах, в интересах которых они работают (ответственностью которых они являются).  
Если один и тот же метод используют разные классы, то метод нужно вынести в отдельный класс, например, "WorldMapUtils".

Чтобы вынести из карты многочисленные методы типа `getFirstNearbyEntity(...)`, в карте достаточно иметь минимальное количество вспомогательных методов.  
Например:
```java
public List<Entity> getEntities() // и/или: public <T extends Entity> List<T> getEntitiesBy(Class<T> type) 
public Coordinate getCoordinate(Entity entity)
public boolean isCellEmpty(Coordinate coordinate) 
```

- Метод совершения хода в карте - это нарушение SRP.

Теперь можно вызвать из карты метод хода и телепортировать зайца из одного края в другой, минуя все правила игровой логистики
```java
public void moveEntity(Coordinate destination, Entity entity) {
  //Содержит часть (16 строк) общеигровой логики совершения хода:
  //координата destination не должна быть занята существом
  //координата position должна быть занята существом
  //расстояние между destination и position не должна быть слишком большой
}
```
Должна ли карта учитывать правила логистики существ? Если да, то как?

Например, имеет ли право заяц телепортироваться на координату, которая уже занята?  
Может ли телепортироваться камень?  
Может ли телепортироваться пустое место на голову волка?

Метод частично отвечает на эти вопросы: он содержит часть правил выполнения хода существами.  
Тем самым единые правила выполнения хода существами разделяются на несколько классов: этот и `Creature`.   

Правила совершения хода существами - это дополнительная причина для изменения этого класса.  
Поэтому карта вообще не должна иметь в себе этого метода.

+ 👍 Хорошо, что возвращается копия списка из мапы, а не оригинал.  
Тем самым соблюдается инкапсуляция и защищается внутреннее устройство класса
```java
public List<Entity> getEntities() {
  Collection<Entity> values = entities.values();
  return new ArrayList<>(values);
}
```

+ 👍 Геттеры не возвращают null, они возвращают Optional, это хорошо
```java
public Optional<Entity> getEntity(Coordinate coordinate)
```

+ 👍 При всех операциях с координатой, она валидируется - это хорошо
```java
public boolean isCellEmpty(Coordinate coordinate) {
  validateCoordinate(coordinate);  <-- Кинет исключение, если координата находится за пределами карты
  return entities.get(coordinate) == null;
}
```

- Нарушение SRP. Расчет площади не имеет отношения к единой ответственности карты.

Если клиенту нужно посчитать площадь карты (или длину периметра, или радиус вписанной окружности) то клиент может сделать это сам, получив от карты её ширину и высоту
```java
public int getWidth() { <-- НОРМ
  return width;
}

public int getHeight() { <-- НОРМ
  return height;
}

public int getArea() { <-- Нарушение SRP
  return width * height;
}
```

Методы чужих ответственностей должны находиться в тех классах, в интересах которых они работают.  
Если один и тот же метод используют разные классы, то метод нужно вынести в отдельный класс, например, "GameMapUtils".

- Не передавай null в методы. Пиши методы так, чтобы в них не пришлось передавать null
```java
public void removeEntity(Coordinate coordinate) {
  //...
  entity.setPosition(null);
}

//ПРАВИЛЬНО:
public void removeEntity(Coordinate coordinate) {
  //...
  entity.clearPosition();
}
```
*Мартин "ЧК", гл.7*
```
"Возвращать null из методов плохо, но передавать null при вызове еще хуже" - Мартин
```

- Наверное, здесь должна быть обратная связь между методами
```java
public void removeEntity(Entity entity) {
  Objects.requireNonNull(entity, "Entity cannot be null");
  if (entities.get(entity.getPosition()) != entity) {
    throw new IllegalArgumentException("Entity is not on the map");
  }
  removeEntity(entity.getPosition());
}

public void removeEntity(Coordinate coordinate) {
  validateCoordinate(coordinate);
  Entity entity = entities.remove(coordinate);
  if (entity != null) {
    entity.setPosition(null);
  }
}

//ПРАВИЛЬНО:
public void removeEntity(Coordinate coordinate) {
  validateCoordinate(coordinate);
  Entity entity = entities.remove(coordinate);
  removeEntity(entity);
}

public void removeEntity(Entity entity) {...}
```

**4. Пакет service**

В этом пакете нет сервисов.  
Он содержит только один утилитный класс, а сервисы не могут быть утилитами.

Утилиты предназначены для вспомогательных операций, утилиты содержат статические методы.  
А сервисы это обычные классы, которые содержат бизнес логику и (в общем случае) не хранят состояния.  
Сделать экземпляры сервиса можно, а утилиты - нет.

**5. class PathFinder**

+ 👍 Это константный класс и он соответствует требованиям для утилитных и константных классов
```java
public final class PathFinder {  <-- final
  private PathFinder() {  <-- закрытый конструктор
  }
  //...
}
```

Невозможно унаследоваться от этого класса или сделать его экземпляр, это хорошо.  
*Блох, "Java. Эффективное программирование", изд.3, гл.2.4*

- Я не вижу, чтобы этот класс искал путь.

Путь это последовательность точек от точки старта до точки финиша.  
Этот класс не ищет путь. Два его публичных метода делают что-то иное:
```java
public static Optional<Coordinate> getNextCoordinate(WorldMap worldMap, Coordinate start, Class<? extends Entity> entityClass) {...}
public static Optional<Coordinate> findNearestTarget(WorldMap worldMap, Coordinate start, Class<? extends Entity> entityClass, int maxPathLength) {...}
```

Поиск пути должен просто искать путь от точки старта до точки, соответствующей заданным условиям согласно алгоритму BFS или A*.

В случае алгоритма BFS, поиск должен искать путь до точки, в которой находится существо нужного класса.  
Например так:
```java
public final class BfsPathFinder {

  private BfsPathFinder() {}

  public static List<Coordinates> find(Карта карта, Coordinates start, Class<? extends Entity> target) {
  //ищет путь на карте от точки start
  //до точки, где находится существо нужного класса(напр. target == Grass.class)
  }
}
```

В классе поиска пути должен быть только один публичный метод - тот, что ищет путь.

- Антипаттерн "Стрела".

Не должно быть больше 2-3 уровней вложенности.  
Если больше, это антипаттерн "Стрела", такой код очень труден для понимания
```java
while (!queue.isEmpty()) {
  for (Coordinate neighbor : worldMap.getNeighbors(current, 1)) {
    if (entity.isPresent()) {
      if (entityClass.isInstance(entity.get())) {
        //наконечник стрелы
      }
    }
  }
}
```
"Стрела" значит, что метод делает несколько дел сразу и его нужно разделить на несколько вспомогательных.
```java
"Если вам нужно более трех уровней вложенности, вы все равно запутались, так что исправьте программу" - Линус Торвальдс
```

**6. Простые Entity: Rock, Tree, Grass**

- Здесь хватит конструктора по умолчанию
```java
public class Rock extends Entity {
  public Rock() {
    super();
  }
}

//ПРАВИЛЬНО:
public class Rock extends Entity {
}
```

**7. abstract class Creature extends Entity**

- Запутанная логика превращения себя в труп
```java
private final DeathHandler deathHandler;

public void takeDamage(int amount) {
  //...
  if (currentHp == 0) {
    deathHandler.handleDeath(this);
  }
}
```
Если в результате поедания существо превращается в труп, то превращать его в труп должен кто-то другой, а не существо самого себя.

Например, Волк должен превращать Зайца в труп при его убийстве.  

Сейчас превращение себя в труп нарушает SRP.  
Всё, что должна делать креатура - это отвечать на вопрос "мёртв, не?", а это у тебя уже есть:
```java
public boolean isDead() {
  return currentHp <= 0;
}
```
А как там потом будут глумиться над трупом, это уже не её забота.

- В ТЗ этот метод называется `makeMove(...)`. Не вижу, что ты улучшил, переименовав его
```java
public abstract void performAction(WorldMap worldMap)
```

+ 👍 Правильно
```java
//Я просто мечтал сделать карту мира ещё одним полем, и избавить себя от сложностей,
// но внутренне ощущал что так нельзя. Надеюсь я был прав, а не просто усложнил себе жизнь

public abstract void performAction(WorldMap worldMap);  <-- Карту мира принимает во входящие 👍
```

- Сложные правила пользования классом.

У этого класса куча публичных методов, поэтому клиенту непонятно, как пользоваться этим классом.  
У классов должно быть минимально необходимое количество ПУБЛИЧНЫХ методов для выполнения своей функции.

Если какие-то методы нужны только внутри самого класса, они должны быть `private`.  
Если какие-то методы нужны только для потомков, они должны быть `protected`.

Например:
```java
public abstract class Creature extends Entity {
  //...  
  public void useActionPoint() {...}
  public void heal(int amount) {...}
}

//ПРАВИЛЬНО:
public abstract class Creature extends Entity {
  //...  
  protected void useActionPoint() {...}
  protected void heal(int amount) {...}
}
```

Чекни все остальные методы и правильно выставь в них модификаторы доступа.

*Вайсфельд "Объектно-ориентированный подход", гл.5, "Минимальный открытый интерфейс"*

- Некромантия запрещена
```java
protected void heal(int amount) {
  if (amount < 0) {
    throw new IllegalArgumentException();
  }
  if (isDead()) {
    return;
  }
  currentHp = Math.min(maxHp, currentHp + amount);
}

//ПРАВИЛЬНО:
protected void heal(int amount) {
  if (isDead()) {
    // попытка некромантии - кинуть исключение
  }
  if (amount < 0) {
    throw new IllegalArgumentException();
  }
  currentHp = Math.min(maxHp, currentHp + amount);
}
```

- Стоит ли делать этот метод абстрактным - большой вопрос.

У всех потомков креатуры часть алгоритма совершения хода будет общим. Этот общий код можно держать на уровне креатуры
```java
public abstract void performAction(WorldMap worldMap);  

//ЛУЧШЕ:
private final Class<? extends Entity> food;

public void makeMove(WorldMap worldMap) {
  List<Coordinate> path = PathFinder.find(worldMap, getCoordinate(), food);
  //пройти по пути path, сколько хватит энергии
  //если дошел до еды - есть её: вызвать метод eat(...)
}

protected abstract void eat(...); // возможно, заяц и волк едят по-разному, значит этот метод должен быть у них переопределен 
```

**8. class Herbivore extends Creature**

Сложная логика убегания от хищника.  
Проследить эту логику мне не удалось, но если тебе нравится, то пусть будет.  

**Лично я сторонник того, чтобы этот проект не усложняли дополнительными фичами - это отвлекает от написания хорошей архитектуры в пользу приколюх.**

**9. Сложные правила поедания существ**

Превращения убитых существ в труп с дальнейшим их поеданием это конечно интересная идея.  
Но это повлекло усложнения кода, которые с точки зрения архитектуры сделаны не очень изящно: класс трупов, фабрика трупов, обработчик смерти.  

Эти усложнения, как мне кажется, здесь неоправданны. Да и поедание трупов это какая-то малоэстетичная концепция.  

Предлагаю другую концепцию: заяц считается трупом только тогда, когда он полностью съеден: `isDead()`.  
Здесь "труп" это не экземпляр другого класса, а состояние зайца.  

Как только заяц съеден, он убирается с карты - самим волком или специальным экшеном, тут на твой вкус.

Или не убирается с карты ещё хода 3 и рисуется на карте в виде 💀 - вообще збс.  
Или убирается с карты грифами-падальщиками 🐦‍⬛. Но это уже мои извращённые фантазии.

В противном случае поедаемый заяц считается раненым, просто с каждым укусом у него падает hp. Раненый заяц может убегать.  

**10. Action's, которых нет** 

По ТЗ, в этом проекте должны быть классы Action's. Но их здесь нет:
```java
Action - действие, совершаемое над миром. Например - сходить всеми существами. 
Это действие итерировало бы существ и вызывало каждому makeMove(). 
Каждое действие описывается отдельным классом и совершает операции над картой. 
Симуляция содержит 2 массива действий:

initActions - действия, совершаемые перед стартом симуляции. 
Пример - расставить объекты и существ на карте
turnActions - действия, совершаемые каждый ход. 
Примеры - передвижение существ, добавить травы или травоядных, если их осталось слишком мало
```

Идея состоит в том, что нужно создать семейство родственных классов, объединенных общим интерфейсом или абстрактным классом.  
Каждый из этих классов должен делать что-то свое с картой: один экшен должен заселять карту существами, другой делать ходы существами и т.д.  
Actions, изложенный в ТЗ, это вариант реализации паттерна Command.  

В каждом action-классе должен быть только один публичный метод (не публичных может быть сколько угодно).

То есть экшены должны быть родственны и одинаково использоваться через полиморфизм.  
Примерно так:
```java
public interface Action{
 void execute(Карта карта);
}

public class MoveAction implements {

  @Override
  void execute(Карта карта) {
    // делает на карте ход всеми существами Creature,
    // вызывая у них метод makeMove(...)
  }
}
```

Сейчас из-за отсутствия экшенов, их функционал рассован по другим классам, переусложняя их.  
Например, переусложняя класс `Simulation`.

**11. class WorldGenerator**

- Нарушение инкапсуляции.

Публичными должны только те методы, которые предназначены для использования клиентами.

- Нейминг.

Название не соответствует тому, что делает класс. Он не генерирует карту, он заполняет уже готовую карту.

Если нужен класс, который создаст карту и заселит на нее существ, то сделай простую фабрику карты:
```java
public class WorldMapFactory {
  //...

  public WorldMapFactory(int width, int height) {...}

  public WorldMap create() {...}
}
```

Но вообще, по ТЗ такой первоначальный спавнер уже предусмотрен в виде action-класса:
```java
initActions - действия, совершаемые перед стартом симуляции. 
Пример - расставить объекты и существ на карте
```

Так что сделай по ТЗ такой спавнер типа такого:
```java
public class InitialSpawnAction implements Action {
  //начальная расстановка существ на карте  
}
```

**12. class SimulationConfig**

- Нейминг.

По сути, это не конфиг.  
Потому что конфиг это некий контейнер с данными. 

Это ридер конфига
```java
public final class SimulationConfig {
  private static final Properties PROPERTIES = new Properties();  <-- Вот настоящий конфиг
  private static final String CONFIG_FILE_NAME = "simulation.properties";  
  //...

  public static int getInt(String key) {
    return Integer.parseInt(get(key));
  }

  public static double getDouble(String key) {
    return Double.parseDouble(get(key));
  }


  public static String get(String key) {  
    // Читает данные из Properties по ключу
  }
}

//ПРАВИЛЬНО:
public final class PropertiesReader {
  private static final Properties PROPERTIES = new Properties();  <-- Вот настоящий конфиг
  private static final String CONFIG_FILE_NAME = "simulation.properties";  
  //...

  public static String read(String key) {...}
}
```

- Нет смысла делать этот класс утилитой.

Можно бесплатно сделать его универсальным ридером пропертис:
```java
public final class SimulationConfig {
  private static final Properties PROPERTIES = new Properties();
  private static final String CONFIG_FILE_NAME = "simulation.properties";

  private SimulationConfig() {
  }

  public static String get(String key) {...}
}

//ЛУЧШЕ:
public class PropertiesReader {
  //...

  public PropertiesReader(String filepath) {...}

  public String get(String key) {...}
}
```

**13. Использование конфига в проекте**

Главная проблема, которую нужно решать при работе с конфигами - это пробела высокой связности между классами.  
Сейчас работа с конфигом/ридером сделана неправильно и в проекте высокая связность между классами - нарушение Low Coupling.  

Все эти классы зависят от общего конфига, UML:
```java
[SimulationConfig] <--+-- [CorpseFactory] <--- [DeathHandler] <--- [Creature]
                      |
                      +-- [SpawnEntityFactory] 
                      |           ↑
                      +-- [WorldGenerator] <--- [Simulation]
```

Классы не должны зависеть от общего конфига проекта.   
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

Если интересно, подробнее я писал [ТУТ](https://t.me/zhukovsd_it_chat/53243/324041).

Но моё мнение - не нужно всем этим заморачиваться.  
Просто убери конфиги из проекта, пусть будет простая архитектура, но красивая.  
Тебе и без этого много чего нужно будет переделывать.

**14. class Simulation**

- Списки actions.

Здесь должны быть списки с экшенами, которые должны одинаково использоваться через полиморфизм.  
Примерно так:
Примерно так:
```java
public class Simulation {
  private final List<Action> initActions;
  private final List<Action> turnActions;
  //...

  public Simulation(...) {
    //...
    this.initActions = List.of(new SpawnAction());
    this.turnActions = List.of(new UnoAction(), new DosAction(), new MoveAction());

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
Даже если будет только один init-экшен и один turn-экшен, все равно их нужно хранить группой - например, в листе.  
Это позволит при необходимости быстро добавить в эти группы новые экшены, которые так же будут использоваться через полиморфизм.

- Нарушение ТЗ, нет указанных для этого класса методов 
```java
Simulation #
Главный класс приложения, включает в себя:
...
nextTurn() - просимулировать и отрендерить один ход
startSimulation() - запустить бесконечный цикл симуляции и рендеринга
pauseSimulation() - приостановить бесконечный цикл симуляции и рендеринга
```

- Класс выполняет ту работу, которую по ТЗ должны выполнять Actions. Например, передвигает существ по карте:
```java
private void runRound(SimulationMode simulationMode) {
  int roundSize = queue.size();
  for (int i = 0; i < roundSize; i++) {
    //...
    creature.performAction(worldMap);
    //...
  }
}
```

**15. class ConsoleUI**

+ 👍 Класс для пользовательского ввода-вывода, это хорошо. 

- Попытка распечатать неизвестное существо - это баг. Его нужно выявить и устранить
```java
private String getEmoji(Entity entity){
  if(entity instanceof Predator){
    return " 🐺";
  }
  //...
  return " ❓";  <-- Нужно кинуть исключение
}
```

**16. Нет работы с потоками**

По ТЗ, во время работы симуляции должна быть возможность выполнять команды старт/стоп.  
Нужно это для практики работы с многопоточностью.

Сейчас в проекте нет многопоточности.

Многопоточность здесь должна выглядеть примерно так:

Работа симуляции без потоков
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

Работа симуляции С ПОТОКАМИ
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

## ВЫВОД

Доделать программу согласно ТЗ: сделать паузу/пуск во время работы программы.  
Это важно для отработки азов работы с многопоточностью.

Придерживайся ТЗ и читай его внимательно, на работе это будет очень важно.  
Если в ТЗ сказано, какие классы и методы нужно делать, то делай их.

Подробнее разберись с Action'ами, посмотри ролики на ютубе про паттерн "Command", чтобы получить о нем общее представление.

Делай только указанный в ТЗ функционал.  
Дополнительные усложнения, при недостаточном умении строить архитектуру программы, приносят больше вреда, чем пользы.  
Убери из программы конфиги, убегание от хищников, сложную систему поедания.

Не видно понимания принципов SOLID: есть тенденция писать божественные классы и делать высокую связанность классов. 

Посмотри ролики Немчинского про SOLID, по одному ролику на каждый принцип:
```
"SOLID принципы: SRP"
"SOLID принципы: OCP"
"SOLID принципы: LSP"
etc. 
```

n.180(391)  
#ревью #симуляция #config #properties 