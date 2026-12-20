# Frontend SDK 0.2.0 и протокол запуска v2

Эта редакция заменяет описание запуска v1, включая платформенные изменения и устройство транспорта. Хост и плагины обновляются вместе. Старые ответы через window и протокол PluginGetLaunchContext не поддерживаются.

## Публичный API

- Attendance вызывает `init().getLaunchParams()`. Результат содержит `call: { id, name }`, `user: { id, displayName, photoUrl?, isGuest }` и `session: { id }`. Все поля строковые, кроме логического isGuest. В Meet call.id равен SID звонка, session.id соответствует identity локального участника.
- Quiz вызывает `init({ hostOrigin, activationId, pluginId: 'quiz' }).getLaunchParams()`. Приложение получает activationId из URL и задаёт доверенный HTTPS origin родителя из конфигурации. Неполная тройка параметров приводит к INVALID_OPTIONS. При отказе нет перехода к базовому режиму.
- Расширенный ответ сохраняет базовые поля и добавляет на верхнем уровне schemaVersion (2), pluginId, activationId (UUID), roomId, runtimeCallId (равен call.id), subjectId, identity ({ kind, identified }), platformRole, platformPermissions (словарь boolean), apiBaseUrl, accessToken и expiresAt (RFC 3339). kind принимает account, personal-member или session. Для session identified=false. user.id служит для отображения, subjectId подтверждается сервером.
- Каждый повторный вызов в расширенном режиме запрашивает новый токен. SDK отклоняет просроченный ответ и смену плагина, активации, комнаты, звонка, сессии, субъекта или API. Роль и права могут обновляться. destroy() закрывает порты, прерывает ожидание и запрещает новые запросы.

## Обмен

SDK создаёт новый MessageChannel на вызов и передаёт port2 родителю через window.parent.postMessage. Для расширенного режима targetOrigin строго равен hostOrigin. Для базового запроса без секретов допускается *. Ответ приходит только через port1. Хост проверяет event.source по contentWindow конкретного iframe и наличие ровно одного порта. Порт закрывается при завершении, ошибке, уничтожении или таймауте (по умолчанию 5 секунд).

| Сообщение | Дополнительные поля |
| --- | --- |
| PluginGetLaunchParams | В базовом режиме отсутствуют. В расширенном требуются activationId и после подготовки документа documentNonce |
| PluginGetLaunchParamsResult | data с параметрами соответствующего режима |
| PluginGetLaunchParamsError | error.code из INVALID_REQUEST, CONTEXT_NOT_READY, UNSUPPORTED_PROTOCOL, ACCESS_DENIED, HOST_UNAVAILABLE |

Каждое сообщение содержит type, schemaVersion=2, requestId и nonce. Последние два значения независимо генерируются из 32 случайных байт в base64url без padding. Хост возвращает их без изменений. SDK проверяет оба, версию и форму данных. Ошибки хоста дают HOST_ERROR, некорректный ответ INVALID_RESPONSE, отсутствие ответа HOST_RESPONSE_TIMEOUT. Запрос без порта игнорируется.

## Интеграция Meet

Базовый режим открывает обычный iframe и не обращается за токеном. Для обоих режимов sandbox разрешает scripts и downloads без allow-same-origin. Origin null сам по себе не подтверждает документ. В расширенном режиме Meet проверяет источник, активацию и доказательство документа. При первом обращении без доказательства Meet закрывает порт без токена, загружает зарегистрированный HTML без переадресации и cookies, добавляет base и meta plugin-document-nonce и устанавливает srcdoc. Новый документ отправляет запрос заново. При навигации незавершённые ответы отбрасываются.

Meet берёт pluginId и URL из выбранной регистрации Manager. Публичный API располагается по пути api/v1/ относительно каталога frontend.url-web. В apiBaseUrl передаётся канонический HTTPS адрес без завершающего слеша, query и fragment. Токен используется в памяти только для Authorization на этом API. Backend проверяет активную регистрацию, участника и права. Манифест не предоставляет сервисных полномочий.

## Приёмка

Проверить базовый запуск без выдачи токена и srcdoc, расширенный запуск и обновление, отказ при неверном документе, чужой активации, изменённой сессии, несовпадении nonce или requestId, истечении срока и закрытии iframe. Ответ через window не завершает запрос.
