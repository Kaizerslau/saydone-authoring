# SayDone Script v1

SayDone Script v1 — исходный язык автоматизаций Project. В кабинете нового проекта выберите SayDone Script v1, сохраните исходник, выполните Check, затем Publish и Enable. При изменении черновика повторите Check перед публикацией. Publish создаёт новую версию, Enable включает выбранную проверенную публикацию.

```text
language "saydone-script/1"
project greeting(name: "Приветствие", locale: "ru")
field name(type: text, scope: user, label: "Имя")

funnel welcome {
  block start {
    on.message(command: start, priority: true)
    message.send(text: "Как вас зовут?")
    input.capture(type: text, field: name) => greet
  }
  block greet {
    message.send(text: "Привет, $name")
  }
}
```

Project содержит объявления DataFields и одну или несколько Funnel. Funnel содержит блоки. Первым входом при отсутствии другого приоритетного маршрута служит первый блок первой Funnel. Имена Project, Funnel, block, field и local — стабильные идентификаторы.

[Полные примеры](script/examples.md) показывают сбор данных, Analytics, HTTP, расписания и оплату. Фрагменты ниже показывают отдельные конструкции: добавляйте их внутрь полного Project в соответствующее место.

[Машиночитаемый указатель операций](script/index.json) помогает найти соответствующий раздел.

## Указатель возможностей

| Что нужно сделать | Конструкции | Раздел |
| --- | --- | --- |
| Хранить или удалить значение | `field`, `data.set`, `data.unset` | Данные и вычисления |
| Вычислить результат или выбрать ветку | `let`, присваивание, `if`, `else if`, `else` | Данные и вычисления |
| Отправить сообщение, медиа или кнопку | `message.send`, `telegram.sendPhoto`, `telegram.sendVideo`, `telegram.sendVideoNote`, `message.button`, `content` | Telegram Messaging |
| Перейти или обработать вход | `next`, `on.message`, `on.event`, `input.capture` | Переходы и события; команды; Billing |
| Запланировать или отменить исполнение | `schedule.create`, `schedule.cancel` | Durable schedules |
| Выполнить интеграцию | `http`, `http.request`, `http.save` | Контролируемый HTTP |
| Создать оплату | `billing.checkout`, `action: hosted_checkout` | Billing |
| Записать бизнес-событие | `analytics.track` | Бизнес-события Analytics |

При ошибке Check исправьте указанные конструкцию и позицию в черновике, повторите Check и только после успешной проверки переходите к Publish и Enable. Проверьте заранее настройки Telegram, HTTP-ресурсов и PaymentAccount, используемых исходником. Check и Publish не отправляют сообщения и не выполняют сетевые запросы сценария.

## Данные и вычисления

Объявляйте поля `field key(type: text|number|boolean, scope: flow|user, label: "...")`. Flow-поля относятся к текущему Flow, user-поля — к пользователю внутри Project. Читайте поле как `$key`; `data.set(field: key, value: ...)` записывает его, а `data.unset(field: key)` удаляет значение. Отсутствующее значение читается как `null`. Значение `null` можно явно записать. Доступен результат предшествующей записи в том же блоке.

`let total = 0.1 + 0.2` объявляет локальную переменную блока, `total = $total + 1` меняет её значение. Имя local не может совпадать с именем поля. Используйте скобки, арифметику `+ - * /`, сравнения, `and` и `or` в допустимых типизированных выражениях. Условия выполняются последовательно в исходном порядке, `and` и `or` останавливаются после определения результата. `if`, `else if`, `else` выбирают первую истинную ветку. Объявляйте locals вне условных веток.

Number использует точную десятичную арифметику. Допускается до 20 целых и 36 дробных цифр. Деление округляет до 18 дробных знаков по ROUND_HALF_UP. Деление на ноль и выход за диапазон вызывают ошибку. Операции выполняются в исходном порядке. Если блок завершается ошибкой, его незавершённые изменения и эффекты откатываются.

## Переходы и события

