# HTTP-запрос через объявленный ресурс

<a id="http-resources"></a>

<a id="http-call"></a>

Объявите ресурс с фиксированным ключом в `httpResources`. Затем вызовите `HTTP_REQUEST` через `call`, указав этот ключ в `resourceKey`.
Исходное описание никогда не содержит значение учётных данных, прямой `fetch`,
произвольные заголовки, сетевой результат или ID поставщика.

```json
{
  "httpResources": {
    "crm_submit": {
      "endpoint": "https://crm.example.test/v1/applications",
      "method": "POST",
      "idempotency": "provider_key",
      "credential": { "reference": "crm_api", "mode": "bearer" },
      "headers": { "content-type": "application/json" },
      "request": { "body": [{ "name": "company", "field": "company_name" }] },
      "response": { "contentType": "application/json", "mappings": [{ "path": "/id", "field": "external_application_id", "type": "text" }] }
    }
  }
}
```

`endpoint` должен быть обычной строкой JSON с абсолютным публичным адресом
`https:`: без Markdown, учётных данных, фрагмента, прямого IP-адреса или локального имени узла.
Допустимы только `GET`/`POST`; POST требует `provider_key`, GET использует
`none`. Заголовки только статические `accept`/`content-type`. Для запроса сопоставьте параметры с объявленными полями данных. Для ответа укажите разрешённые пути JSON Pointer и типы значений. Шаблоны, неявные преобразования типов, повторные записи и динамический ключ ресурса запрещены. Возможные ошибки:
`network`, `timeout`, `http_status`, `response_invalid`, `mapping_failed`.

Эта конструкция не поддерживает входящие вебхуки, произвольные запросы API, сценарии аутентификации и тестовые обращения к действующему сервису.
