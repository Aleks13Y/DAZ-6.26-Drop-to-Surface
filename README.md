# RU DAZ-6.26-Drop-to-Surface
Скрипт для DAZ Studio — автоматическое опускание предметов на поверхности.

# Drop Selected Objects (Опустить выбранные объекты)

**Drop Selected Objects** — скрипт для DAZ Studio, который опускает один или несколько выбранных предметов строго вертикально вниз, пока они не достигнут ближайшей подходящей поверхности под ними.

Скрипт самостоятельно определяет подходящие поверхности по реальной геометрии объектов. Это позволяет устанавливать предметы на столы, полки, холодильники, шкафы и другие объекты сцены.

## Основные возможности

- **Вертикальное опускание:** перемещает выбранные предметы строго вниз вдоль мировой оси Y.
- **Сохранение трансформаций:** не изменяет координаты X и Z, вращение и масштаб объектов.
- **Определение по реальной геометрии:** использует геометрию мешей и проверку пересечения треугольников, а не только ограничивающие рамки (Bounding Box).
- **Автоматический поиск опор:** находит подходящие поверхности под предметами, включая столы, полки, холодильники и другую мебель.
- **Поддержка Instances:** работает с экземплярами объектов DAZ Studio.
- **Размещение нескольких предметов:** позволяет одновременно выбрать несколько объектов. Они обрабатываются снизу вверх, поэтому уже размещённые предметы могут служить опорой для следующих.
- **Работа с внутренними поверхностями:** позволяет находить опоры внутри шкафов и других конструкций.
- **Оптимизация производительности:** использует предварительную проверку Bounding Box, локальную фильтрацию геометрии, пространственные индексы по X и Z и отсечение по высоте Y.
- **Пропуск скрытых объектов:** исключает невидимые узлы сцены из поиска опор, сокращая ненужную обработку геометрии.
- **Обработка ошибок:** выводит сообщения при возникновении ошибок, но не показывает дополнительное окно подтверждения после успешного выполнения.

1. Drop selected objects.dsa

Основной скрипт. Опускает один или несколько выбранных объектов вертикально вниз до ближайшей подходящей поверхности. Поддерживает Instances, вложенные поверхности и размещение нескольких предметов друг на друге.

2. Drop selected objects Toolbar Installer.dsa

Установщик кнопки для панели инструментов DAZ Studio. Автоматически регистрирует основной скрипт как команду и добавляет кнопку с пользовательской PNG-иконкой для быстрого запуска.

## Принцип работы

1. Пользователь выбирает один или несколько предметов в сцене.
2. Скрипт просматривает сцену и находит потенциальные объекты-опоры, расположенные под выбранными предметами.
3. Отбирает подходящих кандидатов с помощью Bounding Box.
4. Проверяет реальную геометрию возможных поверхностей.
5. Вычисляет вертикальное расстояние до ближайшей подходящей поверхности.
6. Опускает выбранные предметы вниз вдоль мировой оси Y до рассчитанного положения соприкосновения.

При выборе нескольких предметов скрипт обрабатывает их последовательно, начиная с самого нижнего. Уже обработанные предметы могут становиться опорами для следующих.

## Примеры использования

- Опускание кружки или стакана на стол.
- Установка стакана на внутреннюю полку кухонного шкафа.
- Размещение вазона на верхней поверхности холодильника.
- Складывание нескольких тарелок друг на друга.
- Установка различных предметов на мебель и другие поверхности сцены.
- Работа как с обычными объектами, так и с Instances.

## Ограничения

Скрипт предназначен для вертикального опускания и установки предметов, а не для полноценной физической симуляции или универсального 3D-движка столкновений.

Точность определения контакта зависит от геометрии объектов и особенностей их треугольной сетки.

Почти вертикальные и вырожденные треугольники могут исключаться из проверки поверхностей.

## Требования

- DAZ Studio 6.x
- Поддержка выполнения скриптов DAZ Script (.dsa).


# EN DAZ-6.26-Drop-to-Surface
DAZ Studio object dropping script

# Drop Selected Objects

**Drop Selected Objects** is a DAZ Studio script that drops one or multiple selected objects vertically downward until they reach the nearest suitable surface beneath them.

The script automatically detects supporting surfaces using actual mesh geometry, allowing objects to be placed on tables, shelves, refrigerators, cabinets, and other scene objects.

## Main Features

- **Vertical dropping:** moves selected objects straight downward along the world Y axis.
- **Transform preservation:** does not intentionally change X and Z coordinates, rotation, or scale.
- **Real geometry detection:** uses mesh geometry and triangle intersection tests to identify actual supporting surfaces rather than relying solely on bounding boxes.
- **Automatic support detection:** finds suitable surfaces beneath objects, including tables, shelves, refrigerators, and other furniture.
- **Instance support:** works with DAZ Studio Instance objects.
- **Multiple object support:** allows several objects to be selected and dropped in one operation. Objects are processed from lowest to highest, allowing already placed objects to serve as supports for others.
- **Nested object support:** can detect supporting surfaces inside cabinets and other structures.
- **Performance optimization:** uses bounding-box filtering, local geometry filtering, X/Z spatial indexes, and Y-axis pruning to reduce unnecessary calculations.
- **Hidden object filtering:** skips invisible scene nodes to avoid unnecessary geometry processing.
- **Error handling:** displays error messages when problems occur, but does not show a confirmation window after successful execution.

1. Drop selected objects.dsa

Main script. Drops one or multiple selected objects vertically onto the nearest suitable surface below them. Supports Instances, surfaces inside furniture, and stacking multiple objects.

2. Drop selected objects Toolbar Installer.dsa

DAZ Studio toolbar installer. Registers the main script as a custom action and adds a toolbar button with a custom PNG icon for quick access.

## How It Works

1. Select one or multiple objects in the scene.
2. The script examines the scene to find potential supporting objects below the selection.
3. It filters possible supports using bounding boxes.
4. It checks the actual mesh geometry of potential supporting surfaces.
5. It calculates the vertical distance between the selected objects and their supporting surfaces.
6. The selected objects are moved downward along the world Y axis until they reach their calculated placement positions.

When multiple objects are selected, they are processed sequentially from lowest to highest. Each successfully planned object can become a supporting surface for the next one.

## Usage Examples

- Dropping a cup or glass onto a table.
- Placing a glass onto a shelf inside a kitchen cabinet.
- Dropping a flower pot onto the top of a refrigerator.
- Stacking multiple plates on top of each other.
- Placing props onto furniture and other scene surfaces.
- Working with both standard geometry objects and Instances.

## Limitations

The script is designed for vertical object dropping and placement, not for full physics simulation or universal 3D collision detection.

Placement accuracy depends on the geometry and triangulation of the objects being processed.

Nearly vertical and degenerate projected triangles may be excluded from surface detection.

## Requirements

- DAZ Studio 6.x
- Support for DAZ Script (.dsa)