`next block` переходит к блоку той же Funnel, `next funnel.block` — к блоку другой Funnel в том же Project. Не создавайте синхронный цикл. В блоке допустима одна авторская отправка, включая все ветки условий. Callback-кнопки следуют непосредственно за отправкой.

## Telegram Messaging в клиентском lifecycle

```text
language "saydone-script/1"
project guide(name: "Справка", locale: "ru")
field caption(type: text, scope: flow, label: "Подпись")
content intro(text: "<b>$caption</b>", format: telegram_html, required: [caption])

funnel main {
  block start {
    data.set(field: caption, value: "Обзор")
    telegram.sendPhoto(fileId: "AgAC_example", content: intro)
    message.button(value: play, label: "Видео", row: 1) => play
    message.button(label: "Сайт", url: "https://example.com", row: 1)
  }
  block play {
    telegram.sendVideo(fileId: "BAAC_example", text: "Инструкция")
    message.button(value: circle, label: "Кружок") => circle
  }
  block circle {
    telegram.sendVideoNote(fileId: "DQAC_example")
  }
}
```

`message.send` принимает `text` или `content`. У photo и video эти аргументы задают необязательный caption. Video note принимает `fileId` и может сопровождаться inline-кнопками. `fileId` — буквальный идентификатор файла Telegram для выбранной Integration. Ссылки и загрузку файлов через этот аргумент Check отклоняет.

В `text` доступны строковый литерал и ссылка на Text. Объявленный Content поддерживает `plain`, `telegram_html` и `telegram_markdown_v2` в допустимых подмножествах renderer. В шаблоне `$name` выводит Text и Number, `$$` задаёт знак доллара. Number выводится канонической десятичной строкой без округления, экспоненты, локализации или разделителей тысяч. Самостоятельная ссылка `text: $name` по-прежнему требует Text. Если указан `required`, он перечисляет используемые подстановки. Разрешение имён выполняется в блоке отправки. Renderer экранирует динамические значения для выбранного формата. Предел текста Telegram — 4096 символов, caption — 1024 после учёта entities.

У всех кнопок одного сообщения `row` либо отсутствует, либо указан явно. Явные строки начинаются с 1 и идут по порядку без пропусков. Пределы SayDone — 100 кнопок на сообщение и 8 на строку. Без `row` каждая кнопка получает свою строку. HTTPS-кнопка открывает сайт и не порождает callback. Callback сохраняет точный origin доставленного сообщения.

Каждый блок допускает одну authored-отправку по всем его веткам. Операция сохраняет значения текста или caption при достижении отправки, а Messaging использует зафиксированные параметры из outbox. Последующая ошибка блока отменяет staged результат. При действующем допуске кнопка доставленной версии работает после Publish новой версии. Отзыв полномочий при Enable приводит к отказу кнопке с сохранением Flow pin.

## Durable schedules

```text
let delay = 30m
schedule.create(id: reminder, value: $delay, target: notify)
schedule.create(id: launch, value: datetime "2026-11-20T14:30Z", target: notify, replace: true)
schedule.cancel(id: reminder)
```

У `schedule.create` один аргумент времени `value`. Duration задаёт относительную задержку от зафиксированного времени попытки B. `datetime "…Z"` и `datetime "…+03:00"` обозначают абсолютный момент. Date означает полночь выбранной даты, Time — сегодня в часовом поясе Project. DateTime без offset также использует Project timezone. Несуществующее или неоднозначное локальное время останавливает атомарный блок. Временные значения можно сохранять в locals и выбирать по условию. Вычисление Duration использует целые миллисекунды, положительная задержка ограничена действующим пределом scheduler в 365 суток.

Срок `dueAt <= now` делает запись готовой к обработке обычным Worker. Нулевая или отрицательная Duration может дать такой срок. Обработка начинается после commit.

`id` задаёт слот внутри конкретного Flow. Повтор create без `replace: true` сохраняет активный срок и target. Replace отменяет активную запись и создаёт новое поколение. Cancel работает в том же слоте. Порядок create/cancel в блоке сохраняется. Ошибка следующей инструкции отбрасывает подготовленные intents. Лимит authored-отправок применяется к каждому блоку отдельно.

