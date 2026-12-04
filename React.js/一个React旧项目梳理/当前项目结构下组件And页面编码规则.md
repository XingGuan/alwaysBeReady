一、目录与命名（先决定"放哪里"）  
不要放在 `src/pages/power|product|order|list|form`等目录下——那些是脚手架遗留页面，新业务一律进`MiddleSystem`。  
二、新建页面：`3`条硬约束  
#### 1.文件末尾必须挂 `.route`，否则页面根本不进路由表  
```tsx
    export default function MidXxx(){……}  
    // 文件最后一行，key只能是对象字面量 / 不需 impoet 的 MENU_* 全局常量  
    MidXxx.route = {[MENU_PATH]:"/coupon/list"};
```  
+ `MENU_PATH`等常量由`vite.config.ts`的`define`全局注入，**源码里绝对不要`import`**。一旦改成`import`常量再写`[MK.path]`，生成的`src/router/auto.jsx`缺`import`会直接`ReferenceError`（引擎在查找某个标识符[变量名/常量名/函数名]时，在当前作用域链里找不到对应的绑定）。  

+ 值必须是**父级`parentPath` + 自身`path`拼接后的完整路径**,且于后台菜单配置的`path`完全一致，否则`intercept.tsx`判定"不在我的菜单里"——>直接渲染`403`。  

+ 写法不合规时插件只`console.warn`后跳过，**不报编译错误**，表现为"页面白屏/404"。所以页面跑不出来，第一反应就是查`route`。  

+ `route`里只写[`MENU_PATH`]（需要整屏布局时再加[`MENU_LAYOUT`:'FULLSCREEN']）。`route`的`order`排序（插件里硬编码,实际恒为0，是死代码）；`keep_alive`目前全项目无消费方，写它没有效果。  

#### 2.列表页骨架固定  
```tsx  
export default function MidXxx(){
    const [tableData,setData] = useState([]);
    const [total,setTotal] = useState(0);  
    const [load,setLoad] = useState(true);
    const [pageData,setPage] = useState<PageInfo>({page:1,limit:10});  
    const [serchForm] = Form.useForm();
    const {data:statusList}:any = fetchEnumsData("/module/admin/enums/xxxStatus");// 枚举统一走这个  
    const updateModal = useModalState(); // 新增/编辑  
    const drawerModal = useModalState(); // 详情
}
``` 
+ 代码详解  
这是一个 **「搜索 + 表格 + 分页 + 新增/编辑弹窗 + 详情抽屉」的列表页模板**。   
```ts
    const [tableData,setData] = useState([]);
    const [total,setTotal] = useState(0);  
    const [load,setLoad] = useState(true);
    const [pageData,setPage] = useState<PageInfo>({page:1,limit:10});  
    const [serchForm] = Form.useForm();
    const {data:statusList}:any = fetchEnumsData("/module/admin/enums/xxxStatus");// 枚举统一走这个  
    const updateModal = useModalState(); // 新增/编辑  
    const drawerModal = useModalState(); // 详情
```  
`React`部分知识点：  
**你看到的**|**`React`概念**  
---|---
`useState/setData`|状态（`state`）:数据变了，界面自动重画  
`useEffect(()=>{……},[pageData])`|副作用：某个值变化时，去执行"干脏活"的函数（请求接口）  
`return (<JSX/>)`|返回值就是界面，不是模版字符串拼接  

关键认知：**函数组件每渲染一次，整个函数就从头到尾重新执行一遍**。`useState`的值在多次执行之间由`React`保存，所以`const [total,setTotal] = useState(0)`第二次执行时拿到的`total`是上次`setTotal`存进去的值，而不是0。理解了这句，后面全部通顺。   

