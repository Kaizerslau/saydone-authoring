# Внешние маршруты SayDone Language

`external.route` сопоставляет exact normalized semantic input с logical block.
В новом authoring один Project source содержит несколько Funnel по DEC-0213.
Маршруты связывают их logical block keys внутри общей composition; отдельные
версии Funnel выбирать не требуется. См. [полный пример](./examples/multi-funnel-routing.c2)
и [порядок авторинга](./LANGUAGE.md#единый-project-и-несколько-funnel).
Существующие runtime правила точного выбора ниже сохраняются. Provider/integration ограничиваются только явно
написанными условиями, а технический route index не является ручным назначением
Funnel к каналу.
Ниже показаны изолированные top-level declarations: в текущей production grammar
весь named call, включая аргументы, должен быть записан на одной строке.

```text
external.route gift(kind: text, value: gift, target: sales.open_gift)
```

Это generic route: provider и integration не участвуют. Provider-aware вариант
может ограничиться `provider`, если достаточно проверить принадлежность каналу:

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

Unknown fact/version/payload fail closed через `C2ProviderFactRegistryV2`.
Нельзя придумывать `deeplink=true`: используются только факты, доказанные и
зарегистрированные provider adapter.

Lifecycle связывает logical target с server-owned stable `blockId` через
`bindC2ExternalRouteIndexV2`. Runtime index не содержит исходник SayDone Language и сортируется по
`routeKey`; source order не имеет смысла.

Внутри funnel `next`, `on.event` и `on.command` принимают только local block
key. Для cross-funnel перехода event/command сначала направляют в local
transient block с `saveState: false`, а уже он выполняет
`route other_funnel.block`.

Разрешение строгое:

- один match → CN-1D `ResolvedExactTargetApplicationServiceV1`;
- ноль matches + active flow → existing current-block path;
- ноль matches без active flow → `unhandled`;
- два и более matches → `ambiguous`, без fallback и исполнения.

Priority, first match, latest wins, hidden specificity, regex, contains, fuzzy
и similarity отсутствуют. Доказуемый overlap отклоняется до compile; оставшаяся
runtime ambiguity fail closed.

Telegram `/start` и `/start gift` — ordinary normalized input, не `START`, не
restart и не mandatory entry. Callback candidate не допускается в generic
external route: без active authorized continuation он остаётся stale/ignored.

При однозначном authored route существующий Flow переходит к exact target текущей опубликованной версии даже после удаления старого блока. Flow ID, история и неиспользуемые значения сохраняются. Pending effects, payments, assets и timers сами по себе не блокируют навигацию. Значение проверяется при фактическом использовании; continuation ограничена областью исполнения. Точная политика — DEC-0216 и раздел «Независимая навигация» ниже.

В переходной production-схеме Telegram ingress включает neutral V2 routing
только когда для current deployment существует опубликованный immutable route
index. Отсутствующий index означает, что V1 artifact продолжает существующий
legacy path; это не создаёт route по умолчанию. Callback независимо от наличия
index всегда остаётся в отдельном G1 authorization path.


### История compatibility admission

Прежние blanket guards и exact typed-input manifest comparison описаны в DEC-0214/DEC-0215 и EVID-0444/EVID-0446. Эти admission clauses заменены DEC-0216; они не являются текущим требованием к авторскому маршруту. Исторические canonical records сохранены без изменения.

## Независимая навигация — DEC-0216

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