Publish сохраняет источник и executable. Runtime B записывает `SCHEDULE_EVENT` с точным сроком, ключом, поколением и stable target из authored Project/Funnel/block. Worker сверяет claim, срок и полномочия, закрепляет совместимый deployment и выполняет целевой блок через тот же Flow commit. Смена Project generation отзывает старый допуск. Publish сохраняет существующие timers и не меняет их срок. Usage использует действующие O30/O31/O32; операции целевого блока учитываются при исполнении.


## Временные выражения

Литералы: `date "2026-11-20"`, `time "14:30"`, `datetime "2026-11-20T14:30Z"`; примеры Duration — `30m`, `1h`, `1d` и `-1h`. Доступны `DateTime + Duration`, `DateTime - Duration` и `DateTime - DateTime`. Результат разности — Duration со знаком. Date сравнивается как календарная дата, Time как время суток, DateTime как абсолютный момент. Секунды по умолчанию равны нулю. Для локальной формы нужен часовой пояс Project. Используется такой же resolver, как при вычислении срока таймера. Пропущенное или повторённое локальное время даёт позиционную ошибку. Арифметика Duration выполняется над точным числом секунд, `1d` равен 24 часам. Итоговый DateTime проверяется на диапазон и передаётся в обычный Scheduler.

## Контролируемый HTTP в Runtime B

```text
http crm(method: POST, endpoint: "https://crm.example.test/leads",
  idempotency: provider_key, credential: crm_api, mode: bearer,
  body: [name: customer_name])

http.request(resource: crm, result: created)
http.save(field: lead_id, path: "/id", result: created)
```

`http` объявляет статический ресурс в исходнике Project. Endpoint должен пройти действующий bounded HTTPS contract. GET работает с `idempotency: none`, POST — с `provider_key`. Список `body` сопоставляет именованные параметры POST с объявленными DataFields. `credential` содержит логический ключ в SecretStore Organization и задаётся вместе с режимом `bearer` или `x_api_key`. Check валидирует декларацию и ссылки. Worker разрешает активный credential и endpoint перед сетью. Действующие лимиты, DNS/IP-проверки, запрет редиректов и маскирование диагностик принадлежат HTTP egress.

`http.request` фиксирует значения DataFields в месте достигнутой команды. `result` связывает запрос с `http.save` в исполняемой области того же блока. Имя доступно в аргументе `result` сохранения. Обе команды работают и внутри выбранной ветки. Save требует writable `flow` или `user` DataField и допустимый JSON Pointer к именованному полю. У одного запроса до 32 уникальных путей и целей. Правило одной authored-отправки сообщения действует независимо от HTTP.

После commit обычный Worker исполняет `HTTP_REQUEST`. Один dispatch учитывается как O28. Каждое успешное сохранение учитывается отдельно как O29 по exact request/result binding. Валидные сохранения остаются в силе при ошибке соседнего пути или типа. Number допускает значения, представимые как точное безопасное целое. HTTP egress проверяет исходный JSON-токен до сохранения и отклоняет несовместимое число для соответствующего mapping.

Поздний ответ проверяется по существующей authority, первоначальному claim и Privacy fences. Неопределённый исход удерживает исходный attempt до допустимого proof. Check и Publish сохраняют выбранный compiler provenance, immutable resource references, operation identities и response mappings. Check, Publish и Enable сами сеть не запускают.

## Приём свободного текста в Telegram

```text
field name(type: text, scope: user, label: "Имя")

funnel dialogue {
  block waiting {
    message.send(text: "Как вас зовут?")
    input.capture(type: text, field: name) => greet
  }
  block greet {
    message.send(text: "Привет, $name")
  }
}
```

`input.capture` объявляется один раз на верхнем уровне ожидающего блока. Цель после `=>` принадлежит той же Funnel. Блок ожидания не содержит `next`. Поле должно быть объявленным `Text` в scope `flow` или `user`. Переход выполняется только из текущего pinned Flow при принятом `TEXT_RECEIVED` из того же доверенного приватного Telegram-диалога. Сообщение, которое поступило до входа в ожидающий блок, не принимается за ответ на этот блок.

