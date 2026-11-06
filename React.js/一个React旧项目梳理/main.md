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

