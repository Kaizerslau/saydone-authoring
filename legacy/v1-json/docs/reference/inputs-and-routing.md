# Ввод и маршрутизация

<a id="routing"></a>

<a id="start-payloads"></a>

<a id="typed-inputs"></a>

`input` описывает типизированный ввод в обычном блоке. `save` — объявленный
`DataField` для записи, `run` — статический логический блок после успешного ввода.

```json
{
  "input": {
    "type": "number",
    "save": "team_size",
    "run": "classify",
    "invalid": { "run": "ask_team_size", "maxAttempts": 2, "exhaustedRun": "input_exhausted" },
    "timeout": { "after": "10m", "run": "timed_out" }
  }
}
```

Поддерживаемые `type`: `text`, `number`, `email`, `phone`, `telegram_contact`.
Для проверки, повтора, исчерпания попыток и тайм-аута указывайте обычные блоки. Эти переходы не могут напрямую вызвать `Subflow` или вернуть управление из него.
`telegram_contact` сочетается с `request_contact` на том же логическом пути.

Статическая маршрутизация:

```json
{
  "startPayloads": { "partner": "partner_menu" },
  "on": [
    { "command": "help", "run": "help" },
    { "text": { "equalsAny": ["Помощь"], "trim": true, "ignoreCase": true }, "run": "help" }
  ],
  "fallback": { "run": "unmatched" }
}
```

Параметр запуска совпадает с заданным значением целиком. Регулярные выражения и извлечение частей значения не поддерживаются. Ключи команд статичны; суффикс имени пользователя Telegram —
часть формата команды в Telegram. В исходном описании указывайте только команду. Более точные псевдонимы и
`on.text` маршруты проверяются до общего типизированного ввода; сам общий ввод
не создаёт неоднозначности. `START`, `TEXT_RECEIVED`, `COMMAND_RECEIVED`,
`UNKNOWN_INPUT` никогда не являются публичным `on.event`.

Порядок: контролируемый жизненный цикл `START` → параметр запуска → `entry` →
точная команда → псевдоним кнопки → точный текст → общий ввод → `fallback` блока →
`fallback` потока или всего бота → необработанный случай.
