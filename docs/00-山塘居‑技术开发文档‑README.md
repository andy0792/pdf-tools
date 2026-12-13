# 山塘居‑技术开发文档
> 
> 本文档面向开发者，记录工程结构、编码约定、扩展规则；普通使用者请阅读仓库根目录 `README.md` 用户说明文档。

## 山塘居・Shantangju
> - 对外品牌：**山塘居**
> - 对外展示：**Shantangju**
> - UI 标题：**山塘居・Shantangju**

Slogan：**文件留在本机，本地运算，保障文档安全**

> 
> 一句话定位：把 PDF、发票、合同台账、项目开票汇总这些零碎活，收进一间「小居」里，点开就用，全程不联网。

---

## 1. 工程总览
项目代号：**shantangju**
历史内部目录名：`pdf‑tools`（保留历史目录，不做重命名迁移）
- 入口壳页面：`index.html`（正式版）
- 开发调试壳页面：`index‑dev.html`（与正式版UI文案、样式、About面板内容完全一致；**页面标题旁附带 DEV 标识，用于区分开发版本**，Tab包含全部实验性功能）
- 子工具页面：独立HTML，每个工具为一个完整页面，由壳页面通过 iframe 加载；根目录存放所有工具HTML。
- `docs/`：文档目录，存放技术开发文档、各工具独立Readme、PDF手册、技术附图、辅助说明文本；**根目录只保留总用户文档 `README.md` 与 LICENSE**。
- `lib/`：存放本地第三方JS依赖库，项目**改造目标：全部第三方库迁移至本地lib目录，消除CDN依赖，实现完全离线可用；当前改造进度50%**。
- 无第三方框架依赖，原生 HTML / CSS / JavaScript，不引入 npm、打包工具，直接浏览器打开即可运行。
- 运行模式：纯前端离线本地文件，**不需要后端服务、不需要Web服务器**，使用 `file://` 协议运行。
> ⚠️ 重要约束：所有子HTML工具文件必须与壳页面放在同一根文件夹，依靠相对路径加载，不能放入子目录。



## 2. 文件目录命名规范

### 文件命名规则
格式：`序号‑迭代号‑功能名称.html`
1. 序号：对应壳层 Tab 的显示顺序；
2. 迭代号：版本迭代编号，放在序号之后，不再放在文件名末尾。
3. 功能名称：英文小写，横线分隔。

示例：
- `01‑04‑pdf‑split‑tool.html`
- `02‑04‑pdf‑merge‑tool.html`
- `03‑02‑invoice‑red‑letter‑sorter.html`

子功能迭代升级流程：
> 1. **Tab‑bar 的 `data‑src` 固定指向不带迭代号的基线副本（如 `01‑pdf‑split‑tool.html`）；不写带迭代号的版本文件名。**
> 2. 迭代升级**不修改tab‑bar `data‑src`**，只替换磁盘上的基线html；
> 3. 目录树注释已有统一标注：`# 当前基线稳定副本，tab‑bar data‑src 指向此文件`；
> 4. 每次迭代升级：保留新版本文件（`01‑06‑pdf‑split‑tool.html`），同时将该新版本**重命名覆盖基线副本 `01‑pdf‑split‑tool.html`**，保证壳页面tab‑bar加载到最新代码。


示例：
> 1. 迭代产出新版本：`01‑06‑pdf‑split‑tool.html`（保留该文件用于版本回溯）
> 2. 将 `01‑06‑pdf‑split‑tool.html` 复制重命名，**覆盖 `01‑pdf‑split‑tool.html`**
> 3. tab‑bar中 `data‑src="01‑pdf‑split‑tool.html"` 无需修改，自动加载最新版本。


### 实际磁盘目录参考（与本机 pdf‑tools 目录保持一致）

```
./pdf‑tools
├─ index.html                     # 正式外壳，无 DEV 标记，仅正式工具 Tab
├─ index‑dev.html                 # 开发外壳，头部带 DEV 标识；全部正式 + 实验 Tab
├─ lib/                           # 本地第三方 JS 库
├─ docs/                          # 全部附属文档存放目录
│  └─ 山塘居‑技术开发文档‑README.md
├─ 01‑03‑pdf‑split‑tool.html
├─ 01‑04‑pdf‑split‑tool.html
├─ 01‑pdf‑split‑tool.html         # 当前基线稳定副本，tab‑bar data‑src 指向此文件
├─ 02‑03‑pdf‑merge‑tool.html
├─ 02‑04‑pdf‑merge‑tool.html
├─ 02‑pdf‑merge‑tool.html         # 当前基线稳定副本，tab‑bar data‑src 指向此文件
├─ 03‑01‑invoice‑red‑letter‑sorter.html
├─ 03‑02‑invoice‑red‑letter‑sorter.html
├─ 03‑invoice‑red‑letter‑sorter.html         # 当前基线稳定副本，tab‑bar data‑src 指向此文件
├─ 04‑03‑pdf‑contract‑ledger‑gen.html
├─ 04‑04‑pdf‑contract‑ledger‑gen.html
├─ 04‑pdf‑contract‑ledger‑gen.html         # 当前基线稳定副本，tab‑bar data‑src 指向此文件
├─ 05‑17‑pdf‑invoice‑stat‑tool.html
├─ 05‑18‑pdf‑invoice‑stat‑tool.html
├─ 05‑19‑pdf‑invoice‑stat‑tool.html
├─ 05‑pdf‑invoice‑stat‑tool.html         # 当前基线稳定副本，tab‑bar data‑src 指向此文件
├─ 06‑03‑red‑letter‑invoice‑sort‑rename.html
├─ 06‑04‑red‑letter‑invoice‑sort‑rename.html
├─ 06‑05‑red‑letter‑invoice‑sort‑rename.html
├─ 06‑red‑letter‑invoice‑sort‑rename.html         # 当前基线稳定副本，tab‑bar data‑src 指向此文件
├─ 07‑01‑pdf‑to‑word‑tool.html
├─ 07‑02‑pdf‑to‑word‑tool.html
├─ 07‑pdf‑to‑word‑tool.html
├─ 08‑pdf‑compress‑tool.html
├─ 09‑pdf‑remove‑watermark‑tool.html
├─ 10‑02‑id‑photo‑tool.html
├─ 10‑01‑id‑photo‑tool.html
├─ 10‑id‑photo‑tool.html
├─ 11‑01‑gaokao‑rk‑spindle‑gen.html
├─ 11‑02‑gaokao‑rk‑spindle‑gen.html
├─ 11‑gaokao‑rk‑spindle‑gen.html
├─ qrcode.png                     # About 面板公众号二维码
├─ README.md                     # 根目录，对外普通用户总文档
└─ LICENSE
```