+ 逐段解释  
1.四个`state`的分工  
```tsx
    const [tableData,setData] = useState([]); //表格行数据  
    const [total,setTotal] = useState(0); // 总条数，给分页器用  
    const [load,setLoad] = useState(true); // 表格 loading 遮罩  
    const [pageData,setPage] = useState<PageInfo>({page:1,limit:10});// 查询参数
```  
`useState`(初始值)返回一个数组：[当前值，修改函数]。名字`setData`和值名`tableData`不一致只是历史命名，[xxx,setXxx]是社区惯例。  
`useState<PageInfo>`是`TypeScript`泛型，声明这个`state`的类型。`PageIno`里定义的是`{page,limit,source?,compnyId?……}`,允许你把筛选条件一起塞进去。  
`pageData`**是这个页面最重要的设计**：它同时是"分页参数"和"搜索条件"的载体，也就是**查询条件的单一真相源**。搜索、翻页、切页大小，全部只是"改 pageData"，没人手写 `getData()`。这是本项目贯穿全站的范式。  
2.表单实例 
```tsx
    const [searchForm] = Form.useForm();
```  
`Ant Design`的表单是**非受控**的：`<Form.Item name="keyword"><Input/></Form.Item>`里有`name`，`antd`就会自动接管这个输入框的值，你**不需要写**`value={xx} onChange={e=>setXx(e.target.value)}`——这正是`antd`帮你省掉的那部分样板代码。  

`Form.useform()` 返回数组，只取第一项（表单实例）。拿它做三件事：  
+ `searchForm.getFieldsValue()`——>**取当前所有字段值**
+ `searchFrom.resetFields()`——>**重置回初始值**  
+ `searchFrom.setFieldsValue(data)`——>回填（编辑弹窗用）  

3.枚举请求（一个"伪装的`hook`"）   
```tsx
    const {data:statusList}:any = fetchEnumsData("/module/admin/enums/xxxStatus");  
```  
`{data:statusList}`它是**对象解构+重命名**，意思是"从返回对象里取出`data`字段"，把它在本作用域里叫作`statusList`"。`:any`是关闭类型检查。  

`fetchEnumsData`:里面用了`useState + useEffect`,**它其实是个`hook`**。只是没按`React`规范写成`useFetchEnumsData`。所以：  

+ 必须写在组件函数体的**最顶层**，不能写在`if`里、不能在`onClick`里调用，否则`React`汇报`Hooks can only be called inside the body of a function component`。（Hook只能在函数组件的主体内部调用）。
+ 它内部把`dt`加工成了`{label:name,value:id}`结构，所以拿到`statusList`后可以直接`<Select options={statusList} />`。  

4.弹窗状态管理  
```tsx
    const updateModal = useModalState(); // 新增/编辑  
    const drawerModal = useModalState(); //详情  
```  
看实现`useModalState`,它包装了三个值和一个对象：  
```tsx
{
    isModalOpen:false, // 开关
    loading:false,// 提交中  
    data:null,// 要传给弹窗的数据  
    open(data?),close(),loadingSwitch(bool)
}
```  
open() 不传参=新增；open(record)=带着这行数据去编辑。实现里`setState(s=>{(……s,data:modalParams || null, isModalOpen:true)})`是"展开旧对象、覆盖几个字段"的标准写法。  
**注意它是自定义`hook`(内部有`useState`),所以每次渲染返回的是新对象**，这也导致后面会说的`memo`失效问题。  

5.请求+响应约定  
```tsx
    const getData = () => {
        xxxList(pageData).then((res)=>{
            const {dt,ss,count}:any = res;
            if(ss){ setTotal(count); setData(dt); }  
            setLoad(false);
        });
    }
```  
项目特有的坑必须知道：  
1.`request.get`**被改写过(`ajax.js`),第二个参数直接当`query`对象用`qs.stringify`拼到`URL`上，**不是`axios`原生的`{params:{……}}`**。所以按项目写法传扁平对象。
+ 这句强调的其实是两件事：**你怎么传参**和**你拿到什么**。 
`request.get`不是`axios`原生的`get`  
原生`axios`的写法（本项目不能这么写）  
```js
    axios.get('/xx/list',{params:{pageNum:1,pageSize:10}})
    // 实际请求:`/xx/list?pageNum=1&pageSize=10`
```  
这里第二个参数是**配置对象**(`config`),真正要拼进`URL`的参数必须放在`params`这个键里。  
本项目`ajax.ts`把它改掉了  
```ts
const rewriteGet = instance.get // 先存下原生 get
instance.get = function(url,data,……any){
    if(getToken()){
        data = {……data,……{Authorization:getToken()}} //①顺手往参数里塞入`token`
    }
    let query = qs.stringify(data,{addQueryPrefix:true})//②整个 data 直接序列化成 "?a=1&b=2"  
    return rewriteGet(url+query,……any) // ③手动拼到 URL 尾部  
}
```  
关键点：**第二个参数`data`被整体`qs.stringify`了**，没有任何`params`这一层。  

