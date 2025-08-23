# TODO 어플리케이션 (Vanilla JavaScript)

## ⚒️ 주요 문제 해결 및 기술적 도전

### 🛠️ **1. 데이터 상태 관리와 참조**
- **문제**: 단순 배열 기반의 상태 관리에서는 참조 문제로 인해 원본 데이터가 의도치 않게 변형되는 문제가 발생. 이는 UI 반영 시 예기치 못한 동작을 일으킴.  
- **해결**: 불변성을 유지하는 방식으로 상태를 관리하고, 참조 대신 새로운 객체/배열을 생성하여 UI와 데이터의 일관성을 확보.  
- 🔗 [문제 해결 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%EA%B3%A0%EB%AF%BC%EA%B3%BC-%ED%95%B4%EA%B2%B0%5D-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%83%81%ED%83%9C-%EA%B4%80%EB%A6%AC%EC%99%80-%EC%B0%B8%EC%A1%B0)

---

### 🛠️ **2. 디렉토리 구조 선택 (MVC & 도메인 중심)**
- **문제**: 프로젝트 규모가 커질수록 MVC 패턴과 도메인 중심 구조 중 어떤 구조를 선택해야 할지 고민. 잘못된 선택 시 유지보수와 확장성 저하.  
- **해결**: MVC 패턴의 단순성은 유지하되, 도메인 중심으로 세분화하여 기능별 관리가 가능하도록 구조 설계. 이를 통해 기능 확장과 협업 시 관리 용이성을 확보.  
- 🔗 [문제 해결 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%EA%B3%A0%EB%AF%BC%EA%B3%BC-%ED%95%B4%EA%B2%B0%5D-%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%A1%B0-%EC%84%A0%ED%83%9D(mvc-&-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%A4%91%EC%8B%AC))

---

### 🛠️ **3. 카드 삭제 기능**
- **문제**: 특정 카드를 삭제할 때, DOM과 상태가 불일치하거나 이벤트 위임 문제로 원하는 요소만 제거되지 않는 이슈 발생.  
- **해결**: 이벤트 위임을 적절히 적용하고 상태와 DOM을 동기화하는 로직을 정리하여 안정적인 삭제 기능 구현.  
- 🔗 [문제 해결 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%EA%B3%A0%EB%AF%BC%EA%B3%BC-%ED%95%B4%EA%B2%B0%5D-%EC%B9%B4%EB%93%9C-%EC%82%AD%EC%A0%9C-%EA%B8%B0%EB%8A%A5)

---

### 🛠️ **4. UUID 버전 선택**
- **문제**: 각 투두 아이템에 고유 식별자를 부여할 때, UUID v1~v5 중 어떤 버전을 사용해야 할지 고민. 시간 기반과 해시 기반의 특성이 다름.  
- **해결**: 충돌 가능성을 낮추고 간단히 적용 가능한 UUID v4를 채택. 랜덤 기반이므로 브라우저 환경에서 간편하게 사용 가능.  
- 🔗 [문제 해결 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%EA%B3%A0%EB%AF%BC%EA%B3%BC-%ED%95%B4%EA%B2%B0%5D-%ED%98%84%EC%9E%AC-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%97%90%EC%84%A0-%EC%96%B4%EB%96%A4-version%EC%9D%98-UUID%EB%A5%BC-%EC%84%A0%ED%83%9D%ED%95%A0-%EA%B2%83%EC%9D%B8%EA%B0%80%3F)

---

### 🛠️ **5. 이벤트 리스너 중복 등록 문제**
- **문제**: 렌더링 최적화 과정에서 동일한 DOM 요소에 이벤트 리스너가 중복 등록되어 예상치 못한 동작 발생.  
- **해결**: 이벤트 위임 패턴을 활용하여 루트 요소 단에서 이벤트를 관리, 불필요한 중복 리스너 등록 제거.  
- 🔗 [문제 해결 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%5D-%E2%80%90-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EB%A6%AC%EC%8A%A4%EB%84%88-%EC%A4%91%EB%B3%B5-%EB%93%B1%EB%A1%9D-%EB%AC%B8%EC%A0%9C)

---

## 📚 학습 정리

### 📖 **1. HTMLCollection vs NodeList**
- DOM API 반환 객체의 차이를 학습하고, live collection과 static collection의 차이를 이해하여 올바른 반복 처리에 활용.  
- 🔗 [학습 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%ED%95%99%EC%8A%B5%5D-HTML-collection%EA%B3%BC-node-list-%EC%B0%A8%EC%9D%B4)

---

### 📖 **2. SVG 파일 색상 변경**
- `<use>` 태그와 CSS 제어의 한계를 이해하고, 직접 `fill` 속성을 조작하는 방식으로 색상 변경을 처리.  
- 🔗 [학습 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%ED%95%99%EC%8A%B5%5D-svg-%ED%8C%8C%EC%9D%BC-%EC%83%89%EC%83%81-%EB%B3%80%EA%B2%BD)

---

### 📖 **3. toString.call 이란?**
- 객체 타입 판별 시 `typeof`와 `instanceof`의 한계를 보완하기 위해 `Object.prototype.toString.call()`을 사용하는 방법 학습.  
- 🔗 [학습 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%ED%95%99%EC%8A%B5%5D-toString.call-%EC%9D%B4%EB%9E%80%3F)

---

### 📖 **4. 모듈 시스템**
- ES Module과 CommonJS의 차이, 번들링 도구의 필요성, import/export 동작 원리를 학습.  
- 🔗 [학습 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%ED%95%99%EC%8A%B5%5D-%EB%AA%A8%EB%93%88-%EC%8B%9C%EC%8A%A4%ED%85%9C)

---

### 📖 **5. 옵셔널 체이닝**
- 안전한 프로퍼티 접근을 위해 `?.` 문법 사용법을 학습하고, 에러 방지 및 가독성 향상 효과 확인.  
- 🔗 [학습 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%ED%95%99%EC%8A%B5%5D-%EC%98%B5%EC%85%94%EB%84%90-%EC%B2%B4%EC%9D%B4%EB%8B%9D(Optional-Chaining))

---

### 📖 **6. Error Handling은 어디서 해야 하나?**
- 전역과 모듈 단위에서 에러 처리를 어떻게 구분할지 학습. 에러 전파 전략과 사용자 친화적 처리 방법 정리.  
- 🔗 [학습 상세 보기](https://github.com/wan0514/FE-Todo/wiki/%5B%ED%95%99%EC%8A%B5%5D%E2%80%90-error-handling%EC%9D%80-%EB%AA%A8%EB%93%A0-%EA%B3%B3%EC%97%90%EC%84%9C-%ED%95%B4%EC%95%BC%ED%95%98%EB%82%98%3F-%EC%96%B4%EB%94%94%EC%84%9C-%ED%95%B4%EC%95%BC%ED%95%98%EB%82%98%3F)