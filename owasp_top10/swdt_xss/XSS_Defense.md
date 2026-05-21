# XSS 防御完整总结

> 基于 WebGoat CrossSiteScriptingMitigation 课程 + OWASP 最佳实践

---

## 一、防御核心原理

### 1.1 WebGoat 的核心定义

WebGoat 将 XSS 防御的核心归纳为一句话：

> **Output Encoding（输出编码）**— 对所有输出到屏幕的不可信数据进行编码，是当前最好的防御手段。

两个关键点：
- **Context matters（上下文决定编码方式）**— HTML 正文、HTML 属性、JavaScript 代码块，编码规则各不相同
- **不可信数据**— 不仅包括用户输入，也包括从数据库读出的数据（数据可能跨系统共享，你团队写进去的未必是你团队创建的）

### 1.2 为什么输出编码优于输入过滤？

```
输入过滤（不推荐）:
  用户输入 → 过滤/黑名单 → 存入数据库 → 显示
  问题: 绕过手法无穷无尽，黑名单永远不全

输出编码（推荐）:
  用户输入 → 原样存入数据库 → 取出 → 编码后输出 → 安全显示
  优势: 在最后的「出口」统一处理，不依赖猜测攻击者的手法
```

WebGoat 特别强调：**不要尝试黑名单过滤 `<script>` 这类字符串**。

---

## 二、编码的本质：什么是 Encoding/Escaping？

### 2.1 原理

编码（转义）意味着将数据中的关键字符**转换**，使其在特定上下文中失去特殊含义。

```
输入:   <script>alert('xss')</script>
         ↓  对 HTML 上下文编码
输出:   &lt;script&gt;alert(&#x27;xss&#x27;)&lt;/script&gt;
         ↓  浏览器渲染
显示:   <script>alert('xss')</script>   ← 纯文本，不执行
```

### 2.2 HTML 特殊字符对照表（WebGoat 定义）

| 字符 | 转义后的实体 | 说明 |
|------|------------|------|
| `<` | `&lt;` | 阻止标签开启 |
| `>` | `&gt;` | 阻止标签关闭 |
| `"` | `&quot;` | 阻止属性值闭合 |
| `'` | `&#x27;` | 阻止属性值闭合（单引号） |
| `&` | `&amp;` | 防止实体注入 |
| `/` | `&#x2F;` | 防止标签自闭合 |

### 2.3 编码的时机与位置

WebGoat 明确指出：
- **编码时机**：数据发送到浏览器的**那一刻**，而不是存入数据库时
- **SPA 应用**：编码需要在**客户端**完成（因为数据不走服务端模板）
- **字符集**：页面必须声明正确的字符集，防止利用不同字符集绕过编码

---

## 三、分层防御体系

### 3.1 防禦層次圖

```
┌──────────────────────────────────────────────────────┐
│  第一层: 输入验证 (Input Validation)                    │
│  不是安全层，是数据质量层。白名单验证类型、长度、格式        │
├──────────────────────────────────────────────────────┤
│  第二层: 输出编码 (Output Encoding)     ★ 核心防线 ★     │
│  根据输出上下文选择合适的编码方式                        │
├──────────────────────────────────────────────────────┤
│  第三层: 安全 API (Safe APIs)                          │
│  使用框架内置的安全方法，避免危险 Sink                    │
├──────────────────────────────────────────────────────┤
│  第四层: CSP (Content-Security-Policy)                 │
│  纵深防御的最后一道防线，限制可执行的脚本来源               │
└──────────────────────────────────────────────────────┘
```

### 3.2 各层详情

#### 第一层：输入验证（辅助，不是主力）

```
作用: 限制数据的类型、长度、格式、范围
方式: 服务端白名单验证
局限: 不能替代输出编码，只能减少攻击面
示例: 手机号只允许数字，邮箱只允许合法格式
```

#### 第二层：输出编码（核心防线）

这是 XSS 防御的**主力**，下面按上下文分别说明。

#### 第三层：安全 API

```
危险 API → 安全替代:
  innerHTML /.html()     → textContent /.text()
  document.write()       → createElement + appendChild
  eval() / new Function  → JSON.parse() / 明确函数调用
  setTimeout(string)     → setTimeout(function)
  v-html                 → {{ }} 模板插值（Vue）
  dangerouslySetInnerHTML → 普通 JSX（React）
```

#### 第四层：CSP（纵深防御）

```
Content-Security-Policy 响应头:
  script-src 'self'        ← 只允许同源脚本
  object-src 'none'        ← 禁用 Flash 等插件
  base-uri 'self'          ← 防止 base 标签劫持

即使攻击者注入成功，脚本也无法执行（因为不在白名单中）
```

