# Описание
Вызывается когда SCP-079 активирует LOCKDOWN в комнате

# Handler
IEventHandler079Lockdown

# Входы/Выходы
Player Player { get; }
Игрок (SCP-079)

RoomManager.Room Room { get; }
Комната

bool Allow { get; set; }
Разрешить активацию?

float APDrain { get; set; }
?


# Пример
```css
   public void On079Lockdown(Player079LockdownEvent ev)
        {
            plugin.Info($"SCP-079 {ev.Player.Nick} ACTIVATED LOCKDOWN IN {ev.Room.label}");
        }
```