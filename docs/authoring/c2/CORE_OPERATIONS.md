# Операции и переходы C2

Используйте общие операции без префикса конкретного канала. Отдельные операции Telegram перечислены ниже.

<!-- c2-operation-signatures:start -->
- `analytics.track(event: ..., [properties: ...], [fields: ...])`;
- `billing.checkout(paymentKey: ..., paymentAccountKey: ..., checkoutType: ..., description: ..., amount: ..., currency: ..., [buyerEmail: ...], [receiptItemName: ...], [receiptVatCode: ...], [receiptPaymentMode: ...], [receiptPaymentSubject: ...], [receiptMeasure: ...])`;
- `message.send(text: ... | content: ..., [chatId: ...], [buttonLabel: ...], [buttonAction: ...])`;
- `telegram.sendPhoto(fileId: ...)`;
- `telegram.sendVideo(fileId: ...)`;
- `telegram.sendVideoNote(fileId: ...)`;
- `data.set(field: ..., value: ...)`;
- `data.unset(field: ...)`;
- `rules.apply(ruleSet: ...)`;
- `http.request(resource: ..., result: ...)`;
- `http.save(field: ..., path: ..., result: ...)`;
- `schedule.create(id: ..., after: ... | at: ..., target: ..., [replace: ...])`;
- `schedule.cancel(id: ...)`;
- `subflow.call(subflow: ..., then: ..., [inputMappings: ...], [returnMappings: ...])`;
<!-- c2-operation-signatures:end -->

Квадратные скобки здесь обозначают необязательный аргумент, `|` — выбор ровно
одного аргумента. Это условная запись сигнатуры, а не синтаксис исходника.
Каждый вызов записывается на одной строке. Для полного исходника используйте [готовые примеры](./examples/README.md).

Операции проверяются по exact именам аргументов, типам, references и допустимому
контексту. Compiler принимает `C2ValidatedSemanticRevisionV2`, где raw source text
отсутствует, и переиспользует существующий BotSpec compiler, DataFields,
RuleSets, HTTP, schedules, subflows, effects и `BotPackageV1`.

У `billing.checkout` ключи identity (`paymentKey`, `paymentAccountKey`,
`checkoutType`, `currency`) всегда статичны. `description`, `amount`,
`buyerEmail` и поля одной фискальной позиции принимают literal либо явную ссылку
`$data_field`. Это существующая DataField binding-модель, а не выражения:
арифметика, interpolation и provider-prefixed аргументы не поддерживаются.
Отсутствующее или некорректное значение завершает конкретный checkout до вызова
provider. Пример двух продуктов с одним checkout —
[dynamic-checkout.c2](./examples/dynamic-checkout.c2).

SayDone фиксирует данные покупки при первом выполнении команды. При повторе той же операции поля заново не считываются. Кнопка `hosted_checkout` получает URL только из подтверждённого `CHECKOUT_CREATED` для этой операции. `PAYMENT_SUCCEEDED` продолжает сценарий только после подтверждённой оплаты с совпадающим `paymentKey`. Не указывайте в исходнике учётные данные провайдера, произвольную ссылку оплаты, полномочия клиента или денежные выражения.

Для разовой оплаты используйте `checkoutType: one_time`. Этот сценарий не описывает подписки Prodamus, управление заявками на вступление в Telegram, напоминания с учётом прав доступа, окончание доступа, льготный период или его отзыв. Не добавляйте для них конструкции, которых нет в справочнике.

`input.capture(...) => local_block`, `on.text(...) => local_block` и
`message.button(...)` с необязательной локальной целью `=> local_block` — структурный ввод, exact text и
модификатор последнего сообщения, а не новые effect-producing операции.
Их сигнатуры и ограничения — в [LANGUAGE](LANGUAGE.md#базовый-диалог).

`telegram.sendPhoto`, `telegram.sendVideo` и `telegram.sendVideoNote` —
единственные provider-specific отправки в этом слое. Каждая принимает literal
Telegram `file_id` длиной 1–1024 без control characters; это не URL, не
SayDone asset и не upload/download mechanism. Compiler помещает значение в
обычный durable `SEND_CONTENT` outbox с уже pinned destination, retry и
idempotency. Необходима server-resolved Telegram capability
`telegram.file_id_media`; отсутствие capability завершается fail-closed.
Пример — [telegram-file-id-media.c2](examples/telegram-file-id-media.c2).

`next local_block` и `on.event`/`on.command` задают локальный control flow.
`route other_funnel.block` — структурный cross-funnel transfer существующей
composition boundary. Если standalone compilation не имеет exact composition,
compiler возвращает `c2.compile.internal_route_requires_composition`, а не
угадывает target или создаёт второй runtime.

`saveState:true` используется по умолчанию и допускает durable position.
`saveState:false` запускает transient chain; если она не достигает stateful
block, CN-1D завершает invocation без искусственного active flow.


## Подтверждение оплаты после навигации

Billing сохраняет оплату независимо от текущего блока и реакции C2. Авторская реакция `on.event(name: PAYMENT_SUCCEEDED, paymentKey: course) => done` выбирается в текущей опубликованной логике: разместите такой handler во всех блоках, из которых нужна реакция на `course`, в том числе в меню, куда ведёт `/start`. Существующего `on.event` достаточно; platform-wide automatic subscription нет. В остальных блоках отсутствие handler означает отсутствие авторского действия. `paymentKey` — ключ исходного checkout, private result сохраняет также exact paymentExecutionId; новая навигация не переназначает старый платёж новому checkout.

В кабинете автоматически виден один системный факт `PAYMENT_SUCCEEDED, paymentKey: course` в достоверно связанном диалоге. Это не Telegram send и не результат reducer. Полный последний authenticated webhook показывается owner в системных данных Entity одним readonly значением; `field`/`data.set` не нужны. Он не входит в C2 DataView/AI context/исходящие сообщения. Отсутствие causal диалога не мешает Billing и не создаёт фиктивную переписку.

Photo/video принимают optional `text` или `content` для caption и последующие `message.button`. VideoNote поддерживает кнопки без caption. Каждая операция создаёт один SEND_CONTENT с закреплённой доставкой. Лимиты приведены в LANGUAGE.md, обработка старой кнопки через `on.callback` — в ROUTING.md.

Статическая HTTPS URL-кнопка: `message.button(label: "Открыть сайт", url: "https://example.com")` без перехода; можно смешивать с choice-кнопками и задавать `row` для всех кнопок. См. [пример](examples/url-buttons.c2). Checkout URL остаётся исключительно trusted runtime результатом.