---

## 四、按上下文的编码规则

WebGoat 归结为三条规则：

### 4.1 HTML Body 上下文 → 编码为 HTML 实体

```html
<!-- 危险：用户输入直接拼接 -->
<td><%= request.getParameter("first_name") %></td>

<!-- 安全：使用 HTML 实体编码后输出 -->
<td>${e:forHtml(param.first_name)}</td>
```

适用场景：`<div>用户输入</div>`、`<td>用户输入</td>`、`<p>用户输入</p>`

### 4.2 HTML 属性上下文 → 编码为 HTML 属性实体

```html
<!-- 危险 -->
<input value="<%= name %>">

<!-- 安全：属性上下文编码 -->
<input value="${e:forHtmlAttribute(param.name)}">
```

如果属性值没有用引号包裹，还需要对更多字符进行编码（空格、反引号、等号等）。

### 4.3 JavaScript 上下文 → 编码为 JavaScript 安全字符

```html
<script>
  // 危险
  var name = '<%= userName %>';

  // 安全：JavaScript 编码
  var name = '${e:forJavaScript(param.name)}';
</script>
```

**但最好的做法是不要将用户输入输出到 JavaScript 代码块中**。

---

## 五、反射型 XSS 防御（WebGoat 练习 3）

### 5.1 漏洞代码（JSP 示例）

```jsp
<!-- main.jsp — 未过滤的用户输入 -->
First Name: <%= request.getParameter("first_name") %>
Last Name:  <%= request.getParameter("last_name") %>
```

攻击者发送链接 `main.jsp?first_name=<script>alert("XSS Test")</script>`，脚本执行。

### 5.2 修复方案：OWASP Java Encoder + JSTL

```jsp
<%@ taglib prefix="e" uri="https://www.owasp.org/index.php/OWASP_Java_Encoder_Project" %>

First Name: ${e:forHtml(param.first_name)}
Last Name:  ${e:forHtml(param.last_name)}
```

**核心思路**：数据在输出的那一刻进行 HTML 实体编码，`<` 变成 `&lt;`，浏览器将其显示为纯文本而不是执行。

---

## 六、存储型 XSS 防御（WebGoat 练习 4）

### 6.1 漏洞代码（Java 示例）

```java
public class AntiSamyController {
    public void saveNewComment(int threadID, int userID, String newComment) {
        // 直接存入数据库，没有任何过滤
        MyCommentDAO.addComment(threadID, userID, newComment);
    }
}
```

### 6.2 修复方案：OWASP AntiSamy

```java
import org.owasp.validator.html.*;

public class AntiSamyController {
    public void saveNewComment(int threadID, int userID, String newComment) {
        Policy policy = Policy.getInstance("antisamy-slashdot.xml");
        AntiSamy as = new AntiSamy();
        CleanResults cr = as.scan(newComment, policy);
        MyCommentDAO.addComment(threadID, userID, cr.getCleanHTML());
    }
}
```

**核心思路**：AntiSamy 不是简单过滤，而是基于**可配置策略文件**解析 HTML，只保留策略允许的标签和属性（白名单模式），生成"干净"的 HTML。

### 6.3 输出编码 vs 输入净化

```
场景选择:
  纯文本内容    → 用输出编码（HTML 实体编码），更简单高效
  富文本内容    → 用 AntiSamy 类库净化，保留安全格式
  两者结合      → 先净化再编码，双重保险
```

---

## 七、DOM 型 XSS 防御

### 7.1 为什么 DOM 型更难防御？

```
反射型/存储型:
  数据 → 服务端模板引擎 → 默认转义 → 安全

DOM 型:
  数据 → JS 直接读 → .html() / innerHTML → 无默认转义 → 危险
  ↑ 不经过服务端，模板引擎的保护完全绕过
```

### 7.2 防御原则

**Rule #1：永远不要用 `innerHTML`/`.html()` 处理用户可控数据**

```javascript
// ❌ 危险
$('.lesson-content').html('test:' + param);

// ✅ 安全 — 使用 textContent
document.querySelector('.lesson-content').textContent = 'test:' + param;

// ✅ 安全 — jQuery 方式
$('.lesson-content').text('test:' + param);
```

**Rule #2：如果必须用 innerHTML，先编码**

