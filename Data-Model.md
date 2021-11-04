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
