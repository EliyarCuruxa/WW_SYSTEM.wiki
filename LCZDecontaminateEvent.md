# Описание
Вызывается при закрытии лайт зоны

# Handler
IEventHandlerLCZDecontaminate

# Входы/Выходы
НЕТ

# Пример
```css
public void OnDecontaminate()
        {
            Server.Round.BroadCast("ЛАЙТ ЗОНА ЗАКРЫТА!", 10, false);
        }
```