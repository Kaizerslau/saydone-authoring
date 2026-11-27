# Машинная справка SayDone Language C2

Версия языка: `saydone-r2/1`.

Верхний уровень: `registry`, `project`, `field`, `content`, `http`, `ruleset`,
`funnel`, `subflow`, `provider`, `external.route`.

Внутри `block`: зарегистрированные операции, `saveState`, `next`, `route`,
`on.event`, `on.command`, `on.callback`, `on.text`, `input.capture`, `message.button`.

Каждое именованное объявление, операция и команда управления занимают одну строку. Неизвестную конструкцию, аргумент или ссылку SayDone отклоняет с диагностикой. Произвольный код, регулярные выражения и приблизительный поиск не поддерживаются.

`input.capture` поддерживает `text`, `number`, `email`, `phone`, `telegram_update`.
`telegram_update` сохраняет JSON одного доверенного сообщения Telegram (текст, контакт или медиа) в текстовое поле. Лимит — 4096 символов. Нажатия кнопок и прочие обновления этим способом не принимаются. `on.text` сопоставляет точный текст в текущем блоке. `message.button` использует стабильный ключ, независимый от надписи и данных Telegram. `external.route` точно сопоставляет нормализованный внешний вход. Канал и подключение ограничивают маршрут, только если указаны явно.

Для `buttonAction` допустимо только `hosted_checkout`. Платёжную ссылку выдаёт SayDone после подтверждения создания оплаты. Указывать её или платёжные данные в исходнике нельзя. При недоступности нужной возможности операция отклоняется.

`telegram.sendPhoto(fileId: ...)`, `telegram.sendVideo(fileId: ...)` и `telegram.sendVideoNote(fileId: ...)` принимают только Telegram `file_id` в виде строкового литерала. Требуется возможность `telegram.file_id_media` и получатель, которого SayDone определяет и закрепляет перед отправкой. Ссылка на файл и произвольный вызов провайдера здесь не поддерживаются.


Медиа-сигнатуры: `telegram.sendPhoto(fileId, text? | content?)`, `telegram.sendVideo(fileId, text? | content?)`, `telegram.sendVideoNote(fileId)`. `text` и `content` взаимоисключающие. Следующие команды `message.button` относятся к этому же сообщению с медиа. Подпись — до 1024 декодированных скалярных значений Unicode. Динамические значения проверяются после формирования текста; подпись не разбивается и не обрезается.

Обычная статическая HTTPS-ссылка задаётся `message.button(label: "Открыть сайт", url: "https://example.com", row: 1)` без перехода. Её можно сочетать с кнопками обратного вызова, указывая `row` для всех. См. `examples/url-buttons.c2`. Для `hosted_checkout` сохраняется проверка связи ссылки с доверенным `CHECKOUT_CREATED`.

`on.callback(key)` внутри блока задаёт вход в него для всех разрешённых исходных кнопок с данным ключом. Локальная цель `message.button` после `=>` необязательна. Прежняя форма `on.callback(key, funnel?, block?, message?) => local_block` выбирает одну исходную кнопку. `funnel`/`block` задаются парой, `message` — положительный порядковый номер команды отправки в исходнике. Явное правило имеет приоритет над локальным, пересечения явных правил отвергаются. [Маршрутизация](ROUTING.md) · [Пример](examples/callback-entry.c2)

Структурированная справка: [mediaCallbackReference в COMPLETENESS_MATRIX.json](COMPLETENESS_MATRIX.json).