2.**响应拦截器已经`return response.data`**,所以`.then(res=>……)`拿到的`res`就是`{ss,ec,em,dt,count}`这个业务体，不需要
`res.data.xxx`。所以注释"响应已是 response.data"是对的。  

6.`useEffect`：**为什么首屏会请求，搜索却不用手动请求**
```tsx
    useEffect(()=>{getData()},[pageData]);
```  
`useEffect`(回调，依赖数组)规则：  
+ 首次渲染后一定执行一次（这就是首屏自动加载的来源）  
+ 之后只有依赖项变化时才再执行  
+ 依赖是`pageData`(对象)，**比较的是引用**。所以只要`setPage({……})`传了新对象，即使内容没变，也会触发重新请求。  

这一条把整个链路串起来了：  
```plaintext
用户点搜索 → setPage(新对象) → state 变化 → 组件重渲染
   → useEffect 发现 pageData 引用变了 → 调用 getData()
   → setData/setTotal → 再次重渲染 → 表格和分页器更新
```  
这就是"单向数据流"：**事件改状态，状态驱动视图，状态变化触发副作用**。全程没有一行"命令式地刷新`DOM`"。

7.搜索与清空  
```tsx
    const search = ()=>{
        let data = searchForm.getFieldsValue();
        setPage({……pageData,……data,page:1});  // 关键：page归1
    };
```  
两个细节：  
+ `page:1`必须放在最后覆盖，否则再第三页搜索会去请求第3页（而搜索结果可能只有1页）。  
+ `……pageData`保留分页/其它条件，`……data`覆盖表单里的字段。  
+ `change`**回调同理**：`(e)=>setPage({……pageData,……e})`——翻页时旧搜索条件被保留，所以翻页不会丢筛选。  
清空按钮：  
```tsx
    onClick={()=>{
        searchForm.resetFields();
        search();
    }}
``` 
`resetFields()`只清表单，不会触发请求（因为表单不是`state`）,所以必须紧跟一次`search()`让`pageData`变化。  

8.界面部分  
```tsx  
<div className="search-container">   // 全局 less 里的 padding: 20px
  <Spin spinning={load}>             // 整个区域加遮罩
    <div className="top-form">       // 搜索区，底部间距
      <Form layout="inline" form={searchForm}>
```  
`layout="inline"`让表单项横向排列。  

```tsx
<MyTable
  scroll={{x: 1300}}        // 你贴的代码写成了 scroll=x: 1300，这不是合法 JSX
  title={renderTitle}       // antd Table 的 title 属性：表格上方区域，用来放"添加"按钮
  dataSource={tableData}    // 数据
  rowKey="id"               // 每行的唯一标识，必填，否则 React 列表 diff 会出问题
  columns={activeCol}       // 列定义
  pagination={false}        // 关掉 antd 自带分页
/>
<MyPagination page={pageData.page} total={total} change={e => setPage({...pageData, ...e})}/>
```
为什么要`pagination={false}`再单独放一个`MyPagination`。因为分页组件是"受控+会改`pageData`的"：它内部  
`change({page,limit:pagesize})`,父组件合并进`pageData`后再由`useEffect`去请求。表格只负责展示，不负责取数。   
`columns`的`render`签名是`(text,record,index) => ReactNode`:  
```tsx
    render:(text,record)=><Button onClick={()=> updateModal.open({modalType:'update',...record})}>编辑</Button>
```  
`text`是当前单元格的值，`record`是整行数据。`...record`把整行摊开传进弹窗，弹窗里`form.setFieldsValue(modalData.data)`就能回填。  
9.两个弹窗的两种熏染策略（重要区别） 
```tsx
    { updateModal.isModalOpen && <UpdateModal modalData={updateModal} onOk={getData} />}
    <DetailDrawer modalData={drawerModal} />
```  