```javascript
// ✅ 编码后使用
$('.lesson-content').html(encodeHtml('test:' + param));

function encodeHtml(str) {
    return str.replace(/&/g, '&amp;')
              .replace(/</g, '&lt;')
              .replace(/>/g, '&gt;')
              .replace(/"/g, '&quot;')
              .replace(/'/g, '&#x27;')
              .replace(/\//g, '&#x2F;');
}
```

### 7.3 jQuery 的陷阱（WebGoat 特别提到）

```javascript
// ❌ 危险 — .html() 解析 HTML
$selector.html(userInputHere);

// ✅ 安全 — .text() 只当作文本
$selector.text(userInputHere);

// ⚠️ 如果必须用 .html()，确保先编码
$selector.html(someEncodeHtmlMethod(userInputHere));
```

---

## 八、完整防御流程

### 8.1 从代码审查到修复的步骤

```
Step 1 — 识别输出点
  找到代码中所有将数据显示到页面的地方
  关键词: innerHTML, .html(), document.write, <%= ... %>

Step 2 — 判断数据来源
  数据是否来自用户输入？
  数据是否来自数据库（原始可能为用户输入）？
  核心原则: 如果怀疑，全部当不可信数据处理

Step 3 — 确定上下文
  HTML 正文?   → HTML 实体编码 (&lt; &gt; &quot; &#x27; &amp;)
  HTML 属性?   → 属性编码 + 确保用引号包裹
  JavaScript?  → JS 编码，或最好别往 JS 里写用户数据
  CSS?         → CSS 编码（最容易被忽略）
  URL?         → URL 编码 + 验证协议（禁止 javascript:）

Step 4 — 选择编码工具
  Java:         OWASP Java Encoder
  JS/TS:        DOMPurify, textContent
  Python:       Jinja2 自动转义, html.escape()
  PHP:          htmlspecialchars()
  C#:           AntiXSS Encoder
  React:        JSX 默认转义（不要用 dangerouslySetInnerHTML）
  Vue:          模板 {{ }} 默认转义（不要用 v-html）

Step 5 — 实施并测试
  确认编码后的输出不会执行脚本
  测试特殊字符: < > " ' & /
  测试绕过 payload: <img src=x onerror=alert(1)>, <svg onload=...>
```

### 8.2 防御清单

```
□ 输出编码: 每个输出的地方都确认编码了吗？
  □ HTML Body 上下文 → HTML Entity 编码
  □ HTML Attribute 上下文 → 属性编码 + 引号包裹
  □ JavaScript 上下文 → JS 编码（或避免）
  □ CSS 上下文 → CSS 编码（或避免）
  □ URL 上下文 → URL 编码 + 协议白名单

□ 不使用黑名单过滤
  □ 不搜索过滤 <script>、javascript: 等字符串
  □ 不使用正则表达式过滤"危险标签"

□ 安全 API
  □ innerHTML → textContent
  □ .html() → .text()
  □ eval() → JSON.parse()

□ 富文本场景
  □ 使用 AntiSamy / DOMPurify 等服务端/客户端净化
  □ 策略文件使用白名单模式

□ CSP
  □ 响应头设置了 Content-Security-Policy
  □ script-src 限制为 'self' 或可信来源
  □ 不使用 'unsafe-inline' 和 'unsafe-eval'

□ 字符集
  □ 页面明确声明了 UTF-8 字符集
```

---

## 九、针对你的 WebGoat 学习

### 9.1 课程对应关系

| 课程 | XSS 类型 | 防御重点 |
|------|---------|---------|
| Cross Site Scripting (lesson 4) | 反射型 / DOM 型 | 理解 XSS 原理和攻击方式 |
| Cross Site Scripting (stored) (lesson 5) | 存储型 | 理解持久化 XSS |
| Cross Site Scripting (mitigation) (lesson 6) | **全部** | **本章就是防御总结** |

### 9.2 两个练习的关键技能

- **练习 3（反射型修复）**：用 OWASP Java Encoder 的 `forHtml()` 方法对 JSP 输出编码
  ```
  <%= request.getParameter("first_name") %>
  → ${e:forHtml(param.first_name)}
  ```

- **练习 4（存储型修复）**：用 AntiSamy 扫描和净化用户输入
  ```
  MyCommentDAO.addComment(threadID, userID, newComment);
  → 先用 AntiSamy.scan() 净化，再用 getCleanHTML() 获取结果存入
  ```

---

## 十、一句话总结

> **对所有输出到页面的不可信数据，在输出那一刻，根据所处的 HTML/属性/JS 上下文，使用对应的编码函数进行转义。永不用黑名单，永不信任输入，永远在出口设防。**
>
> — WebGoat + OWASP Cheat Sheet 核心思想
