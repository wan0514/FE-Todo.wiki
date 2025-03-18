<html><head></head><body><h2>📌 UUID를 사용하게 된 배경</h2>
<p>현재 프로젝트에서는 <strong>클라이언트에서 카드 데이터를 생성할 때, 중복되지 않는 <code inline="">id</code>를 부여해야 합니다</strong>.
보통 서버에서 ID를 생성하는 것이 일반적이지만, 현재는 <strong>목데이터와 메모리에 데이터를 관리하는 방식</strong>이므로, 클라이언트에서 <code inline="">id</code>를 생성하여 랜더링해야 합니다.</p>
<p>또한, 서버에서 UUID를 많이 사용하기 때문에, <strong>UUID가 무엇인지 조사하고, 다양한 UUID 버전을 살펴본 후 프로젝트에 적합한 방식을 선택</strong>했습니다. 기본적인 UUID v4 방식에서 <strong>더 짧은 버전으로 변형하여 사용</strong>하기로 결정했습니다.</p>
<hr>
<h2><strong>UUID란?</strong></h2>
<p>UUID(Universally Unique Identifier, 범용 고유 식별자)는 <strong>전 세계적으로 유일한 값</strong>을 생성하는 식별자입니다. 주로 데이터베이스, 네트워크 시스템, 분산 시스템에서 객체나 리소스를 고유하게 식별하는 데 사용됩니다.</p>
<p>UUID는 128비트(16바이트) 길이를 가지며, 일반적으로 <code inline="">8-4-4-4-12</code> 형식으로 표현됩니다.</p>
<p>예) <code inline="">550e8400-e29b-41d4-a716-446655440000</code></p>
<hr>
<h2><strong>UUID의 버전별 특징</strong></h2>
<p>UUID는 여러 가지 방식(버전)으로 생성될 수 있으며, 각 버전은 특정 알고리즘을 기반으로 합니다.</p>
<h3><strong>1. UUID v1 (Timestamp + MAC 주소 기반)</strong></h3>
<ul>
<li><strong>구성 요소</strong>: 현재 시간(타임스탬프) + 랜덤한 노드 값(MAC 주소)</li>
<li><strong>장점</strong>: 고유성이 뛰어남</li>
<li><strong>단점</strong>: MAC 주소 포함으로 인해 보안 문제가 발생할 수 있음</li>
</ul>
<h3><strong>2. UUID v3 &amp; v5 (네임스페이스 + 해시 기반)</strong></h3>
<ul>
<li><strong>구성 요소</strong>: 네임스페이스(예: 도메인) + 해싱 (v3: MD5, v5: SHA-1)</li>
<li><strong>장점</strong>: 동일한 입력값에서 항상 동일한 UUID 생성 가능</li>
<li><strong>단점</strong>: 암호학적 안전성이 낮음 (특히 MD5)</li>
</ul>
<h3><strong>3. UUID v4 (랜덤 기반) → 가장 일반적으로 사용됨</strong></h3>
<ul>
<li><strong>구성 요소</strong>: 완전히 랜덤한 128비트 값</li>
<li><strong>장점</strong>: 보안성이 높고 MAC 주소 노출 문제 없음</li>
<li><strong>단점</strong>: 완전한 랜덤 값이므로 예측 불가능</li>
</ul>
<p>📌 <strong>현재 프로젝트에서는 <code inline="">UUID v4</code> 기반으로 짧은 ID를 생성하는 방식을 선택함</strong></p>
<hr>
<h2><strong>클라이언트에서 ID 생성 방식 선택</strong></h2>

방식 | 고유성 | 성능 | 길이 | 특징
-- | -- | -- | -- | --
UUID v4 (crypto) | 매우 높음 | 중간 | 36자 | 암호학적으로 안전
랜덤 ID (Math.random()) | 중간 | 빠름 | 6~12자 | 짧고 간결, 충돌 가능성 낮음
Date.now() + 랜덤값 | 높음 | 매우 빠름 | 10~12자 | 시간 순서 유지 가능


