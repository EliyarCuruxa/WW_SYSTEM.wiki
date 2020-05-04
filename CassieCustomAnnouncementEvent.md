# Описание
Вызывается когда происходит попытка создать кастомное CASSIE

# Handler
IEventHandlerCassieCustomAnnouncement

# Входы/Выходы
string Words { get; set; }
Слова

bool MonoSpaced { get; set; }
?

bool Allow { get; set; }
Разрешить?

# Пример
```css
 public void OnCassieCustomAnnouncement(CassieCustomAnnouncementEvent ev)
        {
            plugin.Info($"CASSIE: {ev.Words}");
        }
```