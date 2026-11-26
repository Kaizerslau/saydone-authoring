# Приёмочные сценарии и квалификация

<a id="acceptance"></a>

В `acceptance` опишите, что делает пользователь и что бот должен сделать в ответ. В `qualification` сопоставьте требования со сценариями. В обоих разделах используйте ключи блоков и полей данных из исходного описания.

```json
{
  "acceptanceVersion": 1,
  "scenarios": [{
    "key": "start", "description": "Старт открывает меню",
    "steps": [{ "type": "start" }, { "type": "expectBlock", "block": "menu" }]
  }]
}
```

Обычные значения `type` шага: `start`, `command`, `text`, `contact`, `button`,
публичный `event`, `scheduledEvent`, `processEffects`, `advanceClock`, `restart` и
проверки `expectBlock`, `expectTransition`, `expectContext`, `expectMessage`,
`expectEffects`, `expectBusinessEvent`, `expectSchedule`, `expectNoPendingWork`.
Каждый упомянутый блок, действие или `DataField` должен существовать в исходном
описании. Не используйте сгенерированные идентификаторы состояний, правил, эффектов,
обратных вызовов или базы данных либо
синтаксис `ScenarioV2`.

Для каждого пути из `qualification` укажите хотя бы один сценарий. SayDone выполняет сценарии и проверяет, что они покрывают требования. Добавляйте сценарии к исходному описанию до его компиляции.
