SVG 파일을 `<img>` 태그의 `src` 속성으로 불러오면 내부 스타일을 제어할 수 없기 때문에 색상 변경이 어렵습니다. 이를 해결하기 위한 몇 가지 방법을 정리했습니다.

---

### 1. **SVG 코드를 직접 HTML에 인라인으로 삽입**
SVG를 HTML 내에 직접 `<svg>` 태그로 삽입하면 `fill`, `stroke` 등을 CSS 또는 JavaScript로 변경할 수 있습니다.

```html
<svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red" />
</svg>
```

이렇게 하면 CSS로 컨트롤할 수 있습니다.

```css
svg {
  fill: blue;
}
```

**✅ 장점**  
- 색상, 크기 등을 직접 CSS에서 컨트롤 가능  
- JavaScript로 동적으로 조작 가능  

**❌ 단점**  
- HTML 코드가 길어질 수 있음  
- 여러 곳에서 재사용할 때 불편  

---

### 2. **`use` 태그로 외부 SVG 파일 참조**
외부에 저장된 SVG 파일을 `<symbol>`로 만들어두고 `<use>` 태그로 불러오는 방법입니다.

#### **1) `symbols.svg` 파일 생성**
```xml
<svg xmlns="http://www.w3.org/2000/svg">
  <symbol id="icon-star" viewBox="0 0 24 24">
    <path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z" />
  </symbol>
</svg>
```

#### **2) HTML에서 `use` 태그로 불러오기**
```html
<svg width="50" height="50">
  <use xlink:href="symbols.svg#icon-star" fill="gold"></use>
</svg>
```

**✅ 장점**  
- 여러 곳에서 동일한 아이콘을 재사용 가능  
- CSS로 `fill`, `stroke` 컨트롤 가능  

**❌ 단점**  
- `<use>` 방식은 일부 브라우저에서 CORS 문제 발생 가능  

---

### 3. **CSS `mask-image` 또는 `background-image` 이용**
SVG 파일을 `mask-image` 또는 `background-image`로 설정하면 색상을 컨트롤할 수 있습니다.

```css
.icon {
  width: 50px;
  height: 50px;
  background-color: red;
  -webkit-mask-image: url('icon.svg');
  mask-image: url('icon.svg');
  -webkit-mask-size: cover;
  mask-size: cover;
}
```

```html
<div class="icon"></div>
```

**✅ 장점**  
- 다양한 색상을 동적으로 변경 가능  

**❌ 단점**  
- 일부 브라우저에서 지원이 제한적  

---

### 4. **JavaScript로 `img` 태그의 `src`를 동적으로 변경**
JavaScript로 직접 SVG 파일을 가져와서 `fill`을 변경하는 방법도 있습니다.

```html
<img id="svgIcon" src="icon.svg" width="50" height="50" />
```

```js
fetch('icon.svg')
  .then(response => response.text())
  .then(data => {
    let parser = new DOMParser();
    let svg = parser.parseFromString(data, "image/svg+xml").documentElement;
    svg.setAttribute("fill", "blue");
    document.getElementById("svgIcon").replaceWith(svg);
  });
```

**✅ 장점**  
- 기존 `<img>` 방식 유지 가능  
- 동적으로 색상 변경 가능  

**❌ 단점**  
- JavaScript가 필요함  
- 페이지 로드 후 추가 처리 필요  

---

### **결론**
- **CSS로 직접 컨트롤하고 싶다면?** → **인라인 SVG (`<svg>`) 사용**  
- **재사용이 많고, 유지보수를 편하게 하고 싶다면?** → **`<use>` 태그 활용**  
- **이미지 태그 유지하면서 동적으로 변경하려면?** → **JavaScript로 SVG 조작**  
- **SVG를 배경처럼 활용하려면?** → **CSS `mask-image` 활용**