<p>📌 <strong>최종적으로, 프로젝트 특성을 고려하여 <code inline="">UUID v4</code>를 기반으로 한 더 짧은 ID를 생성하기로 결정함</strong></p>
<hr>
<h2><strong>1️⃣ <code inline="">crypto API</code> 기반 UUID v4 사용 (보안이 중요한 경우)</strong></h2>
<pre><code class="language-javascript">function generateUUID() {
  return ([1e7] + -1e3 + -4e3 + -8e3 + -1e11)
    .replace(/[018]/g, (c) =&gt;
      (c ^ crypto.getRandomValues(new Uint8Array(1))[0] &amp; (15 &gt;&gt; (c / 4))).toString(16)
    );
}

// 사용 예시
const cardId = generateUUID(); // "b8a15948-6d0b-4e94-bc32-1a37bdebb6f4"
const columnId = generateUUID();
</code></pre>
<p>✅ <strong>UUID v4 표준을 따름</strong><br>
✅ <strong>암호학적으로 안전</strong><br>
❌ <strong>ID가 길다 (36자)</strong> → 필요하면 단축 가능</p>
<hr>
<h2><strong>2️⃣ 랜덤 ID (<code inline="">Math.random()</code>) 기반 짧은 ID 사용 (일반적인 경우)</strong></h2>
<pre><code class="language-javascript">function generateShortId(length = 8) {
  return Math.random().toString(36).substring(2, 2 + length);
}

// 사용 예시
const cardId = generateShortId();  // "f8g2o7kl"
const columnId = generateShortId(); // "w9xq1zmt"
</code></pre>
<p>✅ <strong>짧고 간결한 ID</strong><br>
✅ <strong>충돌 가능성이 적음 (8자 기준 36^8 ≈ 2.8조 개 경우의 수)</strong><br>
❌ <strong>절대적으로 고유한 ID는 아님 (랜덤 충돌 가능)</strong> → 길이를 늘리면 해결 가능</p>
<hr>
<h2><strong>3️⃣ <code inline="">Date.now()</code> 기반 순차적 ID 생성 (정렬이 필요한 경우)</strong></h2>
<pre><code class="language-javascript">function generateSequentialId() {
  return Date.now().toString(36) + Math.random().toString(36).substring(2, 5);
}

// 사용 예시
const cardId = generateSequentialId();  // "lkj2e8fabc"
const columnId = generateSequentialId(); // "lkj2e9mtx2"
</code></pre>
<p>✅ <strong>시간 순서대로 정렬 가능</strong><br>
✅ <strong>짧고 고유성이 높음</strong><br>
✅ <strong>중복 가능성 매우 낮음 (1ms 단위 + 랜덤값 조합)</strong><br>
❌ <strong>동일한 밀리초(ms)에서 여러 개 생성하면 충돌 가능</strong> (거의 발생 안 함)</p>
<hr>
<h2><strong>🛠 최종 결론</strong></h2>
<ul>
<li><strong>보안이 중요한 경우</strong> → <code inline="">generateUUID()</code> (crypto API 사용)</li>
<li><strong>짧고 가독성 좋은 ID가 필요할 경우</strong> → <code inline="">generateShortId()</code></li>
<li><strong>시간 순서대로 정렬할 필요가 있을 경우</strong> → <code inline="">generateSequentialId()</code></li>
</ul>
<p>📌 <strong>현재 프로젝트에서는 <code inline="">generateShortId()</code>를 선택하여 사용</strong>
→ 클라이언트에서 카드 ID를 생성할 때 <strong>충돌 가능성이 낮고, 짧고 간결한 ID가 필요하기 때문</strong><br>
→ 그러나, <strong>데이터가 서버에 저장되거나 여러 사용자 간 공유된다면 <code inline="">UUID v4</code>가 가장 안전한 선택!</strong></p></body></html>