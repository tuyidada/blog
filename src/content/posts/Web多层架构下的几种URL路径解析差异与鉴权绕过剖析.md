---
title: "Web 多层架构下的几种 URL 路径解析差异与鉴权绕过剖析"
description: "探索web多层架构下网关绕过的几种方式"
pubDatetime: 2026-12-01T12:32:00Z
author: tuyi
tags:
  - 网关绕过
  - AI润色
---

# Web 多层架构下的几种 URL 路径解析差异与鉴权绕过剖析

在日常安全测试中，遇到一些玄学的现象：同一个接口末尾加 `/` 返回 200，不加 `/` 却返回 404；同一个 URL 在浏览器和 `curl` 中响应截然不同；在路径后加 `;ab=c` 能绕过网关鉴权，开发修复后改成 `;ab=c/` 竟然又绕过了,本质上是由于对URL的规范化不一致导致的，下面是我对此的一些理解

## 一、复盘

在现代 Web 架构中，一个 HTTP 请求很少直接打到业务代码，通常要依次穿过：

```mermaid
flowchart LR
    Client["客户端 (浏览器 / curl)"] --> Edge["边界层 (CDN / SLB / WAF)"]
    Edge --> Proxy["反向代理层 (Nginx / OpenResty)"]
    Proxy --> Gateway["API 网关层 (SCG / Kong / APISIX)"]
    Gateway --> Container["Servlet 容器 (Tomcat / Jetty)"]
    Container --> App["业务框架 (Spring MVC / Controller)"]
```

每一层都有自己的 URI 解析器、路由匹配规则和安全策略。一旦上下游对同一个请求的理解出现偏差，就会衍生出以下三类高频问题：

1. 尾斜杠分歧：
   - `GET /aaa/bbb/` ⟹ 正常返回（200 / 跳转）
   - `GET /aaa/bbb` ⟹ 404 Not Found
2. 客户端结果分歧：
   - 同一个接口与参数，使用 浏览器 请求返回 `404 Not Found`，而使用 **`curl`** 请求却返回 `403 Forbidden`，且两者的响应头、错误页细节完全不同。
3. 分号参数绕过：
   - 在受保护路径后添加 `;ab=c`（如 `/api/admin;ab=c`）可以绕过网关鉴权；
   - 将其改为 `;ab=c/`（如 `/api/admin;ab=c/`），依然可绕过鉴权



## 二、为什么末尾加 `/` 正常，不加 `/` 返回 404

出现不加 `/` 报 404，加 `/` 正常返回，核心原因在于上游严格拦截/路由与下游宽松匹配之间的不对齐。

### 1. Nginx / WAF 的规则与Spring MVC 的规则不一致

常见情景如下：

```nginx
# 隐患配置 1：精确匹配，仅拦截了不带尾斜杠的路径
location = /aaa/bbb {
    return 404;
}

# 隐患配置 2：正则用 $ 锚定结尾，漏掉了可选的末尾斜杠 /?
location ~* ^/aaa/bbb$ {
    return 404;
}

# 通用代理规则：负责把业务路径转发给后端
location /aaa/ {
    proxy_pass http://backend;
}
```

当请求进入时，就会出现如下分裂：

```mermaid
flowchart TD
    R1["GET /aaa/bbb"] --> N1{"Nginx 匹配规则"}
    N1 -- "命中精确规则 location = /aaa/bbb" --> B1["直接返回 404 Not Found"]

    R2["GET /aaa/bbb/"] --> N2{"Nginx 匹配规则"}
    N2 -- "未命中精确规则，落入 location /aaa/" --> P2["转发至后端 Spring MVC"]
    P2 --> S2["Spring MVC 默认开启 TrailingSlashMatch = true，映射到 /bbb"]
    S2 --> B2["正常返回业务逻辑"]
```

**为什么后端会认 `/aaa/bbb/`？**

- 在 Spring Framework 5.x / Spring Boot 2.x 及更早版本中，`PathMatchConfigurer.setUseTrailingSlashMatch(true)` 默认开启。
- 即使后端 Controller 定义的是 `@GetMapping("/bbb")`（没有 `/`），Spring MVC 也会默认认为 `/bbb` 和 `/bbb/` 是同一个路由。
- (注：正是因为这种宽容度引发了大量安全绕过与路由歧义，Spring Framework 6.0 / Spring Boot 3.0 起已正式将 `setUseTrailingSlashMatch` 标记为 `@Deprecated` 并默认改为 `false`。但大量存量 Java 业务仍运行在 Spring Boot 2.x 之上。)

### 2. 其他可能的限制点

除了规则不一致外，还有两种常见成因：

