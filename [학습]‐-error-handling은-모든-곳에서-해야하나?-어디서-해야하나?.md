<html><head></head><body><h2>📌 에러 처리를 어디서, 어떻게 해야 할까?</h2>
<p>에러 처리는 **"어떤 함수가 예외를 직접 처리해야 하는가?"**를 기준으로 고민하면 됩니다.
보통 <strong>세 가지 원칙</strong>을 적용하면 깔끔한 에러 처리를 할 수 있어요.</p>
<hr>
<h2>💡 원칙 1: 비즈니스 로직이 있는 함수에서 에러를 처리해야 한다.</h2>
<ul>
<li><strong>에러를 직접 해결할 수 있는 함수에서는 <code inline="">try-catch</code>를 사용하여 처리</strong></li>
<li><strong>해결할 수 없는 경우에는 예외를 던진다 (<code inline="">throw error</code>)</strong></li>
</ul>
<p><strong>📌 예제</strong>: <code inline="">fetchData()</code>는 API 호출만 담당하므로, <strong>에러를 던지고</strong> <code inline="">loadColumnsData()</code>에서 처리</p>
<pre><code class="language-javascript">// 1️⃣ API 호출 함수 (에러를 던짐)
async function fetchData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`HTTP 오류! 상태 코드: ${response.status}`);
    }
    return await response.json();
  } catch (error) {
    console.error('API 요청 실패:', error.message);
    throw error; // ❌ 여기서 null을 반환하지 않고 예외를 던짐
  }
}

// 2️⃣ 비즈니스 로직 (에러를 처리하고 null을 반환)
async function loadColumnsData() {
  try {
    if (columnData === null) {
      columnData = await fetchData(COLUMN_DATA_URL);
    }
    return columnData;
  } catch (error) {
    console.error('컬럼 데이터를 불러오는 중 오류 발생:', error.message);
    return null; // ❗ 호출하는 쪽에서 null 처리를 할 수 있도록 반환
  }
}

// 3️⃣ UI 렌더링 로직 (null 처리)
async function initializeBoard() {
  const data = await loadColumnsData();

  if (data === null) {
    alert('컬럼 데이터를 불러올 수 없습니다. 다시 시도해주세요.');
    return;
  }

  renderBoard(data);
}
</code></pre>
<p>✔ <strong>API 요청(<code inline="">fetchData</code>)에서 예외를 던지고 (<code inline="">throw error</code>), 비즈니스 로직(<code inline="">loadColumnsData</code>)에서 null을 반환하여 처리 가능하도록 함</strong><br>
✔ <strong>최종적으로 UI 관련 코드(<code inline="">initializeBoard</code>)에서 <code inline="">null</code>을 체크하여 에러 메시지를 표시</strong></p>
<hr>
<h2>💡 원칙 2: <code inline="">throw error</code>는 해결할 수 없는 곳에서만 사용해야 한다.</h2>
<ul>
<li>예를 들어, <code inline="">fetchData()</code>는 단순히 데이터를 가져오는 역할이므로 <strong>에러를 직접 해결하지 않고 던지는 것</strong>이 맞음</li>
<li>하지만, <code inline="">loadColumnsData()</code>는 <strong>데이터 로드를 담당하는 비즈니스 로직</strong>이므로 <strong>실패하면 null을 반환하여 호출하는 쪽에서 대응하도록 함</strong></li>
</ul>
<p>✔ <strong>데이터를 가져오는 함수(<code inline="">fetchData</code>) → <code inline="">throw error</code> (직접 해결 불가능)</strong><br>
✔ <strong>비즈니스 로직 (<code inline="">loadColumnsData</code>) → <code inline="">try-catch</code> 후 <code inline="">return null</code> (호출하는 쪽에서 처리하도록 유도)</strong></p>
<hr>
<h2>💡 원칙 3: 최종적으로 UI를 업데이트하는 곳에서 null을 처리해야 한다.</h2>
<ul>
<li>UI 렌더링을 담당하는 함수(<code inline="">initializeBoard()</code>)에서 <code inline="">null</code>을 체크하여 에러 메시지를 표시하도록 함</li>
<li><code inline="">catch</code> 블록에서 alert 창을 띄우거나 기본값을 설정하는 등의 처리를 수행</li>
</ul>
<p><strong>📌 예제: UI에서 <code inline="">null</code> 처리</strong></p>
<pre><code class="language-javascript">async function initializeBoard() {
  const data = await loadColumnsData();

  if (!data) {
    alert('데이터를 불러올 수 없습니다. 인터넷 연결을 확인하고 다시 시도하세요.');
    return;
  }

  renderBoard(data);
}
</code></pre>
<p>✔ <strong>UI를 업데이트하는 곳에서 <code inline="">null</code> 체크</strong><br>
✔ <strong>사용자에게 알림을 띄우거나 기본 데이터를 설정하여 UI가 깨지지 않도록 함</strong></p>
<hr>
<h2>🎯 정리: 언제 <code inline="">throw error</code>를 사용하고, 언제 <code inline="">null</code>을 반환해야 할까?</h2>

상황 | 예외 처리 방식 | 설명
-- | -- | --
API 요청(fetch, DB 쿼리 등) | throw error | API 요청 자체는 비즈니스 로직을 모름, 예외를 던져야 함
데이터를 가공하는 함수 | return null (예외 캐치) | 데이터를 로드하는 비즈니스 로직이므로 null 반환
UI 렌더링 함수 | if (data === null) { ... }로 예외 처리 | 화면이 깨지지 않도록 null 체크 후 메시지 표시


<hr>
<h2>🚀 결론</h2>
<p>✔ <strong>에러를 해결할 수 없는 곳 (API 호출 함수 등)에서는 <code inline="">throw error</code></strong><br>
✔ <strong>비즈니스 로직이 포함된 함수에서는 <code inline="">try-catch</code>로 예외를 처리하고 <code inline="">null</code> 반환</strong><br>
✔ <strong>UI 렌더링 코드에서는 <code inline="">null</code>을 체크하여 사용자에게 알림을 주거나 기본값을 설정</strong></p>
<p>💡 이렇게 하면 <strong>코드가 깔끔해지고, 예외 발생 시 어디서 처리해야 하는지 명확</strong>해집니다! 🚀</p></body></html>