#### 3.弹窗/抽屉子组件遵守`useModalState` 协议
```tsx
    interface Interface { modalData?:any;onOK?:any;}  
    const DetailDrawer = memo(({modalData,onOk}:Interface)=>{
        const onClose = () => modalData.close();
        useEffect(()=>{
            if(modalData.isModalOpen){/* 拉详情，取 modalData.data.id */}
        },[modalData.isModalOpen])
        return <Drawer title="详情" width={1000} open={modalData.isModalOpen} onClose={onClose}>……</Drawer>
    });  
    export default DetailDrawer;
```  
+ 父页面用 `modalData.open(record)` 打开、子组件用 `modalData.close()` 关闭，禁止自己再维护一套 `visible state`。
+ 子组件不写 `.route`（它不是页面，写了会变成可访问路由）。
+ 跨多个子组件共享的枚举，用父页面 `createContext + <EnumsGroup.Provider value={{...}}>`，不要层层传 props。


#### 3.新建通用组件  
```tsx
// XxxFilter/index.tsx  
import React, {memo} from "react";  
type propsType = { value?:string|number;onChange?:any;style?:any};  
const XxxFilter = memo(function({value,onChange,style}:propsType){……})
export default XxxFilter;
```    
+ 函数组件 + `memo`，**禁止`class`组件**，默认导出。
+ 需要自带样式:同目录`index.less`并在组件内`import "./index.less"`;需要消费 `antd token` 的动态样式,用 `antd-style` 的 `createStyles`。
+ 不引入`Tailwind/UNO/CSS Modules/styled-components`;主题值统一从`theme/var.less`（编译器注入）+ `useThemeToken`取，不要在组件里写死色值。
+ 组件不要自己发请求；需要字典就用`CusSelect`那种"传入已声明`promise`/函数"的方式，或由调用方传`options`。  
+ 通用组件不要写死业务路径/业务字段。

```ts

// + 组件不要自己发请求；需要字典就用`CusSelect`那种"传入已声明`promise`/函数"的方式，或由调用方传`options`。
// 通用自检不要写死业务路径/业务字段。 
import { ThemeToken } from '@/types';
import { createStyles } from 'antd-style';
export default createStyles(({ css }, token: ThemeToken) => ({
  set: css`
    padding: 10px;
    .anticon svg {
      width           : 30px;
      height          : 30px;
      color           : ${token.colorText};
      background-color: ${token.colorPrimary};

      transition: all .3s;
      cursor    : pointer;

      &:hover {
        background-color: ${token.colorPrimaryBorderHover};
        color           : ${token.colorTextSecondary};
      }
    }
  `,
  rowDragging: css`
    background: ${token.colorBgElevated};
    border    : 1px solid ${token.colorBorder};
    z-index   : 10001;
    color     : ${token.colorText};
    .drag-visible {
      visibility: visible;
    }
  
    td {
      padding   : 16px;
      visibility: hidden;
  
      .drag-sort svg {
        width : 25px;
        height: 25px;
      }
    }
   `
}))
```
#### 4.接口层规则（最容易踩坑的一条）  
```tsx
// src/api/xxxSystem/index.ts  —— 新业务接口只加在这个文件
/**
 * module:XXX模块
 * author:xxx
 * updateTime: 2026-11-17
 * */
//列表
export const xxxList = (data?: any) => request.get(`/xxx/admin/xxx/list`, data);
//新增
export const xxxAdd = (data?: any) => request.post(`/xxx/admin/xxx/add`, data);
```  
+ `GET`的第二个参数是**扁平`query`对象**(`ajax.ts`重写了`insatnce.get`,内部用`qs.stringify`拼`URL`),不要写成`axios`原生的`{paramsL:{……}}`，否则参数会嵌套失效。  

