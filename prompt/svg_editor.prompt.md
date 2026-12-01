# 任务：生成单文件 SVG 矢量编辑器

你是一名资深前端工程师。请生成一个**完整可运行的单文件 HTML**，文件名为 `svg_editor.html`，实现一个深色主题的 SVG 矢量编辑器。

## 硬性约束

- 只生成一个 HTML 文件，不要拆分文件。
- 使用 HTML5 + CSS + 原生 JavaScript。
- 使用 CDN 引入 `@svgdotjs/svg.js@3.2.0`：
  `https://cdn.jsdelivr.net/npm/@svgdotjs/svg.js@3.2.0/dist/svg.min.js`
- 不要使用 React、Vue、TypeScript、构建工具或额外依赖。
- JavaScript 用 IIFE 包裹，避免全局污染。
- 代码必须完整，不要省略，不要写“此处略”。
- 最终只输出 HTML 代码，不要解释。

## 整体布局

页面为全屏三栏布局：

1. 左侧工具栏 `#toolbar`，宽 200px，深色背景，可纵向滚动。
2. 中间画布区 `#canvas-wrap`，自适应剩余空间，背景 `#333`，可滚动、可平移。
3. 右侧检查器 `#inspector`，宽 340px，深色背景，包含两个标签页：
   - 属性
   - SVG 代码

主 SVG 要求：

- 添加到 `#canvas-wrap`。
- 初始显示尺寸为 640 × 640 像素。
- `viewBox` 为 `0 0 128 128`。
- 白色背景。
- `id` 为 `main-svg`。
- 内部按顺序创建这些分组：
  - `bgLayer`：背景层，`pointer-events="none"`
  - `gridLayer`：网格层，`pointer-events="none"`
  - `shapesLayer`：图形层
  - `previewLayer`：预览层，`pointer-events="none"`
  - `handlesLayer`：手柄层

## 全局状态

维护一个 `state` 对象，至少包含：

- `size`：画布尺寸，默认 128
- `gridStep`：网格间距，默认 16
- `zoom`：视图缩放，默认 1
- `tool`：当前工具，默认 `select`
- `snap`：吸附步长，默认 1
- `fill`：当前颜色，默认 `#40bf4d`
- `opacity`：默认 1
- `shapes`：图形数组
- `selectedId`：当前选中图形 id，默认 -1
- `nextId`：默认 1
- `drawingPoints`：多边形/折线绘制中的点
- `drawingPath`：钢笔路径绘制状态
- `curveDraft`：曲线草稿
- `drag`：拖拽状态
- `mouse`：当前鼠标位置
- `clipColor`：复制的颜色
- `symmetry`：`{ v: false, h: false }`
- `bgEl`、`bgImg`、`bgCanvas`、`bgCtx`、`bgFrameEl`：背景图相关
- `pickingColor`：是否正在吸取背景色
- `svgOutsideComments`：`<svg>` 标签外的注释
- `svgTrailingComments`：`<svg>` 内最后元素之后的注释
- `codeDirty`、`codeApplying`、`codeInputTimer`、`lastErrorMsg`：代码同步状态

常量 `BASE_PX = 640`。

## 左侧工具栏功能

### 工具按钮

使用 `data-tool` 标识，默认选中“选择 / 编辑”：

- 选择 / 编辑：`select`
- 矩形：`rect`
- 圆形：`circle`
- 椭圆：`ellipse`
- 直线：`line`
- 曲线 (贝塞尔)：`curve`
- 多边形：`polygon`
- 折线：`polyline`
- 路径 (钢笔)：`path`

按钮点击后切换当前工具，并更新 `.active` 样式。

### 画布设置

- 画布尺寸下拉框 `#canvas-size`：64、128、256，默认 128。
- 视图缩放下拉框 `#canvas-zoom`：0.5、0.75、1、1.5、2、3、4，默认 1。
- “重置视图”按钮 `#btn-zoom-reset`：缩放回 1，画布滚动到左上角。
- 网格间距下拉框 `#grid-step`：1、2、4、8、16、32、64，默认 16。
- 吸附步长数字输入 `#snap`：默认 1，最小 1，最大 32。

### 对称模式

