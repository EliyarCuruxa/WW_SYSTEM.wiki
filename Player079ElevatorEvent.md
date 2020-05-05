# Описание
Вызывается когда SCP-079 использует лифт

# Handler
IEventHandler079Elevator

# Входы/Выходы
Player Player { get; }
Игрок (SCP-079)

Lift Elevator { get; }
Лифт который использует SCP-079

bool Allow { get; set; }
Разрешить использование лифта?

float APDrain { get; set; }
?

# Пример
```css
 public void On079Elevator(Player079ElevatorEvent ev)
        {
            plugin.Info($"SCP-079 {ev.Player.Nick} USED ELEVATOR {ev.Elevator.elevatorName}");
        }
```