## 3. 外壳页面 (index.html/index‑dev.html) 实现说明

### DOM 结构

```
.page-header      品牌头部区域：h1标题 + 【仅dev页面显示DEV标记】 + Slogan文字
.tab‑scroll‑wrap  Tab标签滚动容器，内部多个 .tab‑item
#toolIframe       iframe容器，用来加载子工具页面
.footer           页脚区域：品牌落款、GitHub链接、About展开面板
```

### 外壳 JS 职责（壳层只做 3 件事，不介入业务逻辑）

1. Tab 点击事件：清除全部 `.active`，给当前点击 `.tab‑item` 添加 `.active`
2. 读取标签上 `data‑src` 属性，赋值给 iframe.src，切换子工具页面
3. 控制 About 面板展开收起动画

> 
> 壳页面**不处理文件解析、不做导出、不共享变量给 iframe**；全部业务逻辑完全隔离在各个子工具 HTML 内部。

### index.html 和 index‑dev.html 维护约定

1. 两份页面的文案、样式、About 面板内容**必须完全保持一致**。
2. 仅有两处差异：
   - `index‑dev.html`：页面头部标题旁渲染 **DEV 标识**；Tab 列表包含全部正式 + ⚠️实验性功能 Tab；实验 Tab 可以增加灰色样式提示。
   - `index.html`：无 DEV 标识；仅展示✅正式可用工具 Tab。
3. 修改 UI 文案、About 内容时，两份文件同步复制更新，避免内容分叉。

> 
> 注意：tab‑bar 的 `data‑src` 统一填写**不带迭代号的基线文件名**，迭代升级只替换基线文件，不修改 tab‑bar。


## 4. 子工具页面开发约定

1. 每个子工具为独立完整 HTML，可脱离外壳直接浏览器打开运行。
2. 文件读取、解析、计算、导出下载全部在子工具页面内部完成。
3. 尽量使用浏览器原生 API；第三方JS库迁移目标：全部移入`lib/`目录，逐步淘汰CDN网络地址，向着完全离线可用演进。
4. 禁止子工具页面静默向外发起网络请求；仅允许用户手动点击触发外部跳转（GitHub 链接）。
5. 处理完成的文件直接触发浏览器下载保存到本机，不经过壳层中转。

### 编码注释规范

- 注释统一中文，使用 JSDoc 风格；函数写明 `@type`、`@param`、`@returns`。
- 只写实现相关注释，不写大段产品业务描述文案。


## 5. 安全与隐私编码约束（硬性）

1. 所有文件解析运算必须在浏览器内存中完成，**绝对不能上传任何用户文件到远程服务器**。
2. 页面启动后无静默网络请求；只有用户手动点击链接才会访问外网（GitHub）。
3. 文件处理结束、页面关闭，内存数据随浏览器释放。
   - 项目**不使用 sessionStorage**；
   - localStorage仅允许保存界面偏好、功能配置项；**严禁用 localStorage持久存储用户原始业务文档、业务明细数据**。
4. 提示文案统一口径：文件留在本机，本地运算，保障文档安全。


## 6. 扩展新工具流程

1. 按照命名规则编写新工具完整 HTML 页面，放置项目根目录。
2. 在 `index‑dev.html` 的 tab 列表添加新 tab，填写 `data‑src`（填写不带迭代号基线文件名），完整测试功能。
3. 测试稳定，生成基线副本：新版本（序号‑迭代号‑xxx.html）保留，复制覆盖不带迭代号基线文件；确认无误后，把 tab 加入 `index.html` 正式壳。
4. 更新相关文档：
   - 根目录 `README.md` 用户文档：更新工具清单；
   - `docs/山塘居‑技术开发文档‑README.md`：补充关键技术点；
   - 工具配套 Readme、PDF 手册放入 `docs/`。
5. Git 提交：提交完整 HTML 源文件，旧迭代版本文件保留，不做删除。


## 7. 浏览器兼容说明

### 推荐运行环境

- PC 端：Chrome、Edge 新版浏览器

### 不推荐

- 手机自带阉割浏览器；手机处理大扫描件容易内存溢出崩溃，优先电脑操作。


## 8. 仓库与版本管理

- GitHub 仓库地址：[https://github.com/andy0792](https://github.com/andy0792)
- 重大功能变更，更新版本记录，记录版本号、日期、改动要点。
- 源码不需要编译构建，下载完整仓库，双击 index.html 即可直接运行。

