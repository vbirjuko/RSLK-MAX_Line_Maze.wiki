В процессе написания....

В конфигурационном меню возможно изменить многие конфигурационные параметры. Изменения происходят в ОЗУ. При выполнении команды Save&Exit данные из ОЗУ сохраняются в EEPROM, поэтому эти данные становятся доступными и при следующих включениях робота. Аналогично эти параметры можно менять и с командной строки.

# Хардварные параметры
### SensorOffs
Расстояние в миллиметрах от оси колёс до линейки сенсора линии. Это расстояние робот проходит после того как сенсор зафиксировал тупик, поворот, перекрёсток, чтобы встать ровно над ним перед совершением поворота. У моего  робота 50 мм.

## Сенсор линии
### Threshold
Порог между белым и черным в микросекундах. Для меня 400-800 в зависимости от уровня внешнего освещения. К сожалению, у этого робота нет вычитания паразитной засветки. Для этого нужны аналоговые сенсоры, подключенные к АЦП и возможность включать и выключать подсветку.

### IR level
Уровень подсветки от 1 до 31.

## Сенсор цвета
### Color red, Color green, Color blue
Коэффициенты масштабирования соответствующих каналов цвета. 1024 равно единице. Так как после считывания число умножается на этот коэффициент и делится на 1024. Для моих сенсоров понадобилось чуть ослабить красный канал до 970 и усилить синий до 1200 для tcs34725. А для VEML6040 ослабить красный до 780.

### Color thre
Порог чувствительности. Если уровень освещенности сенсора ниже - цвет чёрный.

### Color sat
Порог насыщенности цвета (инверсный). У меня 400-450.

## Мотор
Каждый мотор охвачен обратной связью, обеспечивая ПИД регулировку оборотов. Конечно, из-за большого шума таходатчиков дифференциальная (деривативная) составляющая не используется и всегда равна 0. Так что регулировка пропорционально-интегральная и следующие параметры задают эти коэффициенты:
### MotorKprop
Пропорциональная составляющая ПИД регулировки в 1/1024 долях.

### MotorKint
Интегральная составляющая ПИД регулировки в 1/1024 долях


      {"MAX motor  xxxxx", &data.maxmotor,        decimal},
      {"MAX speed  xxxxx", &data.maxspeed,        decimal},
      {"MIN speed  xxxxx", &data.minspeed,        decimal},
      {"Turn speed xxxxx", &data.turnspeed,       decimal},
      {"Accelerat  xxxxx", &data.acceleration,    decimal},
      {"K*error    xxxxx", &data.k_error,         decimal},
      {"K*de/dt    xxxxx", &data.k_diff,          decimal},
      {"Sigma div  xxxxx", &data.div_sigma,       decimal},


      {"Edit path       ", &edit_path,            execute},
      {"PathLength xxxxx", &data.pathlength,      decimal},
      {"Loop Num   xxxxx", &data.loop,            decimal},
      {"RunNumber  xxxxx", &data.runnumber,       decimal},
      {"Map size   xxxxx", &data.map_size,        decimal},
      {"StartPoint xxxxx", &data.green_cell_nr,   decimal},
      {"End Point  xxxxx", &data.red_cell_nr,     decimal},
      {"Save&Exit       ", 0,                     none},
      {"On Way     xxxxx", &data.on_way,          decimal},
      {"Left Hand  xxxxx", &data.lefthand,        decimal},
      {"DstToleran xxxxx", &data.tolerance,     decimal},
      {"Guard Dist xxxxx", &data.guarddist,     decimal},
      {"IgnoreErrorxxxxx", &data.ignore_coordinate_error, decimal},
      {"Brake Path xxxxx", &data.brake_path,      decimal},
      {"TimeToRun  xxxxx", &data.timetorun,     decimal},
      {"Turn cost  xxxxx", &data.turncost,      decimal},
      {"Cross cost xxxxx", &data.crosscost,     decimal},
      {"Step cost  xxxxx", &data.stepcost,            decimal},
      {"Str Accel  xxxxx", &data.str_accel,           decimal},
      {"Cell step  xxxxx", &data.p_step,              decimal},

## Контроль батареи
### Voltage Cal
Поправочный коэффициент при измерении напряжения батареи. Если делитель ровно 1/4 (у меня 390кОм и 130кОм) то при опорном напряжении полная шкала будет 10 вольт. Т.е. значение должно быть 100.

### LowBat Lvl
Нижняя граница напряжения батареи. Если один из отсчетов будет ниже этой границы - установится флаг "Low battery level". Параметр в силе только после рестарта.
