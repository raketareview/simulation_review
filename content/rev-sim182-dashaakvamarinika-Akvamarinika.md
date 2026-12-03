https://github.com/Akvamarinika/simulation  
[Dasha Akvamarinika]

В целом ок.  
Архитектура MVC.

## НЕДОСТАТКИ РЕАЛИЗАЦИИ

1. Кракозябры  
![pic](https://github.com/raketareview/simulation_review/blob/master/content/resources/rev-sim182/img0.png) 

Если немного исправить `build.gradle`, то норм  
![pic](https://github.com/raketareview/simulation_review/blob/master/content/resources/rev-sim182/img1.png) 

## ХОРОШО

+ 👍 Есть пауза/пуск во время работы
+ 👍 Спрайты существ не хранятся в самих существах
+ 👍 Координаты существ не хранятся в самих существах (мне так больше нравится)
+ 👍 Несколько алгоритмов поиска: BFS, A*
+ 👍 Точки расширения благодаря использованию интерфейсов: рендерер, мультиязычность и т.д.
+ 🚀 MVC

## ЗАМЕЧАНИЯ

**1. Нейминг**

- Избыточный контекст. 

Мы и так понимаем, что метод поиска в интерфейсе поиска пути ищет именно путь, а не что-то иное
```java
public interface PathFinder {
  List<Coordinate> findPath(...); 
}

//ПРАВИЛЬНО:
public interface PathFinder {
  List<Coordinate> find(...); 
}
```

+ 👍 Аббревиатуры написаны по общим правилам (`BfsPathFinder` а не `BFSPathFinder`) - это хорошо
```java
class BfsPathFinder
```

- Без особой необходимости не сокращай названия.  
К тому же здесь это лучше с точки зрения единообразия: `value` и `maxValue` 
```java
int requireInRange(int value, int minVal, int maxVal, String fieldName) 

//ПРАВИЛЬНО:
int requireInRange(int value, int minValue, int maxValue, String fieldName) 
```

- Не используй в названиях методов слово "try".

"try" это зарезервированное слово, оставь его для try-catch
```java
public abstract InteractionStatus tryInteractWith(Entity entity);
```

Метод не должен "пытаться", он должен делать.
Если метод по какой-то причине не может выполнить свой контракт, он должен кинуть исключение.

+ 👍 Префикс "require" тут корректен - в Core библиотеках require-методы работают по такому же принципу
```java
private static int requireInRange(int value, int minVal, int maxVal, String fieldName) {
  if (value < minVal || value > maxVal) {
    throw new IllegalArgumentException(...);
  }
  return value;
}
```

- Константы - всегда static final:
```java
private final int MIN_SATIETY_DECREASE = 2;

//ПРАВИЛЬНО:
private static final int MIN_SATIETY_DECREASE = 2;
```

- Соблюдай естественный порядок слов в английском.  
В Java принято ставить уточнение/контекст впереди главного существительного
```java
class RendererConsole

//ПРАВИЛЬНО:
class ConsoleRenderer
```

*Oracle Java code conventions, part."Naming conventions"*  
*Мартин, "Чистый код", гл.2*  
*Ютуб, Немчинский "Как называть переменные, методы и классы?"*

**2. Форматирование**

- Вертикальное форматирование.

Если аргументов мало, то не нужно их переносить на новые строки
```java
public record Coordinate(
        int x,
        int y
) {}

//ПРАВИЛЬНО:
public record Coordinate(int x, int y) {
}
```

- Здесь достаточно конкатенации
```java
throw new IllegalArgumentException(String.format("Coordinate is out of field bounds: %s", coordinate));

//ПРАВИЛЬНО:
throw new IllegalArgumentException("Coordinate is out of field bounds: " + coordinate);
```

**3. record Coordinate**

+ 👍 Нет ничего лишнего, это хорошо. Record для координаты - идеально
```java
public record Coordinate(int x, int y) {
}
```

**4. class Field**

- Нарушение SRP, методы чужих ответственностей. 

Карта должна только хранить существ и обеспечить базовые операции с ними:  
Вставить, вернуть существо по координате, вернуть координату по существу, удалить существо, вернуть список всех хранимых существ.  
И методы, которые напрямую не управляют размещением существ, но необходимы для этого функционала:  
Сказать ширину/высоту карты и т.д.

Если какой-то метод не нужен для обеспечения хранения существ в карте, 
значит он не принадлежит к ответственности карты, а принадлежит к чужой ответственности.  

Здесь методы чужих ответственностей:  
🔸 Посчитать количество существ определенного вида  
🔸 Вернуть список координат существ определенного типа  
🔸 Проверить доступность координаты: `isCellAvailable(...)`  

Наверное, для проекта в целом полезно иметь метод, который определяет доступность координаты (для заселения на неё существ).  
Но этот процесс не имеет никакого отношения к единой ответственности карты - хранению существ в себе.  
Для организации хранения/удаления/выдачи существ, карте не нужно знать правила игровой логики по заселению существ.

Для того, чтобы клиент в себе хранил собственные правила игровой логики по заселению существ, твоя карта уже имеет все необходимые методы:
```java
public int getHeight() {...}
public int getWidth() {...}
boolean isCellEmpty(Coordinate coordinate) {...}
Optional<Entity> getEntity(Coordinate coordinate) {...}
```

Определять доступность координаты для заселения должен тот класс, чья единая ответственность состоит в заселении карты существами.  
Здесь это класс `EntitySpawn`.

Методы чужих ответственностей должны находиться в тех классах, в интересах которых они работают.  
Если один и тот же метод используют разные классы, то метод нужно вынести в отдельный класс, например, "FieldUtils".

Посчитать количество существ и т.д. вероятно стоит вынести в утилитный класс.

+ 👍 Хороший метод, можно оставить в этом классе
```java
public <T extends Entity> List<T> getEntitiesBy(Class<T> clazz) {...}
```

Используя этот метод, а также `getCoordinate(Entity entity)`, клиенты могут организовать в себе любую нужную им прикладную логику:  
Подсчёт количества существ определенного типа, составления списка координат существ определенного типа и т.д. - эти методы я бы вынес в утилиту карты.

+ 👻 По поводу этого метода - дискуссионно
```java
public int countEntities()
```
С одной стороны, у карты достаточно вспомогательных методов, с помощью которых клиент может определить общее количество существ на карте.  
С другой стороны, держать в карте метод, который определяет заполненность карты - вроде бы тоже норм.

Я бы его вынес в утилиту. Но если тебе этот метод нравится в карте, то оставляй.

- Какой-то сложный для использования метод - нужно одновременно знать и существо и его координату
```java
public void remove(Coordinate coordinate, Entity entity) {...}
```

Если нужно из карты удалить существо - удаляй существо.  
Если нужно удалять существо по координате - удаляй его по координате
```java
public void remove(Entity entity) {...}
public void remove(Coordinate coordinate) {...}
```

Ближайшая аналогия: `List.remove(Object o)` и `List.remove(int index)`.

+ 👍 Геттеры не возвращают null, они возвращают Optional, это хорошо
```java
Optional<Entity> getEntity(Coordinate coordinate) {...}

Optional<Coordinate> getCoordinate(Entity entity) {...}
```

+ 👍 При всех операциях с координатой она проверяется на корректность. Это хорошо
```java
public void set(Coordinate coordinate, Entity entity) {
  Objects.requireNonNull(entity, "Entity must not be null");
  validateBounds(coordinate);  <--- Если координата не находится в пределах карты - кинет исключение
  entities.put(coordinate, entity);
}
```

+ 👍 В целом класс хороший.  

**5. final class FieldUtils**

+ 👍 Это утилитный класс и он соответствует требованиям утилитных классов.

Невозможно унаследоваться от этого класса или сделать его экземпляр, это хорошо.  
*Блох, "Java. Эффективное программирование", изд.3, гл.2.4*

+ 👍 Сюда вынесен метод расчета площади карты, это хорошо.

Этот метод используют разные классы.  
Но для самой карты этот метод не является чем-то необходимым для выполнения её своей единой ответственности - поэтому он здесь.

- Сейчас сюда стоит вынести часть других методов из карты.  
Даже если эти методы будут использовать не разные клиенты, а только один.

Критерий по которому нужно сюда выносить методы:  
Метод напрямую касается карты и операций с ней (подсчёт количества существ нужного типа, расчёт диаметра вписанной окружности etc.), 
но самой карте этот метод не нужен для выполнения ею своей единой ответственностью - хранению существ в себе.

**6. interface PathFinder**

+ 👍 Интерфейс поиска пути - это хорошо. 

Это позволяет делать разные реализации поиска: BFS, A* и т.д.
```java
@FunctionalInterface
public interface PathFinder {
  List<Coordinate> findPath(Field field, Coordinate startCoordinate, Creature creature);
}
```

+ 👍 Внимание к деталям - это збс
```java
@FunctionalInterface
```

- Из сигнатуры мне неясно, как пользоваться поиском
```java
List<Coordinate> findPath(Field field, Coordinate startCoordinate, Creature creature);
```
Поиск должен искать путь от точки старта `startCoordinate` до конкретного существа `creature`? А как же поиск морковки?

Или предполагается, что поиск пути будет опрашивать креатур на предмет того, что им надо найти?  
Если так, то это нарушение SRP - все необходимые для поиска пути данные, класс должен принимать в себя, а не определять их самостоятельно.

**7. В проекте есть два алгоритма поиска: FBS и A⭐**

+ 👍 Отличная практика полиморфизма. 

**8. abstract class AbstractPathFinder**

+ 👍 Общий предок для всех алгоритмов поиска, это хорошо.

Содержит общие методы, которые нужны всем потомкам.  

**9. class BfsPathFinder extends AbstractPathFinder implements PathFinder**

Реализация алгоритма поиска BFS.

- Нарушение SRP.

Поиск должен просто искать путь от точки старта до точки, соответствующей заданным условиям.  
Эти условия класс должен принимать в себя и НЕ ДОЛЖЕН определять эти условия самостоятельно, например путем опроса `Creature` 
```java
public List<Coordinate> findPath(Field field, Coordinate startCoordinate, Creature creature) {
  Class<? extends Entity> target = creature.getTargetClass();  <--- Поиск самостоятельно спрашивает у существ, что нужно для них найти
  //...
}
```

Все необходимые данные для поиска метод должен принимать во входящие аргументы. Примерно вот так:
```java
public List<Coordinates> find(Field field, Coordinate start, Class<? extends Entity> target) {
  //ищет путь на карте field от точки start
  //до точки, где находится существо нужного класса(напр. target == Grass.class)
}
```

**10. class AstarPathFinder extends AbstractPathFinder implements PathFinder**

Реализация алгоритма поиска A*.

- Те же замечания, что и для BFS.

**11. abstract class Entity и его простые наследники Tree/Rock/Grass**

+ 👍 Простые неходячие наследники без состояния и поведения - идеально
```java
public abstract class Entity {
}

public class Grass extends Entity {
}
```

**12. abstract class Creature extends Entity**

- Сложные правила пользования классом - много публичных методов, назначение которых для клиента не всегда очевидно.

С точки зрения клиента я могу понять, зачем нужен этот метод - вызываю его и креатура гуляет по своим делам:
```java
public void makeMove(Field field, Coordinate current, Coordinate destination) 
```

Такой метод тоже понятен - мёртвый негр не может играть в баскетбол, поэтому перед приглашением на игру нужно его спросить, не умер ли
```java
public boolean isDead()
```

Но зачем мне, как клиенту, нужен этот метод, я понять не могу:
```java
public abstract boolean canWalkOn(Entity entity)
```

Мне нет разницы, может креатура ходить или нет - я вызвал `makeMove(...)`, а дальше существо без моего участия должно разобраться, как ему двигаться. 

Возможно (я предполагаю из названия, дальнейший код ещё не смотрел), этот метод нужен какому-то клиенту чтобы узнать, что существо не может ходить.  
Например, если существо не видит еды на карте или зажато препятствиями.  
Если так, то определять это должно не само существо, а другой класс. 
Чья единая ответственность должна состоять в определении обездвиженных существ (или наоборот, двигающихся) и реагированием на это их состояние.

*Вайсфельд "Объектно-ориентированный подход", гл.5, "Минимальный открытый интерфейс"*

- Зачем сбрасывать счётчик шагов - тоже неясно
```java
public void resetCurrentStepCount()
```

Ладно бы ещё знать общий пробег существа.  
Но клиентом сбрасывать существу его пробег - что бы что?  
Клиент должен вникать в правила, при каких обстоятельствах существо предполагает внешнее обнуление своего пробега.

Возможно, пробег как-то влияет на голод существа.  
Типа, если существо долго бегает, но не ест еду, то существо умирает.  
Тогда это подробность внутренней архитектуры существа и существо не должно давать клиенту возможность управлять этой внутренней архитектурой - метод сброса пробега не должен быть публичным.

Возможно, пробег нужно считать и сбрасывать в интересах какого-то клиента, чтобы он принимал на основании этого какие-то действия.  
Тогда считать пробег каждого существа и сбрасывать его должен внутри себя сам клиент, а существо не должно хранить свой пробег.

Аналогия: на заводе работают токари.  
Учёт количества их продукции и реакция на это (премия или выговор) - ответственность не самих рабочих, а мастера.

- Для совершения хода существо должно получать только карту. Остальное оно должно делать само
```java
public void makeMove(Field field, Coordinate current, Coordinate destination) {...}

//ПРАВИЛЬНО НАПРИМЕР ТАК:
private final pathFinder;
private final Class<? extends Entity> food;

public void makeMove(Field field) {
  Coordinates current = field.getCoordinates(this);
  List<Coordinates> path = pathFinder(field, current, food);
  // Пройти по пути path и съесть еду
}
```

- Ок, идея ясна - креатура не имеет своей воли. Её, как куклу, переставляет сам клиент:
```java
public void makeMove(Field field, Coordinate current, Coordinate destination) {
  field.remove(current, this);
  field.set(destination, this);
}
```

Но тогда зачем здесь вообще нужен такой метод?  
Клиент сам внутри себя может убрать существо со старой координаты и поставить его на новую, которую для него наметил.

Думаю, ты оставила здесь метод `makeMove()` для соблюдения ТЗ.  
Но в ТЗ имелось ввиду нечто другое - при вызове `makeMove()`, существо должно само выполнить своё передвижение по карте. 

Аналогия: пнуть кота под хвост чтобы он сам побежал vs самому вместо кота вручную переставлять его лапы.

- Сложная логика интеракшн-статусов проистекает из предыдущего замечания
```java
public abstract InteractionStatus tryInteractWith(Entity entity);
```

**13. interface Action**

В принципе норм
```java
@FunctionalInterface
public interface Action {
  void execute();
}
```

Но у тебя все реализации содержат в себе общие поля:
```java
class RespawnGrassAction implements Action {
  private final Field field; 
  //...
}

public class CreatureMovementAction implements Action {
  private final Field field;
  //...
}
```

Следовательно, если ты хочешь в каждом экшене хранить экземпляр карты, то базовый `Action` должен быть не интерфейсом, а абстрактным классом.

Например так:
```java
public abstract class Action {
  private final Field field; 
  //...
  public abstract void execute();
}
```
Это избавит потомков от необходимости параллельно хранить одинаковые поля.

Если же базу делать интерфейсом, тогда нужно так:
```java
@FunctionalInterface
public interface Action {
  void execute(Field field);
}
```

**14. class CreatureMovementAction implements Action**

- Экшен совершения хода существами должен просто обойти всю карту, найти каждую креатуру и дать ей пинка, чтобы она побежала.

Как при этом будет бежать креатура и что при этом делать, не должно волновать этот экшен. 
Выглядеть это должно примерно так:
```java
class MoveAction реализует Action {

  @Override
  public void execute(Карта карта) {
    List<Creature> creatures = ...
    for(Creature creature : creatures) {
      creature.makeMove(карта);  //даёт пинка котам под хвост, чтобы они побежали
    }
  }
}
```

Сейчас этот экшен содержит алгоритм движения существа и управляет существом вместо него самого.

**15. class RemoveDeadCreaturesAction implements Action**

Очищает карту от костей.

- Чёта сложно
```java
for (Creature creature : creatures) {
  if (creature.isDead()) {
    Optional<Coordinate> optionalCoordinate = field.getCoordinate(creature);
       optionalCoordinate
       .ifPresent(coordinate -> field.remove(coordinate, creature));
  }
}

//ПРАВИЛЬНО:
for (Creature creature : creatures) {
  if (creature.isDead()) {
    field.remove(creature);
  }
}
```

**16. class ResetTurnAction implements Action**

Причина существования этого класса - запутанная архитектура управления существами. 

**17. Экшены спавна/респавна**

+ 👍 В целом ок. 

**18. class Simulation**

+ 👍 Норм.

Этот класс не соответствует ТЗ потому что там `Simulation` по своему функционалу описан как контроллер, а здесь он - модель.  
Здесь симуляция-модель выполняет ту логику, которая не зависит от представления.

### Пакет factory

Фабрики - это тоже модели.  
Не вижу причин, почему пакет `factory` находится вне пакета `model`, а пакет `pathfinding` - внутри моделей.

**19. class EntityFactory**

+ 👍 Фабрика существ - почему бы и нет.

### Пакет view

**20. interface Renderer**

+ 👍 Интерфейс рендерера это хорошо.

Это позволяет делать реализации для пользовательского вывода в разных средах: консоли, аркадном автомате с лампочками etc. 

- Нейминг.

Не вижу оснований, почему одинаковые действия распечатки информации на экран называются по-разному:  
```java
public interface Renderer {
  void render(Field field, int moveCounter);
  void displayWelcomeMessage();
  //...
}
```
Придерживайся единообразия: 
```java
//ИЛИ ТАК:
public interface Renderer {
  void renderField(Field field, int moveCounter);
  void renderWelcomeMessage();
  //...
}

//ИЛИ ТАК:
public interface Printer {
  void printField(Field field, int moveCounter);
  void printWelcomeMessage();
  //...
}
```

**21. class RendererConsole implements Renderer**

Консольная реализация рендерера.

+ 👍 Спрайты существ хранятся здесь, а не берутся из самих существ, это хорошо.

- Нет необходимости в рендерере применять `AtomicBoolean`.  
А если его приходится держать в рендерере - значит рендерер используется как-то неправильно
```java
private final AtomicBoolean showCreaturesInfo = new AtomicBoolean(true);
```

Устройство рендерера не должно зависеть от того, используют его в однопоточной или многопоточной программе. 

- Нарушение правила одной операции
```java
public void render(Field field, int moveCounter)
```
Печатать карту симуляции должен один метод.  
А печатать сопутствующую информацию, в том числе номер хода - другой. 

**22. class InputConsole + enum Command**

- Название путает на ровном месте.

Если в проекте есть интерфейс `Action` то этим именем нельзя называть поля, которые относятся к другому типу данных
```java
private final Consumer<SimulationController> action;
```

- Неправильное использование enum.

В данном случае перечисление используется не просто для представления фиксированного набора констант, а фактически выступает в роли исполнителя команд
```java
public void execute(SimulationController controller) {
  action.accept(controller);
}
```

Енамы нужно использовать как "константы на стероидах", в них не должно быть сложной логики.  
[Документация](https://docs.oracle.com/javase/8/docs/technotes/guides/language/enums.html) на enum сообщает:
```java
Итак, когда следует использовать перечисления (enums)? Всякий раз, когда вам нужен фиксированный набор констант.
```

- Неправильное направление зависимости между слоями.

Класс из слоя представления (view) зависит от класса из слоя контроллеров (controller)
```java
public interface UserInput { <-- Это класс из пакета представлений (view)
  Optional<Command> readCommand();  <-- Возвращает класс из пакета контроллеров
}
```
Представление не должно зависеть от контроллера.  
Его задача - получать пользовательский ввод и предоставлять его в виде данных. Например, в виде модели.

Контроллер должен зависеть от представления, а не наоборот.

- Сейчас система получения/выполнения команд сильно смешивает слои. 

Я бы этот клубок распутал примерно так:
```java
public enum Command {  
  START, PAUSE, ....;  
}

public interface CommandInput {
  Command read();
}

public class ConsoleCommandInput implements {
  private final Scanner scanner = new Scanner(System.in);
  //...

  public ConsoleCommandInput(String title, String fail, String keyStart, String keyPause, ...) {...}

  public Command read() {
    while(true) {
      sout(title);
      String line = scanner.nextLine();
      // если line соответствует key - вернуть соответствующую команду
      // иначе - напечатать fail и начать цикл заново
    }
  }
}
```

И использование в контроллере примерно так:
```java
private final CommandInput commandInput = new ConsoleCommandInput(
  "Введите команду ....", // тут, понятно, можно юзать геттеры из мультиязыковых месседж-классов
  "Ошибка",
  "s", 
  "p", ...  
);

//...
Command command = commandInput.read();
executeCommand(command);

//...
private executeCommand(Command command) {...}
```

Может это и выглядит проще, но зато понятнее и предсказуемее.

**23. interface Message**

+ 👍 Норм тема. Этот интерфейс - точка расширения для мультиязыковых интерфейсов.

**24. class RusMessage implements Message**

- Нарушение DRY, магические буквы.

Названия этих команд ("p", "n" ...) должны быть синхронизированы с использованием этих команд в енаме `Command`
```java
private static final String AVAILABLE_COMMANDS = """
    Доступные команды:
      [p] — пауза / продолжить
      [n] — шаг (на паузе)
      [i] — показать / скрыть инфо о существах
      [q] — выход
    """;
```

### Пакет controller

**25. interface SimulationController**

- Нарушение ТЗ, нет методов, указанных для этого класса 
```java
Simulation #
Главный класс приложения, включает в себя:
...
nextTurn() - просимулировать и отрендерить один ход
startSimulation() - запустить бесконечный цикл симуляции и рендеринга
pauseSimulation() - приостановить бесконечный цикл симуляции и рендеринга
```

Вместо этого есть такие методы:
```java
public interface SimulationController {
  void togglePause();

  void requestStep();

  void stop();

  void toggleCreaturesInfo();
}
```

**26. class ConsoleSimulationController implements SimulationController, SimulationRunner**

+ 👍 Получает в конструктор необходимые для контроллера поля
```java
public ConsoleSimulationController(Simulation simulation, UserInput userInput, Renderer renderer)
```

+ 👍 В целом ок. 

**27. class Main**

Содержит точку входа main.

+ 👍 Только создает и запускает Симуляцию, это хорошо.

*Мартин, "ЧК", гл.11, "Отделение конструирования системы от ее использования"*

+ 👍 Правильный `main` для MVC.

На этом уровне формируются все зависимости-интерфейсы и далее инжектятся в нижние слои.  
Для архитектуры MVC это особенно важно, потому что позволяет создавать разные Main-классы с разными конфигурациями моделей и представлений.

Контроллеры тут тоже можно делать разными - они тоже интерфейсы.  
Но практическая польза от интерфейсов-контроллеров *тут* сомнительна.

## Архитектура MVC 

MVC используется правильно:  
Разделение по слоям в основном сделано хорошо, все зависимости формируются на самом верху и оттуда инжектятся вниз.  
Благодаря интерфейсам есть много точек расширения, которые позволяют делать разные представления, алгоритмы поиска, мультиязычность и т.д.

Архитектура MVC может быть двух типов: с богатой моделью и бедной моделью.  
Тут все модели - богатые (rich).

Но `Creature` сейчас это что-то среднее между богатой и бедной моделью.  
Креатуре нужно вернуть суверенитет над своими ногами. 

## ВЫВОД

👍 Местами мне показалось, что оверинжиниринг, но в целом ок.  

n.182(393)  
#ревью #симуляция #mvc 