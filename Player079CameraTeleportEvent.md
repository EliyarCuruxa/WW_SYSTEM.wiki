# Описание
Вызывается когда SCP-079 телепортируется на другую камеру 

# Handler
IEventHandler079CameraTeleport

# Входы/Выходы
Player Player { get; }
Игрок (SCP-079)

Vector Camera { get; set; }
Позиция камеры

bool Allow { get; set; }
Разрешить телепортацию?

float APDrain { get; set; }
?

# Пример
```css
 public void On079CameraTeleport(Player079CameraTeleportEvent ev)
        {
            plugin.Info($"SCP-079 {ev.Player.Nick} TELEPORTED TO CAMERA {ev.Camera.ToVector3()}");
        }
```