# Описание
Вызывается когда игроку отправляют броадкаст

# Handler
IEventHandlerPersonalBroadcast

# Входы/Выходы
bool Allow { get; set; }
Разрешить отправку броадкаста?

string BroadcastMessage { get; set; }
Сообщение

Player Player { get; }
Игрок

# Пример
```css
 public void OnPersonalBroadcast(PersonalBroadcastEvent personalBroadcastEvent)
        {
            plugin.Info("[BROADCAST FROM SERVER TO PLAYER] PLAYER: " + personalBroadcastEvent.Player.Nick + ". DATA: " + personalBroadcastEvent.BroadcastMessage);
        }
```