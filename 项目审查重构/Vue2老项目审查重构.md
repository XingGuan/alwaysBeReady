### 项目背景 
`Vue2`生态的老版本组合
+ `vue` 2.6.12
+ `vue-router` 3.4.9
+ `vuex` 3.6.0
+ `element-ui` 2.15.0  
+ `typescript` 3.9.7  

> Vue Router 3.4.9 属于 `3.x`,它没有`v4`的"守卫可以`return false/return route/返回Promise自动解析"语义`"。守卫的返回值会被直接丢弃，所以只能靠显式`next()`表态。  

> `3.4.9` 也还没有 `router.addRoute`（3.5.0 才引入），所以项目走的是静态 `routes` 数组 + `meta.access` 字段做权限过滤，加动态路由得升级到 3.5+ 或改用它路。  

> `Vue 2.6.12` 不支持 `Composition API`（需要额外装 `@vue/composition-api`），因此组件层只能继续用 `vue-class-component` / `vue-property-decorator` 那一套。  

> 路由守卫是"审批制"：每次导航都要被明确批准或拒绝一次。漏掉表态，这一跳就悬在半空——首屏表现为白屏，站内表现为点击无反应；而 `async` 守卫不会因为函数执行结束就自动获批。  

#### 1.问题（1）路由守卫缺失   

```javascript
router.beforeEach(async (to, from, next) => {
  const exchangeToken = to.query.exchangeToken;
  const systemCode = to.query.systemCode;
  let exchangeLoginSuccess: any = sessionStorage.getItem(
    "exchangeLoginSuccess"
  );
  exchangeLoginSuccess =
    exchangeLoginSuccess && exchangeLoginSuccess === "true" ? true : false;
  if (
    to.path === "/login" ||
    (to.path === "/revisePassword" && !exchangeLoginSuccess) ||
    (to.path === "/componentRevisePassword" &&
      localStorage.getItem("saasUser") &&
      !exchangeLoginSuccess)
  ) {
    next();
  } else {
    if (exchangeToken && systemCode && !exchangeLoginSuccess) {
      const res: any = await fetchLoginByToken(exchangeToken, systemCode);
      // 【隐患C-1】↑ await 之后若下面任意一行抛错，守卫从这里就断了，两个缺口都走不到
      if (res && res.ss) {
        handelLoginResult(res);
        // 【隐患C-1】↑ handlePermissionNew / changeLogin 里抛错即中断（隐性未表态，无 next）
        sessionStorage.setItem("exchangeLoginSuccess", "true");
        const token = localStorage.getItem("saasToken");
        const userName = localStorage.getItem("userName");
        if (userName || token) {
          if (to.path === "/home" || to.path === "/emojiGroup") {
            next();
          } else {
            next("/home");
          }
        }
        // 【缺口A】缺 else —— res.ss 为真但 res.dt 缺失时，这里既没 next 也没兜底
      } else {
        // 【缺口B】的入口有 3 种：res 为 undefined / res 为 null / res.ss 为 false
        if (res && res.em) {
          store.dispatch("userStore/initUserStore");
          const errorTip = `${res.em},请重新跳转授权!`;
          Vue.prototype.$message({
            showClose: true,
            message: errorTip,
            duration: 0,
            type: "error",
          });
        }
        // 【缺口B】整个 else 分支唯一缺少表态的地方，res 为 undefined/null 时 if 也进不去
        // next("/login");
      }
    } else {
      upload.refresh(to.path);
      // 【隐患C-2】↑ 这里抛错同样中断；下面 JSON.parse 亦然
      const token = localStorage.getItem("saasToken");
      if (token === null || token === "") {
        next("/login");
      } else {
        if (to.path === "/") {
          next("/home");
        } else {
          let pageAccessData: any = [];
          if (
            store.getters["userStore/getPageAccessData"] !== "undefined" &&
            store.getters["userStore/getPageAccessData"] &&
            typeof store.getters["userStore/getPageAccessData"] === "string"
          ) {
            pageAccessData = JSON.parse(
              store.getters["userStore/getPageAccessData"]
              // 【隐患C-2】↑ localStorage 里若是坏 JSON（非 "undefined" 字符串），这里抛错即中断
            );
          } else {
            pageAccessData = store.getters["userStore/getPageAccessData"];
          }
          const status = pageAccessData.includes(to.meta.access);
          if (status) {
            next();
          } else {
            if (to.path === "/home") {
              next();
            } else {
              next("/home");
            }
          }
        }
      }
    }
  }
});
```
改动之后
```plaintext
fix(router): 补全路由守卫缺失的 next()，修复免登失败白屏

