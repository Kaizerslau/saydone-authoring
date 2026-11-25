# Полные примеры Script v1

Эти примеры создают отдельные Project. Замените тестовые адреса и логические ключи на настроенные в вашем Project.

## Сбор обращения и аналитика

```text
language "saydone-script/1"
project lead(name: "Заявка", locale: "ru")
field name(type: text, scope: user, label: "Имя")
field score(type: number, scope: flow, label: "Баллы")
funnel lead {
  block start {
    on.message(command: start, priority: true)
    message.send(text: "Как вас зовут?")
    input.capture(type: text, field: name) => complete
  }
  block complete {
    data.set(field: score, value: 10)
    analytics.track(event: "lead_received", properties: [step: "complete"], fields: [name: $name, score: $score])
    message.send(text: "Спасибо, $name")
  }
}
```

## HTTP-запрос

До включения настройте credential с ключом `crm_api` и разрешённый HTTPS endpoint.

```text
language "saydone-script/1"
project crm_demo(name: "CRM", locale: "ru")
field note(type: text, scope: flow, label: "Обращение")
field crm_id(type: text, scope: user, label: "Идентификатор")
http crm(method: POST, endpoint: "https://example.test/customer", idempotency: provider_key, credential: crm_api, mode: bearer, body: [note: note])
funnel main {
  block start {
    data.set(field: note, value: "Обращение")
    http.request(resource: crm, result: response)
    http.save(field: crm_id, path: "/id", result: response)
    message.send(text: "Запрос отправлен")
  }
}
```

## Напоминание

```text
language "saydone-script/1"
project reminder(name: "Напоминание", locale: "ru")
funnel main {
  block start {
    schedule.create(id: reminder, value: 30m, target: notify)
    message.send(text: "Напомню через полчаса")
  }
  block notify {
    message.send(text: "Напоминание")
  }
}
```

## Разовая покупка

До включения подключите PaymentAccount с ключом `merchant` к Project.

```text
language "saydone-script/1"
project billing_demo(name: "Покупка", locale: "ru")
field title(type: text, scope: flow, label: "Заказ")
field price(type: text, scope: flow, label: "Цена")
funnel main {
  block start {
    on.event(value: CHECKOUT_CREATED, paymentKey: order) => pay
    on.event(value: CHECKOUT_CREATE_FAILED, paymentKey: order) => failed
    data.set(field: title, value: "Покупка")
    data.set(field: price, value: "120.00")
    billing.checkout(paymentKey: order, paymentAccountKey: merchant, checkoutType: one_time, description: $title, amount: $price, currency: RUB)
  }
  block pay {
    on.event(value: PAYMENT_SUCCEEDED, paymentKey: order) => paid
    message.send(text: "Оплатите покупку")
    message.button(label: "Оплатить", action: hosted_checkout, row: 1)
  }
  block failed { message.send(text: "Не удалось подготовить оплату") }
  block paid { message.send(text: "Оплата подтверждена") }
}
```

## Условие, отмена напоминания и переход между Funnel

Первый выбор сохраняет число и передаёт управление другой Funnel. Второй удаляет значение и отменяет напоминание текущего Flow.

```text
language "saydone-script/1"
project choices(name: "Выбор", locale: "ru")
field count(type: number, scope: flow, label: "Количество")
funnel orders {
  block start {
    message.send(text: "Выберите действие")
    message.button(value: confirm, label: "Подтвердить", row: 1) => save
    message.button(value: cancel, label: "Отмена", row: 1) => cancel
  }
  block save {
    let total = (0.1 + 0.2) * 10
    if $total > 0 { data.set(field: count, value: $total) }
    next support.done
  }
  block cancel {
    data.unset(field: count)
    schedule.cancel(id: reminder)
    message.send(text: "Отменено")
  }
}
funnel support {
  block done { message.send(text: "Принято") }
}
```
