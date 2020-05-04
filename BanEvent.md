# Описание
Вызывается когда кого то банят

# Handler
IEventHandlerBan

# Входы/Выходы
Player Player { get;}
Игрок

Player Admin { get;}
Админ

int Duration { get; set; }
Время бана в минутах

string Reason { get; set; }
Причина

bool AllowBan { get; set; }
Разрешить бан?

# Пример
```css
 public void OnBan(BanEvent ev)
        {
            plugin.Info($"Игрок: {ev.Player.Nick} был забанен администратором {ev.Admin.Nick} на {ev.Duration} по причине {ev.Reason}");
        }
```