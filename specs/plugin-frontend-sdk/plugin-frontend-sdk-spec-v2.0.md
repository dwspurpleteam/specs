# Frontend Plugin SDK — спецификация v2.0

[Структура SDK](plugin-frontend-sdk-structure.md) · [Контракт LaunchParams](plugin-launch-params-contract.md)

Версия SDK — 0.2.0. Версия протокола запуска — 2.

Хост — приложение, которое открывает интерфейс плагина в iframe. SDK работает внутри этого iframe. Хост сопоставляет данные своей ВКС с полями общего контракта. Плагину не нужно знать, как ВКС хранит участников, называет роли или выдаёт токены.

В обоих режимах плагин вызывает `getLaunchParams()`. Режим определяется при создании клиента.

| Задача | Инициализация | Результат |
| --- | --- | --- |
| Показать название звонка и имя участника | `init()` | `Promise<LaunchParams>` |
| Вызвать API плагина от имени участника | `init({ hostOrigin, pluginId, activationId })` | `Promise<SecureLaunchParams>` |

## Публичный API

Импортируйте `init` и `PluginSdkError` из `@dwspurpleteam/plugin-frontend-sdk`. Клиент работает в браузере внутри iframe.

| Параметр `init(options)` | Назначение |
| --- | --- |
| `timeoutMs` | Положительное конечное число миллисекунд ожидания одного ответа. По умолчанию 5000 |
| `window` | Окно для тестирования. По умолчанию используется текущее окно |
| `hostOrigin` | Точный HTTPS origin родителя из доверенной конфигурации, без пути и завершающего слеша |
| `pluginId` | Ожидаемый идентификатор плагина из конфигурации приложения |
| `activationId` | UUID конкретной активации плагина |

Последние три параметра передаются вместе для расширенного запуска. Каждый вызов `getLaunchParams()` создаёт независимый запрос. Допускается до 32 одновременных запросов на экземпляр. После `destroy()` для повторного запуска создайте новый экземпляр.

## Пример 1. Показать имя участника

Код выполняется как TypeScript-модуль внутри iframe. При прямом открытии страницы без родительского окна запрос завершится с `INVALID_OPTIONS`.

```ts
import { init, PluginSdkError } from '@dwspurpleteam/plugin-frontend-sdk';

const sdk = init();
try {
  const { call, user } = await sdk.getLaunchParams();
  document.title = `${call.name} · ${user.displayName}`;
} catch (error) {
  document.title = error instanceof PluginSdkError
    ? error.hostCode ?? error.code
    : 'Ошибка запуска';
} finally {
  sdk.destroy();
}
```

Пример базового ответа

```json
{
  "call": { "id": "call-42", "name": "Планирование" },
  "user": { "id": "u-17", "displayName": "Анна", "isGuest": false },
  "session": { "id": "session-83" }
}
```

`call.id` идентифицирует конкретный звонок, `user.id` — пользователя для отображения, `session.id` — текущее подключение участника. Все значения строковые, кроме логического `isGuest`. Допускается необязательная строка `user.photoUrl`. Базовый ответ не содержит токена и не подтверждает полномочия для серверных операций.

Для всех участников одного звонка `call.id` одинаков. Один пользователь может подключаться с разных устройств с тем же `user.id`. Каждое независимое подключение получает собственный `session.id`. При восстановлении того же подключения идентификатор сохраняется.

## Пример 2. Загрузить состояние опроса

В примере хост передаёт UUID активации в URL страницы. Адрес родительского приложения, идентификатор плагина и ожидаемый адрес API берутся из доверенной конфигурации. Замените демонстрационные значения на свои. Путь `/state` относится к API этого примера.

```ts
import { init, PluginSdkError } from '@dwspurpleteam/plugin-frontend-sdk';

const activationId = new URL(document.baseURI).searchParams.get('activationId');
if (!activationId) throw new Error('Missing activationId');

const sdk = init({
  hostOrigin: 'https://host.example.com',
  pluginId: 'poll',
  activationId
});

async function loadState() {
  const { apiBaseUrl, accessToken } = await sdk.getLaunchParams();
  if (apiBaseUrl !== 'https://plugins.example.com/poll/api/v1') {
    throw new Error('Unexpected API destination');
  }

  return fetch(`${apiBaseUrl}/state`, {
    headers: { Authorization: `Bearer ${accessToken}` },
    credentials: 'omit',
    redirect: 'error'
  });
}

try {
  let response = await loadState();
  if (response.status === 401) response = await loadState();
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const state = await response.json();
  document.title = state.title;
} catch (error) {
  if (!(error instanceof PluginSdkError)) throw error;
  console.error(error.hostCode ?? error.code);
} finally {
  sdk.destroy();
}
```

