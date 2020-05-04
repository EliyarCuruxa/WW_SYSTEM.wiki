# Описание
Вызывается когда производиться попытка воспроизвести CASSIE о приезде МОГ

# Handler
IEventHandlerCassieTeamAnnouncement

# Входы/Выходы
char NatoLetter { get; set; }
Буква отряда

int NatoNumber { get; set; }
Номер отряда

int SCPsLeft { get; set; }
Сцп осталось

bool Allow { get; set; }
Разрешить?

# Пример
```css
     public void OnCassieTeamAnnouncement(CassieTeamAnnouncementEvent ev)
        {
            plugin.Info($"CASSIE TEAM: MTF {ev.NatoLetter} {ev.NatoNumber} SCPS {ev.SCPsLeft}");
        }
```