- **反向代理 / 网关路由前缀带 `/`**：
  例如配置了 `location /aaa/bbb/ { proxy_pass ...; }`，同时外层存在另一个抢占匹配 `/aaa/bbb` 的静态目录规则（如 `location /aaa/ { root /var/www; }`）或网关精确路由断言，导致不带 `/` 时落入了静态文件目录，找不到对应文件而返回 404。
- **后端框架严格模式**：
  若后端路由本身显式定义为带 `/` 的路径（如 `/bbb/`），且关闭了自动补斜杠重定向（例如 Django `APPEND_SLASH = False`、Flask `strict_slashes = True`、Spring Boot 3+），不加 `/` 时会由后端应用直接返回 404。

### 3. 通过不同的回显判断是哪一层

| 404 响应特征 | 拦截/限制所在层级 |
|---|---|
| 纯 HTML `<h1>404 Not Found</h1>` + `<hr><center>nginx</center>` 或 `msie_padding` 注释 | **Nginx / OpenResty **这种网关层 |
| JSON 格式 `{"timestamp":...,"status":404,"error":"Not Found","path":"..."}` 或 Whitelabel Error Page | **Spring Boot 应用层** |

## 三、浏览器访问和 `curl` 访问的结果不同

在安全测试中，遇到浏览器打开返回 404，换 `curl` 发同一个 URL 却返回 403的情况

### 1. 抓包指纹分析）

观察同一目标在发包工具中仅切换客户端请求头后的典型响应差异：

| 对比维度 | `curl` 请求组（返回 `403`） | 浏览器请求组（返回 `404`） |
|---|---|---|
| **关键请求头** | `User-Agent: curl/8.x`<br/>`Accept: */*` | `User-Agent: Mozilla/5.0 ... Chrome/...`<br/>`Accept: text/html,...`<br/>`Sec-Ch-Ua` / `Sec-Fetch-*`<br/>`Accept-Encoding: gzip, deflate, br` |
| **HTTP 状态码** | `403 Forbidden` | `404 Not Found` |
| **`Server` 响应头** | `Server: nginx`（存在） | 无 `Server` 响应头（已抹除） |

**分析**

1. **两个响应不是同一个节点生成的**
   
   `403` 响应保留了 `Server: nginx` 和 `<hr><center>nginx</center>`。
   
   `404` 响应虽然抹除了 `Server` 头和 `<hr><center>nginx</center>`，但底部出现了 6 行 `<!-- a padding to disable MSIE and Chrome friendly error page -->`。这段注释源自 Nginx 源码 `src/http/ngx_http_special_response.c` 中的 `msie_padding on` 机制：仍属于nginx网关层。
2. **测试发现 `Accept` 请求头有问题**
   
   通过控制变量法逐一替换请求头实测发现：并不是 `User-Agent` 导致的差异，而是 `Accept` 请求头直接决定了走 `404` 还是 `403`：
   
   携带浏览器导航头 `Accept: text/html,application/xhtml+xml,application/xml;q=0.9,...` ⟹ 返回 404
   
   改为 `Accept: */*` ⟹ 返回 403
   
   背后的逻辑：

```mermaid
flowchart TD
    Req["客户端请求"] --> Outer["外层 Nginx / 边界网关 (无 Server 头，无 nginx 尾注，加第 1 个 Vary)"]
    Outer -- "Accept 含 text/html (识别为浏览器页面访问)" --> BranchA["直接在外层拦截返回 404，或路由至前端静态站点找不到该路径"]
    BranchA --> ResA["404 Not Found | 无 Server 头 | 1 个 Vary"]

    Outer -- "Accept: */* (未命中 text/html 规则，识别为 API/接口调用)" --> Inner["转发至内层业务 Nginx / WAF (带 Server: nginx，加自身 Vary)"]
    Inner --> BranchB["内层拦截请求 (如命中接口鉴权/XSS 防护/访问控制)"]
    BranchB --> ResB["403 Forbidden | Server: nginx | 2 个 Vary | 含 nginx 尾注"]
```

**为什么会出现这种现象**

1. **防浏览器直接访问后端接口 / 防 XSS 弹窗（测试paylod带有xsspoc）**：
   在 Nginx / OpenResty 中通过 `$http_accept` 判断客户端是否期望渲染 HTML 页面，若直接用浏览器导航打开纯 API 接口，直接返回 404 隐藏接口或阻止反射型 XSS 在浏览器中渲染执行：
   
   ```nginx
   # 典型加固写法：禁止浏览器直接以页面形式打开后端接口
   if ($http_accept ~* "text/html") {
       return 404;
   }
   ```
