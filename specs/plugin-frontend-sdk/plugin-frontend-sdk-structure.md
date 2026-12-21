# Frontend Plugin SDK: структура, функции и домены

## 1. Назначение

Документ описывает внутреннюю структуру SDK, публичные функции, используемые домены и примеры интеграции frontend-плагина с Host.

[Спецификация v2.0](plugin-frontend-sdk-spec-v2.0.md) описывает оба режима. SDK работает в iframe плагина. Хост получает данные от платформы и отвечает через выделенный порт. Формат запроса и ответа приведён в [контракте LaunchParams](plugin-launch-params-contract.md).

## 2. Термины и домены

| Домен | Ответственность |
|---|---|
| Plugin UI | Frontend-приложение плагина, загруженное в `iframe`. Использует SDK. |
| Plugin SDK | Клиентская библиотека, формирующая запросы и принимающая ответы Host. |
| Host | Frontend приложения видеоконференций, внутри которого открывается интерфейс плагина (`iframe`). Host располагает контекстом текущего звонка, взаимодействует с платформой и передаёт необходимые данные frontend-плагина. В этом документе `Host` и `Host Frontend` обозначают один и тот же компонент; далее используется название `Host`. |
| LaunchParams | Параметры запуска frontend-плагина, содержащие контекст текущего звонка, пользователя и его конкретного участия в звонке. Платформа формирует их, передаёт в Host, а frontend-плагин получает через SDK. Это контекст UI, а не подтверждение личности или полномочий. |
| SecureLaunchParams | Базовые параметры и подтверждённый контекст запуска с токеном API плагина. |
| Call | Текущий звонок с общим для всех участников `call.id`. |
| Room | Комната, в которой могут последовательно проходить разные звонки. |

| User | Пользователь платформы; идентифицируется `user.id`. |
| Session | Конкретное участие пользователя в звонке; идентифицируется `session.id`. |
| Window bridge | Передаёт порт через `postMessage` и принимает ответ через `MessageChannel`. |

## 3. Структура пакета

```text
plugin-frontend-sdk/
├── package.json
├── README.md
├── src/
│   ├── index.ts          # публичная точка входа
│   ├── sdk.ts            # init и жизненный цикл SDK
│   ├── bridge.ts         # жизненный цикл портов MessageChannel
│   ├── secure-launch.ts  # типы сообщений и проверка протокола v2
│   ├── types.ts          # LaunchParams и публичные типы
│   └── validation.ts     # проверка формы ответа
└── test/
    ├── bridge.test.ts
    ├── secure-bridge.test.ts
    ├── secure-launch.test.ts
    ├── validation.test.ts
    └── sdk.test.ts
```

## 4. Публичный API

```typescript
export interface PluginSdkOptions {
  timeoutMs?: number;
  window?: Window;
  hostOrigin?: string;
  activationId?: string;
  pluginId?: string;
}

export type SecureOptions = PluginSdkOptions &
  Required<Pick<PluginSdkOptions, 'activationId' | 'pluginId' | 'hostOrigin'>>;

export interface PluginSdk<T extends LaunchParams = LaunchParams> {
  getLaunchParams(): Promise<T>;
  destroy(): void;
}

export declare function init(options: SecureOptions): PluginSdk<SecureLaunchParams>;
export declare function init(options?: PluginSdkOptions): PluginSdk;
```

### `init(options)`

`init()` создаёт клиент базового режима. Для расширенного режима задайте вместе `hostOrigin`, `activationId` и `pluginId`. Неполная конфигурация приводит к ошибке при запросе. В обоих режимах доступны таймаут `timeoutMs` и подмена окна `window` для тестов.

### `getLaunchParams()`

Отправляет Host сообщение `PluginGetLaunchParams` и возвращает Promise с проверенными LaunchParams.

Каждый вызов создаёт новый порт и независимые `requestId` и `nonce`. Таймаут по умолчанию составляет 5000 мс. Ошибка хоста преобразуется в `PluginSdkError` с кодом `HOST_ERROR`. Повторный расширенный запрос получает новый токен.

### `destroy()`

Закрывает порты, отклоняет ожидающие запросы и запрещает новые. Вызывается при размонтировании интерфейса плагина.

## 5. Внутренние модули

### `bridge.ts`

Передаёт порт родительскому окну и завершает каждый запрос при ответе, ошибке или таймауте. Для расширенного режима проверяет точный HTTPS origin хоста, ожидаемый плагин, срок действия токена и неизменность привязки при обновлении.

### `validation.ts`

Проверяет, что ответ содержит непустые строки и boolean-поле `isGuest`:

```typescript
function parseLaunchParams(value: unknown): LaunchParams;
```

Проверка формы не является проверкой подлинности. SDK использует данные как контекст запуска.

### `secure-launch.ts`

```typescript
export const SECURE_LAUNCH_MESSAGE_TYPES = {
  request: 'PluginGetLaunchParams',
  result: 'PluginGetLaunchParamsResult',
  error: 'PluginGetLaunchParamsError'
} as const;
```

## 6. Ошибки SDK

```typescript
type PluginSdkErrorCode =
  | 'INVALID_OPTIONS'
  | 'UNSUPPORTED_HOST'
  | 'HOST_RESPONSE_TIMEOUT'
  | 'HOST_ERROR'
  | 'INVALID_RESPONSE'
  | 'SDK_DESTROYED';

declare class PluginSdkError extends Error {
  readonly code: PluginSdkErrorCode;
  readonly hostCode?: string;
  readonly hostMessage?: string;
}
```

SDK не повторяет запрос автоматически. Решение о повторе принимает плагин.

## 7. Пример использования

LaunchParams нужны плагину, чтобы понимать, в рамках какого звонка и для какого пользователя открыт его интерфейс. `user.id` идентифицирует пользователя, а `session.id` отличает конкретное участие, например подключения одного пользователя с нескольких устройств. Плагин может использовать эти идентификаторы в UI и, если это нужно его бизнес-логике, передавать их в запросах к Backend плагина. Backend плагина не должен доверять идентификаторам из браузера без собственной проверки авторизации.

Пример для React с очисткой при размонтировании

```typescript
import { useEffect, useState } from 'react';
import { init, type LaunchParams } from '@dwspurpleteam/plugin-frontend-sdk';

export function useLaunchParams() {
  const [params, setParams] = useState<LaunchParams>();
  const [failed, setFailed] = useState(false);

  useEffect(() => {
    const sdk = init();
    let active = true;
    sdk.getLaunchParams().then(
      result => { if (active) setParams(result); },
      () => { if (active) setFailed(true); }
    );
    return () => {
      active = false;
      sdk.destroy();
    };
  }, []);

  return { params, failed };
}
```

Пример обращения к API с обновлением токена приведён в [спецификации v2.0](plugin-frontend-sdk-spec-v2.0.md).

## 8. Требования к Host

1. Проверить окно отправителя, версию запроса и наличие одного порта.
2. Собрать данные одного подключения. Для расширенного режима дополнительно проверить документ, активацию и доступ пользователя.
3. Вернуть результат или код ошибки через полученный порт, сохранив оба идентификатора запроса.
4. Закрыть порт. Отбросить устаревшие ответы при смене подключения или навигации.

## 9. Тестирование

- Базовый и расширенный запуск, обновление токена.
- Два параллельных запроса с ответами в обратном порядке.
- Игнорирование ответа через окно и отклонение неверных `requestId`, `nonce` и версии.
- Ошибка хоста, таймаут, неполные данные и просроченный токен.
- Отмена ожидающих запросов и запрет новых после `destroy()`.
