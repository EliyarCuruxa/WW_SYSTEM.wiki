# Описание
Вызывается когда SCP-079 получает опыт

# Handler
IEventHandler079AddExp

# Входы/Выходы
ExperienceType ExperienceType { get; }
За что дают опыт

float ExpToAdd { get; set; }
Сколько опыта выдать

Player Player { get; }
Игрок (SCP-079)

# Пример
```css
 public void On079AddExp(Player079AddExpEvent ev)
        {
            plugin.Info($"SCP-079 {ev.Player.Nick} получил {ev.ExpToAdd} опыта за {ev.ExperienceType.ToString()}");
        }
```