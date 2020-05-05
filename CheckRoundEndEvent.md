# Описание
Вызывается при проверке на конец раунда

# Handler
IEventHandlerCheckRoundEnd

# Входы/Выходы
int MTF_AND_SCIENCE { get; }
Количество учёных и МОГ

int CHAOS_AND_CLASSD { get; }
Количество Хаоса и Класса Д

int SCPS { get; }
Количество SCP

ROUND_END_STATUS Status { get; set; }
Статус конца раунда

bool EndRound
Завершить ли раунд?

# Пример
```css
public void OnCheckRoundEnd(CheckRoundEndEvent ev)
        {

            if (ev.EndRound)
            {

                if ((ev.CHAOS_AND_CLASSD > 0 && ev.SCPS > 0))
                {

                    ev.EndRound = false;
                    ev.Status = ROUND_END_STATUS.ON_GOING;

                }

            }
        }
```