- 交换登录成功/失败/异常统一收敛，避免异步守卫未调用 next() 导致导航永久挂起
- handelLoginResult 返回 boolean，接口报成功但缺少 dt 时按失败处理
- 权限数据解析加 try/catch 与 Array.isArray 保护，脏缓存不再抛 TypeError
- 失败提示改为 3 秒自动关闭；跳转使用 replace，避免浏览器后退重复触发免登
- 弱密码跳转改密页前清除免登标记，修复改密页被弹回登录页
```  
```javascript
// 返回是否真正拿到用户信息并写入本地登录态，供守卫判断免登是否成功
const handelLoginResult = (data: any): boolean => {
  if (!data || !data.dt) {
    return false;
  }
  const { sysPermissionTreeVo, ...userInfo } = data.dt;
  const result = sysPermissionTreeVo
    ? handlePermissionNew(sysPermissionTreeVo)
    : {};
  const info = {
    user: data.dt,
    permissionList: result,
  };
  store.dispatch("userStore/initUserStore");
  store.dispatch("userStore/commitLogin", info);
  return true;
};

router.beforeEach(async (to, from, next) => {
  // to:Route 即将要进入的目标路由对象
  // from:Route 当前导航正要离开的路由
  const exchangeToken = to.query.exchangeToken;
  const systemCode = to.query.systemCode;
  let exchangeLoginSuccess: any = sessionStorage.getItem(
    "exchangeLoginSuccess"
  );
  exchangeLoginSuccess =
    exchangeLoginSuccess && exchangeLoginSuccess === "true" ? true : false;
  if (
    to.path === "/login" ||
    (to.path === "/revisePassword" && !exchangeLoginSuccess) ||
    (to.path === "/componentRevisePassword" &&
      localStorage.getItem("saasUser") &&
      !exchangeLoginSuccess)
  ) {
    next();
  } else {
    if (exchangeToken && systemCode && !exchangeLoginSuccess) {
      // vue-router 3.x 的异步守卫若抛异常或未调用 next()，导航会永久挂起（表现为白屏），
      // 故此处无论成功、失败还是异常，都必须且只能调用一次 next()
      let res: any;
      let loginSuccess = false;
      try {
        res = await fetchLoginByToken(exchangeToken, systemCode);
        loginSuccess = !!res && !!res.ss && handelLoginResult(res);
      } catch (error) {
        console.error("Error exchange login:", error);
        loginSuccess = false;
      }
      // 先读取本地登录态再清理，避免被 initUserStore 清空后取不到
      const token = localStorage.getItem("saasToken");
      const userName = localStorage.getItem("userName");
      if (loginSuccess && (userName || token)) {
        sessionStorage.setItem("exchangeLoginSuccess", "true");
        if (to.path === "/home" || to.path === "/emojiGroup") {
          next();
        } else {
          next("/home");
        }
      } else {
        // 交换登录失败：包含返回失败、返回体缺 dt、请求异常返回 undefined 三种情况
        sessionStorage.removeItem("exchangeLoginSuccess");
        store.dispatch("userStore/initUserStore");
        const errorTip =
          res && res.em
            ? `${res.em},请重新跳转授权!`
            : "免登失败,请重新跳转授权!";
        // Vue.prototype.$message.error(errorTip);
        // 此处后续会跳转到登录页，提示需自动消失，避免常驻遮挡登录表单
        Vue.prototype.$message({
          showClose: true,
          message: errorTip,
          duration: 3000,
          type: "error",
        });
        // 用 replace 跳转，避免用户后退回到带 exchangeToken 的地址再次触发失败的免登
        next({ path: "/login", replace: true });
      }
    } else {
      upload.refresh(to.path);
      const token = localStorage.getItem("saasToken");
      if (token === null || token === "") {
        next("/login");
      } else {
        if (to.path === "/") {
          next("/home");
        } else {
          const rawPageAccessData =
            store.getters["userStore/getPageAccessData"];
          let pageAccessData: any = [];
          if (typeof rawPageAccessData === "string") {
            // 页面权限可能是字符串形式的数组，解析失败时降级为空数组，避免守卫抛异常导致导航挂起
            try {
              pageAccessData = JSON.parse(rawPageAccessData);
            } catch (error) {
              console.error("Error parsing pageAccessData:", error);
              pageAccessData = [];
            }
          } else {
            pageAccessData = rawPageAccessData;
          }
          const status =
            Array.isArray(pageAccessData) &&
            pageAccessData.includes(to.meta.access);
          if (status) {
            next();
          } else {
            if (to.path === "/home") {
              next();
            } else {
              next("/home");
            }
          }
        }
      }
    }
  }
});
```  

#### 2.裸JSON.parse加保护  
`JSON.parse`和`decodeURIComponent`解析抛错，出现"整页挂死"而不是局部报错情况：因为当前行代码写在`class`字段初始化器里，执行时机是组件实例构造期，不在`created/mounted`里。
此时异常直接冒泡到`Vue`的实例化调用栈，`Vue`没有错误边界能捕获它；结果是整个组件实例都没构造完，内容区一片空白，只有控制台有错，用户感觉就是"页面死了"。所以它比`creted`里抛错更严重——至少组件还有壳。
```ts
 info = JSON.parse(decodeURIComponent((this as any).$route.query.info)); 