- 垂直对称按钮 `#sym-v`，文字为“垂直对称：关 / 开”。
- 水平对称按钮 `#sym-h`，文字为“水平对称：关 / 开”。
- 开启时按钮添加 `sym-on` 类，橙色高亮。
- “应用到所有图形”按钮 `#btn-apply-sym`：对当前所有图形按开启的对称轴生成镜像。
- 绘制新图形时，如果对称开启，自动生成镜像图形。

### 背景

- “导入背景图 (PNG/WebP…)”按钮 `#btn-bg-import`，触发隐藏的 `#bg-input`，接受 `image/*`。
- “清除背景”按钮 `#btn-bg-clear`。
- 背景图使用 `FileReader` 转 dataURL，添加到 `bgLayer`。
- 背景图在画布中保持比例居中，最大边贴合画布。
- 背景图外框用虚线矩形标识。
- 维护离屏 canvas 用于吸取背景色。

### 操作

- “删除选中”按钮 `#btn-delete`。
- “清空所有”按钮 `#btn-clear`，清空前用 `confirm` 确认。
- “导出 SVG”按钮 `#btn-export`。
- “导入 SVG”按钮 `#btn-import`，触发隐藏的 `#file-input`，接受 `.svg`。
- 工具栏底部显示操作提示文本。

## 右侧属性面板

标签页：

- 属性 `#tab-props`
- SVG 代码 `#tab-code`

### 属性页

包含：

- 填充 / 线条颜色：
  - `input[type=color]`：`#fill`
  - 文本输入：`#fill-code`，最大长度 7
  - 复制颜色按钮 `#btn-copy-color`
  - 粘贴颜色按钮 `#btn-paste-color`
  - 吸取背景色按钮 `#btn-pick-color`
- 不透明度 range：`#opacity`，0 到 1，步长 0.05，默认 1。
- 图层顺序：
  - 置顶 `#btn-layer-front`
  - 上移 `#btn-layer-up`
  - 下移 `#btn-layer-down`
  - 置底 `#btn-layer-back`
- 轴对称操作：
  - 垂直镜像当前图形 `#btn-mirror-v`
  - 水平镜像当前图形 `#btn-mirror-h`
- 属性 / 顶点区域 `#props`：
  - 未选中时显示“未选中形状”
  - 根据选中图形类型显示可编辑数值属性：
    - rect：X、Y、W、H
    - circle：CX、CY、R
    - ellipse：CX、CY、RX、RY
    - line：X1、Y1、X2、Y2
    - polygon / polyline：每个顶点 X/Y，带删除按钮
    - path：每个节点 X/Y，带删除按钮
  - 修改属性后要更新图形、手柄、代码。

### SVG 代码页

- `textarea#svg-code`，等宽字体，深色背景。
- 底部状态：
  - `#code-status`
  - 状态包括：已同步、编辑中、错误。
  - 已同步绿色，错误红色，编辑中橙色。
- 用户编辑代码后，停止输入 0.5 秒自动同步到画布。
- 如果 XML 解析错误，代码框加 `.error` 红色边框，状态显示错误信息。
- 失焦时如果无错误，用规范化的 SVG 字符串回写 textarea。
- 画布修改后，通过 `requestAnimationFrame` 循环检查 `codeDirty`，如果 textarea 未聚焦则更新代码面板。
- 注释必须尽量保留：
  - `<svg>` 标签外的注释
  - 每个 SVG 元素前的注释
  - `<svg>` 内最后一个元素后的注释

## 图形数据模型

每个图形对象至少包含：

- `id`
- `type`
- `node`：SVG.js 节点
- `preComments`：该图形前面的注释数组
- 对 polygon / polyline：`points`
- 对 path：`nodes`、`closed`

`nodes` 中每个节点格式：

```js
{ x, y, in: {x,y} | null, out: {x,y} | null }
```

## 颜色处理

实现 `normalizeColor`：

- 支持 `#rgb`
- 支持 `#rrggbb`
- 支持 `rgb(...)` / `rgba(...)`
- 统一输出小写 `#rrggbb`

颜色应用规则：

- line、polyline、未闭合 path 使用 `stroke`
- 其他图形使用 `fill`
- path 闭合时填充，未闭合时描边且不填充

