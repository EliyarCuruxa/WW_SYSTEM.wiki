# Описание
Вызывается когда SCP-079 получает новый уровень

# Handler
IEventHandler079LevelUp

# Входы/Выходы
Player Player { get; }
Игрок (SCP-079)

int LevelToUP { get; }
Уровень для получения

# Пример
```css
public void On079LevelUp(Player079LevelUpEvent ev)
        {
            plugin.Info($"SCP-079 {ev.Player.Nick} ПОЛУЧИЛ НОВЫЙ УРОВЕНЬ {ev.LevelToUP}");
        }
```