Runtime B убирает внешние пробелы. Пустой или неподходящий ввод оставляет Flow в ожидании без записи поля, перехода или Usage capture. Успешная запись, O21 и целевой блок проходят действующую атомарную границу. Продолжают действовать dedup, STOP, conversation pause, Privacy и commercial admission. `DISABLED` закрывает новые входы. Новое сообщение может продолжить уже открытое ожидание в той же активной версии deployment. После смены deployment старое ожидание не принимает ввод.

## Billing и hosted checkout в Runtime B

```saydone
billing.checkout(paymentKey: course, paymentAccountKey: shop, checkoutType: one_time, description: $title, amount: $price, currency: RUB)
on.event(value: CHECKOUT_CREATED, paymentKey: course) => checkout_ready
on.event(value: CHECKOUT_CREATE_FAILED, paymentKey: course) => checkout_failed
on.event(value: PAYMENT_SUCCEEDED, paymentKey: course) => paid
```

```saydone
block checkout_ready {
  message.send(text: "Перейти к оплате")
  message.button(label: "Оплатить", action: hosted_checkout, row: 1)
  message.button(label: "Условия", url: "https://example.org/terms", row: 1)
  message.button(value: menu, label: "Меню", row: 2) => waiting
  on.event(value: PAYMENT_SUCCEEDED, paymentKey: course) => paid
}
```

`paymentKey`, `paymentAccountKey`, `checkoutType` и `currency` — статические идентификаторы. Поддерживается `one_time` в RUB. Описание, сумма и допустимые поля покупателя и фискальной позиции принимают литерал либо явную ссылку на объявленный DataField. Сумма принимается как десятичный литерал без потери точности либо Text с десятичной суммой или совместимое значение Number из DataField. Billing канонизирует сумму в положительный текст с двумя десятичными знаками без округления. Ссылки разрешаются в месте достигнутой операции. Дальнейшая запись в DataField не меняет покупку. Сумма с дробными копейками, неподходящий чек и несовместимая сумма отклоняются.

При наличии чека автор указывает `buyerEmail`, `receiptItemName`, `receiptVatCode`, `receiptPaymentMode`, `receiptPaymentSubject` и `receiptMeasure`. Checkout фиксирует одну фискальную позицию с количеством 1. Требования и допустимость определяет действующий provider account. Check и Enable проверяют готовность точной привязки PaymentAccount к Project через ограниченную проекцию метаданных. Worker заново проверяет актуальный допуск оплаты перед вызовом провайдера.

Checkout создаёт durable intent `CREATE_CHECKOUT` после успешного вычисления блока. O41 учитывается по действующему Billing/Usage protocol. Подтверждённый результат работы провайдера направляется в текущий Flow по паре `value` и `paymentKey` и полному происхождению checkout execution. Один блок может объявить по одному переходу на пару. Авторский callback не создаёт доверенный платёжный результат. `CHECKOUT_CREATED` разрешает передать ссылку в `action: hosted_checkout` только из точного Billing execution. Обычные URL и callback-кнопки могут сопровождать платёжную кнопку. Ограничение одной authored-отправки и правила `row` действуют для всего блока.

Факт оплаты фиксируется независимо от наличия допустимого обработчика. Для продолжения Flow остаются обязательными текущие authority, Privacy, точные pins и совпадающий обработчик. Однозначный отказ до отправки, например недоступность адаптера, может запустить `CHECKOUT_CREATE_FAILED`. После допуска и сетевой попытки классификация ошибки адаптером сама по себе не доказывает отсутствие checkout. В таком случае Billing сохраняет неопределённый исход для сверки и повторно не создаёт checkout. Checkout и результат выполняются асинхронно через Worker. Script не ждёт сетевого ответа в блоке.

## Команды и текст в SayDone Script v1

```text
block start {
  on.message(command: start, priority: true)
  message.send(text: "Главное меню")
}
block ask_name {
  message.send(text: "Как вас зовут?")
  on.message(text: "Назад") => start
  input.capture(type: text, field: name) => greet
}
```

