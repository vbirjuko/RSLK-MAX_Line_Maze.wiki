Для общения с роботом также доступна командная строка. Командная строка работает, когда робот подключен к USB или имеется Bluetooth соединение через BGX13. Синтаксис командной строки напоминает язык ФОРТ (Forth), но на этом сходство и заканчивается. Это не является полноценным языком. Но правила те же самые: для управления используются слова отделенные друг от друга пробелом (или пробелами). Если слово есть в словаре оно исполняется. Если слова нет, то интерпретатор пытается его принять как число и, в случае успеха, значение ложится на стек. Если используется шестнадцатеричная система счисления, то цифрой являются только большие буквы: DEAD - число, DeAD - не число. Доступен 16-уровневый стек данных. Все числа 32-битные.

Конечно, командная строка не работает как отдельная задача в многозадачной операционной системе. Интерпретатор активизируется только тогда, когда робот ожидает ввода с клавиатуры (кнопок на передней панели). Поэтому во время работы робота в режиме _Solve Maze_ и _Explore Maze_ робот на командную строку реагировать не будет пока процесс не завершится.

## Команды похожие на форт
### words
Печатает словарь доступных слов

### show
Распечатывает в отладочных целях содержимое стека в шестнадцатеричном виде. Стек не модифицируется.

### list
Выводит список переменных и их значений.

### drop
Сбросить верхнее значение со стека

### dup
продублировать верхнее значение на стеке

### swap
Поменять местами два верхних значения на стеке

### @
Разыменовать: снять значение со стека и поместить туда значение которое находится по адресу, которое было на стеке.

### +
Сложение. Складывает два верхних значения на стеке. Результат помещается на стек. Пример: `2 2 + .` даст 4.

### *
Умножение. Умножает два верхних значения на стеке и результат помещает на стек. Пример `2 2 * .` даст 4.

### /
Деление. Верхнее значение делит следующее на стеке значение. Пример `4 2 / .` даст 2.

### -
Вычитание. Из второго значения на стеке вычитается первое. Пример: `4 2 - .` даст 2.

### <<
Сдвиг влево. Второе значение на стеке сдвигается влево на число бит соответствующему верхнему значению. Пример `1 3 << .` даст 8

### !
Записать 32-битное число по адресу. Адрес - верхнее значение на стеке, число второе значение на стеке. `0 20000 !` запишет 0 по адресу 20000.

### b!
Записать байт по адресу. Адрес - верхнее значение на стеке, число второе значение на стеке. `0 20000 b!` запишет 0 по адресу 20000.

### w!
Записать 16-битное число по адресу. Адрес - верхнее значение на стеке, число второе значение на стеке. `0 20000 w!` запишет 0 по адресу 20000.

### &
Побитовое И двух верхних значений на стеке.  Пример: `10 01 & .` даст 0.

### |
Побитовое ИЛИ двух верхних значений на стеке.  Пример: `10 01 | .` даст 11.

### ^
Побитовое исключающее ИЛИ двух верхних значений на стеке.  Пример: `101 111 ^ .` даст 10.

## Команды вывода
### .
Распечатать верхнее на стеке число в выбранной системе счисления.

### sp
Распечатать на экране пробел.

### cr
Распечатать на экране переход на начало новой строки.

## Команды выбора системы счисления
### hex
Включить шестнадцатеричную систему счисления

### bin
Включить двоичную систему счисления

### decimal
Включить десятичную систему счисления

## Команды контроля робота
### vbat
Положить на стек число соответствующее десятым долям вольт напряжения батареи.

### crc
Посчитать контрольную сумму области памяти длиной соответствующей вернему значнию стека с адреса указывающего вторым значением на стеке. Пример `0 256 crc .` посчитает и покажет контрольную сумму 256 байт с нулевого адреса.

### dump
распечатать соержимое памяти длиной соответствующей вернему значнию стека с адреса указывающего вторым значением на стеке. Пример `0 256 dump` посчитает и покажет контрольную сумму 256 байт с нулевого адреса.

### threshold
Выполняет переинициализацию сенсора со значением порога, находящимся на вершине стека и сохраняет это значение в переменной _Threshold_.

### searchWay
Выполняет вычисление крачайшего маршрута в лабиринте сохранённом в EEPROM

### save_conf
Сохраняет переменные конфишурации в EEPROM. Среди сохраняемых данных информация о маршруте, поэтому, если после _searchWay_ не выполнить эту команду, маршрут после перезапуска робота будет утерян.

### dump_log
Распечатать информацию из журнала о последнем выполнении роботом команд _Solve Maze_ и _Explore Maze_.

### dump_log_ft
Распечатать фрагмент информации из журнала о последнем выполнении роботом команд _Solve Maze_ и _Explore Maze_. На стек следует положить симла соответствующие от и до какого момента выводить.

### dump_map
Распечатать содержимое карты в памяти.

### show_path
Распечатать маршрут находящийся в памяти робота.

## Переменные
Переменные это слова, которые кладут на стек адрес, где находится эта переменная. Обычно они 32 битные. Для работы с ними используются операции присваивания и разыменования. Например, прочитать значение переменной Threshold: `Threshold @ .`, а записать туда число 800: `800 Threshold !`. Для того, чтобы легче определить, что слово является переменной, переменные здесь называются с большой буквы. Так слово Threshold - переменная, которая кладёт на стексвой адрес, а слово threshold - выполняет переинициализацию сенсора линии с новым параметром границы между черным и белым.

### Переменные конфигурации 
Имеют то же самое назначение, как и переменные в разделе Configuration.
* [Threshold](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#threshold)
* [MAXspeed](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#max-speed)
* [MINspeed](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#min-speed)
* [MAXmotor](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#max-motor)
* [TurnSpeed](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#turn-speed)
* [Accelerat](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#accelerat)
* [K*error](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#kerror)
* [K*de/dt](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#kdedt)
* [Kintegral](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#kintegral)
* [MotorKprop](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#motorkprop)
* [MotorKint](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#motorkint)
* [OnWay](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#on-way)
* [RunNumber](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#runnumber)
* [PathLength](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#pathlength)
* [MapSize](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#map-size)
* [StartPoint](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#startpoint)
* [EndPoint](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#end-point)
* [IRlevel](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#ir-level)
* [LeftHand](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#left-hand)
* [ColorRed](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#color-red-color-green-color-blue)
* [ColorGreen](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#color-red-color-green-color-blue)
* [ColorBlue](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#color-red-color-green-color-blue)
* [ColorThr](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#color-thre)
* [DstToleran](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#dsttoleran)
* [GuardDist](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#guard-dist)
* [SensorOffs](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#sensoroffs)
* [IgnoreError](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#ignoreerror)
* [BrakePath](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#brake-path)
* [TimeToRun](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#timetorun)
* [TurnCost](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#turn-cost)
* [CrossCost](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#cross-cost)
* [Volt_calibr](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#voltage-cal)
* [Bat_low_lvl](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#lowbat-lvl)
* StepCost
* StrAccel
* CellStep
* [ColorSat](https://github.com/vbirjuko/RSLK-MAX_Line_Maze/wiki/Configuration#color-sat)
### Watermark
Переменная показывающая сколько вызовов записи в лог произошло, пока производилась запись в EEPROM предыдущего буфера.

### map
Адрес карты в памяти робота.

### Length_tab
Адрес таблицы расстояний в памяти
