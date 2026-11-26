# Примеры JSON V1

Каждый файл `.bundle.json` содержит полный `SayDoneAuthoringBundleV1` с приёмочными сценариями. Файлы с фрагментами показывают отдельные действия и не заменяют полный исходник.

| Пример | Что показывает |
|---|---|
| `simple-menu.bundle.json` | стабильные ключи, семантические `choice`/`url`, псевдонимы, приёмочные сценарии и квалификация |
| `lead-application.bundle.json` | Telegram-бот для заявки: `DataField`, типизированный ввод с повтором и тайм-аутом, `Conditions`, `RuleSet`, `SafeTransform`, статический `Subflow`, контент и активы, контакт, HTTP и триггеры |
| `minimal/routing.bundle.json` | `command`, `fallback` и статический параметр запуска в отдельном небольшом Bundle |
| `minimal/typed-input.bundle.json` | один `DataField` и типизированный числовой ввод |
| `minimal/logic.bundle.json` | Conditions, `RuleSet`, `Subflow` и `SafeTransform` в отдельном квалифицированном пути |
| `minimal/http.bundle.json` | контролируемый `HTTP_REQUEST` и один типизированный результат |
| `COMPLETENESS_MATRIX_V1.json` | соответствие конструкций примерам, правилам и способам исправления |
| `lead-application.patch.template.json` | отдельный фрагмент `Patch` для исправления; проверка дрейфа привязывает его заполнители к точной версии и контрольной сумме снимка перед валидацией |
| `schedule-cancel.fragment.json` | отдельный статический шаблон `schedule`/`cancel`; проверка дрейфа компилирует его в минимальный корректный `Bundle` |

Не копируйте привязки заполнителей из шаблона `Patch`. Получайте версию и
контрольную сумму только из текущей проверки или описания, как указано в
[протоколе диалога](../../docs/AUTHORING_CHAT_PROTOCOL_V1.md).
