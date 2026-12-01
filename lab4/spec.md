# Лабораторна 4

### Юнцов Олександр Олександрович ІМ-о51

Обрана форма: Activity діаграма у Mermaid flowchart, де swimlanes реалізовано як subgraph (по одному на учасника).

## UC з лаби 2: Створювати підписки на міста

```gherkin

Функціонал: Створювати підписки на міста
  Як зареєстрований користувач (USER)
  Я хочу створити підписку на місто з радіусом відстеження
  Щоб отримувати повідомлення про повітряні загрози поблизу обраного міста

  Передумова:
    Дано користувач авторизований у системі як USER
    І довідник міст України доступний

  Сценарій: Успішне створення підписки на місто
    Дано користувач відкрив форму створення підписки
    Коли користувач обирає місто "Київ"
    І вводить радіус відстеження 20км
    І підтверджує створення підписки
    Тоді в системі створюється нова підписка
    І підписка містить місто "Київ"
    І підписка містить радіус 20км
    І користувач бачить повідомлення про успішне створення

  Сценарій: Некоректні вхідні дані радіуса
    Дано користувач відкрив форму створення підписки
    Коли користувач обирає місто "Львів"
    І вводить радіус відстеження (хибний радіус)
    І підтверджує створення підписки
    Тоді підписка не створюється
    І користувач бачить повідомлення про помилку

  Сценарій: Місто не знайдено або не вибрано
    Дано користувач відкрив форму створення підписки
    Коли користувач вводить місто (хибне місто)
    І вводить радіус відстеження 30км
    І підтверджує створення підписки
    Тоді підписка не створюється
    І користувач бачить повідомлення про помилку

```


## Ролі

| Роль (swimlane) | Тип | Відповідальність у процесі | Сутність ER |
|---|---|---|---|
| USER | Актор | Обирає місто, вводить радіус, підтверджує | USER |
| SubscriptionForm | UI | Збирає введення, надсилає запит, показує результат | рівень інтерфейсу |
| SubscriptionService | Логіка | Керує процесом, валідує, координує CityCatalog і Repository | рівень логіки |
| CityCatalog | Дані | Пошук міста за назвою | CITY |
| SubscriptionRepository | Дані | Збереження підписки | SUBSCRIPTION |


## Кроки процесу

| # | Роль | Крок | Тип |
|---|---|---|---|
| 1 | USER | openCreateForm() | Початок |
| 2 | SubscriptionForm | renderForm() | Дія |
| 3 | USER | Починає паралельне введення | Fork |
| 4a | USER | selectCity(city) або enterCity(city) (значення може бути хибним або порожнім) | Дія branch A |
| 4b | USER | enterRadius(radius) | Дія branch B |
| 5 | USER | Обидва поля заповнено | Join |
| 6 | USER | submitSubscription() | Дія |
| 7 | SubscriptionForm - SubscriptionService | createSubscription(userId, city, radius) | message 1 (M1) |
| 8 | SubscriptionService - CityCatalog | findCityByName(city) | message 2 (M2) |
| 9 | CityCatalog - SubscriptionService | City(id, name) або null | message 3 (M3) |
| 10 | SubscriptionService | Очікує M3, таймаут T1 | Accept/таймаут |
| 11 | SubscriptionService | Перевіряє M3 і знайдене місто (D1, D2) | Розгалуження |
| 12 | SubscriptionService | validateRadius(radius) (лише якщо місто знайдено) | Дія |
| 13 | SubscriptionService | Перевіряє радіус (D3) | Розгалуження |
| 14 | SubscriptionService - SubscriptionRepository | save(userId, cityId, radiusKm) | message 4 (M4) |
| 15 | SubscriptionRepository - SubscriptionService | Subscription(id) | message 5 (M5) |
| 16 | SubscriptionService | Очікує M5, таймаут T2 | Accept/таймаут |
| 17 | SubscriptionService - SubscriptionForm | SubscriptionCreated(id) | message 6 (M6) |
| 18 | SubscriptionForm - USER | showMessage("Підписку створено"); USER бачить результат | Кінець (успіх) |
| E | SubscriptionService - SubscriptionForm | Помилка (тип залежить від гілки) | message 7 (M7) |
| E | SubscriptionForm - USER | showError(текст за типом і reason помилки); USER бачить результат | Кінець (помилка) |

## Розгалуження

| id | умова | так | ні |
|---|---|---|---|
| D1 | M3 отримано до таймауту T1 | перейти до D2 | ServiceUnavailableError (M7) (PR1), кінець(помилка) |
| D2 | Місто знайдено | validateRadius(radius), потім D3 | CityNotFoundError з reason (M7), кінець(помилка) |
| D3 | Радіус валідний | M4 save() | InvalidRadiusError з reason (M7), кінець(помилка) |
| D4 | M5 отримано до таймауту T2 | M6 SubscriptionCreated(id), кінець(успіх) | SaveTimeoutError (M7) (PR2), кінець (помилка) |

## Повідомлення

