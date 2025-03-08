# toString.call 이란?

`toString.call`은 JavaScript에서 객체의 정확한 타입을 확인하는 방법 중 하나예요. 이를 활용하면 `Object.prototype.toString` 메서드를 이용해 객체의 내부 `[[Class]]` 값을 확인할 수 있어요.

### 기본 문법
```javascript
Object.prototype.toString.call(value)
```
- `toString` 메서드는 기본적으로 객체의 문자열 표현을 반환하지만, `Object.prototype.toString.call(value)`을 사용하면 좀 더 정확한 타입을 알 수 있어요.

### 사용 예시
```javascript
console.log(Object.prototype.toString.call([]));        // "[object Array]"
console.log(Object.prototype.toString.call({}));        // "[object Object]"
console.log(Object.prototype.toString.call(null));      // "[object Null]"
console.log(Object.prototype.toString.call(undefined)); // "[object Undefined]"
console.log(Object.prototype.toString.call(123));       // "[object Number]"
console.log(Object.prototype.toString.call('hello'));   // "[object String]"
console.log(Object.prototype.toString.call(true));      // "[object Boolean]"
console.log(Object.prototype.toString.call(()=>{}));    // "[object Function]"
console.log(Object.prototype.toString.call(new Date()));// "[object Date]"
```

### 왜 `toString.call`을 사용할까?
1. **정확한 타입 확인**  
   `typeof` 연산자는 몇 가지 타입에 대해서만 정확한 값을 반환하지만, 객체의 세부적인 타입(예: `Array`, `Date`, `RegExp`)을 판별하는 데는 한계가 있어요.
   
   ```javascript
   console.log(typeof []);       // "object" (배열인지 정확히 구분 불가능)
   console.log(typeof new Date());// "object" (날짜인지 구분 불가능)
   ```
   반면 `Object.prototype.toString.call`을 사용하면 보다 정확한 타입을 확인할 수 있어요.

2. **일관성 있는 동작**  
   `instanceof` 연산자는 상속 관계나 실행 환경에 따라 다르게 동작할 수 있어요.
   ```javascript
   console.log([] instanceof Array); // true
   ```
   하지만 다른 `window`나 `iframe`에서 생성된 객체는 `instanceof`로 판별하기 어려운 경우가 있어요.  
   이런 경우 `Object.prototype.toString.call`을 사용하면 더욱 정확한 타입 확인이 가능해요.

### 정리
- `Object.prototype.toString.call(value)`는 객체의 정확한 타입을 반환하는 방법이에요.
- `typeof`보다 정밀하게 타입을 확인할 수 있어요.
- `instanceof`의 한계를 보완할 수 있어요.