```  
##### `decodeURIComponent()`错误  

> `decodeURIComponent`的解码错误几乎都指向同一个结果：抛出`URIError：malformed URI sequence`。触发这个错误的核心条件只有两个，`MDN`对此有明确的定义。

`decodeURIComponent`触发解码错误的情况：

+ 情况一：非法的`%`序列（裸`%`或截断）  
`decodeURIComponent`严格要求`%`后面必须紧跟**两位十六进制数字**（`0-9,a-f,A-F`）。违反这个规则的任何形式都会直接报错。  
1.裸`%`  
一个`%`后面没有跟任何内容，或者跟了非十六进制字符，都属于此类。  
```javascript
decodeURIComponent("%"); // 报错
decodeURIComponent("100%"); //报错 
decodeURIComponent("%Directory"); //报错，因为 % 后面的两个字符 D 和 i 中，i 不是十六进制数字，无法组成合法的 %XX 转义。
```  
2.被截断的转义序列  
编码后的数据在传输中丢失了尾部，导致`%xx`不完整。例如，一个完整的序列`%E4%B8%AD`("中")如果只剩下`%E4%B8%A`,最后一位`A`无法构成完整的两位十六进制数，就会报错。  
```javascript
  decodeURIComponent("%E0%A4%A");  // 报错：最后一段`%A`不完整
```  
**情况二：无效的`UTF-8`字节序列**  
即使所有`%`后面都跟着合法的两位十六进制数，如果这些字节组合起来**无法构成一个有效的`UTF-8`字符**，解码同样会失败。  
一个经典的例子是孤立的使用多字节字符的"续字节"：  
```javascript
  decodeURIComponent("AF"); // 报错
```  
`%AF`在`UTF-8`中是一个合法的字节值，但它是一个"续字节"，必须跟随在一个"前导字节"后面（例如`%C2%AF`才能正确表示字符`-`）。单独出现时，它不代表任何有效字符，因此解码器会判定为非法序列。  

如何安全地处理解码  
鉴于上述错误难以完全避免（尤其是处理外部输入时），在实际代码中始终假定输入可能不合法，并采用防御性措施。  
推荐模式：使用`try……catch`包裹  
这是处理不可信输入的标准做法，可以防止整个应用因为一个坏参数而崩溃。  
```javascript
function safeDecodde(value){
  if(typeof value !== 'string') return value;
  try{
    return decodeURIComponent(value);
  }catch(e){
    // 解码失败，返回原始值进行其他降级处理
    consoel.warn('Decoding failed for:',value,e);
    return value;
  }
}
```
**特殊情况：已被编码的`%`**  
如果原始数据本身就包含`%`字符，正确的做法是在编码阶段将其处理为`%25`。解码时`%25`会被安全地还原为`%`,而不会引发错误。  

> 总结：
> `decodeURIComponent`的解码错误源于输入**不符合严格的百分号编码和`UTF-8`编码规范**。当你处理来自`URL`、用户输入或任何不可信来源的编码数据时，最稳妥的方式就是用`try……catch`将其包裹起来，为解码失败提供一个安全的兜底方案。  

`try……catch`能兜住`URIError:malformed URI sequence`,根本原因是：`decodeURIComponent`遇到非法序列时，是同步地"抛出异常"，而`try……catch`的作用就是捕获当前执行上下文中同步抛出的异常。   
`try……catch`捕获`try`块内同步异常，把控制流转到`catch`，从而阻止错误冒泡、给解码失败一个兜底分支。它兜的是"异常",不是"坏数据"。

##### `JSON.parse()`错误  
什么时候 `JSON.parse` 会失败？为什么需要`JSON.parse`?  
`JSON.parse`失败，基本是因为你给它的文本不符合`JSON`语法；
需要它，是因为网络、存储、`API`拿到的通常是`JSON`字符串，必须反序列化成`JS`才能操作。  
1.什么时候`JSON.parse()`会失败？  
`JSON.parse(text)`在解析失败时通常抛出`SyntaxError`（语法错误）, 不是返回`null`或`undefined`。  

`JSON`只允许这些值：  
+ 对象:`{}`  
+ 数组：`[]`  
+ 字符串：必须双引号  
+ 数字：十进制`JSON`数字  
+ `true`/`false`
+ `null`  

`JSON`不允许：单引号、注释、尾逗号、未加引号的键、`undefined`、函数、`NAN`、`Infinity`、`Bigint`字面量等。  

**非字符串参数可能隐式转换**  
规范上 `JSON.parse` 会先把参数转成字符串，所以会出现一些"奇怪"结果；  
```javascript
  JSON.parse(null)  // 等价于 JSON.parse('null'),返回 null  
  JSON.parse(123) // 等价于 JSON.parse('123'),返回 123  
  JSON.parse(true) // 返回true  
  JSON.parse(undefined) // 转成'undefined',抛 SyntaxError  
  JSON.parse({}) // 转成'[Object Object]',抛 SyntaxError
