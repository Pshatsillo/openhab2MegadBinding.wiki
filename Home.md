### Добро пожаловать в руководство по использованию биндинга для устройства MegaD в системе умного дома Openhab

Для работы понадобится: 
1. Установленный и запущенный сервер Openhab
2. Установленный биндинг **"Ab-log.ru MegaD-2561/328 binding"**

Установка возможна двумя способами:
1. Маркет внутри сервера Openhab

![1.jpg](img/1.jpg)

2. Прямое копирование файла в папку addons из репозитория [Github](https://github.com/Pshatsillo/openhab2MegadBinding/releases/latest)
В случае, если используется openhabian, папку можно найти в SMB 

![2.JPG](img/2.JPG)

3.Использование файла со списком для альтернативной установки ```https://raw.githubusercontent.com/Pshatsillo/openhab2MegadBinding/refs/heads/jsons/addons.json```
прописываем по адресу ```http://<URL>:8080/settings/services/org.openhab.jsonaddonservice``` ссылку выше и в маркете появятся новые биндинги для устновки

# **Приступаем к настройке**

## Настройка портов

Настройка возможна двумя способами: текстовыми файлами и через веб-интерфейс. Приоритетным способом является настройка через веб.

1. Заходим в закладку Things-> + -> MegaDBinding

![3.JPG](img/3.JPG)
2. Нажимаем кнопку Scan и ждём, когда в списке появятся Мега-Д устройства

![4.JPG](img/4.JPG)

![5.JPG](img/5.JPG)

3. Нажимаем на него и добавляем Thing
4. Ждём примерно минуту, когда сервер просканирует устройства и определит тип портов.
5. После сканирования inbox отобразит список всех распознанных портов

![6.JPG](img/6.JPG)
![7.JPG](img/7.JPG)
6. Добавляем нужные нам порты в Thing
7. В зависимости от настроек Меги, будут доступны разные каналы. Например, для типа **IN** доступны следующие каналы:

![8.JPG](img/8.JPG)

Названия каналов формируются из настроек меги и типа канала
8. Прилинковываем к нужному каналу Item.
9. На этом базовая настройка закончена. 

В настройках порта можно изменить время опроса. По умолчанию оно составляет 30 секунд
![9.JPG](img/9.JPG)

Так же возможно изменение некоторых настроек каналов в зависимости от их типа. Например, при использовании расширителя MegaD-16PWM-I2C возможно настроить канал на работу как диммера или как шим-устройства

![10.JPG](img/10.JPG)
![11.JPG](img/11.JPG)

В канале **Dimmer** предусмотрена возможность плавного управления шим. Для этого в прилинкованном к каналу Item нужно добавить метаданные  State Description
и в Options прописать `10=smooth`, где цифра значение затухания в секундах

![13.JPG](img/13.JPG)

В каналах **IN**, **OUT**, **CONTACT** возможно инвертировать вывод. Для этого нужно выбрать канал и нажать _Configure Channel_. 
После чего выбрать режим работы канала. Таким образом ON меги будет равняться OFF в Openhab

![14.JPG](img%2F14.JPG)
![15.JPG](img%2F15.JPG)

## Настройка устройства

В биндинге есть возможность обновления прошивки, считывания и записи конфигурации устройства

В списке каналов устройства есть всё необходимое:

![12.JPG](img/12.JPG)

При перезапуске устройства срабатывает Starting Mega trigger, перечитывает конфигурацию. Триггер можно использовать при создании правил. 
Считанная конфигурация хранится в папке `userdata\MegaD\cfg`. Файл с конфигурацией может быть помещён туда вручную и записан в мегу. 
**Важно понимать, что несколько конфигураций от устройства с одним ip адресом перезапишут друг друга** 
После окончания процесса прошивки или считывания конфигурации, переключатель автоматически возвращается в положение ВЫКЛ

# **Датчики I2C**
Список датчиков считывается автоматически с сервера, однако, чтобы иметь возможность пользоваться датчиками до того, как они будут добавлены в базу, есть возможность создать json файл самостоятельно.
Для этого создаём json файл формата:
`{
"htu11": {
"Label": "HTU11D",
"Address": "0x49",
"Parameters": {
"temperature": {
"name": "Температура",
"path": "i2c_par=1",
"OH": "Number:Temperature",
"HASS": "Temperature"
},
"humidity": {
"name": "Влажность",
"path": "i2c_par=0",
"OH": "Number:Dimensionless",
"HASS": "Temperature"
}
},
"Init": false
}
}`
и кладём его в папку _**openHAB-userdata\MegaD\sensors**_
Для каждого датчика создаём один файл. Со временем файлы можно будет удалять и датчик подгрузится с сервера


# **Текстовые файлы**
Сначала создаем файл `megad.things`.
Внутри файла создаем  блок Bridge с ip адресом Меги `hostname` и указываем пароль `password`.

### Bridge (устройство MegaD)

```
Bridge megad:device:<id> "<label>" [
    hostname="<ip>",
    password="<password>",
    ping=true,
    setup=false,
    port=<openhab_port>
] {
    ...
}
```

Параметры:

| Параметр | Тип | Описание |
|----------|-----|----------|
| `hostname` | String | IP адрес MegaD |
| `password` | String | Пароль доступа к устройству (часть URL, например `sec` в `http://192.168.1.14/sec/`) |
| `ping` | Boolean | Пинговать устройство раз в секунду для контроля доступности. По умолчанию `true` |
| `setup` | Boolean | Автоматически прописать SRV и Script в MegaD при инициализации. По умолчанию `true` |
| `port` | Integer | Порт OpenHAB на который MegaD будет отправлять события (HTTP порт OpenHAB) |

> **Важно про `setup=true` в Docker**: биндинг определяет свой IP автоматически по сетевым интерфейсам. В Docker контейнере присутствует множество bridge-интерфейсов. Биндинг выбирает адрес из той же подсети что и MegaD — убедитесь что OpenHAB контейнер имеет интерфейс в той же подсети что и MegaD устройство. При `setup=false` нужно вручную прописать SRV в веб-интерфейсе MegaD.

> **Важно про `port`**: при использовании Docker с `network_mode: host` или проброске портов укажите реальный HTTP порт OpenHAB (обычно `8080` или `8081` для HTTPS). MegaD будет отправлять HTTP запросы на `http://<openhab_ip>:<port>/megad`.

Внутри блока Bridge прописываем порты с указанием номера порта `port` и временем опроса `refresh`:

```
Bridge megad:device:<device_id> "<label>" [ ... ] {
    Thing port <port_id> "<label>" [ port=<N>, refresh=<seconds> ] {
        Channels:
            Type <channel_type> : <channel_id> "<label>" [ invert=false ]
    }
}
```

Параметры порта:

| Параметр | Тип | Описание |
|----------|-----|----------|
| `port` | Integer | Номер порта на устройстве (0-45 для MegaD-2561) |
| `refresh` | Integer | Период опроса состояния в секундах. По умолчанию 30 |

Типы каналов:

| Тип | Описание | Item тип |
|-----|----------|----------|
| `out` | Цифровой выход (реле, лампа) | Switch |
| `in` | Цифровой вход (кнопка, датчик) | Contact / Switch |
| `dimmer` | ШИМ выход | Dimmer |
| `adc` | Аналоговый вход | Number |
| `dsen` | Датчик температуры DS18B20 | Number:Temperature |
| `i2c` | I2C датчик | Number |

Параметры канала:

| Параметр | Тип | Описание |
|----------|-----|----------|
| `invert` | Boolean | Инвертировать состояние (ON↔OFF). По умолчанию `false` |

```
Bridge megad:device:m6 "MegaD6" [hostname="192.168.1.6", password="sec", ping=true, setup=false] {

    // M6-1-SD порты (входы)
    Thing port m6_p0   "M6 P0 Гостиная - КЛАВИША Верхний свет"     [port="0", refresh=0] {
        Channels:
            Type in : in "Input" [ invert=false ]
    }
    Thing port m6_p10  "M6 P10 Гостиная - НАГРУЗКА Верхний свет"   [port="10", refresh=0] {
        Channels:
            Type out : out "Output" [ invert=false ]
    }

    // I2C датчики
    Thing port m6_p30 "M6 P30 Гостиная - Датчик I2C в стене"       [port="30", refresh=60]

    // 1-Wire датчики температуры
    Thing port m6_p34 "M6 P34 Детская - Датчик 1W на радиаторе"    [port="34", refresh=60]

    // RS485 счётчик электроэнергии DDS238
    Thing rs485 id1_main "M6-P32-P33 Счётчик Главный"              [type="dds238", refresh=3, address="01"]
}

```

Далее создаем файл `megad.items` в котором прописываем все требуемые  items и в каналах указываем things из  `megad.things`:

```
// Нагрузка (OUT), в тэге "smooth=1" указываем время в сек для плавного включения-выключения для каналов PWM если нужно
Dimmer  roomLight_Cell1Dim      "Гостиная верхний"  ["smooth=1"]  {channel="megad:port:m6:m6-1-sd_p13:dimmer" } 

// Клавиша (IN), нажатие, ужержание
Switch  roomBut_Cell1Dim         "Кнопка Гостиная верхний свет"   <lamp>      {channel="megad:port:m6:m6_p0:in" }
                                                                                             
// Датчик i2c bmx280, каналы для других типов датчиков можно посмотреть в channel выбранного порта в веб интерфейсе
Number  roomSens_InWallTemp_R   "Гостиная температура [%.1f°]"    <tempin>    {channel="megad:port:m6:m6_p30:bmx280_temperature" }
Number  roomSens_InWallHum_R    "Гостиная влажность [%.0f%%]"     <hum>       {channel="megad:port:m6:m6_p30:bmx280_humidity" }
Number  roomSens_InWallPress_R  "Гостиная давление [%.1f ]"       <pressure>  {channel="megad:port:m6:m6_p30:bmx280_pressure" } 

// 1-Wire датчики температуры
Number  kidSens_RadTemp_R       "Радиатор [%.1f°]"                <radiator>  {channel="megad:port:m6:m6_p34:temp" }

// Счетчик rs485 Напряжение, другие параметры можно посмотреть в channel выбранного порта в веб интерфейсе
Number  sysSens_PowMeterVoltage "Счётчик Напряжение [%.0f V]"     <energy>    {channel="megad:rs485:m6:id1_main:cmn#voltage"}
```
Пример правил для нажатия и удержания:
```
rule "Вкл-Выкл 'Гостиная верхний свет' если нажали roomBut_Cell1Dim"
when
    Item roomBut_Cell1Dim changed to ON
then
    if (roomLight_Cell1Dim.state > 0) { 
        roomLight_Cell1Dim.sendCommand(OFF)
    } else {
        roomLight_Cell1Dim.sendCommand(100)
    }
end

rule "Выключить всё если удержана roomBut_Cell1Dim"
when
	Channel "megad:port:m6:m6_p0:longpress" triggered LONGPRESS
then
    roomLight_Cell1Dim.sendCommand(OFF)
    // остальные нагрузки
end
```
Найти список возможных каналов можно по ссылке, https://github.com/Pshatsillo/openhab2MegadBinding/blob/V5/src/main/resources/OH-INF/thing/channels-description.xml или через web


## Получение событий от кнопок в реальном времени

MegaD отправляет события нажатий кнопок через HTTP запрос на сервер OpenHAB. Для этого в веб-интерфейсе MegaD (`http://<ip>/<password>/?cf=1`) нужно указать:

- **SRV**: `<openhab_ip>:<port>` — например `192.168.1.2:8080`
- **SRV Type**: `HTTP`
- **Script**: `megad`

## Настройка в Docker

При запуске OpenHAB в Docker контейнер имеет несколько сетевых интерфейсов (bridge сети Docker). MegaD должен обращаться к OpenHAB по IP адресу хоста, а не по IP docker bridge.

> Обратите внимание на слеш перед `megad`. Без слеша в Docker MegaD формирует некорректный URL и получает ошибку от сервера, из-за чего реле не переключается.

Убедитесь что:
1. В SRV прописан IP хоста (`192.168.1.2`), а не IP docker bridge (`172.x.x.x`)
2. Порт OpenHAB проброшен из контейнера на хост
3. Script указан как `/megad` (со слешем)