При первом HTTP 401 пример один раз повторяет GET с новым токеном. При отказе в доступе клиент не переходит на базовый запуск. Храните токен в памяти, не пишите его в журнал и не передавайте через URL. При нескольких запросах используйте тот же экземпляр SDK и вызывайте `destroy()` при завершении работы плагина.

## Расширенный ответ

В дополнение к `call`, `user` и `session` на верхнем уровне возвращаются следующие поля.

| Поля | Тип и назначение |
| --- | --- |
| `schemaVersion` | Число 2 |
| `pluginId`, `activationId` | Идентификатор плагина и UUID его активации |
| `roomId`, `runtimeCallId` | Строковые идентификаторы комнаты и текущего звонка. Второй совпадает с `call.id` |
| `subjectId` | Подтверждённый сервером идентификатор субъекта в рамках запуска |
| `identity` | Объект с `kind` из `account`, `personal-member`, `session` и логическим `identified`, равным false только для `session` |
| `platformRole`, `platformPermissions` | Строка роли и словарь логических разрешений. Сервер проверяет права на каждую операцию |
| `apiBaseUrl` | Доверенный абсолютный HTTPS-адрес API без логина, пароля, query, fragment и завершающего слеша |
| `accessToken`, `expiresAt` | Непрозрачный токен и время окончания действия в RFC 3339 |

Повторный вызов запрашивает новый токен. Роль и права могут обновляться. SDK отклоняет просроченный ответ и смену плагина, активации, комнаты, звонка, сессии, субъекта или адреса API. Для другой сессии создайте новый клиент.

## Протокол для разработчика хоста

1. SDK создаёт отдельный `MessageChannel` и передаёт `port2` родителю через `window.parent.postMessage`. Для расширенного режима `targetOrigin` строго равен доверенному HTTPS origin хоста. Базовый запрос без секретов допускает `*`.
2. Хост проверяет `event.source` по `contentWindow` нужного iframe, происхождение документа согласно правилам встраивания, версию, форму сообщения и наличие ровно одного порта. Запрос без порта игнорируется.
3. Для расширенного запроса хост подтверждает документ, активную регистрацию, участника и права. Одного `event.source` недостаточно после навигации. Если хост использует доказательство документа, SDK читает его из `<meta name="plugin-document-nonce">` и передаёт как `documentNonce`. Хост не выдаёт токен без требуемого подтверждения. Способ проверки и подготовки страницы определяет хост.
4. Хост отправляет один ответ через переданный порт и закрывает его. При навигации и смене сессии хост отбрасывает устаревшие ответы. SDK принимает ответ только через `port1` и закрывает порт при завершении запроса.

Каждое сообщение содержит `type`, `schemaVersion: 2`, `requestId` и `nonce`. SDK независимо генерирует два последних значения из 32 случайных байт каждое и кодирует в base64url без дополнения. Хост возвращает их без изменений.

| Тип сообщения | Остальные поля |
| --- | --- |
| `PluginGetLaunchParams` | Нет в базовом режиме. В расширенном передаются `activationId` и при наличии `documentNonce` |
| `PluginGetLaunchParamsResult` | `data` с параметрами соответствующего режима |
| `PluginGetLaunchParamsError` | `error.code` со значением `INVALID_REQUEST`, `CONTEXT_NOT_READY`, `UNSUPPORTED_PROTOCOL`, `ACCESS_DENIED` или `HOST_UNAVAILABLE` |

## Структура SDK

| Модуль в `src/` | Ответственность |
| --- | --- |
| `index.ts` | Публичные экспорты пакета |
| `sdk.ts` | Инициализация клиента, выбор режима и завершение работы |
| `bridge.ts` | Передача порта, таймауты, закрытие запросов и проверка привязки при обновлении |
| `types.ts` | Типы параметров, клиента и ошибок |
| `validation.ts` | Проверка полей базового ответа |
| `secure-launch.ts` | Формат сообщений, проверка версии, идентификаторов и расширенных данных |

## Ошибки и приёмка

- Неполная тройка параметров расширенного запуска даёт `INVALID_OPTIONS`. Отсутствие MessageChannel или Web Crypto даёт `UNSUPPORTED_HOST`.
- Ошибка хоста даёт `HOST_ERROR` с причиной в `hostCode`. Неверные поля, чужая активация, несовпадение `requestId` или `nonce` дают `INVALID_RESPONSE`.
- Ответ через окно не завершает запрос. По истечении `timeoutMs` (по умолчанию 5000 мс) SDK возвращает `HOST_RESPONSE_TIMEOUT`.
- `destroy()` прерывает ожидание и запрещает новые запросы с ошибкой `SDK_DESTROYED`.
- Проверьте запуск без токена, выдачу и обновление токена, отказ при смене документа или сессии и закрытие iframe во время ожидания.
