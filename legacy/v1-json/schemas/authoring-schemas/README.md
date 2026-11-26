# Схемы JSON V1

Здесь находятся пять версионированных схем для предварительной проверки формы
исходного JSON. Каждая схема использует JSON Schema Draft 2020-12.

| Артефакт | Схема |
|---|---|
| `SayDoneAuthoringBundleV1` | [saydone-authoring-bundle-v1.schema.json](saydone-authoring-bundle-v1.schema.json) |
| `SayDoneAuthoringPatchV1` | [saydone-authoring-patch-v1.schema.json](saydone-authoring-patch-v1.schema.json) |
| `BotSpecV1` | [bot-spec-v1.schema.json](bot-spec-v1.schema.json) |
| `BotAcceptanceSpecV1` | [bot-acceptance-spec-v1.schema.json](bot-acceptance-spec-v1.schema.json) |
| `DataFieldCatalogV1` | [data-field-catalog-v1.schema.json](data-field-catalog-v1.schema.json) |

Схема проверяет структуру JSON. Полная проверка в SayDone также проверяет повторяющиеся ключи, ссылки между частями описания, покрытие приёмочными сценариями и соответствие `Patch` текущей версии исходника.

`saydone-authoring-bundle-v1.schema.json` использует стабильные внешние URN
ссылки на схемы `BotSpecV1`, `DataFieldCatalogV1` и
`BotAcceptanceSpecV1`. Перед проверкой `Bundle` зарегистрируйте в валидаторе JSON Schema все четыре соответствующих файла. Для задания ИИ приложите схемы того формата, который ожидаете в ответе.
