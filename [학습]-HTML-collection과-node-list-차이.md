<html><head></head><body><h3><strong>HTMLCollection이란?</strong></h3>
<p><code inline="">HTMLCollection</code>은 <strong>문서 내의 HTML 요소들의 집합(컬렉션)</strong> 을 나타내는 객체예요. <code inline="">document.getElementsByTagName()</code>이나 <code inline="">document.getElementsByClassName()</code> 같은 DOM 메서드를 사용하면 <code inline="">HTMLCollection</code>이 반환됩니다.</p>
<p><code inline="">HTMLCollection</code>은 <strong>유사 배열 객체(array-like object)</strong> 이며, <code inline="">NodeList</code>와 비슷하지만 몇 가지 차이점이 있어요.</p>
<hr>
<h2><strong>1. HTMLCollection의 특징</strong></h2>
<ol>
<li>
<p><strong>라이브(Live) 컬렉션</strong></p>
<ul>
<li><code inline="">HTMLCollection</code>은 <strong>동적(Live) 컬렉션</strong>이므로, 문서 내의 요소가 변경될 때 컬렉션도 자동으로 업데이트됩니다.</li>
</ul>
</li>
<li>
<p><strong>인덱스로 접근 가능</strong></p>
<ul>
<li>배열처럼 <code inline="">index</code>를 이용해 요소에 접근할 수 있음. (<code inline="">collection[0]</code>, <code inline="">collection[1]</code> ...)</li>
</ul>
</li>
<li>
<p><strong>이름 또는 id로 접근 가능</strong></p>
<ul>
<li><code inline="">collection["id값"]</code> 형식으로 특정 요소에 접근 가능.</li>
</ul>
</li>
<li>
<p><strong>배열(Array)이 아님</strong></p>
<ul>
<li>배열 메서드(<code inline="">forEach()</code>, <code inline="">map()</code>, <code inline="">filter()</code> 등)를 직접 사용할 수 없음.</li>
<li><code inline="">Array.from()</code> 또는 <code inline="">spread 연산자([...collection])</code>를 사용해서 배열로 변환해야 함.</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>2. HTMLCollection 얻는 방법</strong></h2>
<h3><strong>1) <code inline="">getElementsByTagName()</code></strong></h3>
<p>특정 태그 이름을 가진 요소들을 선택해서 <code inline="">HTMLCollection</code>으로 반환함.</p>
<pre><code class="language-js">const divs = document.getElementsByTagName("div");
console.log(divs); // HTMLCollection(3) [div, div, div]
</code></pre>
<h3><strong>2) <code inline="">getElementsByClassName()</code></strong></h3>
<p>특정 클래스를 가진 요소들을 선택해서 <code inline="">HTMLCollection</code>으로 반환함.</p>
<pre><code class="language-js">const items = document.getElementsByClassName("item");
console.log(items); // HTMLCollection(5) [div.item, div.item, ...]
</code></pre>
<h3><strong>3) <code inline="">document.forms</code>, <code inline="">document.images</code>, <code inline="">document.links</code></strong></h3>
<p>HTML 문서에서 특정 요소 그룹을 직접 가져올 수도 있음.</p>
<pre><code class="language-js">console.log(document.forms);  // HTMLCollection(2) [form, form]
console.log(document.images); // HTMLCollection(4) [img, img, img, img]
console.log(document.links);  // HTMLCollection(3) [a, a, a]
</code></pre>
<hr>
<h2><strong>3. HTMLCollection 사용법</strong></h2>
<h3><strong>1) 인덱스로 개별 요소 접근</strong></h3>
<pre><code class="language-js">const paragraphs = document.getElementsByTagName("p");
console.log(paragraphs[0]); // 첫 번째 &lt;p&gt; 요소
console.log(paragraphs[1]); // 두 번째 &lt;p&gt; 요소
</code></pre>
<h3><strong>2) <code inline="">length</code> 속성을 이용한 반복문</strong></h3>
<pre><code class="language-js">const items = document.getElementsByClassName("item");
for (let i = 0; i &lt; items.length; i++) {
    console.log(items[i].textContent);
}
</code></pre>
<h3><strong>3) <code inline="">for...of</code> 반복문</strong></h3>
<pre><code class="language-js">const items = document.getElementsByClassName("item");
for (let item of items) {
    console.log(item.textContent);
}
</code></pre>
<h3><strong>4) 배열로 변환 후 <code inline="">forEach</code> 사용</strong></h3>
<pre><code class="language-js">const items = document.getElementsByClassName("item");
Array.from(items).forEach(item =&gt; console.log(item.textContent));
</code></pre>
<p>또는</p>
<pre><code class="language-js">[...items].forEach(item =&gt; console.log(item.textContent));
</code></pre>
<hr>
<h2><strong>4. HTMLCollection과 NodeList 차이점</strong></h2>

  | HTMLCollection | NodeList
-- | -- | --
반환 메서드 | getElementsByTagName(), getElementsByClassName(), document.forms, document.images | querySelectorAll()
라이브(Live) 여부 | ✅ Live (자동 업데이트됨) | ❌ Static (변경되지 않음)
배열 메서드 지원 | ❌ forEach(), map() 등 지원 안 함 | ✅ forEach() 사용 가능
요소 접근 방식 | 인덱스, ["id값"] 으로 접근 가능 | 인덱스만 가능


<hr>
<h2><strong>5. HTMLCollection 활용 예제</strong></h2>
<h3><strong>1) HTML 요소의 스타일 변경</strong></h3>
<pre><code class="language-js">const divs = document.getElementsByTagName("div");
for (let div of divs) {
    div.style.color = "blue";
}
</code></pre>
<h3><strong>2) 특정 클래스 요소 변경</strong></h3>
<pre><code class="language-js">const items = document.getElementsByClassName("item");
for (let i = 0; i &lt; items.length; i++) {
    items[i].textContent = `아이템 ${i + 1}`;
}
</code></pre>
<h3><strong>3) 배열 변환 후 <code inline="">map()</code> 사용</strong></h3>
<pre><code class="language-js">const divs = [...document.getElementsByTagName("div")];
const texts = divs.map(div =&gt; div.textContent);
console.log(texts);
</code></pre>
<hr>
<h2><strong>6. 결론</strong></h2>
<ul>
<li><code inline="">HTMLCollection</code>은 <strong>동적(Live) 컬렉션</strong>으로, 요소가 변경되면 자동 업데이트됨.</li>
<li>배열처럼 보이지만, 배열 메서드(<code inline="">map()</code>, <code inline="">forEach()</code> 등)는 직접 사용 불가.</li>
<li>필요하면 <code inline="">Array.from()</code>이나 <code inline="">[...collection]</code>을 사용해 배열로 변환 가능.</li>
<li><code inline="">NodeList</code>와 다르게 <code inline="">document.forms</code>, <code inline="">document.images</code> 등에서도 제공됨.</li>
</ul>
</body></html>