# Полные примеры Script v1

Каждый пример — полный исходник отдельного проекта. Пример можно вставить в редактор целиком. Перед запуском замените демонстрационные адреса и идентификаторы ресурсов значениями вашего проекта. Секретные значения задавайте в настройках подключений.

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

Перед запуском настройте секрет с ключом `crm_api` и укажите разрешённый адрес HTTPS. Сценарий отправляет обращение и сохраняет поле `id` из ответа. Сообщение пользователю не ждёт ответа CRM.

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

Перед запуском выберите кассу для проекта и подставьте её ключ вместо `cashbox_example`. Сценарий показывает кнопку оплаты после того, как провайдер подготовит страницу, и подтверждает покупку после получения события об оплате.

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
    billing.checkout(paymentKey: order, paymentAccountKey: cashbox_example, checkoutType: one_time, description: $title, amount: $price, currency: RUB)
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

## Обычная оплата и подписной тариф Prodamus

Подключите в кабинете тестовую кассу Prodamus и выберите её для проекта. Замените `cashbox_prodamus` фактическим ключом выбранной кассы, `123` ID тарифа Payform, сумму и описание ожидаемыми значениями. Настройте деморежим, фиксированную цену и период списаний в Payform. Сумма первой оплаты и всех автосписаний должна совпадать с `amount`, без меняющейся скидки. Обработчик в блоке после оплаты доступен для последующих подтверждённых событий. Автоматическая обработка очередного списания зависит от получения подписанного исходного ref и явного признака успеха. Их наличие требуется подтвердить на действующей форме Prodamus.

```text
language "saydone-script/1"
project prodamus_demo(name: "Оплата", locale: "ru")
funnel main {
  block start {
    on.message(command: start, priority: true)
    message.send(text: "Выберите оплату")
    message.button(value: once, label: "Разовая оплата") => once
    message.button(value: tariff, label: "Подписка") => tariff
    on.event(value: PAYMENT_SUCCEEDED, paymentKey: order) => paid
  }
  block once {
    billing.checkout(paymentKey: order, paymentAccountKey: cashbox_prodamus, checkoutType: one_time, description: "Разовая оплата", amount: 120.00, currency: RUB)
    on.event(value: CHECKOUT_CREATED, paymentKey: order) => pay
    on.event(value: CHECKOUT_CREATE_FAILED, paymentKey: order) => failed
    on.event(value: PAYMENT_SUCCEEDED, paymentKey: order) => paid
  }
  block tariff {
    billing.checkout(paymentKey: order, paymentAccountKey: cashbox_prodamus, checkoutType: recurring_contract, subscription: 123, description: "Подписка", amount: 120.00, currency: RUB)
    on.event(value: CHECKOUT_CREATED, paymentKey: order) => pay
    on.event(value: CHECKOUT_CREATE_FAILED, paymentKey: order) => failed
    on.event(value: PAYMENT_SUCCEEDED, paymentKey: order) => paid
  }
  block pay {
    message.send(text: "Перейдите к оплате")
    message.button(label: "Оплатить", action: hosted_checkout, row: 1)
    on.event(value: PAYMENT_SUCCEEDED, paymentKey: order) => paid
  }
  block paid {
    message.send(text: "Оплата подтверждена")
    on.event(value: PAYMENT_SUCCEEDED, paymentKey: order) => paid
  }
  block failed {
    message.send(text: "Не удалось создать ссылку")
    on.event(value: PAYMENT_SUCCEEDED, paymentKey: order) => paid
  }
}
```

## Условие, отмена напоминания и переход между воронками

Кнопка «Подтвердить» сохраняет вычисленное число и переводит пользователя в другую воронку. Кнопка «Отмена» удаляет значение и отменяет расписание с ключом `reminder` в текущем выполнении, если оно было создано.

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
