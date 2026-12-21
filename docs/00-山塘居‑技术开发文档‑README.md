# 山塘居‑技术开发文档‑README.md

> 
> 本文档面向开发者，记录工程结构、编码约定、扩展规则；普通使用者请阅读仓库根目录 `README.md` 用户说明文档。

## 山塘居・Shantangju

> 
> - 对外 - 对外品牌：**山塘居**
> - 对外展示：**Shantangju**
> - UI 标题：**山塘居・Shantangju**
> - Slogan：**文件留在本机，本地运算，保障文档安全**
> 
> 一句话定位：把 PDF、发票、合同台账、项目开票汇总这些零碎活，收进一间「小居」里，点开就用，全程不联网。



## 🧰 包含哪些工具

- **01｜PDF 分割**：按页码拆分 PDF
  > 财审、档案整理快速拆分卷宗，本地离线处理涉密资料。

- **02｜PDF 合并**：PDF、图片合并为一份文档
  > 项目佐证材料一键归集，生成审计、归档所需完整案卷。

- **03｜发票红冲分拣**：识别红字发票与被冲销蓝票，自动分类
  > 批量隔离红冲票据，降低票账核对工作量，财务归档更高效。

- **04｜生成合同台账**：解析合同文件名，导出台账表格
  > 附带甲方项目统计、乙方接单统计，直观识别核心金主单位、高产能合作伙伴，量化企业业务往来紧密程度，支撑客户结构与经营研判；全程离线，涉密合同不外流。

- **05｜项目开票情况汇总**：按项目统计开票金额与进度
  > **分税率归集收入，适配规上工业、规上服务业统计测算口径**；区分 13%/9%/6%/3% 等税档，输出入规测算口径收入、开票进度；Excel 自带打印优化版式，支撑统计报送、税源分析、项目财审，减少二次加工。

- **06｜发票分拣与重命名**：票据分类 + 批量重命名
  > 标准化电子税务局下载的票据文件，便于归档、检索、台账匹配。

---

## 📑 目录

