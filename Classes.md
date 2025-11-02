# Component

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| isLoaded | `boolean` | `readonly` | * `Component` `load` 여부 |
| root | `root` | `readonly` | * 현재 `Component`를 호출 한 `Document` 또는 `Component` 객체 |
| action | `action` | `readonly` | * `EventListener`에 할당 할 `data-sce-action`을 정의한 `action` |
| allAction | `action` | `readonly` | * `Component`에서 사용할 모든 `action` |
| css | `string` | `readonly` | * `ShadowRoot`에 적용 할 `style`을 정의한 `css`문자열 |
| el | `Component` \| `ShadowRoot` | `readonly` | * `html`을 `render`하는 `Component` 또는 `ShadowRoot` 객체 |

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| init |  | `Promise<void>` |  | * `Component`가 할당 될 때 실행한다. |
| updateEvent |  | `void` |  | * `Component`객체의 `action`에 정의한 이벤트들의 `eventListener`를 갱신한다. <br><br> * `removeEventListener` -> `addEventListener` <br><br> * `eventListener`를 갱신 후 실행할 `callback` 정의. |
| addEvent |  | `void` |  | * `Component`객체의 `action`에 정의한 이벤트를 `addEventListener`에 적용할 시 실행할 `callback`. |
| removeEvent |  | `void` |  | * `Component`객체의 `action`에 정의한 이벤트를 `removeEventListener`에 적용할 시 실행할 `callback`. |
| afterRender |  | `void` |  | * `rendering`이후 실행 할 `callback` |
| render |  | `string` \| `void` |  | * 화면에 `render`할 html 문자열을 반환한다. |
| destroy |  | `void` |  | * `Component`가 제거될 때 혹은 `state`가 변경되어 다시 `rendering`을 하기 이전에 실행할 `callback` |
| setState\<T extends object> |  | `State<T>` |  | * `arg`를 `state`로 갖는 `State`객체를 반환한다. |
|  | state | `T` | `require` |  |
| getParams |  | `URLSearchParams` |  | * 현재 페이지의 `URLSearchParams`객체를 반환한다. |
| connectedCallback |  | `void` |  | * `Component`가 `connected`될 때 실행할 `callback` |
| disconnectedCallback |  | `void` |  | * `Component`가 `disconnected`될 때 실행할 `callback` |
| adoptedCallback |  | `void` |  | * `Component`가 새로운 `document`로 이동되었을 때 실행할 `callback` |
| attributeChangedCallback |  | `void` |  | * `Component`의 `observedAttributes`가 변경 될 때 실행할 `callback` |
|  | target | `string` | `require` |  |
|  | oldValue | `string` | `require` |  |
|  | newValue | `string` | `require` |  |
| updateAttribute |  | `void` |  | * `Component`의 `attributeChangedCallback`가 실행 될 때 실행 할 `callback` |
|  | target | `string` | `require` |  |
|  | oldValue | `string` | `require` |  |
|  | newValue | `string` | `require` |  |

## Static properties

| Property |  |  |  |
| --- | --- | --- | --- |
| observedAttributes | `string[]` | `readonly` | * `Component`의 `attributeChangedCallback`를 실행하기 위해 추척할 `attributes` |

---

# State\<T extends object>

## Constructor

| Parameter |  |  |  |
| --- | --- | --- | --- |
| state | `T` | `require` |  |
| callback | `() => void` | `require` |  |

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| set |  | `void` |  | * `target`을 수정한다. |
|  | arg0 | `T` \| `keyof T` | `require` |  |
|  | arg1 | `T[keyof T]` | `optional` |  |
| get |  | `T` \| `T[keyof T]` |  | * `target`을 반환한다. |
|  | arg | `keyof T` | `optional` |  |

---

# Interceptor

## Static properties

| Property |  |  |  |
| --- | --- | --- | --- |
| interceptor | `interceptor[]` | `readonly` | * `simple-custome-element`에 사용할 `interceptor` 배열 객체 |

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| append |  | `void` |  | * `simple-custome-element`에 사용할 `interceptor`을 추가 한다. |
|  | interceptor | `interceptor` \| `interceptor[]` | `require` |  |

---

# Plugin

## Static properties

| Property |  |  |  |
| --- | --- | --- | --- |
| plugin | `plugin[]` | `readonly` | * `simple-custome-element`에 사용할 `plugin` 배열 객체 |

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| append |  | `void` |  | * `simple-custome-element`에 사용할 `plugin`을 추가 한다. |
|  | plugin | `plugin` \| `plugin[]` | `require` |  |

---

# Register

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| element | `element[]` | `readonly` | * `customElement.define`을 실행 시 사용할 `element` |

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| preHandle |  | `void` |  | * `customElement.define` 이전에 실행할 `callback` |
| postHandle |  | `void` |  | * `customElement.define` 이후에 실행할 `callback` |