#### 5.状态、类型与其他约定  
+ 页面状态用`useDtate/useReducer`就地管理；只有布局模式、菜单展开状态、主题这类全局态才碰`Redux`（且是手写`actionTypes/action/reducer`三件套，无`RTK`、无中间件）。  
+ 新代码优先写明确`interface`,不要继续扩散`any`;但对接存量`MyTable/MyPagination`的入参类型直接复用，不要自造。















## 拓展  
`typescript`中`interface`和`type`的区别  
> `type`和`interface`是`TypeScript`中定义类型的两种主要方式。它们功能高度重叠，在多数场景下可以互换使用，但在扩展性、声明合并和类型表达能力上存在关键差异。  

**核心差异对比**  
特性|`interface`|`type`（类型别名）  
主要用途|描述对象活类的结构（形状）|任何类型：对象、联合、元组、函数、映射类型等  
扩展方式|使用`extends`关键字继承|使用交叉类型`&`进行组合  
声明合并|支持。同名`interface`会自动合并，这是其独有能力|不支持，同名`type`会直接报错。  
类型操作能力|较弱，主要用于描述对象结构|强大。原生支持映射类型、条件类型等高级类型编程  
类实现（`implements`）|支持|支持（当`type`表示对象形状时）  

+ 1.语法与核心能力 最直观的区别在语法上，`interface`使用`{}`来定义对象结构；而`type`使用`=`进行赋值，这赋予了它定义任何类型的能力。  
```typescript
    // interface:专注于对象结构  
    interface Point {
        x: number;
        y: number;
    }
    // type:可以是对象，也可以是其他任何类型
    type ID = string | number; // 联合类型
    type PointTuple = [number, number]; // 元组类型
    type Callback = (data: string) => void; // 函数类型
```  
因此，当你需要定义**联合类型、元组、函数签名**或进行**复杂类型编程**（如映射类型）时，`type`是唯一的选择。  

+ 2.扩展性：`extends`vs`&`  
两者都支持扩展，但机制不同。  
+ `interface`使用面向对象风格的`extends`关键字。
+ `type`使用交叉类型`&`来组合多个类型。  
```typescript
    interface Animal { name:string; }
    interface Dog extends Animal { breed:string;} // 使用 extends

    type AnimalType = { name:string; };
    type DogType = AnimalType & { breed:string; }; // 使用 &  
```  
值得注意的是，两者可以**互相扩展**，`interface`可以扩展一个`type`，`type`也可以通过`&`组合一个`interface`。  

3.声明合并（`Declaration Merging`）: `interface`的独有能力。  
这是两者最根本的区别。同名的`interface`声明会自动合并，而`type`不允许重复声明。  
```typescript
    // ✅ 正常工作：最终 User 包含 name 和 age
    interface User { name: string; }
    interface User { age: number; }

    // ❌ 报错：Duplicate identifier 'User'
    type User = { name: string; };
    type User = { age: number; };
```  
**声明合并**在扩展第三方库的类型定义或为全局对象（如`Window`）添加属性时非常有用。`interface`的这种"开放性"与`type`的"封闭性"是设计上的关键区别。  
4.性能与错误信息  
在多数情况下，性能差异可以忽略不计。不过`TypeScript`的官方文档指出，**优先使用**`interface`的一个原因是它有时能提供**更简洁、更准确的错误信息**,并且在语言引擎层，`interface`的处理有时开销更小。   

> 如何选择：最佳实践    
一个被广泛接受的原则是：**优先使用`interface`来定义对象的结构**，当`interface`无法满足需求时再使用`type`。  
优先使用`interface`的场景：  
+ **定义对象结构**，尤其是作为公共API的契约（如库的导出类型）。  
+ 需要利用**声明合并**来扩展类型（例如，扩展第三方库或全局作用域）。  
+ 希望使用清晰的**面向对象继承**（extends）。  
优先使用`type`的场景：  
+ 定义**非对象类型**，如联合类型、元组、函数类型。
+ 需要使用**映射类型**、**条件类型**等高级类型工具进行类型编程。  
+ 需要组合多个类型，且**不涉及声明合并**时，`&`操作符非常直接。  