`on.message` связывает объявление с точной целью. Без стрелки целью служит содержащий блок. После `=>` указывают локальный блок или `funnel.block` того же Project. Ровно один селектор задаёт имя команды либо точный текст. Объявление на верхнем уровне блока с `priority: true` действует во всей разрешённой композиции. Опущенный или ложный `priority` ограничивает объявление текущим блоком.

Для допущенного сообщения порядок такой: приоритетное совпадение, локальное совпадение, затем действующий Text capture. Совпадение на одном уровне должно быть единственным. Check проверяет все Funnel. При неоднозначности исполнение останавливается до изменения позиции, DataFields или создания эффектов. При отсутствии активного Flow и объявленного приоритетного `/start` голая команда `/start` открывает первый блок включённой композиции. У активного Flow такой неявный вход отсутствует. Повторный разрешённый `/start` исполняет цель на текущих данных и сохраняет Flow, Entity, историю, ранее созданные эффекты и таймеры. Повторная доставка того же update сохраняет результат первой обработки.

Селектор без `argument` совпадает с Telegram-командой, чей нормализованный аргумент пуст. Telegram подтверждает команду entity типа `bot_command` с начала сообщения. Строка `/start` без этого факта обрабатывается как текст. Для доверенной команды можно указать точный аргумент.

```text
on.message(command: start, argument: "course", priority: true) => offers.course
```

Аргумент — строковый токен из 1–64 символов `A–Z`, `a–z`, `0–9`, `_` и `-`. Сопоставление учитывает регистр. Telegram-адаптер удаляет внешние пробелы из аргумента. Форма `argument: ""` отклоняется на Check. Пустой аргумент обрабатывает объявление без селектора. Команда с аргументом и голая команда могут иметь разные цели на одном уровне. Одинаковые пары «команда и аргумент» конфликтуют среди приоритетных объявлений всего Project или среди локальных объявлений одного блока. Приоритетный и локальный селекторы могут сосуществовать. Блок выбирается по подготовленному индексу точных ключей.

Telegram передаёт переход по ссылке `?start=course` как команду `/start course`. Ручной ввод той же команды с фактом Telegram даёт тот же маршрут. Неизвестный или недопустимый аргумент завершает вход как `unhandled`: стартовый блок, текстовый обработчик и Text capture его не получают. Опубликованный маршрут с аргументом может открыть Flow в целевом блоке или перевести существующий Flow между Funnel с сохранением Entity, данных, истории и уже зафиксированных эффектов. Подробности формата параметров приведены в [документации Telegram](https://core.telegram.org/bots/features#deep-linking).

Callback продолжает проверку происхождения доставленной кнопки, а платёжные факты обрабатывает доверенный `on.event`. Обычные входы проходят действующие проверки Project, Entity, диалога, состояния, версии и Usage.

## Бизнес-события Analytics

```text
data.set(field: score, value: 10)
analytics.track(
  event: "lead_progress",
  properties: [step: "qualified"],
  fields: [lead_score: $score]
)
data.set(field: score, value: 20)
```

В этом примере Analytics запишет `lead_score` со значением `10`, а в поле останется `20`. Имя события обязательно. Оба списка можно опустить. В `properties` автор задаёт строковые константы, в `fields` связывает ключ с объявленным DataField текущего Project в области `flow` или `user`. Имена свойств уникальны для обоих списков вместе. Check отклоняет зарезервированные имена, неизвестные поля, ссылки на locals и вложенные объекты.

Исполнение выбранной ветки подготавливает один эффект на достигнутую инструкцию. Расход O38, изменения Flow и запись эффекта фиксируются вместе после успешного вычисления и допуска. Worker повторно проверяет полномочия и pin публикации, сохраняет событие и завершает обработку эффекта в одной транзакции. Время события соответствует переходу Flow. В Project Analytics доступно происхождение Script с версией, контрольными суммами и идентификатором операции. Publish и Enable сами по себе событий не создают.
