# 옵셔널 체이닝(Optional Chaining) 정리

## 1. 옵셔널 체이닝(Optional Chaining)이란?
옵셔널 체이닝(`?.`)은 **객체, 배열, 함수 등의 속성에 접근할 때, 해당 값이 `null` 또는 `undefined`일 경우 에러 없이 안전하게 처리할 수 있도록 도와주는 문법**입니다.

```js
const user = { profile: null };
console.log(user.profile?.name); // undefined (에러 발생 X)
```

위 코드에서 `user.profile`이 `null`이므로, `?.` 연산자를 사용하여 `user.profile.name` 접근을 방지하고 `undefined`를 반환하도록 합니다.

---

## 2. 옵셔널 체이닝이 **가능한 경우** ✅

### 1️⃣ 객체 속성에 안전하게 접근할 때
```js
const user = { name: "Sunwon", address: { city: "Tianjin" } };
console.log(user.address?.city); // "Tianjin"
console.log(user.address?.zipCode); // undefined
```

### 2️⃣ 배열 요소에 접근할 때
```js
const students = [{ name: "John" }, { name: "Alice" }];
console.log(students[0]?.name); // "John"
console.log(students[2]?.name); // undefined
```

### 3️⃣ 함수 호출 시 안전하게 접근할 때
```js
const obj = { greet: () => "Hello!" };
console.log(obj.greet?.()); // "Hello!"
console.log(obj.sayGoodbye?.()); // undefined (에러 없이 실행됨)
```

### 4️⃣ DOM 요소 찾을 때 (`querySelector` 등과 함께 사용)
```js
buttonMap.forEach((handler, selector) => {
    document.querySelector(selector)?.addEventListener('click', handler);
});
```
- `document.querySelector(selector)`가 `null`이면 `?.`이 동작하여 `addEventListener()` 호출을 방지.
- **메서드 호출에는 사용 가능**

---

## 3. 옵셔널 체이닝이 **불가능한 경우** ❌

### ❌ 1️⃣ 값 할당할 때
```js
columnElement.querySelector('.task-container')?.innerHTML = ''; // ❌ SyntaxError
```
**이유:** `?.`은 **읽기 전용 연산자**이며, `null?.innerHTML = ''` 같은 값 할당이 불가능.

✅ 해결 방법:
```js
const taskContainer = columnElement.querySelector('.task-container');
if (taskContainer) taskContainer.innerHTML = '';
```
또는
```js
columnElement.querySelector('.task-container') && (columnElement.querySelector('.task-container').innerHTML = '');
```

### ❌ 2️⃣ `querySelectorAll()` 같은 NodeList 반환 메서드와 함께 사용
```js
document.querySelectorAll('.item')?.[0]?.textContent; // ❌ 의미 없음
```
`querySelectorAll()`은 항상 `NodeList`를 반환하며, 요소가 없을 경우 **빈 리스트(`[]`)를 반환**하므로 `?.`이 의미 없음.

✅ 해결 방법:
```js
const firstItem = document.querySelectorAll('.item').length ? document.querySelectorAll('.item')[0].textContent : undefined;
```
또는
```js
const firstItem = Array.from(document.querySelectorAll('.item'))?.at(0)?.textContent;
```

### ❌ 3️⃣ `getElementsByClassName()`, `getElementsByTagName()`과 함께 사용
이 메서드들은 `HTMLCollection`을 반환하며, 존재하지 않는 요소가 있더라도 `null`이 아니라 **빈 컬렉션**을 반환하므로 `?.`이 의미 없음.

✅ 해결 방법:
```js
const boxes = document.getElementsByClassName("box");
const firstBox = boxes.length ? boxes[0].textContent : undefined;
```

---

## 4. 📌 내가 겪은 문제 & 해결 방법
### ❌ 잘못된 코드 (에러 발생)
```js
const columnTaskList = columnElement.querySelector('.task-container')?.innerHTML = '';
columnTaskList && (columnTaskList.innerHTML = '');
```
**오류 발생:** `SyntaxError: Invalid left-hand side in assignment expression`

### ✅ 올바른 해결 방법
```js
const columnTaskList = columnElement.querySelector('.task-container');
if (columnTaskList) columnTaskList.innerHTML = '';
```
또는
```js
columnElement.querySelector('.task-container')?.innerHTML = '';
```
**하지만 옵셔널 체이닝을 할당(`=`)에 사용할 수 없으므로 `if` 문을 사용하는 것이 가장 안전함!**

---

## **📌 결론**
✔ 옵셔널 체이닝(`?.`)은 **객체 속성, 배열 요소, 메서드 호출** 시 안전하게 사용할 수 있음 ✅
✔ 하지만 **값을 할당할 때(`=` 연산)** 사용하면 에러 발생 ❌
✔ `querySelectorAll()`과 같은 `NodeList` 반환 메서드에는 의미 없음 ❌
✔ 안전한 사용을 위해 `if` 문이나 `&&` 연산자와 함께 활용하면 좋음 ✅

🚀 옵셔널 체이닝을 적절하게 활용하면 **코드를 더 간결하고 안전하게 작성할 수 있음!**

