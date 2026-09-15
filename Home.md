# БроньLab

Учебный проект по программной инженерии, РТУ МИРЭА.
Идея — сервис бронирования оборудования лаборатории: выбор прибора, запись на время и учёт возврата.

## Документация

- [Начало работы](https://github.com/lksndrvvv/mag-prog-inj/wiki/%D0%9D%D0%B0%D1%87%D0%B0%D0%BB%D0%BE-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B)
- [Окружение разработки](https://github.com/lksndrvvv/mag-prog-inj/wiki/%D0%9E%D0%BA%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8)
- [Команда](https://github.com/lksndrvvv/mag-prog-inj/wiki/Our-team)
- [План работ](https://github.com/lksndrvvv/mag-prog-inj/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D1%81%D1%82%D0%BE%D1%8F%D1%89%D0%B8%D0%B5-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F)
- [Wiki проекта](https://github.com/lksndrvvv/mag-prog-inj/wiki)

## Практические работы

- [1.1. Создание проекта](https://github.com/lksndrvvv/mag-prog-inj/blob/main/reports/%D0%9F%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F-1.1.md)
- [1.2. Работа с Wiki](https://github.com/lksndrvvv/mag-prog-inj/blob/main/reports/%D0%9F%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F-1.2.md)

Задания Azure DevOps адаптированы для GitHub. Сейчас подготовлена документация; приложение ещё не реализовано.

## Схема будущего приложения

```mermaid
flowchart LR
    A[Студент] --> B[Каталог оборудования]
    B --> C[Бронирование]
    C --> D[Журнал выдачи]
```