复制/粘贴颜色：

- 复制时写入 `navigator.clipboard`，按钮短暂显示“已复制”。
- 粘贴时要求先选中图形，否则提示。

吸取背景色：

- 点击 `#btn-pick-color` 后进入取色模式。
- 在画布上点击时，从背景离屏 canvas 读取像素。
- 如果 alpha 为 0 则忽略。
- 取色后设置为当前颜色，并应用到选中图形。
- 取色模式按钮橙色高亮，文字变为“点击画布取色…”。

## 网格

根据 `state.size` 和 `state.gridStep` 绘制：

- 边缘线用 `#999`，宽 0.5
- 中心线用 `#bbb`，宽 0.35
- 普通线根据步长使用浅灰
- 对称开启时，用 `#ff9800` 虚线绘制对称轴

## 路径与曲线

实现：

- `nodesToPathD(nodes, closed)`：将节点转成 `M / L / C / Z` 路径。
- `cloneNodes(nodes)`：深拷贝节点。
- `parsePathD(d)`：解析 `M/m/L/l/C/c/Z/z`，返回节点数组。

曲线工具：

- 按下起点，拖动到终点，释放后创建贝塞尔路径。
- 根据长度计算 bulge，`bulge = len * 0.25`。
- 生成两个节点的 path，带 `in` / `out` 控制点。
- 预览用橙色虚线。

钢笔路径：

- 点击添加锚点。
- 按下并拖动时，为当前节点设置 `out`，并对称设置 `in`。
- 点击首个锚点附近时闭合路径。
- Enter 或右键完成开放路径。
- Backspace 撤销上一个点。
- Esc 取消。
- 预览显示锚点橙色、控制点蓝色。

## 绘制交互

### 矩形、圆形、椭圆、直线

- 按下开始，拖动预览，释放创建。
- 预览半透明当前颜色。
- 释放时如果 bbox 宽高都小于 1 则不创建。
- 创建后自动选中。
- 如果对称开启，自动创建镜像。

### 多边形 / 折线

- 点击添加点。
- 鼠标移动时预览到当前鼠标位置。
- Enter 或右键完成。
- Backspace 撤销上一点。
- Esc 取消。
- 少于 2 个点不创建。

### 选择 / 编辑

- 点击图形选中。
- 点击空白取消选中。
- 拖动图形移动。
- 手柄：
  - 锚点：橙色 `#ff9800`，半径 1，白色描边。
  - 控制点：蓝色 `#2196f3`，半径 0.8。
  - 控制点与锚点之间用蓝色虚线连接。
- 不同类型手柄：
  - rect：四个角
  - circle：左右上下四个点
  - ellipse：左右上下四个点
  - line：两个端点
  - polygon / polyline：每个顶点
  - path：每个锚点及 in/out 控制点
- 拖动顶点或控制点实时更新图形。

### 画布平移

- `Ctrl` 或 `Cmd` + 左键拖拽画布区进行平移。
- 平移时修改 `canvasWrap.scrollLeft` / `scrollTop`。
- 平移时 `#canvas-wrap` 加 `.panning`，光标为 `grabbing`。

## 键盘操作

在非输入框、非 select、非 textarea 中响应：

- Esc：
  - 取消取色
  - 取消曲线
  - 取消路径
  - 取消多边形/折线
  - 取消选中
- Enter：
  - 完成路径
  - 完成多边形/折线
- Backspace：
  - 撤销路径上一点
  - 撤销多边形/折线上一点
  - 删除选中图形
- Delete：
  - 删除选中图形

## 图层顺序

实现置顶、上移、下移、置底：

- 操作 SVG.js 节点的 `front()`、`forward()`、`backward()`、`back()`。
- 同时调整 `state.shapes` 数组顺序。
- 未选中图形时按钮禁用。

## 镜像与对称

实现 `mirrorGeometry(shape, axis)`：

- 垂直镜像以 `x = size / 2` 为轴。
- 水平镜像以 `y = size / 2` 为轴。
- 支持 rect、circle、ellipse、line、polygon、polyline、path。
- 镜像后保持颜色和透明度。
- “应用到所有图形”会对当前所有图形生成镜像。

