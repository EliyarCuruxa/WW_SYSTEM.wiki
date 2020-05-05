# Описание
Вызывается когда SCP-079 телепортируется на камеру лифта.

# Handler
IEventHandler079ElevatorTeleport

# Входы/Выходы
Player Player { get; }
Игрок (SCP-079)

Vector Camera { get; set; }
Позиция камеры лифта

bool Allow { get; set; }
Разрешить телепортацию?

float APDrain { get; set; }
?

# Пример
```css
 public void On079ElevatorTeleport(Player079ElevatorTeleportEvent ev)
        {
            plugin.Info($"SCP-079 {ev.Player.Nick} TELEPORTED TO ELEVATOR CAMERA {ev.Camera.ToVector3()}");
        }
```