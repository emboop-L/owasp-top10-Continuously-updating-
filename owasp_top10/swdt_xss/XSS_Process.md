# XSS 漏洞完整知識體系

---

## 1. XSS 三種類型 — 核心區別

### 反射型 XSS (Reflected)
- 數據流: 用戶輸入 → **服務器** → 立即拼進響應 HTML → 瀏覽器執行
- 特點: 一次性、需要誘導點擊鏈接
- 載荷在 **HTTP 請求/響應** 中來回
- 服務器參與: ✅
- 常見場景: 搜索框、錯誤提示、參數回顯

### 存儲型 XSS (Stored)
- 數據流: 用戶輸入 → **服務器** → 存入數據庫 → 後續請求查出 → 顯示 → 瀏覽器執行
- 特點: 持久化、一個受害者觸發多人受害
- 載荷存儲在 **服務器端**
- 服務器參與: ✅
- 常見場景: 評論區、留言板、用戶簽名、頭像名

### DOM 型 XSS (DOM-Based)
- 數據流: 用戶輸入 → **瀏覽器 JS 直接讀取** → 寫入 DOM → 瀏覽器執行
- 特點: 載荷**永不發送到服務器**
- Hash (#) 是經典入口
- 服務器參與: ❌
- 常見場景: hash 路由、postMessage、前端即時渲染

```
            用戶可控輸入來源
            (URL參數、表單、hash、Referer、postMessage...)
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
    傳給服務器    存入數據庫    客戶端 JS 直接取
        │           │           │
    服務器拼響應  查詢後拼響應  JS 寫入 DOM
        │           │           │
    需要服務端    需要服務端    服務器不參與
    輸出編碼      輸出編碼      需要 JS 手動編碼
        │           │           │
        ▼           ▼           ▼
    反射型 XSS   存儲型 XSS    DOM 型 XSS
```

---

## 2. 攻擊面：入口點在哪裡

### 2.1 SPA 框架路由（最優先搜索）
- Backbone: `routes: { ... }`
- Vue: `router/index.js`、`routes: [...]`
- React: `<Route path="..." />`
- Angular: `app-routing.module.ts`
- 搜索關鍵字: `routes`、`route`、`path`、`router`

### 2.2 用戶輸入讀取點（DOM 型重點）
- `location.hash` ← DOM XSS 最常見入口
- `location.search` ← URL 查詢參數
- `location.href` ← 完整 URL
- `document.URL`
- `document.referrer`
- `window.name` ← 跨域場景
- `postMessage` / `.onmessage`
- `localStorage` / `sessionStorage`

### 2.3 事件監聽
- `addEventListener`
- jQuery: `.on()`
- 框架模板: `@click`、`v-on:`、`onClick`

### 2.4 搜索策略總結
1. **先搜路由**（集中、覆蓋面大）
2. **再搜 location**（DOM 型專用入口）
3. **最後搜事件**（補充攻擊面）

---

## 3. 核心方法論：從入口點追蹤到 Sink

### 3.1 原則
> 不是搜索 sink（正向太多），而是**跟蹤數據流**
> 每遇到一個函數調用就繼續跟進去，直到找到 DOM 寫入點

### 3.2 追蹤鏈路（MVC 框架通用）
```
入口點 (Route / 事件監聽)
    │  問: "它把用戶輸入傳給了誰？"
    ▼
控制器層 (Controller / Handler)
    │  問: "它又把數據傳給了誰？有沒有轉手給其他對象？"
    ▼
視圖層 (View / Render)
    │  問: "這裡用什麼方法寫入 DOM？"
    ▼
Sink (.html / .innerHTML / document.write / eval ...)
```

### 3.3 實例：WebGoat DOM XSS 追蹤過程
```
GoatRouter.js 路由表
  'test/:param': 'testRoute'     ← ① 搜 "routes" 找到異常路由
        │
        ▼
  testRoute → lessonController.testHandler(param)  ← ② 跟函數名
        │
        ▼
LessonController.js
  testHandler → lessonContentView.showTestParam(param)  ← ③ 繼續跟
        │
        ▼
LessonContentView.js
  showTestParam: $('.lesson-content').html('test:' + param)  ← ④ Sink!
```

### 3.4 實例：WebGoat 存儲型 XSS 追蹤
```
stored-xss.js
  $("#postComment").click → $.post(commentInput)  ← ① 事件監聽
        │
        ▼
  getChallenges() → $.get() 獲取所有評論
        │
        ▼
  comment = template.replace('COMMENT', result[i].text)  ← ② 數據拼接
        │
        ▼
  $("#list").append(comment)  ← ③ Sink! append 內部用 innerHTML
```

---

## 4. Sink 大全：危險函數

### 4.1 原生 JavaScript（高危）

| Sink | 危險原因 |
|------|---------|
| `element.innerHTML =` | 解析 HTML，執行事件屬性 |
| `element.outerHTML =` | 同 innerHTML，連自身替換 |
| `document.write()` | 寫入文檔流 |
| `document.writeln()` | 同上 |
| `insertAdjacentHTML()` | 指定位置插入 HTML |
| `eval()` | 執行任意 JS 字符串 |
| `setTimeout(str)` / `setInterval(str)` | 字符串參數等同 eval |
| `new Function(str)` | 從字符串創建函數 |
| `location.href =` | javascript: 偽協議 |
| `location.assign()` | 同上 |

### 4.2 jQuery（高危）

| Sink | 等價原生 |
|------|---------|
| `.html()` | innerHTML |
| `.append()` | innerHTML |
| `.prepend()` | innerHTML |
| `.after()` | innerHTML |
| `.before()` | innerHTML |
| `.replaceWith()` | innerHTML |

### 4.3 框架特有（危險出口）

| Sink | 框架 |
|------|------|
| `dangerouslySetInnerHTML` | React |
| `v-html` | Vue |
| `bypassSecurityTrustHtml` | Angular |

### 4.4 不執行 `<script>` 但執行事件
```
.innerHTML / .html() / .append() 的行為:
  <script>alert(1)</script>     → ❌ 不執行 (HTML5 規範禁止)
  <img src=x onerror=alert(1)>  → ✅ 執行 (事件觸發不受限)
  <svg onload=alert(1)>         → ✅ 執行
  <body onload=alert(1)>        → ✅ 執行
  <iframe src=x onerror=...>    → ✅ 執行
```

### 4.5 搜索 Sink 的關鍵字
```
\.html\(
innerHTML
outerHTML
document\.write
insertAdjacentHTML
eval\(
setTimeout\(
setInterval\(
new Function\(
dangerouslySetInnerHTML
v-html
bypassSecurityTrust
```

---

## 5. Payload 構造原理

### 5.1 為什麼 `<script>` 不執行？
> HTML5 規範 §4.12.1:
> "script elements inserted using innerHTML do not execute when they are inserted."
>
> 這是規範層面的安全設計，innerHTML 的定位是解析靜態 HTML，不是執行動態腳本

### 5.2 為什麼 `<img onerror>` 會執行？
```
innerHTML 插入 <img src=x onerror="alert(1)">
        │
        ▼
瀏覽器創建 <img> DOM 元素
        │
        ▼
瀏覽器嘗試加載 src="x" → 失敗 (x 不是有效圖片)
        │
        ▼
觸發 error 事件 → 執行 onerror 處理器 ✅
```

### 5.3 關鍵區別
- `<script>`: **主動執行型** → HTML5 在 innerHTML 路徑中明確禁用
- `<img onerror>`: **事件回調型** → DOM 節點創建後，資源加載觸發事件，這條路沒有被禁用

### 5.4 常用 Payload 變體
```html
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
<body onload=alert(1)>
<iframe src=x onerror=alert(1)>
<!-- 不需要閉合、不需要引號，瀏覽器容錯解析 -->
```

### 5.5 HTML 容錯解析
瀏覽器會自動修正不完整的標籤，以下全部能執行：
```javascript
.html('<img src=x onerror=alert(1)>')     // ✅ 無引號
.html('<img src=x onerror="alert(1)">')   // ✅ 雙引號
.html('<img src=x onerror=alert(1) >')    // ✅ 末尾空格
// 等同於: <img src="x" onerror="alert(1)">
```

---

## 6. URL 構造（攻擊鏈接拆解）

### 6.1 完整 URL 結構
```
http://host:port/path?query=value#fragment
│      │    │   │   │           │
協議   主機  端口 路徑 查詢參數    Hash/Fragment
                              (不發送給服務器!)
```

### 6.2 各部分角色（以 DOM XSS 為例）
```
http://127.0.0.1:8080/WebGoat/start.mvc?username=jifudo#test/<img src=x onerror=phoneHome()>

① 協議+主機+端口: http://127.0.0.1:8080
② 應用路徑:       /WebGoat/start.mvc     ← SPA 入口頁面
③ 查詢參數:       ?username=jifudo       ← 會話關聯，發送到服務器
④ Hash:           #test/<payload>        ← 純客戶端，不發送到服務器
   ├─ test     → Backbone 路由匹配 'test/:param'
   └─ <img...> → 作為 param 傳入，最終寫入 DOM
```

### 6.3 Hash (#) 的關鍵特性
- Hash 部分**永遠不發送到服務器**
- 這是 DOM 型 XSS 的標誌：載荷全程在客戶端
- WAF、服務端日誌、IDS 都無法檢測 hash 中的攻擊載荷

---

## 7. 防禦對比：三種類型的差異

### 7.1 為什麼前兩種容易被防住？
- 數據經過**服務端** → 模板引擎（Thymeleaf、JSP EL、Jinja2）
- 模板引擎**默認輸出轉義** → `<` 自動變成 `&lt;`
- 程序員不需要額外操作，框架幫你防了

### 7.2 為什麼 DOM 型容易被忽略？
- 數據**不經過服務器** → 模板引擎保護無效
- JS 的 `.html()` / `.innerHTML` **不會自動轉義**
- 程序員必須**手動意識到**並編碼
- `textContent` 是安全的，但程序員常用 `innerHTML`

### 7.3 防禦方案對比
```
反射型/存儲型:
  入口層: WAF、輸入過濾
  出口層: 模板引擎輸出編碼 (自動)
  補充層: CSP (Content-Security-Policy)

DOM 型:
  入口層: JS 手動編碼或使用安全 API (textContent)
  出口層: 避免 innerHTML，用 textContent / createTextNode
  補充層: CSP、Trusted Types
```

---

## 8. 三種類型完整對比表

| 維度 | 反射型 | 存儲型 | DOM 型 |
|------|--------|--------|--------|
| 載荷經過服務器 | ✅ | ✅ | ❌ |
| 載荷持久化 | ❌ | ✅ (數據庫) | ❌ |
| 攻擊觸發 | 點擊惡意鏈接 | 訪問正常頁面 | 點擊惡意鏈接 |
| 受影響用戶 | 點擊者本人 | 所有訪問者 | 點擊者本人 |
| 經典入口 | URL 參數、搜索框 | 評論框、留言板 | location.hash、postMessage |
| WAF 可檢測 | ✅ (請求體) | ✅ (請求體) | ❌ (載荷在 hash) |
| 框架默認防禦 | ✅ (模板轉義) | ✅ (模板轉義) | ❌ (需手動編碼) |
| 尋找難點 | 找迴顯點 | 找存儲+迴顯點 | 找 JS 數據流 |
| Payload 差異 | 需繞服務端過濾 | 需繞服務端過濾 | 不需繞服務端 |
| 修復方式 | 服務端輸出編碼 | 服務端輸出編碼 | JS 手動編碼 / textContent |

---

## 9. 實戰方法論總結

### 找漏洞三步法
```
Step 1 — 找入口點
  搜: routes / location / addEventListener / 表單 / 輸入框
  問: 用戶的數據從哪裡進入系統？

Step 2 — 追數據流
  從入口點函數跟進去，一層層追
  問: 數據傳給了誰？有沒有被編碼或過濾？
  每遇到函數調用就繼續跟，直到看到 DOM 操作

Step 3 — 判斷 Sink
  看到 .html() / innerHTML / document.write → 漏洞確認
  問: 傳入的參數是否用戶可控？是否經過編碼？
```

### 一條核心心法
> 入口點找的不是代碼量，而是**代碼模式**
> 路由 + 監聽器 + location 讀取 = 三個模式覆蓋 90% 攻擊面
> sink 不是搜出來的，是**跟數據流跟出來的**