```
> 实际开发中应始终传字符串。    

`reviver`抛错也会导致失败，`JSON.parse(text,reviver)` 的第二个参数`reviver`(恢复/还原)是解析完成后用来转换/过滤结果的函数；如果它在执行过程中抛出异常，这个异常会直接从`JSON.parse`传播出来，导致整个`JSON.parse`调用失败——不会返回解析后的对象，而是抛错。  

```javascript
JSON.parse('{"a":1}',(key,value)=>{
  if(key === 'a') throw new Error('boom');
  return value;
})
// 抛 `Error:boom`
```  
资源/环境限制  
超大文本、极深嵌套可能导致内存或栈相关错误；某些环境对`BOM`开头也比较严格。一般业务里最常见还是语法错误。   

2.为什么需要`JSON.parse`?  
因为`JSON`是文本格式，不是内存中的`JS`对象。  
例如接口返回的是字符串：  
```javascript
  const text = '{"name":"Alice","age":18}'
  // 这时 text 只是字符串，不能直接 text.name  
  const data = JSON.parse(text);
  console.log(data.name); // Alice
```  
典型场景EG：  

```javascript
  // fetch 响应  
  const res = await fetch('api/user');  
  const data = await res.json(); // 内部大致是读文本 + JSON.parse  

  // localStorage 只能存字符串  
  const user = JOSN.parse(localStorage.getItem("user"));  
  // 跨语言/跨传输系统  
  // Java/Python/Go  服务端生成 JSON 文本，JS 端解析成对象
```  
对应关系：  
```javascript
  JSON.stringify(obj); // JS 值 ——> JSON字符串：序列化
  JSON.parse(str); // JSON 字符串 ——> JS 值：反序列化
```  
3.关键注意点  
+ 失败时用`try/catch`:  
```javascript
  try {
    const data = JSON.parse(text);
  } catch(e){
    console.error('JSON 格式不合法',e);
  }
```
+ `JSON.parse('null')`是成功的，结果是`null`，所以不能用"返回值是否为假"判断解析是否失败。
"返回值是否为假"通常指：
```javascript
  if(!res){
    // 认为解析失败
  }