| ID | Відправник - Одержувач | Зміст | Якщо є відповідь | Якщо відповіді немає |
|---|---|---|---|---|
| M1 | SubscriptionForm - SubscriptionService | createSubscription(userId, city, radius) | Сервіс починає перевірки (відповідь на M1 надходить як M6 або M7) | Форма не отримує M6/M7: поведінка на боці UI не визначена (виходить за межі процесу) |
| M2 | SubscriptionService - CityCatalog | findCityByName(city) | M3: City(id, name) або null, далі D2 | Таймаут T1, D1 = "ні": ServiceUnavailableError, підписка не створюється (PR1) |
| M3 | CityCatalog - SubscriptionService | City(id, name) або null | Далі D1 і D2 | Пізня відповідь після T1 ігнорується (PR3) |
| M4 | SubscriptionService - SubscriptionRepository | save(userId, cityId, radiusKm) | M5: Subscription(id) | Таймаут T2, D4 = "ні": SaveTimeoutError; стан запису невідомий (PR2) |
| M5 | SubscriptionRepository - SubscriptionService | Subscription(id) | Далі M6 | Дивитися M4 |
| M6 | SubscriptionService - SubscriptionForm | SubscriptionCreated(id) | Форма показує "Підписку створено" | N/A (кінець процесу) |
| M7 | SubscriptionService - SubscriptionForm | Помилка: ServiceUnavailableError, CityNotFoundError, InvalidRadiusError, SaveTimeoutError (CityNotFoundError і InvalidRadiusError несуть reason) | Форма показує showError() з текстом за типом і reason | N/A (кінець процесу) |

Таймаути (припущення): NFR5 обмежує обробку запиту 3 секундами, тому T1 + T2 <= 3с; пропонується T1 = 1с і T2 = 1,5с (0,5с запасу). Значення потрібно підтвердити.

### Відсутність відповіді

Передумова Gherkin "довідник міст доступний" не каже, що робити при таймауті. Тому поведінку без відповіді визначено окремими вимогами (EARS), виведеними з NFR5:

| id | Вимога |
|---|---|
| PR1 | Коли SubscriptionService не отримує відповідь M3 від CityCatalog протягом T1, система не повинна створювати підписку і повинна повернути ServiceUnavailableError. |
| PR2 | Коли SubscriptionService не отримує відповідь M5 від SubscriptionRepository протягом T2, система не повинна повідомляти про успішне створення підписки, повинна повернути SaveTimeoutError з повідомленням, що створення не підтверджено, і не повинна повторювати збереження автоматично. |
| PR3 | Коли відповідь M3 або M5 надходить після спливу T1 або T2 відповідно, система повинна ігнорувати цю відповідь. |
| PR4 | Система повинна задавати T1 і T2 так, щоб T1 + T2 <= 3с (NFR5). |

PR2 забороняє автоматичний повтор, бо після SaveTimeoutError невідомо, чи підписку збережено, і повтор міг би створити дублікат.

### Типи помилок і тексти

Помилки M7 побудовано як ієрархію: ValidationError (загальний тип зі scenario1) має два види, InvalidRadiusError і CityNotFoundError. Кожен вид несе reason, за яким SubscriptionForm вибирає точний текст з EARS (REQ3-REQ7). ServiceUnavailableError і SaveTimeoutError не є видами ValidationError.

| Тип помилки | reason | Коли виникає | REQ | Текст у showError() |
|---|---|---|---|---|
| InvalidRadiusError | NOT_INTEGER | значення не є цілим числом або є від'ємним (текст, дробове, порожнє поле тощо) | REQ5 | "Радіус має бути цілим числом від 5 до 100 км" |
| InvalidRadiusError | TOO_SMALL | ціле число менше 5 | REQ3 | "Радіус має бути не менше 5км" |
| InvalidRadiusError | TOO_LARGE | ціле число більше 100 | REQ4 | "Радіус має бути не більше 100 км" |
| CityNotFoundError | NOT_CHOSEN | значення міста порожнє | REQ6 | "Необхідно обрати місто" |
| CityNotFoundError | NOT_IN_CATALOG | назву не знайдено в довіднику (M3 = null) | REQ7 | "Місто не знайдено у довіднику" |
| ServiceUnavailableError | - | PR1 | - | текст в EARS не визначено |
| SaveTimeoutError | - | PR2 | PR2 | повідомлення, що створення не підтверджено |

Якщо значення радіуса підпадає під кілька причин (наприклад, -3), обирається перша за порядком у таблиці (припущення).


### FORK/JOIN

На початку процесу USER заповнює дві незалежні частини форми паралельно:
- Гілка A: місто (selectCity або enterCity);
- Гілка B: радіус (enterRadius).

Порядок заповнення не визначений. Join спрацьовує, коли обидва поля мають значення (воно може бути хибним, а для міста навіть порожнім), після чого USER підтверджує форму (submitSubscription).

Перевірки на боці SubscriptionService виконуються послідовно, як у sequence-діаграмах: спочатку пошук міста (M2, M3), потім validateRadius(radius) лише якщо місто знайдено.