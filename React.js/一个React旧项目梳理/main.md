### 项目架构 
这是一个基于开源模版`react-ant-admin`二次开发而来，不是从零搭建的。  
[react-ant-admin(TypeScript 版)](https://github.com/kongyijilafumi/react-ant-admin-ts)   
[react-ant-admin vite](https://github.com/kongyijilafumi/react-ant-admin/tree/vite)

这是一个`React + Vite + Ant Design 5`的中后台管理系统。  

+ **是`React`项目**：`React 18.2 + TypeScript 4.9`,构建工具是**`Vite 3`**(不是`Create React App`,只是沿用了`CRA`的`React_APP_`环境变量前缀)。  
+ **`CSS`方案是**`[Ant Design 5 + Less + antd-style(CSS-in-JS)]`三层混合，没有`Tailwind/UnoCSS`,也没有`CSS Modules`。  
+ 整体是一个**基于后端菜单数据动态渲染路由的`To B`运营后台系统，**带有`RBAC`权限拦截、多布局切换、可配置主题。    

### 核心技术栈

| 类别 | 选型 | 说明 |
|---|---|---|
| 框架 | React 18 + TypeScript 4.9 | 函数组件 + Hooks，无 class 组件 |
| 构建 | Vite 3 | @vitejs/plugin-react，输出目录 gy-cms-admin |
| UI 库 | Ant Design 5 (antd@^5.9.3) | 中文 locale，通过 ConfigProvider 注入主题 token |
| 样式方案 | Less（32 个 .less 文件）+ antd-style（CSS-in-JS，7 处） | 不是 Tailwind / CSS Modules；主题变量来自 theme/var.less + antd 的 defaultAlgorithm |
| 路由 | react-router-dom v6 | 支持 Hash / Browser 两种模式切换 |
| 状态管理 | Redux（原生 redux，未用 Redux Toolkit） | createStore + combineReducers，配自定义 hooks 封装 |
| 请求 | axios 0.21 | 自己封装的实例，非 React Query/SWR |
| 图表 | ECharts 5 + echarts-for-react |  |
| 拖拽 | @dnd-kit + array-move | 表格列排序、菜单拖拽 |
| 其他 | xlsx（Excel 导入导出）、react-quill（富文本）、crypto-js/js-md5（加密与签名）、dayjs/moment |  |  

目录结构  
```
admin/
├── index.html                 # 入口，内置首屏 loading 动画 + 百度统计
├── vite.config.ts             # 别名 @→src、代理 /api、路由自动生成插件
├── theme/var.less             # 全局样式变量（会被注入 antd modifyVars）
├── .env-cmdrc.js              # 多环境配置（dev / release / pro / mock / color）
└── src/
    ├── main.tsx               # createRoot 挂载 <App/>
    ├── App.tsx                # Provider + ConfigProvider + 路由 + 布局设置 + 主题面板
    ├── api/                   # 接口定义层
    │   ├── index.ts           # 登录/权限/菜单/系统管理等通用接口
    │   └── middleSystem/      # 业务接口
    ├── common/ajax.ts         # axios 实例 + 请求/响应拦截器 + 签名
    ├── router/                # 路由（自动生成 + 菜单合并 + 拦截器）
    ├── store/                 # Redux（menu/user/layout/visible/theme 五个模块）
    ├── layout/                # 布局外壳：header / siderMenu / topMenu / footer
    │   └── mode/              # 4 种布局：单列、双列、两翼、全屏
    ├── pages/                 # 业务页面
    ├── components/            # 自研通用组件
    ├── hooks/                 # 主题相关 hooks
    ├── utils/                 # 工具函数）
    ├── types/                 # 全局 TS 类型
    ├── assets/                # 全局 less、图片、iconfont
    └── mock/                  # 本地模拟数据
```
#### `vite.config.js`详解  

1.`vite.config.js` 是**构建期/开发服务器（`Node`侧）**执行的代码，不是浏览器里跑的代码。
它做两件事：
① **告诉`Vite`怎么编译、怎么起服务;**
② **在编译前把一些"环境信息"以文本替换的方式"烧"进源码(`define`)或"生成"进源码（插件）。**    

一、`base + build.outDir`  
```ts
    base:"./",
    build:{outDir:"gy-cms-admin"}
```  
+ `base`默认是 `/` (绝对路径引用资源)。这里改成"./"（相对路径），意味着产物里的`index.html`用`./assets/xx.js`引用资源，**不绑定部署路径**——可以扔到任意子目录(如`https://xxx.cn/gy-cms-admin/`)。  
+ 代价：**`History`路由会失效**。因为`BrowserRouter`刷新`/xxxx/coupon/list`时，服务器没有这个物理路径的文件，会`404`。  
所以`appRouter.tsx`里留了`REACT_APP_ROUTER_ISHASH`开关走`HashRouter`（# 后面的内容不发请求）。这解释了本项目"相对 `base + Hash` 路由"这对组合为什么是成对出现的。  
+ TODO `outDir`改名为`xxx-admin`,且被`.gitignore`忽略；`base:"./"`与`REACT_APP_ROUTERBASE:"xxx-admin"`（见`.env-cmdrc.js`）是部署目录的呼应关系。  
##### `base`配置及`Nginx`配置情况解析  
[`base`配置及`Nginx`配置情况解析](https://chat.deepseek.com/a/chat/s/0a4a98c2-d10a-42bf-b195-c1c81216aee5)  

二、`define`  
```ts
    define:{
        MENU_PATH: `"path"`,
        MENU_SHOW: `"hideInMenu"`,
        ...
        __IS_THEME__: `${process.env.REACT_APP_COLOR === "1"}`,
        CUSTOMVARLESSDATA: `${JSON.stringify(customVarLessJson)}`
    }
```  

```ts
const [total, setTotal] = useState(0)  //上次存进去的值    
MidXxx.route = {[MENU_PATH]:"/coupon/list"};
``

1.`define`的本质：纯文本替换，不是运行时变量  
2.`MENU_*`常量表：一套"字段名协议"    
```ts
MENU_PATH: `"path"`, MENU_KEY: `"id"`, MENU_TITLE: `"name"`,
MENU_CHILDREN: `"children"`, MENU_PARENTKEY: `"parentId"`,
MENU_LAYOUT: `'layout'`, MENU_ORDER: `"displayOrder"`, ...
```  
3.`define`的三个固有陷阱  
+ **不分作用域**：连`obj.MENU_PATH`、字符串字面量里的同名词都可能被替换，命名上必须足够独特（这里全大写 + MENU_前缀是正确做法）。  
+ **只是编译期替换**：所以`import.meta.env.REACT_APP_X`不能动态取值(`import.meta.env[key]`无效)，_IS_THEME_也无法在运行时改变。  
+ 不要用它塞大对象（如这里整个`antd token`表），会显著拖慢编译且产物里字符串体积明显。
##### `css.preprocessorOptions.less.modifyVars`——把`antd`主题塞进`Less`  
```ts
    const { defaultAlgorithm, defaultSeed } = theme; 
    // defaultSeed 是 antd的**种子变量（`colorPrimary`、`fontSize`、`borderRadius`等十来个源头值）**
    const mapToken = defaultAlgorithm(defaultSeed);              
    //  defaultAlgorithm 是派生算法，会把种子扩散成几百个派生`token`（`colorTextSecondary、colorBorderSecondary、paddingXXS…`）,最终
    // 返回一个`camelCase`命名的扁平对象，例如：`{ colorPrimary: '#1677ff', colorText: 'rgba(0,0,0,0.88)', fontSize: 14, borderRadius: 6, ... }` 也就是说`mapToken`相当于把`antd`主题系统计算出的结果**整体提取出来**，并非手写。
    const varLessStr = readFileSync("./theme/var.less", "utf-8"); 
    // 把业务自定义的`Less`变量文件当**纯文本**读进来。当前仓库里它只有一行。`@test-color: red;`
    // 这里用的是相对路径 ./theme/var.less，依赖 Node 进程的 cwd 是项目根目录（vite 命令在根目录跑才成立，在别的目录执行会 ENOENT）
    // 这是 `vite.config.ts` 加载时执行一次，`var.less` 不在 `Vite` 的依赖图里，改它不会热更新，必须重启 `dev server`。  
    const customVarLessJson = lessToJs(varLessStr, { // 把 `Less`源码编译成`JS`对象，两个开关各自解决一个真实问题：
        resolveVariables: true, stripPrefix: true              
        // resolveVariables 解析变量之间的引用，如@a:@colorPrimary->直接得到 #1677ff，这层请求只在**构建期发生一次**；一旦序列化成`JSON`,
        // Less 后面没有机会再解析了  
        // stripPrefix:true 去掉 key 的 @：'test-color'而不是'@test-color' 因为这份对象还要给浏览器端用，React里写`token['test-color']`比`token
        //['@test-color']`自然。结果：`customVarLessJson = { 'test-color': 'red' }。`（至于注入 `Less` 时，`Less` 内部会对 `modifyVars` 的 `key` 自动补 @ 归一化，所以去掉前缀不影响生效。）  
    });
    css: { preprocessorOptions: { less: { modifyVars: { ...mapToken, ...customVarLessJson } } } }
    // 关键：这份数据不止一个消费方，同一份`CUSTOMVARLESSDATA：`${JSON.stringify(customVarLessJson)}`  
    // 于是行成三个消费方共用一份源数据：  
    // 1.编译器：`modifyVars`->业务`.less`  
    // 2.运行时初始`token`:`store/theme/reducer`用它和`defaultAlgorithm(defaultSeed)`合并作为`Redux`主题初值，再流向`ConfigProvider`的`theme。token`  
    // 3.换肤面板：用`Object.keys(CUSTOMVARLESSDATA)`遍历出可调色项，用token['test-color']真实读取  
    // 真正的设计**意图**，让"`Less`变量"和"`antd token`"看起来是用一套东西
```  
这段代码在**构建期**把`antd`的默认设计`token`和你自己`Less`文件里的变量合并成一张**扁平化的键值字典**，交给`Vite`的`Less`编译器当作`modifyVars`,于是全项目任意`.less`文件都能直接用`@colorPrimary`、`@colorText`这类变量。本质上它是**一份"Less全局变量表"的自动生成逻辑**




##### `resolve`与`server`  
```tsx
    alias:{"@":resolve(".","./src"),"~":resolve(".","./node_modules")},
    extensions:['.mjs','.js','.ts','.jsx','.tsx','.json'，'.less']
```  
+ `@->src`(无需 `path.resolve(__dirname,……)`)只因**`Vite`配置在根目录运行**，`resolve(".")`即(`cwd`)。  
+ `~->node_modules`,这是`Webpack`时代`~pkg/file`写法的兼容，`Vite`里其实多余。  
+ `extensions`的顺序是**解析优先级**：`./style`会先命中`style.js/.ts`再命中`style.less`。本项目大量`import "./index.less"`带了后缀，
说明`.less`这一项 的实际收益很小；反过来它的隐患是`index.tsx`与`index.ts`并存时谁被选中的问题。
+ **不要把`.less`放进`extensions`再加`import "./index`"这类省略后缀的写法**,会让`IDE`跳转和类型提示全部失效。   

```ts
server: {
  port: 3001, host: true, open: false,
  proxy: { '^/api': { target: "https://xxx/xxx", changeOrigin: true,
    rewrite: (path) => path.replace("/api", "") } }
}
```       

+ `host:true`监听`0.0.0.0`,供局域网/真机联调。  
+ 代理`key'^/api'`以`^`开头，`Vite`会当作**正则**处理，而不是前缀字符串。
+ `changeOrigin:true`把请求头`Host`改写成目标域名（否则网关、`CDN`按`Host`路由会403）。
+ `rewrite`去掉`/api`前缀，因为后端路径没有这个前缀；而`ajax.ts`的`baseURL`取`REACT_APP_API_BASEURL`。
 `.env-cmdrc.js` 里只有 `local` 环境是 "`/api`"，`dev` 直接写成 `https://xxx/`。`axios` 遇到绝对 `URL` 不会走浏览器同源路径，`server.proxy` 直接失效。也就是说 `npm run dev:dev` 时这份 `proxy` 配置形同虚设，跨域问题实际靠后端 `CORS` 解决  

##### `envPrefix:"REACT_APP_"`  
`Vite`默认只暴露`VITE_`前缀的变量；这里改成`REACT_APP_`是为了复用团队旧 `CRA` 项目的 `.env` 命名习惯（项目本身不是 `CRA，package.json` 里没有 `react-scripts`）。  

由此产生的三条硬知识：  
+ 源码里取环境变量必须 `import.meta.env.REACT_APP_XXX`，不能用 `process.env`（浏览器里没有 `process`，会 `ReferenceError`）。  
+ 未在 `vite-env.d.ts` 的 `ImportMetaEnv` 里声明的字段，`TS` 会报错。  
+ `envPrefix`只影响"暴露给浏览器"，不影响`vite.config.ts`自己读`process.env`。  

##### 重点：路由插件`ReactRouterGenerator`到底起了什么作用  
```ts
plugins:[
    ReactRouterGenerator({
        outputFile:resolve(".","./src/router/auto.jsx"),
        isLazy:true,
        comKey:"components"
    }),
    react(),
]
```  
1.它要解决的问题："手写路由表"的维护成本。  
传统写法要维护一份`route.ts`：  
```ts
    { path:"/xxx/list",component:()=>import("@/pages/xxx") }
```    
页面一多就会出现：新建页面忘了加路由、删除页面留死代码、路由表和页面目录两套真相源不同步。这个插件把它变成**约定式路由**（`Convention over Configuration`）:页面自己是谁，路由表由插件在构建期自动生成。  

2.工作原理  
扫描`src/pages`目录，找出所有**默认导出组件且挂了静态`route`属性**的模块，把这些模块的`route`对象+组件懒加载函数汇总，写成`src/router/auto.jsx`这个文件。   
配套的页面侧约定： 
```ts
function MidCoupon(){……}  
export default MidCoupon;
MidCoupon.route = {[MENU_PATH]:"/xxx"}; //给函数对象挂静态属性   
```  
生成结果：  
```jsx
// src/router/auto.jsx —— 构建产物，勿手改，已 gitignore  
export default[
    { path："/xxx",components:()=> import("@/xxxxx")},
    { path:"xxx",layout:"FULLSCREEN",components:()=>import('@/pages/xxxx')},
    ……
]
```  
3.三个参数逐一  
参数|值|作用耦合点
---|---|----
`outputFile`|`src/router/auto.jsx`|生成文件的绝对位置。用`resolve(".",……)`即以项目根（`cwd`）为基准；且被`.gitignore`的`scr/router/auto.**`忽略，属于**构建产物**。只有`runner(dev/build)`已经运行过，这个文件才存在——所以你在仓库里搜不到它，`npm run dev`之前`IDE`会标红`import auto frm "./auto"`,这是正常的。  
`isLazy`|`true`|生成的`components`是`()=>import(……)`惰性函数而非组价引用。这强耦合于 `list.tsx` 里的 `loadable(item.components, { fallback })——@loadable/component` 只接受"返回 `Promise` 的函数"。若把 `isLazy` 改成 `false`，`loadable` 会直接崩，两者必须一起改。
`comKey`|`"components"`|生成对象里"组件字段"的键名。它把三个文件串起来：`RouterInfo.components(list.tsx类型)——>loadable(item.componets)->Intercept里return(components)`。改成背的名字，这三处都要跟着改。  

4.完整链路（这是全项目最容易"卡住"的部分）  
```plaintext
① 页面写静态 route 属性（如 MidCoupon.route = {path:"/coupon/list"}）
        ↓ 构建期：插件扫描并生成
② src/router/auto.jsx  =  [{ path, components: () => import(...) }, ...]
        ↓ 运行期：list.tsx import 后逐个 loadable 包装成 React 元素
③ routerList（本地路由表）+ defaultArr（"*" 404 等兜底）= list
        ↓ router/index.tsx：与 getMenus() 返回的后端菜单树合并
④ mergeRouterList（按 parentPath + path 匹配，**本地字段优先**）
        ↓ 生成 <Route element={<Intercept .../>}>
⑤ Intercept：path 不在用户菜单里 → 渲染 403；在 → 渲染 components，
   同时同步菜单选中/展开、加入已打开页签、按 route.layout 切换布局
```  
所以这个插件的定位是：**它只负责"第一步到第二步"**——把页面变成可被路由消费的清单；权限（谁能访问）、菜单（显示什么）完全是另外两条链路（后端菜单 + `Intercept`）。二者是"路由表"与"权限表"的分离，缺一不可，这也是排查问题的分水岭：  
+ 页面`404`/路由不存在->查页面没有挂`route`、插件有没有生成`auto.jsx`  
+ 页面`403`->查后端菜单/`localstorage`里有没有这条`path`  

5.为什么它必须写在`react()`前面  
`Vite`插件是**按数组顺序执行**`resolved/load/transform/buildStart`等钩子的。生成文件发生在`buildStart/configResolved`阶段，排在`react()`之前可以保证：`list.tsx`里的`import "./auto"`被解析时，文件已经落盘（首次启动尤其关键）。顺序颠倒在某些版本下会直接抛`Failed to resolve import "./auto"`。  

6.这套约定的代价（隐式魔法）  
+ `route`**必须是静态对象字面量**。插件不执行页面模块，只能静态提取，所以不能写`route=getRoute()`、不能引用运行时变量/接口数据。  
+ **新页面"消失了"**：挂载`route`后**必须重启`dev server`(生成只在构建期发生)；**漏挂`route`时页面既没路由也没任何报错，非常难查——这是本项目最常见的"新页面进不去"原因。  
+ **全局常量`MENU_*`无类型定义来源**：靠`vite.env.d.ts`手写，和`vite.config.ts`是两份真相源。`IDE`无法`ctrl+`点击跳转，重构时也不能安全改名。  
+ `auto.jsx`是`.jsx`而非`.tsx`(配合`tsconfig`允许`js`才能正常解析)，产物文件出现任何`TS`语法都会报错。  
+ 想改生成规则(比如自动生成`title`)只能`fork`插件，属于"外部依赖承担了项目核心机制"的架构风险。  

7.小结：这份配置的知识点清单   
类别|关键点
执行环境|配置在`Node`侧执行，可直接读`process.env、fs`；与`import.meta.env`(浏览器侧、受`envPrefix`约束)是两套体系。  
`define`|文本替换，值必须是合法`js`表达式源码；是"字段名协议"与"编译期常量"的实现手段；需要配`.d.ts`声明  
`Less+antd`|`antd token->modifyVars(自动补@)+ less-vars-to-js`(`stripPrefix/resolveVariables`),项目自定义变量优先  
部署形态|相对`base+`子目录`outDir`+`Hash`路由开关,三者是同一个决策
代理 | 正则`key`、`changeOrigin`、`rewrite`去前缀；但`env`里的绝对`baseURL`会让`proxy`失效  
路由插件|约定式路由+构建期代码生成：`outputFile/isLazy/comKey` 分别绑定"产物位置/`@loadable`"懒加载/`Intercept`渲染契约";它只产出"路由清单"，鉴权与菜单是另外两条链路。  















#### `.env-cmdrc.js `详解  
> `.env-cmdrc.js`是**`env-cmd`的配置文件（`env-cmd`会自动识别`.env-cmdrc.js`、`.env-cdmrc.json`、`.env-cmdrc`）**,里面用一个对象声明了 环境名->环境变量集合的映射表。`package.json`里的每个`script`通过`env-cmd -e <环境名>`选择其中一个环境块，env-cmd 随后把这些变量注入`vite`进程的环境变量，`vite`再将它们传给浏览器端代码。  

它不是在"配置`vite`",而是在"给`vite`进程准备环境变量"。真正把这些变量放进`import.meta.env`的是 `vite.config.ts`里的`envPrefix:"REACT_APP_"`。  


##### `env-cmd`是什么？  
`env-cmd`是一个`npm`命令行小工具，只做一件事：先把你指定的环境变量注入`process.env`，然后启动你指定的命令，并让被启动的进程继承这些环境变量。  
它本身**不是库、不是运行时依赖**，业务代码里永远不会`import`它；它只是`package.json`里的一个`devDependency package.json`，只在开发、构建时充当命令行前缀。  
```plaintext
env-cmd -e dev vite <- 先塞变量，再`exec("vite")`
```  
它解决什么问题  
前端要区分 本地/测试/预发/生产 的后端地址、部署子路径、模式开关，传统做法有三种，都有明显缺点：  
做法|问题
直接改源码里的常量|切环境要改代码，容易误提交  
起一堆`shell`脚本/手写`cross-env A=1 B=2 vite`|`Windows`与`Unix`语法不一致、变量多了命令行超长  
用`vite`内置的`.env.[mode]+ --mode` | 只能一个`mode`一个文件，无法表达 `dev + mock、pro + color`这种组合，也无法复用公共配置。 

`env-cmd`的定位就是**替代`shell`脚本的跨平台方案：**把多个环境*多个开关写成一张`JS`对象表，用`-e <key>`选中其中一行，其余交给它拼环境变量。   

工作机制  
1.**解析命令行**：`-e dev`表示环境名；`-f .env.test`表示额外的`env`文件；`-c <path>`表示自定义`rc`文件路径。  
2.**找配置文件**：没有`-c`时按默认名查找`.env-cmdrc.js/.env-cmdrc.json/.env-cmdrc`（这是本项目不写`-f`也能生效的原因）。`.js`形式支持`module.exports={……}`，也支持导出`Promise`（本项目`.env-cmdrc.js`的`Promise.resolve(……)`正是为这个能力准备的）。  
3.**合并取值**：`-f`给的`env`文件内容+ `-e`选中的对象，合成一份最终变量表。   
4.写给子进程：在`process.env`上设置这些变量，然后`spawn`你给的命令（`vite/vite build`）,命令结束后`env-cmd`自己也退出。   









### 拓展
> `RBAC`权限： **`RBAC（Role-Based Access Control`，基于角色的访问控制）**  
> 是一种权限模型：不直接把权限授予用户，而是在两者之间加一层[角色]。
> 用户——（多对多）——角色——（多对多）——权限/资源  

判断一次访问是否允许，本质是判断："当前用户是否有角色能访问这个资源？"而不是"这个用户是谁"。  
核心思想与好处
+ **解耦**：人员变动只改[用户->角色]的绑定关系，不用逐个调整权限。  
+ **可复用**：如[运营][财务][超管]等角色配置一次，所有该岗位的人都继承。  
+ **最小权限原则**：默认无权限，按需授权，避免越权。  
+ **易审计**：权限变更可追溯到角色层面的操作。   

+ `shell`脚本是什么？`shell`命令是什么？  
> `Shell`命令指的是：用户在终端（命令行界面）中输入给`Shell`解释并执行的一条指令。  
这里的`Shell`是操作系统提供的一个"命令解释器"，常见的有`bash`、`zsh`、`sh`等。它负责接收你输入的命令，理解后交给操作系统执行，并把结果返回给你。    
`Shell`命令大致包括两类：  
1.`Shell`内置命令  
由`Shell`自己实现并执行，例如：  
```bash
cd /home 
echo "hello" 
pwd
```  
2.外部命令/程序  
`Shell`找到对应的可执行程序并运行，例如：  
```bash
ls -l 
grep "abc" file.txt  
pyhton script.py
```  
`Shell`命令还可以组合使用，例如管道、重定向、通配符等：  
```bash
ls *.txt | grep test > result.txt
```  
意思是：列出所有`.txt`文件，筛选包含`test`的行，并把结果写入`result.txt`。  

> 简单说：`Shell`命令就是你在终端里输入、由`Shell`解释执行的操作命令。它既可以是一条简单命令，也可以由管道、重定向、变量、通配符等组成的复杂命令。   

`ls *.txt | grep test > result.txt` 这段怎么理解？ 
```bash
ls *.txt | grep test > result.txt
```  
整体意思是：  
> 列出当前目录下所有`.txt`文件，再从中筛选出文件名里包含`test`的行，并把结果写入`result.txt`。   

注意：这里`grep test`筛选的是`ls`输出的文件名，不是`.txt`文件里面的内容。  

1.`ls *.text`:通配符的作用  
`*`是`Shell`通配符，也叫`glob`。  
`*.txt`表示：当前目录下所有以`.txt`结尾的文件名。  
假设当前目录有：  
```text
    a.txt
    b.txt
    hello.txt
    note.md
    test1.txt
```  
那么`Shell`在执行命令前，会先把`*.txt`展开成匹配的文件列表：  
```bash
ls a.txt b.txt hello.txt test1.txt
```  
所以通配符的关键作用是：    

> 由`Shell`在命令执行前做文件名扩展，把`*.txt`替换成一批匹配的文件名，再交给`ls`。   

不是`ls`自己一定去解释`*`,而是`Shell`先展开。  

2.`|`:管道  
`|`是管道，把左边命令的标准输出，交给右边命令的标准输入。  
这里：  
```bash
    ls *.txt
```  
输出的是文件名列表，例如：  
```text
    a.txt
    b.txt
    hello.txt
    test1.txt
```  
然后：  
```bash
grep test  
```  
从标准输入里逐行读取，筛选包含`test`的行。  
所以`grep test`实际匹配的是这些文件名行，比如留下：  
```text
test1.txt
```  
如果文件名是：  
```text
mytest.txt
test1.txt
abc.txt
```  
则留下：  
```text
mytest.txt
test1.txt
```  
因为`grep test`表示"行里包含`test`这个子串"  
3.`>`:输出重定向  
```bash
> result.txt
```  
表示把`grep`的标准输出写入`result.txt`。
+ `>`：覆盖写入，文件原来内容会被清空。  
+ `>>`:追加写入。  
所以最终：  
```bash
ls *.txt | grep test > result.txt
```  
会把筛选后的文件名写入`result.txt`。  
假设匹配结果是：  
```text
    test1.txt
    mytest.txt
``` 
那么`result.txt`内容就是：  
```text
    test1.txt
    mytest.txt
```  
4.通配符到底起了什么作用？ 
通配符`*`的作用是：  
> 在命令真正执行前，由`Shell`把模式匹配成实际的文件名列表。  

```bash
ls *.txt
```  
可能等价于：
```bash
ls a.txt b.txt hello.txt teat1.txt
```  
如果没有匹配文件，不同`Shell`行为可能不同。以`bash`默认行为为例，如果没有`.txt`文件，`*.txt`可能不会被展开，而是原样传给`ls`,于是可能报错：  
```text
    ls:cannot access "*.txt":No such file or directory
```  
5.常见误区  
这条命令：  
```bash
ls *.txt | grep test > result.txt
```  
不是在`.txt`文件内容里搜索`test`。  
它是在`ls`输出的**文件名列表**中搜索`test`。  
如果你想搜索文件内容，应该用：  
```bash
grep test *.txt > result.txt
```  
这里`*.txt`同样由`Shell`展开成多个文件名，然后`grep`在这些文件内容里搜索`test`。  
一句话总结：  
```bash
ls *.txt | grep test > result.txt
```  
可以理解为：  
1.`Shell`先把`*.txt`展开成当前目录下所有`.txt`文件名;  
2.`ls`输出这些文件名；  
3.管道 `|` 把这些文件名交给`grep test`;
4.`grep test` 筛选文件名中包含`test`的行；
5.`>` 把筛选结果写入`result.txt`。   



`Shell`广义上就是"接收你输入的命令，解释并交给系统执行的程序"。  

平台|常见`Shell`/命令解释器
---|---
`Linux`|`bash、sh、zsh、dash`等  
`macOS`|`zsh`(默认)、`bash`、`sh`等 
`Windows`|`cmd.exe、PowerShell`
跨平台/可安装|`bash(Git Bash、WSL)、PowerShell、zsh`等  

但有几个概念要区分清楚：  
1.**终端/终端窗口：**你看到的那个黑框或命令行窗口，比如`Windows Terminal`、`CMD`窗口、`PowerShell`窗口、`macOS Terminal、Linux`终端。  
2.`Shell`:运行在终端里的解释器程序，比如`bash、zsh、cmd.exe、PowerShell`。  
3.`Shell`命令：你在这个解释器里输入的具体指令，比如:  
    + `Linux/macOS bash`里：`ls -l`  
    + `Windows cmd`里：`dir`  
    + `PowerShell`里：`Get-ChildItem`  

> `bash/zsh/sh`和`cmd/PowerShell`是不同操作系统/环境下同类角色的不同程序，都是"`shell`",只是语法和功能不同。





`shell`**脚本**是一个包含一系列`Shell`命令的文本文件，由`Shell`（如`bash`、`sh`、`zsh`）逐行解释执行。它不需要像`C/JAVA`那样先编译，通常以`.sh`结尾，开头用`shebang`指定解释器，例如：  


