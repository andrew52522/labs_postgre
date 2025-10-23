# Лаба раз

## Блок 1.2
Задача: Найдите все рейсы прибившие в SVO в интервале с 16:00 до 19:00 2017-07-22
#### Разъяснения
взяли фильтрацией бахнули и всё
```
SELECT flight_id FROM bookings.flights
WHERE arrival_airport = 'SVO' AND actual_arrival BETWEEN '2017-07-22 16:00' AND '2017-07-22 19:00'
ORDER BY flight_id; 
```
## Блок 2.2
Задача: Увеличьте стоимость всех билетов бизнес-класса, которые дешевле чем 10000, на 10%.
#### Разъяснения
Update + set + where
Update - функция для выбора данных под изменение, set- функция для перезаписи, where - наше условие
```
UPDATE ticket_flights
SET amount = amount * 1.1
WHERE fare_conditions = 'Business' AND amount < 10000;
```
## Блок 3.1
Задача: Рассчитайте количество рейсов и среднюю продолжительность полета для каждого аэропорта вылета.
#### Разъяснения
Запросик подсчитывает общее количество фактически выполненных рейсов и 
вычисляет среднюю продолжительность полета, используя готовый столбец 'actual_duration'
```
SELECT
    departure_airport_name,
    departure_city,
    COUNT(flight_id) AS total_flights,
    AVG(actual_duration) AS avg_flight_duration
FROM
    bookings.flights_v
WHERE
    status = 'Arrived'  
GROUP BY
    departure_airport,
    departure_airport_name,
    departure_city
```

# Лаба два, варик 3
Задача: Проведите анализ предпочтений пассажиров времени бронирования билетов по дням недели и времени суток. 
Определите наиболее востребованные дни недели и часы. 
Найдите наиболее оптимальное время для бронирования
относительно средней цены на рейс и учитывая класс бронирования.
#### Разъяснения

```
code
```
