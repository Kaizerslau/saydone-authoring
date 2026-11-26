# Маршрутизация C2

`external.route` связывает точное нормализованное значение входа с блоком проекта. Маршрут может вести в любую воронку того же исходника. При необходимости ограничьте маршрут каналом или конкретным подключением. Вызов `external.route` должен быть записан на одной строке. [Пример двух воронок](./examples/multi-funnel-routing.c2)

```text
external.route gift(kind: text, value: gift, target: sales.open_gift)
```

Этот маршрут подходит для любого канала и подключения. Чтобы ограничить маршрут Telegram, добавьте `provider`.

```text
external.route telegram_event(kind: event, value: registration, provider: telegram, target: events.registration)
```

`integration` добавляют только для привязки к конкретной integration, а
зарегистрированный typed fact — только когда route действительно опирается на
provider-specific факт. Например, Telegram `/start gift` выражается так:

```text
external.route telegram_gift(kind: text, value: gift, provider: telegram, fact: telegram.bot_command, factVersion: 1, factValue: "{\"arguments\":\"gift\",\"command\":\"start\",\"startParameterCandidate\":\"gift\"}", target: sales.open_gift)
```

Полные copy-ready examples, проверяемые production parser, доступны в
[examples](./examples/).

Неизвестные факт, версия или значение отклоняются. Вместо вымышленных параметров вроде `deeplink=true` используйте только зарегистрированные факты канала.

SayDone связывает маршрут с устойчивым идентификатором блока при публикации. Порядок маршрутов в исходнике не влияет на выбор.

Внутри воронки `next`, `on.event` и `on.command` указывают на локальный блок. Для перехода по событию или команде в другую воронку укажите промежуточный блок с `saveState: false` и выполните в нём `route other_funnel.block`.

Если подходит ровно один маршрут, SayDone выполняет целевой блок. Если маршрутов нет, продолжается обработка в текущем блоке активного сценария. Если активного сценария нет, результат — `unhandled`. При двух и более совпадениях результат — `ambiguous`, без перехода и выполнения. Порядок объявления, приоритет, регулярные выражения, совпадение по части строки и приблизительный поиск не используются. Проверка отклоняет пересечения, которые можно обнаружить в исходнике.

Telegram `/start` и `/start gift` — ordinary normalized input, не `START`, не
restart и не mandatory entry. Callback candidate не допускается в generic
external route: без active authorized continuation он остаётся stale/ignored.

При однозначном authored route существующий Flow переходит к exact target текущей опубликованной версии даже после удаления старого блока. Flow ID, история и неиспользуемые значения сохраняются. Pending effects, payments, assets и timers сами по себе не блокируют навигацию. Значение проверяется при фактическом использовании; continuation ограничена областью исполнения. Подробности описаны в разделе «Переход при уже открытом сценарии».

В переходной production-схеме Telegram ingress включает neutral V2 routing
только когда для current deployment существует опубликованный immutable route
index. Отсутствующий index означает, что V1 artifact продолжает существующий
legacy path; это не создаёт route по умолчанию. Callback независимо от наличия
index всегда остаётся в отдельном G1 authorization path.


## Переход при уже открытом сценарии

Однозначный `external.route` текущей опубликованной композиции исполняет указанную существующую цель в том же Flow. Удалённая прежняя позиция, старые поля/счётчики и pending effects, checkout, assets или timers сами по себе не запрещают переход. ID, история и значения сохраняются; изменения делает только исполняемая логика. `/start` — обычный input, без implicit restart. При отсутствии маршрута нужен существующий stable block текущей композиции; historical fallback и угадывание цели не появляются.

Текущая операция проверяет только используемые значения. Malformed читаемый counter или несовместимое значение дают `runtime_counter_invalid`/`runtime_data_value_invalid`; независимый следующий route остаётся доступен. Старые continuation frames сохраняются, но `return` из новой области исполнения отклоняется как `runtime_continuation_unavailable`. Это не reset/migration переменных. Явный reset scope:flow пока отдельная future idea.

Committed effects сохраняют origin версии/контента/подключения. Навигация не меняет их получателя, не отменяет и не повторяет работу. Для старых pending effects без explicit origin первый transition атомарно фиксирует прежний resolver pin Flow (version, deployment, effective content, integration). Это сохраняет ранее действовавшее разрешение эффекта; первоначальная creation provenance задним числом не заявляется. Новые эффекты получают собственный explicit origin.

## Явный обработчик ранее показанной кнопки

`message.button(key: help, label: "Помощь")` объявляет callback-кнопку. В блоке назначения `on.callback(key: help)` принимает нажатия всех авторизованных кнопок с ключом `help` в активной композиции. У одного блока может быть несколько таких объявлений для разных ключей.

```c2
block support {
  on.callback(key: help)
  on.callback(key: contact)
  message.send(text: "Чем можем помочь?")
}
```

У ключа может быть одно правило входа в композиции. Пересечение с origin-bound обработчиком для той же кнопки отвергается. Компилятор связывает правило с каждым конкретным origin, поэтому совпадение ключа не даёт полномочий. При отсутствии явного правила действует локальный `=> target`, если он задан. Если обе цели отсутствуют, авторизованное нажатие получает ACK, Flow и эффекты не меняются.

Формы с `=>` сохраняют привязку к одному origin:

```c2
on.callback(key: support) => support
on.callback(key: support, funnel: main, block: menu) => support
on.callback(key: support, funnel: main, block: menu, message: 2) => support
```

Короткая форма допустима только для единственного origin. `funnel` и `block` задаются вместе. `message` — номер authored отправки (`message.send`, photo, video, videoNote) с единицы внутри блока, включая отправки без кнопок. Он различает одинаковые ключи в нескольких сообщениях одного блока. Невалидная ссылка, неоднозначный origin и два явных обработчика одной кнопки отвергаются при проверке C2.

Цель после `=>` разрешается в области объявления обработчика. Уникальный явный `on.callback` определяет переход для выбранной кнопки во всех позициях, включая её блок отправки. Для остальных кнопок действуют прежние локальные переходы. При отсутствии обоих вариантов Flow остаётся на месте. Flow identity, context и поля сохраняются. Переход из subflow сохраняет его старые continuation frames и отделяет их от новой навигации. Нужен активный Flow и успешная tenant/Entity/Integration и version-aware authorization. Давность сообщения сама по себе не влияет на выбор.

После публикации другой C2 версия/привязка остаётся существенной: старый key не переназначается на произвольную новую кнопку. Удаление или структурное rekeying origin может сделать старое нажатие unhandled/rejected. Совпадение подписи или logical key само по себе не даёт authority. Кнопки subflow могут использовать короткую ссылку при однозначности; qualifier `funnel/block` адресует Funnel, не subflow. Неоднозначный subflow origin требуется устранить уникальным authored key.

Полные примеры: [вход по ключу](examples/callback-entry.c2), [старое меню](examples/old-menu-callback.c2), [выбор конкретного origin](examples/qualified-callback.c2).
