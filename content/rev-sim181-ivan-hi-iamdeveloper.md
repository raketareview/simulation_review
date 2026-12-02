https://github.com/hi-iamdeveloper/Simulation  
[Иван]

Есть над чем поработать.  
Функционал не полностью соответствует ТЗ.

## НЕДОСТАТКИ РЕАЛИЗАЦИИ

1. Нет паузы/пуск во время работы. Хотя это требование есть в ТЗ.

2. Ок, текстовый рендерер. Но ху ис ху?  
G (grass) есть, а P (predator) - нет:  
![pic](https://github.com/raketareview/simulation_review/blob/master/content/resources/rev-sim181/img0.png) 

## ХОРОШО

+ 👍 С помощью использования потоков можно прекратить бесконечную симуляцию - остановить работу программы

## ЗАМЕЧАНИЯ

**1. Нейминг**

- Придерживайся единообразия
```java
public class Simulation {
  //...
  public void stop() {...}
  public void startSimulation() {...}
}
```
Единообразие: `stop()` и `start()`.  
Но вообще название этих методов класса `Simulation` указано в ТЗ - придерживайся его.

*Oracle Java code conventions, part."Naming conventions"*  
*Мартин, "Чистый код", гл.2*  
*Ютуб, Немчинский "Как называть переменные, методы и классы?"*

**2. Распределение классов по пакетам**

Сейчас в проекте 17 классов и ни одного пакета.  
Если в программе есть больше 4-5 классов, то классы нужно распределять по пакетам. 

**3. Нарушения конвенции кода**

- Скобочки.

В любой ситуации выделяй тело блока скобочками, даже если тело состоит из одной строки  
```java
private boolean canEnter(Position neighbor, PathSearch search, Set<Position> visited) {
  if (visited.contains(neighbor)) return false;
  if (!search.map().isInBounds(neighbor)) return false;
  //...
}
```
Исключение - метод `equals()`.  
Там стандартом Intellij IDEA де-факто разрешается после `if` не выделять блоки скобочками. 

**4. record Position(int x, int y)**

+ 👍 Нет ничего лишнего, это хорошо. Record для координаты - идеально.

+ 👍 В этом рекорде есть метод, который рассчитывает дистанцию. Почему бы и нет
```java
public record Position(int x, int y) {
  public int distanceTo(Position other) {
    return Math.abs(x - other.x()) + Math.abs(y - other.y());
  }
}
```

**5. class SimulationMap**

- Координата, находящаяся за пределами карты, не должна считаться ни свободной, ни занятой: её просто не существует в карте
```java
static void main(String[] args) {
  SimulationMap simulationMap = new SimulationMap(10, 10);
  Position position = new Position(+100500, +100500);
  System.out.printf("Cell %s is empty = %B ", position, simulationMap.isCellEmpty(position));
}

//РЕЗУЛЬТАТ:
Cell Position[x=100500, y=100500] is empty = TRUE 
```

- При всех операциях с участием координаты (добавить, выдать, удалить и т.д.) нужно проверять координату на корректность
```java
public void placeEntity(Entity entity, Position position) {
  entities.put(position, entity);
}
```
Ближайшая аналогия: стандартные хранилища типа List и массива.  
При попытке обратиться к их элементам по несуществующему индексу, бросается исключение.

+ 👍 Геттеры не возвращают null, они возвращают Optional, это хорошо
```java
public Optional<Entity> getEntity(Position position) {...}

public Optional<Position> getPosition(Entity entity) {...}
```

+ 👍 Хорошо, что возвращается копия коллекции из мапы, а не оригинал.  
Тем самым соблюдается инкапсуляция и защищается внутреннее устройство класса
```java
public Collection<Entity> getAllEntities() {
  return Collections.unmodifiableCollection(entities.values());
}
```

- Нарушение OCP. 

Карта должна работать со всеми хранимыми существами одинаково.  
И не должна работать как-то по-особому с конкретными классами-наследниками Entity
```java
public List<Creature> getCreatures()
```
Если карта будет знать по именам наследников Entity и иметь для них персональные методы, то класс будет открыт для изменений.  
Например, при добавлении в проект класса Птица, понадобится изменить класс Карта и добавить в него метод `getBirds()`.

Либо отдавай клиенту всех существ через `getAllEntities()`, а дальше пусть он сам среди них ищет креатур.  
Либо напиши универсальный метод, который будет принимать дженерик нужного класса и по этому дженерику возвращать список существ нужного класса.

- Метод совершения хода в карте - это нарушение SRP
```java
public void moveEntity(Entity entity, Position to) {
  //Содержит часть общеигровой логики совершения хода: 17 строк кода
}
```
Должна ли карта учитывать правила логистики существ? Если да, то как?

Например, имеет ли право заяц телепортироваться на координату, которая уже занята?  
Может ли телепортироваться камень?  
Может ли телепортироваться пустое место на голову волка?

Метод частично отвечает на эти вопросы: он содержит часть правил выполнения хода существами.  
Тем самым единые правила выполнения хода существами разделяются на несколько классов: в этом и в потомках `Creature`.   
Все правила совершения хода должны находиться в одном месте.

Правила совершения хода существами - это дополнительная причина для изменения этого класса.  
Поэтому карта вообще не должна иметь в себе этого метода.

+ 👍 В целом класс ок. Замечания к нему - незначительные.

**5. class BfsPathFinder**

+ 👍 Поиск получает в себя аргументы для поиска в виде объекта-аргумента. Почему бы и нет
```java
public class BfsPathFinder {
  public List<Position> findPath(PathSearch search) <--- PathSearch - это объект-аргумент
}
```

Лично я не вижу здесь особой необходимости для объекта-аргумента.  
Просто группа входящих аргументов тоже смотрится норм:
```java
public List<Position> findPath(SimulationMap map, Position start, Position target) {...}
```
Но если тебе нравится, то пусть будет.

*"ЧК", гл.3, "Объекты как аргументы"*

- Поиск по алгоритму BFS первой вершины, которая соответствует заданным условиям.  

Сейчас поиск ищет путь от координаты старта до координаты цели
```java
List<Position> findPath(PathSearch search) {...}

record PathSearch(Position start, Position target, SimulationMap map) {...}
```

Идея поиска в ширину(BFS) состоит в том, что начиная с точки старта алгоритм перебирает все вершины(координаты) и находит вершину, которая соответствует заданным условиям.

ЛИБО в качестве заданного условия может быть конкретная координата.  
Например, координата заранее найденной цели - сейчас у тебя сделано именно так.

ЛИБО в качестве заданного условия может быть нахождение в вершине существа нужного типа.

В "Симуляции" использовать BFS для поиска пути между координатой старта и координатой финиша - это избыточно и неоптимально
```java
record PathSearch(
    Position start,  <--- Координата старта
    Position target,  <--- Координата финиша 
    SimulationMap map) {...}
```
В этом случае приходится предварительно искать на карте все цели, выбирать ближайшую, а затем передавать её координату в поиск пути.
При этом может возникнуть ситуация, когда к ближайшей цели не удастся проложить путь, потому что она окружена препятствиями. 

**В "Симуляции" лучше искать путь между точкой старта и точкой, где сидит еда.**

То есть, при обходе координат нужно проверять существ, которые находятся на этой координате. 
Если существо на координате соответствует критерию еды - значит мы нашли цель и выполнили поиск. 
Такой алгоритм здесь будет проще, а работать он будет быстрее. 

Пример такого поиска: поиск продавца манго в книге "Грокаем алгоритмы", гл.6.

- Никогда не возвращай null
```java
private Map<Position, Position> findPathMap(PathSearch search) {
  //...
  return null;
}
```
Возврат null повышает риск возникновения NullPointerException в программе.

*Мартин, "Чистый код", гл.7.7-8*  
*Ютуб, Немчинский "Почему нельзя возвращать NULL?"*  

**6. abstract class Entity**

- Не вижу причин делать этот конструктор protected 
```java
public abstract class Entity {
  protected Entity(char symbol) {...}
  //...
}
```

Сейчас нельзя создать потомков этого класса в других пакетах.  
Ок, но какую проблему это решает?

Допустим, я хочу сделать тестовый `main` и в нем сделать тестовый класс-наследник `Entity`.  
Не знаю, зачем. Например проверить, как будет работать симуляция с неизвестным существом:
```java
static void main(String[] args) {
  SimulationMap simulationMap = new SimulationMap(10, 10);
  Entity fakeEntity = new Entity('F') {};
  simulationMap.placeEntity(fakeEntity, new Position(1, 1));
  //...
}
```
Но сейчас я не смогу это сделать, если тестовый `main` не будет в одном пакете с `Entity`.

- Нарушение SRP, зависимость модели от представления - существо хранит спрайт с собственным изображением
```java
public abstract class Entity {
  private final char symbol;
    //...
}
```
Модель (а это модель) не должна зависеть от представления и знать, как ее будут показывать юзеру.  
Потому что в разных средах (консоль, Swing, Android) одна и та же модель может быть показана разными способами - пиксельной картинкой, анимацией etc.  
Спрайты всех существ должны храниться в классе, который распечатывает карту.

**7. abstract class Creature extends Entity**

- Слишком пусто в классе
```java
public abstract class Creature extends Entity {

  private final Random random = new Random();  <--- Это поле вообще не используется

  protected Creature(char symbol) {
    super(symbol);
  }

  public abstract void makeMove(SimulationMap map);
}
```

На уровне `Creature` должны находиться все общие поля и методы, которые есть у потомков.  
Например, все его потомки хранят в себе `BfsPathFinder`.  
Значит, это общее поле для всех потомков и оно должно находиться на уровне `Creature`. 

Если у потомков будет *частично* общий код совершения хода (а он будет), то этот код тоже нужно вынести на уровень `Creature`.  
Иначе в потомках происходит дублирование кода:
```java
public class Herbivore extends Creature {

  @Override
  public void makeMove(SimulationMap map) {
    Optional<Position> myPosOpt = map.getPosition(this);
    if (myPosOpt.isEmpty()) {
      return;
    }
    Position myPos = myPosOpt.get();
    //...
  }
}

public class Predator extends Creature {

  @Override
  public void makeMove(SimulationMap map) {
    Optional<Position> myPosOpt = map.getPosition(this);
    if (myPosOpt.isEmpty()) {
      return;
    }
    Position myPos = myPosOpt.get();
    //...
  }
}
```

**8. class Herbivore/Predator extends Creature**

- Нарушение DRY. 

Прямое и опосредованное дублирование кода у наследников `Creature`.  
Чеклист ТЗ
```
Проблемы и ошибки в коде:
Дублирование кода между классами Herbivore и Predator
```
Общий код потомков выноси в предка.

Например, эти методы отличаются только типом существа, которое ищут:
```java
// Herbivore.java
private List<Position> findGrassPositions(SimulationMap map) {  
  List<Position> result = new ArrayList<>();
  for (Entity entity : map.getAllEntities()) {
    if (entity instanceof Grass) {  <------- Grass
      map.getPosition(entity).ifPresent(result::add);
    }
  }
  return result;
}

// Predator.java
private List<Position> findPreyPositions(SimulationMap map) {  
  List<Position> result = new ArrayList<>();
  for (Entity entity : map.getAllEntities()) {
    if (entity instanceof Herbivore) {  <------- Herbivore
      map.getPosition(entity).ifPresent(result::add);
    }
  }
  return result;
} 
```
Это - опосредованное дублирование кода.  
Вместо двух разных методов нужно сделать один, который будет принимать тип искомого существа во входящие аргументы.

**9. interface Action**

👍 Идеально
```java
public interface Action {
  void execute(SimulationMap map);
}
```

**10. class MoveCreaturesAction implements Action**

- Дублирование кода.

Идея понятна: сначала ходят все волки, а потом - все зайцы
```java
public void execute(SimulationMap map) {
  //...    
  for (Creature creature : creatures) {
    if (creature instanceof Predator) {
      creature.makeMove(map);
    }
  }

  for (Creature creature : creatures) {
    if (creature instanceof Herbivore) {
      creature.makeMove(map);
    }
  }
}
```
Но общий код нужно выносить во вспомогательные методы.

+ 👍 В остальном норм. 

**11. class GrowGrassAction implements Action**

+ 👍 Норм. 

**12. class Renderer**

- Отделяй модель от её представления.

Спрайты существ нужно хранить в этом классе, а не брать их из самих существ. 

**13. class Simulation**

- Симуляция должна принимать в себя экземпляр карты, а не создавать её самостоятельно
```java
public Simulation(int width, int height)  <--- Принимает размеры карты, а потом создаёт её внутри себя
```

- Кроме `turnActions` должны быть еще `initActions` 
```java
private final List<Action> turnActions;
```

ТЗ:
```java
initActions - действия, совершаемые перед стартом симуляции. Пример - расставить объекты и существ на карте
```

- Нарушение инкапсуляции.

Класс отдаёт свои внутренности наружу
```java
public SimulationMap getMap() {
  return map;
}
```

Для чего?  
Чтобы клиент заполнил эту карту существами:
```java
Simulation simulation = new Simulation(20, 10);
SimulationMap map = simulation.getMap();
```
Таким образом, здесь класс симуляции используется *почти* как фабрика карты.  
Но если тебе нужна фабрика карты, то создай класс Фабрика карты. 

Тогда внутри этой фабрики ты сможешь не только сделать карту с заданными размерами.  
Но также заселить её существами в нужном количестве - то, что сейчас происходит в классе `Main`.

Да, можно сделать фабрику. Но по ТЗ начальное заполнение карты существами должно происходить в экшенах:
```java
initActions - действия, совершаемые перед стартом симуляции. Пример - расставить объекты и существ на карте
```

+ 👍 В целом класс норм. 

**14. class InputListener**

- Нейминг.

"Listener" (Слушатель) - это название стандартного паттерна.  
Этот класс не имеет отношения к паттерну Слушатель, а поэтому не должен так называться.

- Управление.

Этот класс позволяет прекратить работу программы с помощью ввода команды "q".  
Но юзер об этом не знает - на экране об этом не написано.

- Назначение класса.

Этот класс использует потоки.  
Но использует их непредусмотренным ТЗ способом: просто прекращает работу программы.  

По ТЗ мы должны иметь возможность ВО ВРЕМЯ РАБОТЫ симуляции вводить команды и выполнять такие действия:  
🔹 Запустить бесконечную симуляцию  
🔹 Пауза  
🔹 Сделать один ход  

**15. class Main**

Содержит точку входа main.

+ 👍 Только создает и запускает Симуляцию и поток прекращения работы программы, это хорошо.

*Мартин, "ЧК", гл.11, "Отделение конструирования системы от ее использования"*

- Начальное заполнение карты существами.

Ставить существ на фиксированные позиции - слишком просто
```java
map.placeEntity(new Rock(), new Position(3, 3));
map.placeEntity(new Rock(), new Position(12, 2));
```

Сделай фабрику карты или экшен начальной расстановки существ.  
И с их помощью помещай существ в карту на случайные координаты. 

- Использование потоков.

Переделай использование потоков в карте таким образом, чтобы во время работы симуляции можно было выполнять предусмотренные ТЗ команды:  
Прервать бесконечную симуляцию и поставить программу на паузу.  
А после - снова запустить бесконечную симуляцию или выполнить один ход.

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

По запуску второго симуляция должна работать так, как сейчас, - с возможностью делать паузу/пуск.  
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

## ВЫВОД

Пока получается вполне неплохо.  
Учитывая твой бэкграунд, идешь хорошо.

Доделай функционал программы по ТЗ.  
В том числе переделай работу потоков и сделай класс `Tree`.

Традиционно советую посмотреть ролики про SOLID, по одному ролику на каждый принцип
```
Немчинский, ютуб:
"SOLID принципы: SRP"
"SOLID принципы: OCP"
"SOLID принципы: LSP"
etc.
```

n.181(392)  
#ревью #симуляция 