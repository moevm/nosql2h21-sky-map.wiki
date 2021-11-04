# Схемы данных

## SQL
![](https://github.com/moevm/nosql2h21-sky-map/blob/main/info/sql_diag.jpg)

## NOSQL
![](https://github.com/moevm/nosql2h21-sky-map/blob/main/info/nosql_diag.jpg)

# Список сущностей

## SQL
* `pgc: Int` - pgc индекс небесного тела
* `name: Str` - имя небесного тела
* `type: Str` - тип небесного тела
* `distance: Float` - дистанция от солнца
* `galactic_latitude: Float` - широта в галактических координатах
* `galactic_longitude: Float` - долгота в галактических координатах
* `barred: Bool` - флажок, показывающий есть ли в галактике полоска
* `multiple: Bool` - флажок, показывающий является ли галактика частью скопления галактик
* `rings: Bool` - флажок, показывающий есть ли у галактики кольца
* `compact: Bool` - флажок, показывающий является ли галактика компактной
* `diameter_log: Float` - логарифм диаметра галактики
* `brightness: Float` - яркость тела
* `radial_speed: Float` - угловая скорость

## NOSQL
Каждое небесное тело представляет из себя документ. Отличие от SQL заключается в том, что поля `distance`, `galactic_latitude`, `galactic_longitude` находятся в объекте `coords`, а поля `barred`, `multiple`, `rings`, `compact` - в объекте `galactic_info`, который может отсутствовать у некоторых тел.

# Объем информации БД

## MongoDB (чистый объем):
1. celestial_body:
* PGC - 8B
* name - 50B
* type - 2B
* brightness - 8B
* radial_speed - 8B

2. galactic_info:
* barred - 2B
* multiple - 2B
* rings - 2B
* compact - 2B
* diameter_log - 8B

3. coords:
* distance - 8B
* galactic_longitude - 8B
* galactic_latitude - 8B

Тогда чистый объем информации будет равен N * (size(celestial_body) + size(galactic_info) + size(coords)) = 110 * (N + M), где N - количество галактик, M - количество всех остальных объектов

# MongoDb (фактический объем):

1. celestial_body:
* _id - 12B
* PGC - 8B
* name - 50B
* type - 2B
* brightness - 8B
* radial_speed - 8B

2. galactic_info:
* _id - 12B
* barred - 2B
* multiple - 2B
* rings - 2B
* compact - 2B
* diameter_log - 8B

3. coords:
* _id - 12B
* distance - 8B
* galactic_longitude - 8B
* galactic_latitude - 8B

Фактический объем будет зависеть от типа хранимого объекта т.к. для звезд galactic_info хранится не будет. Обозначим за N количество галактик, за M - количество всех остальных объектов.
Тогда фактический объем будет составлять N * (size(celestial_body) + size(galactic_info) + size(coords)) + M * (size(celestial_body) + size(coords)) = 152 * N + 124 * M

Пусть M = 5N, тогда чистый объем равен 660N, фактический объем 772N, 660N/772M = 1.17, чем больше в данных будет не галактик, тем менее избыточными будут данные и тем медленнее будет расти объем данных.

Направление роста по галактикам: K * 152

По не галактикам: K * 124

# SQL (чистый объем):

* PGC - 8B
* name - 50B
* type - 2B
* brightness - 8B
* radial_speed - 8B
* barred - 2B
* multiple - 2B
* rings - 2B
* compact - 2B
* diameter_log - 8B
* distance - 8B
* galactic_longitude - 8B
* galactic_latitude - 8B


Тогда чистый объем информации будет равен N * (size(celestial_body) + size(galactic_info) + size(coords)) = 110 * N, где N - количество небесных тел

# SQL (фактический объем):

* PGC - 8B (первичный ключ)
* name - 50B
* type - 2B
* brightness - 8B
* radial_speed - 8B
* barred - 2B
* multiple - 2B
* rings - 2B
* compact - 2B
* diameter_log - 8B
* distance - 8B
* galactic_longitude - 8B
* galactic_latitude - 8B

Тогда фактический объем информации будет равен N * (size(celestial_body) + size(galactic_info) + size(coords)) = 110 * N, где N - количество небесных тел.
Избыточность данных 1.
Направление роста по галактикам и негалактикам: 110 * N.

# Запросы

## SQL

1. Выбрать все галактики, которые дальше от солнца, чем 20 мегапарсек, и логарифм диаметра у нее меньше 0.5:

```SQL
SELECT * 
WHERE distance > 20 and type = "G" and diameter_log < 0.5
```

2. Добавление данных:

```SQL
INSERT INTO celestial_body VALUES(...)
```

3. Поиск объекта по идентификационному номеру:

```SQL
SELECT *
WHERE pgc = 4659362
```

## NOSQL

1. Выбрать все галактики, которые дальше от солнца, чем 20 мегапарсек, и логарифм диаметра у нее меньше 0.5:

```Python
db.skymap.find({
 distance: { $gte: 20},
 diameter_log: { $lte: 0.5 },
 type: { "G" }
})
```

2. Добавление данных:

```Python
db.skymap.insert_one({
    "pgc": 2026386,
    "name": "PGC2026386",
    "type": "G",
    "coords": {
        "distance": 42.397,
        "galactic_longitude": 192.7258661,
        "galactic_latitude": 61.2064296
    },
    "galactic_info" : {
        "barred": False,
        "multiple": False,
        "rings": False,
        "compact": False,
        "diameter_log":  0.45
    },
    "brightness": 23.664,
    "radial_speed": -28280.3
})
```

3. Поиск объекта по идентификационному номеру:

```Python
db.skymap.find({ pgc: 4659362 })
```

# Сравнение моделей.

По памяти NOSQL является предпочтительным в использовании, если в данных содержится малое количество галактик, во всех остальных случаях SQL использует меньше памяти. В данных, которые удалось найти группе, галактик в 1.78 раз больше, чем других объектов, поэтому использовать SQL имеет смысл. Запросы SQL выглядят несколько более компактными, чем запросы NOSQL.
