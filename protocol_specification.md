# UDP Protocol Specification

## 1. Общая информация

Протокол предназначен для обмена данными между UDP-клиентом
и UDP-сервером.

Transport: UDP
Address family: IPv4
Server port: 5000
Encoding: UTF-8

## 2. MOVEMENT

Команда используется для передачи координат объекта.

### Формат

MOVEMENT X Y Z

### Поля

| Поле | Тип | Описание |
|---|---|---|
| MOVEMENT | command | Идентификатор команды |
| X | double | Координата X |
| Y | double | Координата Y |
| Z | double | Координата Z |

### Пример

MOVEMENT 10.5 20.0 5.3

## 3. MOVEMENT_OK

Ответ сервера на корректную команду MOVEMENT.

### Формат

MOVEMENT_OK X=10.5 Y=20 Z=5.3

## 4. SHOOT

Команда имитирует выстрел.

### Запрос

SHOOT

### Ответ

SHOOT_OK Shot simulated

## 5. Ошибки

| Код | Описание |
|---|---|
| ERROR Empty command | Получена пустая команда |
| ERROR Unknown command | Неизвестная команда |
| ERROR Invalid coordinates | Некорректные координаты |
| ERROR MOVEMENT requires X Y Z | Неверное количество параметров |