总的来说，理解它们的差异并遵循"对对象结构用`interface`",用其它类型用`type`的约定，能让代码更清晰、更符合`TypeScript`的设计意图。     

5.什么是`antd token`动态样式  ？
**`antd 5`的主题不再是`Less`变量，而是一组运行时可计算的`JS`对象（`Dessign Token`）;** 所谓"消费`antd token`的动态样式"，指的你的自定义
样式里用`${token.colorPrimary}`这类变量，而不是硬编码`#1677ff`。这样换肤/暗黑模式时，你的样式会跟着变。  
+ `antd`需要`token`吗？
`antd 5`的样式底座就是`token`；  
`antd 4`及之前用`Less`变量（`@primary-color`）在**编译期**定死颜色。`antd 5`改为`CSS-in-JS`+`Design Token`:  
`Token`:  
+ `token`就是一个普通`JS`对象，由`ConfigProvider`的`theme`计算生成，字段如`colorPrimary、colorText、colorBorder、colorBgContainer、borderRadius、controlHeight…`  
+ `antd` 自己的每个组件内部都在读这套 `token` 来生成样式，所以你改主色时整个 `antd` 组件库联动变色。  
+ 项目里把它包了一层类型：`ThemeToken = GlobalToken & CustomThemeToken（CustomThemeToken 允许 'test-color'` 这类自定义字段，来自 `theme/var.less`）。  
取 `token`，本质就是 `theme.useToken().token`。 


6.`ConfigProvider`的中文意思是"全局配置提供者"。它是一个在前端`UI`组件库（`Ant Design`、`Element Plus`）中常见的**包装组件**，核心作用是一次配置，全局生效。  

它主要用来干什么？  
它的本质是一个"配置容器"，通常被放在应用的最外层（根组件），为内部所有子组件提供统一的全局配置，免去逐个设置的麻烦。主要用途包括：  
+ 国际化（`i18n`）  
这是最常见的用途。通过`local`属性一键切换整个应用的语言(如中文、英文)，组件库内部的日期选择器、分页器、空状态文案等都会自动切换。   
```jsx
// React (Ant Design)示例
import zhCN from 'antd/locale/zh_CN'；
<ConfigProvider locale={zhCN}>
    <App/>
</ConfigProvider>
```  
+ 主题定制  
+ 可以统一配置品牌色、圆角、字体等设计变量（`Design Token`），甚至动态切换亮色/暗色主题。在`Ant Design v5`中,通过`theme`属性配置尤为常用。  
```jsx
<ConfigProvider theme={{ token: { colorPrimary: '#00b96b' } }}>
  <App />
</ConfigProvider>
```  
全局尺寸与方向  
+ 统一尺寸：通过`compontSize`一键设置所有组件的基础尺寸（如`small`、`middle`、`large`）。  
+ 布局方向：通过`direction`属性全局切换从左到右(`ltr`)或者从右到左(`rtl`),对阿拉伯语等`RTL`语言至关重要。  

+ 样式隔离与作用域  
`ConfigProvider`可以**嵌套使用**来实现**局部配置**。在它内部配置的主题或样式不会泄漏到外部，非常适合在同一应用的不同区域（如一个特殊的活动页）使用不同的视觉风格。  

+ 底层是如何实现的
不同框架下的实现机制略有不同，但目的都是让配置能跨越组件层级传递：  
+ `React`版本(`Ant Design`):利用`React`的`Context` API将配置注入到组件树中。
+ `Vue`版本（`Element Plus/Ant Design Vue`）:利用`Vue`的`provide/inject`特性，实现配置的逐层下发。  
> `ConfigProvider`是 UI组件库中用于**集中管理全局配置**（语言、主题、尺寸等）的根级包装器，它让你不再为每个组件单独设置属性，是实现应用统一视觉风格和国际化体验的核心工具。  






