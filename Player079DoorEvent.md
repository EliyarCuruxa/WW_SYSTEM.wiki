# Описание
Вызывается когда SCP-079 взаимодействует с дверью

# Handler
IEventHandler079Door

# Входы/Выходы
Player Player { get; }
Игрок (SCP-079)

Door Door { get; }
Дверь которую использует SCP-079

Allow { get; set; }
Разрешить ли взаимодействие

float APDrain { get; set; }
?

# Пример
```css
 public void On079Door(Player079DoorEvent ev)
        {
            plugin.Info($"SCP-079 {ev.Player.Nick} USED DOOR {ev.Door.DoorName}");
        }
```