2. **前后端同域部署的路由分流**：
   部分前后端同域系统会根据 `Accept` 是否包含 `text/html` 做内容协商分流——含 `text/html` 交给前端静态目录（`root /var/www/dist`，找不到对应静态路由或资源即报 404），`application/json` 或 `*/*` 才 `proxy_pass` 给后端 API 集群（进入内层 Nginx 后触发 403）。
3. **WAF / 网关针对不同流量类型的差异化处置策略**：
   部分 WAF 会将携带 `Accept: text/html` 且含 XSS Payload（如 `javascript:confirm(...)`）的请求直接在外层按页面防探测/静默丢弃返回 404；而对 `Accept: */*` 的请求放行至下游或交给另一套接口防护引擎返回 403。

**结论**：在实际工作中，不要因为打开接口报 404 就断定接口不存在或已下线！将 `Accept` 改为 `*/*` 或 `application/json此类尝试绕过网关层的限制。

## 四、 ;ab=c ;ab=c/ 绕过网关鉴权

这是 Java 生态（Tomcat + Spring MVC）与前置网关/代理联用时最经典、也最容易修完又绕的漏洞链。

### 1. ;ab=c` 绕过网关鉴权的原理

#### 什么是 `;ab=c`
根据 RFC 3986 (Section 3.3) 规范，URI 的每一个路径段（Path Segment）都允许通过分号 `;` 携带路径参数（Path Parameters / Matrix Variables）。在 Java Servlet 体系中最常见的合法用法就是会话标识 `;jsessionid=xxxx`。

例如在 `/api/admin;ab=c` 或 `/public/..;ab=c/admin` 中，`;ab=c` 属于路径段上的矩阵参数。

#### 为什么能绕过网关？
Tomcat 在 `CoyoteAdapter.parsePathParameters()` 中，会遍历 URI 的每一个路径段，自动剥离每个 `;` 到下一个 `/`之间的所有内容，再交给 Servlet / Spring 分发。Spring MVC 中的 `UrlPathHelper` 也默认开启 `removeSemicolonContent = true`，同样会自动去除分号内容。因此，在后端眼里：`/api/admin;ab=c` 等价于 `/api/admin`。但在网关层许多网关不按 Servlet 规范剥离矩阵参数，而是把 `;ab=c` 当作普通字符做字符串匹配。

由此衍生出三种高频绕过姿势：

| 绕过姿势 | Payload 示例 | 网关 | 后端 |
|---|---|---|---|
| 黑名单 / 鉴权路由精确匹配绕过 | `/api/admin;ab=c` | 不等于需鉴权的 `/api/admin`，未命中拦截规则而放行 | 剥离 `;ab=c` ⟹ 执行 `/api/admin` |
| 静态后缀白名单绕过 | `/api/admin;ab=c.js` | 以 `.js` 结尾，命中静态资源免鉴权白名单 | 剥离 `;ab=c.js` ⟹ 执行 `/api/admin` |
| 目录白名单 + 跨目录穿越绕过 | `/login/..;ab=c/admin` | 以 `/login/` 开头，且 `..;ab=c` 不是 `..`，网关路径归一化不折叠它 ⟹ 放行 | 剥离 `;ab=c` 变成 `/login/../admin` ⟹ 折叠为 `/admin` |

---

### 2. `;ab=c/` 绕过

在真实环境中，此类的绕过多半是由于不完整修复导致的：

```mermaid
flowchart TD
    Req["攻击请求: /api/admin;ab=c/"] --> Fix{"网关的不完整修复"}

    Fix -- "缺陷 1: 正则锚定末尾 matches('.*;[^/]+$')" --> Bypass1["末尾有 '/'，正则不匹配 ⟹ 放行"]
    Fix -- "缺陷 2: 只检查最后一个 '/' 后的段落" --> Bypass2["lastSegment 为空串，不含 ';' ⟹ 放行"]
    Fix -- "缺陷 3: 仅剥离分号，未规范化尾斜杠" --> Bypass3["'/api/admin/' != '/api/admin' ⟹ 放行"]

    Bypass1 --> Backend["到达后端 Tomcat + Spring MVC"]
    Bypass2 --> Backend
    Bypass3 --> Backend

    Backend --> Step1["Step 1: Tomcat 按段剥离 ';ab=c' ⟹ /api/admin/"]
    Step1 --> Step2["Step 2: Spring MVC 尾斜杠宽容匹配 ⟹ /api/admin"]
    Step2 --> Pwn["鉴权被绕过"]
```

## 五、结论

在真实环境中，这类问题依然存在，虽然现在ai如此发达，但是在脱离ai时，我们要做的是保证这种敏锐的嗅觉来发现这种问题，配合ai进行更加深入的挖掘
