# Описание
Вызывается когда кто то пишет команду в RA.

# Handler
IEventHandlerAdminQuery

# Входы/Выходы
Player Admin { get; }
Админ

ulong Permissions { get; }
Права админа

string query { get; }
Запрос

string output { get; set; }
Сообщение которое напишет админу

bool handled { get; set; }
Был ли обработан запрос?

bool successful { get; set; }
Был ли запрос успешным?

# Пример
```css
public void OnAdminQuery(AdminQueryEvent ev)
        {
            if (ev.Query.ToUpper().StartsWith("MYCMD"))
            {
                if (!ev.Admin.IsPermitted(PlayerPermissions.PlayersManagement))
                {
                    ev.Output = "MYCMD#НЕТ ПРАВ!";
                    ev.Successful = false;
                    ev.Handled = true;
                    return;
                }
                string[] array = ev.Query.Split(new char[]
                {
                        ' '
                });
                try
                {
                    if (array.Length > 1)
                    {

                        if(string.IsNullOrEmpty(array[1]){
			ev.Output = "MYCMD#use: MYCMD id";
                        ev.Successful = false;
                        ev.Handled = true;
                            return;
			}
                        int id = int.Parse(array[1]);

                        Player pl = Server.Round.FindPlayerWithId(id);
                        if(pl != null)
                        {
                            pl.BreakDoors = true;

                            ev.Output = "MYCMD#DONE!";
                            ev.Successful = true;
                            ev.Handled = true;
                            return;
                        }else
                        {
                            ev.Output = "MYCMD#USER NOT FOUND!";
                            ev.Successful = false;
                            ev.Handled = true;
                        }


                    }
                    else
                    {
                        ev.Output = "MYCMD#use: MYCMD id";
                        ev.Successful = false;
                        ev.Handled = true;
                    }
                }
                catch (Exception ex)
                {


                    ev.Output = "MYCMD#ERROR: " + ex;
                    ev.Successful = false;
                    ev.Handled = true;
                    return;
                }


           
            }
        }
```