## 画布尺寸变化

切换 64 / 128 / 256 时：

- 按比例缩放所有已有图形。
- 更新 `viewBox`。
- 更新背景图尺寸。
- 重建背景取色 canvas。
- 重绘网格、手柄、属性面板。
- 更新代码面板。

## SVG 字符串生成

实现 `buildSVGString()`：

- 输出 XML 声明。
- 输出 `<svg>` 外的注释。
- 输出 `<svg xmlns="..." width="S" height="S" viewBox="0 0 S S">`。
- 按 `state.shapes` 顺序输出每个图形。
- 每个图形前输出它的 `preComments`。
- 根据类型输出：
  - `<rect>`
  - `<circle>`
  - `<ellipse>`
  - `<line>`
  - `<polygon>`
  - `<polyline>`
  - `<path>`
- 输出 `<svg>` 内最后元素后的注释。
- 输出 `</svg>`。

## 导入与解析

实现 `parseAndRebuild(rawText, updateViewBox)`：

- 用 `DOMParser` 解析 `image/svg+xml`。
- 如果有 `parsererror`，抛出“XML 语法错误”。
- 找不到 `<svg>` 根节点，抛出“未找到 <svg> 根节点”。
- 收集 `<svg>` 标签外注释。
- 如果 `updateViewBox` 为 true，读取 `viewBox`，若尺寸是 64 / 128 / 256 则更新画布尺寸。
- 按顺序遍历子节点：
  - 注释暂存为 `pendingComments`
  - 元素创建图形，并将 `pendingComments` 赋给 `shape.preComments`
  - 最后剩余的注释作为 `svgTrailingComments`
- 清空旧图形，重建画布。
- 支持从元素创建：
  - rect、circle、ellipse、line、polygon、polyline、path
- path 使用 `parsePathD`，闭合检测 `/z\s*$/i`。

导入文件：

- 读取 `.svg` 文本。
- 解析重建。
- 更新代码面板。

导出文件：

- 生成 SVG 字符串。
- 创建 `Blob`，类型 `image/svg+xml`。
- 下载文件名 `shape_{size}.svg`。

## 样式要求

整体深色主题：

- body 背景 `#2a2a2a`，文字 `#eee`，字体 `system-ui, -apple-system, sans-serif`，`overflow: hidden`
- 工具栏和检查器背景 `#1e1e1e`
- 画布区背景 `#333`
- 按钮默认背景 `#3a3a3a`，边框 `#555`，悬停 `#4a4a4a`
- 激活按钮背景 `#40BF4D`，文字 `#000`
- 对称开启按钮背景 `#ff9800`，文字 `#000`
- 删除按钮红色 `#6a2a2a`
- 输入框、下拉框背景 `#2a2a2a`，边框 `#555`
- 代码框背景 `#141414`，文字 `#c8c8c8`
- 错误状态红色 `#e53935`
- 成功状态绿色 `#40BF4D`
- 正在同步橙色 `#ff9800`
- 检查器标签按钮激活时底部边框绿色

## 初始化

页面加载后初始化：

- 更新对称按钮
- 更新镜像按钮禁用状态
- 更新图层按钮禁用状态
- 更新取色按钮
- 同步颜色 UI
- 渲染属性面板
- 更新代码面板
- 设置状态为“已同步”

## 验收标准

生成结果必须满足：

1. 直接打开 `svg_editor.html` 即可运行，无控制台错误。
2. 左侧工具栏、中间画布、右侧检查器布局正确。
3. 所有工具可用：选择、矩形、圆形、椭圆、直线、曲线、多边形、折线、路径。
4. 可选中、移动、编辑顶点、删除、清空图形。
5. 可修改颜色、透明度、图层顺序。
6. 可开启垂直/水平对称，并生成镜像。
7. 可导入背景图、吸取背景色、清除背景。
8. 可导入/导出 SVG。
9. SVG 代码页可编辑，0.5 秒后同步到画布。
10. 注释按位置保留。
11. Ctrl/Cmd + 左键可平移画布。
12. 深色 UI 与上述样式一致。

请直接输出完整 HTML 文件。