```  




### 拓展  
#### `URIError:malformed URI sequence`
> `URIError: malformed URI sequence`  
+ `URIError`：`URI`错误（`URI=Uniform Resource Identifier`,统一资源标识符）  
+ `malformed`：格式错误的、畸形的、不合规范的  
+ `URI sequece`:`URI`序列(这里指 `URI` 编码/解码中的字符序列)  
+ `URI`错误：格式错误的`URI`序列  
+ **`URI`编解码错误：传入的`URI`字符串格式不正确/不合法。**  

`URIError:malformed URI sequence`是一个`JavaScript`异常，它的核心意思是：**你传递给`URI`处理函数的字符串格式不正确，导致编码或解码操作失败**。  
一般什么情况下会触发这个错误？  
这个错误通常是由`JavaScript`中四个与`URI`处理相关的全局函数抛出：`decodeURI()`、`encodeURI()`、`encodeURIComponent()`和`decodeURIComponent()`。当它们接收到的参数字符串不符合规范时，就会报错。   
浏览器不同，报错信息可能略有差异，但含义相同：  
+ `Firefox: URIError: malformed URI sequence`  
+ `Chrome (V8): URIError: URI malformed`  
+ `Safari: URIError: String contained an illegal UTF-16 sequence.`  

#### `encodeURI()`、`decodeURI()`、`encodeURIComponent()` 、`decodeURIComponent` 4个函数区别  

这四个函数可以分成两组：  
+ `encodeURI/decodeURI`：面向**完整`URI`**  
+ `encodeURIComponent/decodeURIComponent`：面向**`URI`的某个组件/参数值**  

> "面向`URI`的某个组件/参数值"  
+ 组件：`URI`的组成部分，比如协议、主机、路径、查询字符串、锚点。
+ 参数值：查询字符串里某个参数的值，比如`?name=张三&age=18`中的`张三`和`18`。
> `encodeURIComponent`的设计目标就是：你给它一段**要放进`URI`某个位置的内容**,它把这段内容里可能破坏`URI`结构的字符串全部编码掉，保证这段内容能安全地作为那个组件、参数值使用。   

核心区别是：哪些**字符会被编码/解码**。

| 函数 | 作用 | 不编码/不解码的字符 | 典型用途 |
| --- | --- | --- | --- |
| `encodeURI(str)` | 编码完整 URI | 字母数字和 `; , / ? : @ & = + $ # - _ . ! ~ * ' ( )` | 编码整个 URL，保留 URL 结构 |
| `decodeURI(str)` | 解码完整 URI | 不会解码 URI 保留字符的转义，如 `%3F`、`%2F`、`%23` 等 | 配合 `encodeURI` |
| `encodeURIComponent(str)` | 编码 URI 组件 | 字母数字和 `- _ . ! ~ * ' ( )` | 编码 query 参数值、路径段、表单值 |
| `decodeURIComponent(str)` | 解码 URI 组件 | 会解码所有合法 `%XX` 序列 | 配合 `encodeURIComponent` |  

#### `JSON.parse()`常见语法错误  
```javascript
  JSON.parse('')  // 失败：空字符串
  JSON.parse('  ') // 失败：只有空白  
  JSON.parse("{'a':1}") // 失败：键和字符串必须双引号  
  JSON.parse('{a:1}')               // 失败：键必须加双引号
  JSON.parse('{"a":1,}')            // 失败：尾逗号
  JSON.parse('[1,2,]')              // 失败：尾逗号
  JSON.parse('// comment\n{}')      // 失败：JSON 不支持注释
  JSON.parse('{"a":undefined}')     // 失败：没有 undefined
  JSON.parse('{"a":function(){}}')  // 失败：不能有函数
  JSON.parse('{"a":NaN}')           // 失败：NaN 不是 JSON 数字
  JSON.parse('{"a":Infinity}')      // 失败：Infinity 不是 JSON 数字
  JSON.parse('{"a":01}')            // 失败：不允许前导零
  JSON.parse('{"a":1.}')            // 失败：数字格式不合法
  JSON.parse('{"a":+1}')            // 失败：不允许 +1
  JSON.parse('{"a":1} extra')       // 失败：JSON 后面有多余内容
  JSON.parse('"\\x41"')             // 失败：JSON 字符串不支持 \x 转义
```  


#### 文本格式  
文本格式和字符串是一样的吗？
"文本格式"和"字符串"不是同一个概念，但在很多场景下关系很近。   
+ 字符串：一种数据类型/值,比如`JavaScript`里的'{"a":1}'、'hello'、'123'。它是一串字符。  
+ 文本格式：一种用字符来表示数据的约定/规则，比如`JSON、CSV、XML`、纯文本、`Markdown`。它规定了字符怎么排列才表示什么数据。  

```javascript
 '{"a":1}'
```  
这是一个字符串，同时它也是**一段`JSON`文本**，符合`JSON`这种文本格式。  
但字符串不一定是某种文本格式：  
```javascript
  'hello'
```  
它是字符串，但不是合法`JSON`文本（作为`JSON`文档时;`JSON.parse('"hello"')`）才是`JSON`字符串文本）。  

再比如：  
```javascript
  '{"a":1}'
```  
+ 从类型看：它是字符串。  
+ 从格式看：它是`JSON`文本。  
+ `JSON.parse`的第一个参数`text`要求的是**字符串**，而这个字符串的内容通常需要符合**`JSON`文本格式**。

> 总结：  
> **文本格式通常由字符串来承载；字符串是数据类型，文本格式是内容规则**。 
> "文本格式就是字符串的意思吗？"——不是，但文本格式的数据通常以字符串形式存在和传输。  



