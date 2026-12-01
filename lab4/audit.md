## Аудит

### Звірка з UC:

| Сценарій | Шлях у процесі | REQ |
|---|---|---|
| 1. Успішне створення (Київ, 20км) | 1 - 2 - Fork - (4a ∥ 4b) - Join - 6 - M1 - M2 - M3 - D1 так - D2 так - validateRadius - D3 так - M4/M5 - D4 так - M6 - Кінець(успіх) | REQ1, REQ2 |
| 2. Некоректний радіус (Львів) | ... - M3 - D1 так - D2 так - validateRadius - D3 ні - M7 InvalidRadiusError (TOO_SMALL / TOO_LARGE / NOT_INTEGER) - Кінець(помилка) | REQ3–REQ5 |
| 3. Місто не знайдено або не вибрано (радіус 30 км) | ... - M3 - D1 так - D2 ні - M7 CityNotFoundError (NOT_CHOSEN / NOT_IN_CATALOG) - Кінець (помилка) | REQ6, REQ7 |
| Немає в Gherkin: довідник не відповів | ... - M2 - D1 ні - M7 ServiceUnavailableError - Кінець(помилка) | PR1, PR3, PR4 |
| Немає в Gherkin: сховище не відповіло | ... - M4 - D4 ні - M7 SaveTimeoutError - Кінець(помилка) | PR2, PR3, PR4 |


### Звірка с Sequence:

| Повідомлення процесу | Є в sequence | Збіг назви й напрямку | Примітка |
|---|---|---|---|
| selectCity / enterCity, enterRadius | scenario1, 2 (selectCity), scenario3 (enterCity), enterRadius у всіх | так, але порядок інший | У sequence спочатку місто, потім радіус, у процесі паралельно |
| M1 createSubscription | scenario1, 2, 3 | так | У процесі аргумент city, у sequence конкретне значення |
| M2 findCityByName | scenario1, 2, 3 | так | |
| M3 City / null | scenario1, 2 (City), scenario3 (City \| null) | так | |
| validateRadius | scenario1, 2 | так | Після M3 і лише якщо місто знайдено; у scenario3 не викликається, як і в процесі |
| M4 save | scenario1 | так | |
| M5 Subscription(id) | scenario1 | так | |
| M6 SubscriptionCreated(id) | scenario1 | так | |
| M7 InvalidRadiusError | scenario2 | так | У процесі додано reason (REQ3-REQ5), текст у sequence "Некоректний радіус" скорочений |
| M7 CityNotFoundError | scenario3 | так | У процесі додано reason (REQ6, REQ7), текст у sequence "Місто не знайдено" скорочений |
| M7 ValidationError | scenario1 | так, як базовий тип | У процесі ValidationError є базовим типом для InvalidRadiusError і CityNotFoundError, окремо не показується |
| M7 ServiceUnavailableError, SaveTimeoutError | жодна | ні | Нові повідомлення процесу (PR1, PR2), у sequence гілок таймауту немає |


### Чекліст

- [x] Кожен вузол, крім кінцевих, має вихідний перехід
- [x] Кожне розгалуження D1-D4 має обидва виходи (так і ні)
- [x] Усі вузли досяжні від початку
- [x] З кожного вузла досяжний один із двох кінцевих (успіх або помилка)
- [x] Fork має 2 вихідні гілки, Join має 2 вхідні
- [x] Для кожного повідомлення задано відправника, одержувача й реакцію на відсутність відповіді
- [x] Умови D1-D4 взаємовиключні й вичерпні


### Топ-3 розбіжності

1. **Паралельна валідація суперечила порядку в sequence** Було: у scenario1 і scenario2 validateRadius викликається після відповіді CityCatalog, а в scenario3 при невдалому пошуку міста validateRadius() не викликається взагалі, тоді як у процесі validateRadius виконувався паралельно з findCityByName. Виправлення: процес зроблено послідовним, як у sequence (M2/M3, потім validateRadius лише якщо місто знайдено; у scenario3 validateRadius не викликається), sequence-діаграми не змінювалися. Паралельну гілку Fork/Join перенесено на початок процесу: USER одночасно заповнює місто й радіус. Наслідок: sequence фіксує порядок "спершу місто, потім радіус", а процес його не вимагає; на поведінку системи це не впливає, бо submitSubscription відбувається після Join.

2. **Нема гілок "відповіді немає" ні в UC, ні в sequence, виправлено на рівні вимог.** Було: передумова Gherkin "довідник доступний" виключає недоступність каталогу, у NFR5 є ліміт 3с, але немає поведінки при його перевищенні, а ServiceUnavailableError і SaveTimeoutError немає в жодній sequence-діаграмі; після SaveTimeoutError невідомо, чи підписку збережено. Виправлення: поведінку без відповіді оформлено вимогами PR1-PR4 у spec (EARS, виведені з NFR5): PR1 для CityCatalog, PR2 для SubscriptionRepository (успіх не повідомляється, автоматичного повтору немає, щоб не створити дублікат), PR3 для пізніх відповідей, PR4 для бюджету T1 + T2 <= 3с; діаграма, розгалуження D1 і D4 та таблиця повідомлень посилаються на них, а шляхи таймаутів додано до звірки з UC.

3. **Типи й тексти помилок розходилися між sequence і EARS** Було: scenario1 має узагальнений ValidationError і текст "Підписку не створено", scenario2 і scenario3 мають InvalidRadiusError ("Некоректний радіус") та CityNotFoundError ("Місто не знайдено"), а EARS вимагає п'ять різних текстів (REQ3-REQ7), зокрема різних для "місто не обрано" (REQ6) і "міста немає в довіднику" (REQ7), які sequence об'єднує в один тип. Виправлення: у spec ValidationError визначено як базовий тип для InvalidRadiusError і CityNotFoundError (тому scenario1 не суперечить scenario2 і scenario3); кожен вид несе reason (NOT_INTEGER, TOO_SMALL, TOO_LARGE; NOT_CHOSEN, NOT_IN_CATALOG), за яким форма показує точний текст з EARS; таблицю "тип, reason, REQ, текст" додано до spec, а діаграма показує reason на вузлах помилок.