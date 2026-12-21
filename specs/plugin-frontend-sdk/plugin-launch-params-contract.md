# Контракт передачи LaunchParams

## 1. Назначение

Контракт определяет структуру LaunchParams, правила формирования контекста на Backend платформы, его хранение в Host и обмен между Host и plugin UI.

В [спецификации v2.0](plugin-frontend-sdk-spec-v2.0.md) один метод `getLaunchParams()` обслуживает оба режима. Базовые поля предназначены для интерфейса. В расширенном режиме сервер плагина проверяет предъявленный токен и полномочия пользователя.

## 2. Модель данных

```typescript
export interface LaunchParams {
  call: {
    /** Идентификатор текущего звонка. */
    id: string;
    /** Отображаемое название звонка/комнаты. */
    name: string;
  };
  user: {
    id: string;
    displayName: string;
    photoUrl?: string;
    isGuest: boolean;
  };
  session: {
    id: string;
  };
}
```

| Путь | Тип | Обязательность | Источник | Описание |
|---|---|---|---|---|
| `call.id` | `string` | Да | Данные звонка | Идентификатор текущего звонка. |
| `call.name` | `string` | Да | Данные звонка | Отображаемое название звонка/комнаты. |
| `user.id` | `string` | Да | Серверная сессия пользователя | Идентификатор пользователя платформы. |
| `user.displayName` | `string` | Да | Данные участника | Имя для отображения. |
| `user.photoUrl` | `string` | Нет | Серверный профиль пользователя | URL фотографии пользователя. |
| `user.isGuest` | `boolean` | Да | Серверная сессия пользователя | Признак неавторизованного гостя. |
| `session.id` | `string` | Да | Сессия участника | Идентификатор конкретного участия. |

Расширенный ответ содержит все поля `LaunchParams` и дополнительные поля на верхнем уровне.

```typescript
export interface SecureLaunchParams extends LaunchParams {
  schemaVersion: 2;
  pluginId: string;
  activationId: string;
  roomId: string;
  runtimeCallId: string;
  subjectId: string;
  identity: { kind: 'account' | 'personal-member' | 'session'; identified: boolean };
  platformRole: string;
  platformPermissions: Readonly<Record<string, boolean>>;
  apiBaseUrl: string;
  accessToken: string;
  expiresAt: string;
}
```

## 3. Правила идентификаторов

- `user.id` идентифицирует пользователя и может совпадать на нескольких устройствах.
- `session.id` идентифицирует конкретное участие в звонке.
- Параллельные подключения одного пользователя должны иметь разные `session.id`.
- Временный reconnect должен сохранять `session.id`, если это продолжение того же участия.
- Новое независимое участие получает новый `session.id`.
- `call.id` общий для всех участников звонка. В расширенном ответе он совпадает с `runtimeCallId`. Идентификатор комнаты `roomId` может сохраняться между звонками.
- `activationId` — UUID запуска плагина. Серверный субъект `subjectId` может отличаться от `user.id`.

## 4. Пример JSON

```json
{
  "call": {
    "id": "room-123",
    "name": "Команда разработки"
  },
  "user": {
    "id": "user-789",
    "displayName": "Александр",
    "photoUrl": "https://cdn.example.com/users/user-789/avatar.jpg",
    "isGuest": false
  },
  "session": {
    "id": "session-device-a"
  }
}
```

## 5. Компоненты и формирование контекста

Платформа определяет параметры звонка и подключения. Хост сопоставляет их с полями контракта, проверяет полноту и согласованность. При выходе участника хост очищает контекст.

## 6. Передача контекста плагину

SDK отправляет запрос родительскому окну через `postMessage`, передавая один порт нового `MessageChannel`. При расширенном запуске SDK указывает точный доверенный `hostOrigin`. Базовый запрос без секретов допускает `*`. Хост проверяет источник и отвечает только через переданный порт.

## 7. Формат сообщений

```typescript
interface Envelope {
  schemaVersion: 2;
  requestId: string;
  nonce: string;
}

type GetLaunchParamsMessage = Envelope & {
  type: 'PluginGetLaunchParams';
} & (
  | { activationId?: never; documentNonce?: never }
  | { activationId: string; documentNonce?: string }
);

interface LaunchParamsResultMessage extends Envelope {
  type: 'PluginGetLaunchParamsResult';
  data: LaunchParams | SecureLaunchParams;
}

interface LaunchParamsErrorMessage extends Envelope {
  type: 'PluginGetLaunchParamsError';
  error: {
    code: 'INVALID_REQUEST' | 'CONTEXT_NOT_READY' | 'UNSUPPORTED_PROTOCOL'
        | 'ACCESS_DENIED' | 'HOST_UNAVAILABLE';
  };
}
```

Для каждого вызова SDK генерирует `requestId` и `nonce` независимо из 32 случайных байт каждый, в base64url без дополнения. Ответ повторяет оба значения. Если хост требует подтверждения документа, SDK передаёт значение `documentNonce` из метатега `plugin-document-nonce`. Хост проверяет его до выдачи токена.

## 8. Жизненный цикл

1. Хост открывает интерфейс плагина в iframe.
2. Плагин создаёт клиент и вызывает `getLaunchParams()`.
3. Хост возвращает базовые поля либо расширенный ответ после проверки доступа.
4. SDK проверяет версию, идентификаторы и данные, затем закрывает порт.
5. Для обновления токена плагин повторяет вызов на том же клиенте. При завершении работы вызывает `destroy()`.

## 9. Ошибки и ограничения

Если обязательные данные временно недоступны, хост возвращает `CONTEXT_NOT_READY`. SDK передаёт причину в `PluginSdkError.hostCode`. При отказе в расширенном запуске SDK не запрашивает базовый ответ автоматически.

Токен хранится в памяти и передаётся только в заголовке Authorization доверенного API. При изменении привязки или истечении срока действия SDK отклоняет ответ. См. [структуру SDK и обработку ошибок](plugin-frontend-sdk-structure.md).
