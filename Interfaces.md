# actionItem

| Property |  |  |  |
| --- | --- | --- | --- |
| event | `string` \| `string[]` | `optional` | * `EventListener`에 적용할 `event` <br><br> * 지정되지 않았을 경우 `data-sce-event`의 값 사용 |
| callback\<T extends Event, U extends HTMLElement> | `(ev: T, target: U \| EventTarget, component: Component) => void \| Promise<void>` | `require` | * `EventListener`에 적용할 `callback` |
| option | `EventListenerOptions` | `optional` | * `EventListener`에 적용할 `option` |
| flag | `boolean` | `optional` | * 지정되지 않았을 경우 `data-sce-event` `attribute`를 사용하여 `event`를 지정했는지 여부 |

---

# action

| Property |  |  |  |
| --- | --- | --- | --- |
| `[data_sce_action: string]` | `actionItem[]` | `require` |  |

---

# plugin

| Property |  |  |  |
| --- | --- | --- | --- |
| component | `Component[]` | `optional` | * `Plugin`를 적용할 `Component` <br><br> * 지정되지 않았을 경우 모든 `Component`에 적용 |
| action | `action` | `require` | * `Plugin`으로 추가할 `action` |
| afterRender | `(component: Component) => void` | `optional` | * `render`이후 실행 할 `callback` |
| destroy | `(component: Component) => void` | `optional` | * `destroy` 시 실행 할 `callback` |

---

# interceptor

| Property |  |  |  |
| --- | --- | --- | --- |
| component | `Component[]` | `optional` | * `Interceptor`를 적용할 `Component` <br><br> * 지정되지 않았을 경우 모든 `Component`에 적용 |
| action | `string[]` | `optional` | * `Interceptor`를 적용할 `action`명 <br><br> * 지정되지 않았을 경우 모든 `action`에 적용 |
| preHandle\<T extends Event, U extends HTMLElement> | `(ev: T, target: U \| EventTarget, component: Component) => boolean \| void` | `optional` | * `action`동작 전에 실행 할 `callback` <br><br> * `false` 반환 시 `action` 중단 |
| postHandle\<T extends Event, U extends HTMLElement> | `(ev: T, target: U \| EventTarget, component: Component) => void` | `optional` | * `action`동작 이후 실행 할 `callback` |

---

# element

| Property |  |  |  |
| --- | --- | --- | --- |
| tagName | `string` | `require` | * `simple-custom-element`로 사용할 `Component`의 `tagName` |
| element | `Component` | `require` | * `simple-custom-element`로 사용할 `Component` |