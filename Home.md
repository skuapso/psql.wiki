**На данный момент описание не полное, оно для общего представления**
# SQL
SQL-часть представляется не только как место хранения, но так же несет в себе логику помещения данных в хранилище и логику выдачи данных пользователям. Нетрадиционный MVC.  
Моделью являются таблицы, представлением view и функции, контроллером - функции.  
В больших таблицах id может быть преобразован в timestamptz - время помещения записи в таблицу. Сделано для экономии места.

## Таблицы и представления
### Соединения
- [connections.types](sql/connections/types) enum-тип возможных типов соединений
- [data.connections](sql/connections/data) содержит основные (общие для все соединений) сведения о соединениях
- [connections.ip_data](connections/ip) содержит дополнительные данные о ip-соединениях
На данный момент другие типы соединений не реализованы
- [connections.ip](connections/ip) сводное представление о ip-соединениях

### Данные
- [data.types](sql/data/types) enum-тип, перечисляет типы возможных событий терминалов
- [data.binary](sql/data/binary) хранит все бинарные данные
- [data.broken](sql/data/broken) пакеты, которые не были декодированы из-за того что не подходят под шаблон
- [data.raw](sql/data/raw) хранит данные о "сырых" пакетах, поступивших с навигационных терминалов
- [data.packets](sql/data/packets) отдельные пакеты о событиях, выделены обязательные части

### Терминалы
- [terminals.data](sql/terminals/data) view терминалов с использованием [контроля доступа пользователей](sql-uac)
- [terminals._data](sql/terminals/data) данные о терминалах
- [terminals.models](sql/terminals/models) описание моделей терминалов
- [terminals.ports](sql/terminals/ports) описание портов терминалов (помодельно)
- [terminals.protocols](sql/terminals/protocols) enum-тип протоколов использованных для декодирования сообщений терминалов
- [terminals.port_types](sql/terminals/port_types) enum-тип типов данных, которые могут быть получены с терминала
- [terminals.commands](sql/terminals/commands) команды для отсылки терминалам

### Объекты
Это объекты, мониторинг которых осуществляется терминалами. Чаще всего - транспортные средства (ТС).
- [objects.viewable](sql/objects/viewable) вспомогательное view объектов с [контролем доступа](sql-uac)
- [objects.data](sql/objects/data) view объектов с использованием [контроля доступа](sql-uac)
- [objects.groups](sql/objects/groups) view групп объектов с использованием [контроля доступа](sql-uac)
- [objects._data](sql/objects/data) данные об объектах
- [objects._groups](sql/objects/groups) данные о группах объектов
- [objects.models](sql/objects/models) модели объектов
- [objects.specializations](sql/objects/specializations) назначение объектов
- [objects.tools](sql/objects/tools) инструменты объектов
- [objects.sensors](sql/objects/sensors) - view установленных на объекте датчиков с [контролем доступа](sql-uac)
- [objects._sensors](sql/objects/sensors) - данные о датчиках объектов

### Датчики
Датчики иногда инвентаризируются по количеству, иногда производитель не предоставляет необходимые для учета конкретного датчика (к примеру серийный номер) данные.  
Из-за этого для [типов датчиков](sql/sensors/types), [моделей](sql/sensors/models) и непосредственно [датчиков](sql/sensors/data) используется одна sequence для id. И objects.sensors.id проверяют что id есть именно в объединении (из-за чего там нет `foreign key`)
- [sensors.data](sql/sensors/data) сводное представление - объединение типов, моделей и датчиков
- [sensors._data](sql/sensors/data) данные датчиков
- [sensors.models](sql/sensors/models) модели датчиков
- [sensors.types](sql/sensors/types) типы датчиков