- [1. 工程总览](#1-%E5%B7%A5%E7%A8%8B%E6%80%BB%E8%A7%88)
- [2. 文件目录命名规范](#2-%E6%96%87%E4%BB%B6%E7%9B%AE%E5%BD%95%E5%91%BD%E5%90%8D%E8%A7%84%E8%8C%83)
- [3. GitHub 仓库配置 & Git Commit 提交规范](#3-github-%E4%BB%93%E5%BA%93%E9%85%8D%E7%BD%AE--git-commit-%E6%8F%90%E4%BA%A4%E8%A7%84%E8%8C%83)
- [4. 外壳页面 \(index.html/index‑dev.html\) 实现说明](#4-%E5%A4%96%E5%A3%B3%E9%A1%B5%E9%9D%A2-indexhtmlindex%E2%80%91devhtml-%E5%AE%9E%E7%8E%B0%E8%AF%B4%E6%98%8E)
- [5. 子工具页面开发约定](#5-%E5%AD%90%E5%B7%A5%E5%85%B7%E9%A1%B5%E9%9D%A2%E5%BC%80%E5%8F%91%E7%BA%A6%E5%AE%9A)
- [6. 安全与隐私编码约束（硬性）](#6-%E5%AE%89%E5%85%A8%E4%B8%8E%E9%9A%90%E7%A7%81%E7%BC%96%E7%A0%81%E7%BA%A6%E6%9D%9F%E7%A1%AC%E6%80%A7)
- [7. 扩展新工具流程](#7-%E6%89%A9%E5%B1%95%E6%96%B0%E5%B7%A5%E5%85%B7%E6%B5%81%E7%A8%8B)
- [8. 浏览器兼容说明](#8-%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%BC%E5%AE%B9%E8%AF%B4%E6%98%8E)
- [9. 仓库与版本管理](#9-%E4%BB%93%E5%BA%93%E4%B8%8E%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86)
- [10. 项目待办清单](#10-%E9%A1%B9%E7%9B%AE%E5%BE%85%E5%8A%9E%E6%B8%85%E5%8D%95)
- [11. 第三方依赖本地化改造，实现内网离线可用](#11-%E7%AC%AC%E4%B8%89%E6%96%B9%E4%BE%9D%E8%B5%96%E6%9C%AC%E5%9C%B0%E5%8C%96%E6%94%B9%E9%80%A0%E5%AE%9E%E7%8E%B0%E5%86%85%E7%BD%91%E7%A6%BB%E7%BA%BF%E5%8F%AF%E7%94%A8)


---

## 1. 工程总览

项目代号：**shantangju**
历史内部目录名：`pdf‑tools`（保留历史目录，不做重命名迁移）

- 入口壳页面：`index.html`（正式版）
- 开发调试壳页面：`index‑dev.html`（与正式版 UI 文案、About 面板内容完全一致；**页面标题旁附带 DEV 标识，用于区分开发版本**，Tab 包含全部实验性功能）
- 子工具页面：独立 HTML，每个工具为一个完整页面，由壳页面通过 iframe 加载；根目录存放所有工具 HTML。
- `docs/`：文档目录，存放技术开发文档、各工具独立 Readme、PDF 手册、技术附图、辅助说明文本；**根目录只保留总用户文档 `README.md` 与 LICENSE**。
- `lib/`：存放本地第三方 JS 依赖库，项目**改造目标：全部第三方库迁移至本地 lib 目录，消除 CDN 依赖，实现完全离线可用；当前改造进度 80%**。
- 无第三方框架依赖，原生 HTML / CSS / JavaScript，不引入 npm、打包工具，直接浏览器打开即可运行。
- 运行模式：纯前端离线本地文件，**不需要后端服务、不需要 Web 服务器**，使用 `file://` 协议运行。

> 
> ⚠️ 重要约束：所有子 HTML 工具文件必须与壳页面放在同一根文件夹，依靠相对路径加载，不能放入子目录。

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

> 
> 1. **Tab‑bar 的 `data‑src` 固定指向不带迭代号的基线副本（如 `01‑pdf‑split‑tool.html`）；不写带迭代号的版本文件名。**
> 2. 迭代升级**不修改 tab‑bar `data‑src`**，只替换磁盘上的基线 html；
> 3. 目录树注释已有统一标注：`# 当前基线稳定副本，tab‑bar data‑src 指向此文件`；
> 4. 每次迭代升级：保留新版本文件（`01‑06‑pdf‑split‑tool.html`），同时将该新版本**重命名覆盖基线副本 `01‑pdf‑split‑tool.html`**，保证壳页面 tab‑bar 加载到最新代码。

示例：

> 
> 1. 迭代产出新版本：`01‑06‑pdf‑split‑tool.html`（保留该文件用于版本回溯）
> 2. 将 `01‑06‑pdf‑split‑tool.html` 复制重命名，**覆盖 `01‑pdf‑split‑tool.html`**
> 3. tab‑bar 中 `data‑src="01‑pdf‑split‑tool.html"` 无需修改，自动加载最新版本。

### 实际磁盘目录参考（与本机 pdf‑tools 目录保持一致）

```
./pdf‑tools
├─ index.html                     # 正式外壳，无 DEV 标记，仅正式工具 Tab
├─ index‑dev.html                 # 开发外壳，头部带 DEV 标识；全部正式 + 实验 Tab
├─ lib/                           # 本地第三方 JS 库
├─ docs/                          # 全部附属文档存放目录
│  └─ 00-山塘居‑技术开发文档‑README.md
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
├─ qrcode.png                     # About 面板公众号二维码
├─ README.md                     # 根目录，对外普通用户总文档
└─ LICENSE
```

## 3. GitHub 仓库配置 & Git Commit 提交规范

### 3.1 GitHub 仓库 About 设置（仓库首页右侧设置）

> 
> ⚠️ GitHub Topics **不支持中文标签保存**；中文业务描述写在 Description / README，不要写到 Topics。

1. **Description（仓库简介）**

```
山塘居｜本地离线财审文档工具集，浏览器内本地运算，不上传服务器。包含 PDF 拆分合并、发票红冲分拣、合同台账、开票汇总等辅助工具，无需安装软件。
```

2. **Website**：后续配置 GitHub Pages 后填入预览地址
3. **Topics（英文标签，直接复制）**

```
pdf,offline,invoice,audit,browser-tool
```

4. 仓库功能勾选设置

- ✅ **Releases**：保留；用于后续打包发布版本压缩包给使用者下载。
- ☐ **Deployments**：取消勾选；无部署流程。
- ☐ **Packages**：取消勾选；本项目不发布 npm/ghcr 软件包。

### 3.2 Git Commit Message 提交规范（采用 Conventional Commits 约定式提交）

#### 基础格式

```
<type>: <简短标题，不超过72字符，末尾不加句号>

【可选正文，空一行之后写，解释改动原因、影响范围、注意事项，分条优先】
```

#### type 类型对照表

表格

| type | 用途说明 |
| --- | --- |
| `feat` | 新增工具、新增功能点 |
| `fix` | 修复 bug、页面报错、逻辑异常 |
| `refactor` | 代码重构，无新增功能，无 bug 修复 |
| `style` | UI 样式调整、CSS 改动；**业务逻辑不变** |
| `docs` | 修改文档、README、开发说明 |
| `chore` | 仓库维护杂活：删除系统垃圾文件、修改.gitignore、工程清理 |

> 
> 推荐优先级排序：`feat` → `fix` → `refactor` → `style` → `docs` → `chore`

---

#### 项目真实参考样例（参照仿写）

##### 样例 1：新增正式工具，更新外壳 tab

```
feat: 将发票红冲分拣与重命名加入正式壳index.html

- index‑dev.html已有该工具tab，本次同步至正式版
- data‑src指向基线副本，不修改子工具源码
- 更新根README工具清单
```

##### 样例 2：子工具 bug 修复

```
fix(05‑tool): 修复项目开票汇总导出Excel小数精度丢失问题

- 修改金额格式化逻辑，避免浮点运算误差
- 保留旧迭代版本文件，覆盖更新基线副本
```

##### 样例 3：子工具代码重构（refactor）

```
refactor(06-invoice): 重构发票分拣解析逻辑，拆分独立解析函数

- 不新增功能、不修复 bug，输出结果行为不变
- 原大函数拆分为 XML 读取、发票类型判断两段独立函数
- 增加内部注释，方便后续扩展红冲识别规则
- UI、文案、导出字段全部保持原样
```

##### 样例 4：外壳 UI 样式调整（About 面板加宽）

```
style(shell): About正文max-width由660px调整至960px

- 原宽度660px宽屏折行过多，面板展开高度过高
- index.html、index‑dev.html同步修改，保持两份外壳一致
- 仅修改.about-panel样式，tab、footer、文案均无改动
```

##### 样例 5：修改开发技术文档

```
docs: 更新开发文档，补充github仓库配置与commit规范

- 新增第三章GitHub仓库配置、git commit提交规范与样例
- 记录Topics、Description、仓库勾选项设置
```

##### 样例 6：清理 Windows 系统 desktop.ini 垃圾文件

```
chore: remove desktop.ini Windows system file

- 删除lib/、docs/下被git跟踪的desktop.ini
- .gitignore已配置desktop.ini，阻止后续再次提交该系统文件
```


### 3.3 提交实操约束

1. 标题行尽量简短，**不要末尾带句号**；原因、影响范围放到正文。
2. 相关联文件放到同一次提交；无关文件不要混入同一个 commit。
3. Windows 系统注意：`.gitignore` 添加 `desktop.ini`、`Thumbs.db`，防止系统隐藏文件被误提交。
4. 使用 GitHub Desktop：Repository → Open in Terminal，在弹出终端粘贴 git 命令执行；也可以 GUI 勾选文件提交，但 message 必须遵守上述格式。
5. 迭代子工具：旧迭代版本 HTML 文件保留不删除；只**覆盖不带迭代号的基线副本**。

> 
> 提示：提交前确认变更集合，只把本次改动文件加入暂存：
> `git add index.html index‑dev.html` 只提交指定文件，避免 `git add .` 把无关系统文件带入提交。

## 4. 外壳页面 (index.html/index‑dev.html) 实现说明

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

## 5. 子工具页面开发约定

1. 每个子工具为独立完整 HTML，可脱离外壳直接浏览器打开运行。
2. 文件读取、解析、计算、导出下载全部在子工具页面内部完成。
3. 尽量使用浏览器原生 API；第三方 JS 库迁移目标：全部移入`lib/`目录，逐步淘汰 CDN 网络地址，向着完全离线可用演进。
4. 禁止子工具页面静默向外发起网络请求；仅允许用户手动点击触发外部跳转（GitHub 链接）。
5. 处理完成的文件直接触发浏览器下载保存到本机，不经过壳层中转。

### 5.1 编码注释规范

- 注释统一中文，使用 JSDoc 风格；函数写明 `@type`、`@param`、`@returns`。
- 只写实现相关注释，不写大段产品业务描述文案。


### 5.2 统一视觉形象
> 当前只试点 **2项强制改动**，其余UI规范仅文档占位；
> 策略：新增工具必须完整遵守；存量工具暂不批量全盘修改，后续迭代工具代码时，按需顺带补齐。

**🔴 试点强制项（新增工具必做；存量工具后续迭代再落地）**

#### 5.2.1 **全局字体族兜底**
```css
font-family: system-ui, "Microsoft Yahei", sans-serif;
```
说明：末尾 `sans‑serif` 是无衬线字体兜底指令。
若系统没有预装微软雅黑（macOS / Linux / 国产操作系统），缺少该兜底会回退为宋体，造成跨平台页面观感不一致。

#### 5.2.2 **统一橙色为小米橙`#FF6700`**
- 旧色值 `#ff7520` → 替换标准小米橙 `#FF6700`
- 配套上传框 hover 加深边框：`border‑color: #E55900;`

> 
> 约束：小米橙`#FF6700` **禁止作为主操作按钮背景色**，仅用于slogan、边框、计数、标签点缀。


## 6. 安全与隐私编码约束（硬性）

1. 所有文件解析运算必须在浏览器内存中完成，**绝对不能上传任何用户文件到远程服务器**。
2. 页面启动后无静默网络请求；只有用户手动点击链接才会访问外网（GitHub）。
3. 文件处理结束、页面关闭，内存数据随浏览器释放。
   - 项目**不使用 sessionStorage**；
   - localStorage 仅允许保存界面偏好、功能配置项；**严禁用 localStorage 持久存储用户原始业务文档、业务明细数据**。
4. 提示文案统一口径：文件留在本机，本地运算，保障文档安全。


## 7. 扩展新工具流程

1. 按照命名规则编写新工具完整 HTML 页面，放置项目根目录。
2. 在 `index‑dev.html` 的 tab 列表添加新 tab，填写 `data‑src`（填写不带迭代号基线文件名），完整测试功能。
3. 测试稳定，生成基线副本：新版本（序号‑迭代号‑xxx.html）保留，复制覆盖不带迭代号基线文件；确认无误后，把 tab 加入 `index.html` 正式壳。
4. 更新相关文档：
   - 根目录 `README.md` 用户文档：更新工具清单；
   - `docs/00-山塘居‑技术开发文档‑README.md`：补充关键技术点；
   - 工具配套 Readme、PDF 手册放入 `docs/`。
5. Git 提交：提交完整 HTML 源文件，旧迭代版本文件保留，不做删除。

## 8. 浏览器兼容说明

### 推荐运行环境

- PC 端：Chrome、Edge 新版浏览器

### 注意事项

- 普通手机浏览器**可以打开使用**；但手机内存有限，处理大体积扫描件、多份 PDF 文件时容易出现内存溢出、页面崩溃，**优先建议电脑端操作**。

## 9. 仓库与版本管理

- GitHub 仓库地址：[https://github.com/andy0792](https://github.com/andy0792)
- 重大功能变更，更新版本记录，记录版本号、日期、改动要点。
- 源码不需要编译构建，下载完整仓库，双击 index.html 即可直接运行。


## 10. 项目待办清单

> 
> 状态标记说明：✅已完成｜⏳进行中｜📋待开始

### GitHub 仓库侧配置

- ✅ About 区域：点击齿轮图标完善仓库简介、标签等基础信息
- ✅ Releases：正式版本打包后，创建 Release，上传手工打包 `shantangju‑vX.Y.Z.zip` 压缩包，对外提供下载
- ✅ Packages：保持关闭，项目不发布软件包
- ✅ 配置 GitHub Pages，获取在线预览演示地址 [https://andy0792.github.io/pdf-tools/](https://andy0792.github.io/pdf-tools/)（仅演示；正式处理发票、合同，**强烈建议下载 Release 压缩包，本地电脑离线运行，不要直接在网页处理涉密文件。**）

### 根目录 README.md 文档建设

- ✅ 文档开头：补充一句话项目介绍 + 项目特点
- ✅ 增加【文档导航】章节；`quickstart.md`、`faq.md` 实体文档已补齐，相对路径链接正式启用

### 文档补齐（docs 目录）

- ✅ 编写 QuickStart 快速上手文档 `docs/quickstart.md`
- ✅ 开发者文档：`docs/山塘居‑技术开发文档‑README.md` 
- ✅ 编写常见问题文档 `docs/faq.md`

### 长期运营规划

- ⏳ 制作功能演示视频，用于项目宣发
- 📋 主动引流，扩大项目曝光



## 11. **lib/第三方JS依赖库本地化改造，实现内网离线可用**

### lib/ 目录树

```
./pdf‑tools/lib/
├─ vue.global.prod.js          # Vue3 生产版 UI组件渲染；版本跟随现有基线
├─ pdf-lib.min.js              # 1.17.1｜PDF分割、合并、生成新PDF
├─ jszip.min.js                # 3.10.1｜ZIP解压/打包、OFD容器解析
├─ pdf.min.js                  # 3.11.174｜pdf.js主库，PDF文本提取【cmaps必须同版本】
├─ pdf.worker.min.js           # 3.11.174｜pdf.js后台工作线程，必须和pdf.min.js版本完全一致
├─ xlsx.full.min.js            # 0.18.5｜SheetJS，导出xlsx/csv台账
├─ cropper.min.js              # 图片裁剪组件，基线工具暂未使用，预留实验功能
├─ cropper.min.css             # 裁剪组件样式，基线工具暂未使用
└─ cmaps/                      # pdfjs‑dist@3.11.174 字符映射表【方案B精简版】
   ├─ 78‑H.bcmap               # GB‑2312 简体中文横向，国内发票最高频
   ├─ Adobe‑GB1‑UCS2.bcmap     # GB1大字符集UCS2，数电发票高频
   ├─ UniGB‑UTF8‑H.bcmap       # GB Uni‑UTF8 简体中文横向
   └─ UniGB‑UTF16‑H.bcmap      # GB Uni‑UTF16 简体中文横向
```


#### cmaps 资源裁剪说明（pdfjs‑dist@3.11.174）

> 
> - 业务场景面向内地财审，主要处理简体中文发票、合同 PDF。
> - cmaps 目录存放 pdf.js 二进制字符映射 bcmap 文件，用于 CID 编码字体 PDF 的文字提取。
> - 保留文件集合：`78‑H.bcmap`、`Adobe‑GB1‑UCS2.bcmap`、`UniGB‑UTF8‑H.bcmap`、`UniGB‑UTF16‑H.bcmap`。
> - 删除对象：全部竖排 V 后缀、繁体 CNS1、日文、韩文相关 bcmap，减少维护与仓库体积。
> - 能力边界：竖排中文、繁体中文 PDF 会出现文字提取乱码；cmaps 仅保留 4 个简体中文横向 bcmap；**竖排、繁体、日韩映射全部移除**；竖排 / 繁体 PDF 会出现文字提取乱码。
> - 代码配置不改动：`PDF_CMAP_BASE = "./lib/cmaps/"`。
> - 🔗资源溯源（**仅维护补文件用，程序不访问**）：`https://fastly.jsdelivr.net/npm/pdfjs-dist@3.11.174/cmaps/`
> - 强约束：cmaps 内 bcmap 必须和 pdf.js 主库版本严格匹配，升级 pdf.js 时这 4 个文件需要同步替换。所有 bcmap 文件版本必须严格对齐 `pdf.min.js` / `pdf.worker.min.js` 版本 `3.11.174`，版本混用中文提取直接乱码。
> - 下面记录原始 CDN 溯源地址，用于后续补文件、版本升级对照，**代码运行时禁止访问该外网地址**，代码配置固定使用本地路径 `PDF_CMAP_BASE = "./lib/cmaps/"`。
> - 原始 cmaps 完整包下载源：`https://fastly.jsdelivr.net/npm/pdfjs-dist@3.11.174/cmaps/` 

#### 📎 cmaps 完整原始包 CDN 地址（用来找回缺失 bcmap、对比新版本）

```
https://fastly.jsdelivr.net/npm/pdfjs-dist@3.11.174/cmaps/
```


### lib/ 本地第三方 JS 依赖库

表格

| 文件 | 版本 | 用途说明 | 被哪些基线工具使用 |
| --- | --- | --- | --- |
| `vue.global.prod.js` | Vue3 生产版 | UI 框架，页面组件渲染 | 01‑pdf‑split‑tool.html、02‑pdf‑merge‑tool.html |
| `pdf-lib.min.js` | 1.17.1 | PDF 生成、分割、合并、页面复制；生成全新 PDF 文档 | 01‑pdf‑split‑tool.html、02‑pdf‑merge‑tool.html |
| `jszip.min.js` | 3.10.1 | ZIP 压缩 / 解压；OFD 文件解析（OFD 本质 zip 包）；打包输出 ZIP 结果包；**04 工具用于改写 xlsx 的 OOXML 实现 Excel 单元格样式、打印配置** | 03‑invoice‑red‑letter‑sorter.html、04‑pdf‑contract‑ledger‑gen.html、05‑pdf‑invoice‑stat‑tool.html、06‑red‑letter‑invoice‑sort‑rename.html |
| `pdf.min.js` | 3.11.174 | pdf.js 主库，读取 PDF、提取 PDF 文本内容，用于发票解析 | 05‑pdf‑invoice‑stat‑tool.html、06‑red‑letter‑invoice‑sort‑rename.html |
| `pdf.worker.min.js` | 3.11.174 | pdf.js 后台工作线程，分担解析 CPU 运算，防止页面卡死；**必须和 pdf.min.js 同版本** | 05‑pdf‑invoice‑stat‑tool.html、06‑red‑letter‑invoice‑sort‑rename.html |
| `cmaps/*.bcmap` | 3.11.174 | PDF 字符映射表，**保守精简：仅保留 4 份简体中文横向映射**：`78‑H.bcmap`、`Adobe‑GB1‑UCS2.bcmap`、`UniGB‑UTF8‑H.bcmap`、`UniGB‑UTF16‑H.bcmap`；竖排、繁体、日韩映射全部移除；竖排 / 繁体 PDF 会文字提取乱码。🔍原始完整资源溯源（仅维护备查，代码禁止访问）：`https://fastly.jsdelivr.net/npm/pdfjs-dist@3.11.174/cmaps/` | 05‑pdf‑invoice‑stat‑tool.html、06‑red‑letter‑invoice‑sort‑rename.html |
| `xlsx.full.min.js` | 0.18.5 | SheetJS，导出`.xlsx`/`.csv`电子表格台账；搭配 jszip 实现自定义 Excel 单元格样式 | 04‑pdf‑contract‑ledger‑gen.html、05‑pdf‑invoice‑stat‑tool.html |
| `cropper.min.js`  `cropper.min.css` | — | 图片裁剪组件 | 当前 6 个基线工具未使用；预留给后续实验工具 |



### 第三方JS依赖库本地化改造现状和进度

> - 当前状态：01‑04 全部完成；05、06**第一期 JS 库本地化已完成（静态引入本地 lib，移除 JS 相关 CDN 兜底），cmaps 字符映射仍使用外网地址，为第二期待改造项**。
> - lib 资源备注：**cmaps 做保守精简，仅保留 4 个简体中文横向 bcmap，剔除竖排、繁体、日韩字符映射文件；bcmap 文件版本必须与 pdf.js 严格对齐 `3.11.174`**。


表格

| 工具 HTML 文件名 | 用到第三方库 | lib 资源是否完整就位 | CDN 现状 | 改造进度 |
| --- | --- | --- | --- | --- |
| 01‑pdf‑split‑tool.html | vue + pdf‑lib | ✅ | CDN script 已注释，静态读取本地 lib | ✅完成；无需代码改动；复核不要解开注释的 CDN 代码 |
| 02‑pdf‑merge‑tool.html | vue + pdf‑lib | ✅ | CDN script 已注释，静态读取本地 lib | ✅完成；无需代码改动；复核不要解开注释的 CDN 代码 |
| 03‑invoice‑red‑letter‑sorter.html | JSZip | ✅ | CDN script 已注释，静态读取本地 lib | ✅完成；移除动态加载与 CDN 兜底；加载失败提示本地 lib 文件缺失 |
| 04‑pdf‑contract‑ledger‑gen.html | **xlsx + JSZip（新增）** | ✅ xlsx；✅ jszip | CDN script 已注释，静态读取本地 lib | ✅完成；移除动态加载与 CDN 兜底；jszip 缺失降级无样式导出；加载失败提示本地 lib 文件缺失 |
| 05‑pdf‑invoice‑stat‑tool.html | pdf.js + JSZip + xlsx | ✅全部就位（cmaps 保守精简，仅保留 4 个简体中文横向 bcmap） | JS、Worker 已改为静态读取本地 lib；**cmap 字符映射仍使用外网地址（第二期待处理）** | ✅第一期已完成：JS 库静态引入，移除全部 JS 相关 CDN 兜底⏳第二期待改造：新增`cMapUrl: './lib/cmaps/', cMapPacked: true`配置⚠️cmaps bcmap 版本必须与 pdf.js 版本严格对齐 3.11.174 |
| 06‑red‑letter‑invoice‑sort‑rename.html | JSZip + pdf.js（主 + worker+cmaps） | ✅全部就位（cmaps 保守精简，仅保留 4 个简体中文横向 bcmap） | JS、Worker 已改为静态读取本地 lib；**`PDF_CMAP_BASE`仍配置为外网 https 地址（第二期待处理）** | ✅第一期已完成：JS 库静态引入，移除全部 JS 相关 CDN 兜底⏳第二期待改造：修改`PDF_CMAP_BASE`指向本地`./lib/cmaps/`⚠️cmaps bcmap 版本必须与 pdf.js 版本严格对齐 3.11.174 |



> 
> 备注：
> 
> - `01/02 pdf分割合并`只依赖`vue + pdf‑lib`，不依赖 pdf.js、jszip、xlsx。
> - `03‑invoice‑red‑letter‑sorter.html`（纯红冲分拣）只依赖`jszip.min.js`，**不依赖 pdf.js、xlsx、vue**。
> - `04‑pdf‑contract‑ledger‑gen.html`依赖`xlsx.full.min.js + jszip.min.js`，不依赖 Vue；jszip 缺失会丢失 Excel 版式。
> - cmaps 维护约束：所有 bcmap 必须和 pdf.js 版本严格一致；升级 pdf.js 版本，cmaps 内 4 个 bcmap 要同步从上面溯源地址下载替换。
> - 第一期验证标准：断网环境 JS 库正常加载；网络面板仅残留 cmap (bcmap) 外网请求，无 JS/Worker 类外网请求。
> - 内网离线部署：本集合覆盖国内绝大多数简体中文财审 PDF；遇到竖排、繁体 PDF 文字提取乱码，提示用户打印另存普通文字版 PDF 再导入。