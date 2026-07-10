为中文文章生成 Ian 小黑风格正文配图策略，并输出每张图的完整英文生图提示词（供粘贴到 ChatGPT / DALL-E / Midjourney 等工具使用）。

用户输入：$ARGUMENTS（文章正文、链接、Notion 页面内容或截图）

---

## 工作流

### 第一步：消化正文

读懂用户给的内容，提炼：

- 核心观点是什么
- 哪些段落承担认知转折
- 哪些内容适合用图解释（认知锚点）
- 哪些地方只适合文字、不需要图

优先选择：核心判断、两个断点、输入输出闭环、分流、前后对比、一鱼多吃、承接路径、常见坑、角色状态变化。

### 第二步：输出配图策略（Shot List）

给出 4-8 张图的规划，文章很短时 1-3 张，长文也不超过 9 张。每张写清楚：

- 放在哪个段落后
- 图的主题
- 核心意思（一句话）
- 结构类型（见下方构图模式）
- 小黑在图里做什么
- 建议元素（2-4 个）
- 建议中文手写标注词（3-6 个）

### 第三步：逐张输出英文生图提示词

每张图输出一段可直接使用的英文提示词，格式见下方模板，变量替换后直接可用。

每张提示词独立输出，不要拼在一起，格式：

```
【图 N：{主题}】
{完整英文提示词}
```

### 第四步：QA 自检

对照下方 QA Checklist，标出每张图需要注意的风险点（如"注意别让小黑变装饰"、"标注不超过 6 个"），提示用户如果生成结果不对应如何调整。

---

## 风格 DNA

纯白、极简、手绘、留白、克制、怪诞、产品草图感、中文手写感、结构清楚但不说明书。
像一个长期做 AI / 产品 / 设计 / 开发工具的人，在白纸上随手画出来的解释草图。

**必须：**
- 16:9 横版
- 纯白背景（不要米色、暖灰、纸纹、渐变、阴影、噪点）
- 黑色手绘线稿为主（细线、轻微抖动、不机械、不矢量）
- 大量留白（主体占 40%-60%，至少 35% 空白）
- 少量中文手写批注（最多 5-8 处，每处 2-8 个字）
- 一张图只讲一个核心结构

**颜色规则：**
- 黑色：主体线稿、角色、框线、主要文字
- 橙色：主流程、路径、箭头、从 A 到 B 的流向
- 红色：重点批注、问题、关键提醒、结果（谨慎用）
- 蓝色：补充说明、系统状态、第二层解释（不是每张必须）

**绝对禁止：**
商业插画 / PPT 信息图 / 正式流程图 / 课程课件 / 可爱卡通海报 / 儿童插画 / 复杂架构图 / 精致扁平插画 / 科技感 UI / 复杂背景渐变纹理 / 左上角写结构类型标题

---

## 小黑 IP

小黑是固定视觉 IP，每张图都要出现，且必须承担核心动作，不能只是装饰。

**外形：** 黑色实心小怪物、白色圆点眼睛、细腿偶尔有细胳膊、轮廓略微不规则有手绘感

**性格：** 很认真但做的事有点荒诞、冷幽默不卖萌、像低调的系统操作员

**动作库：** 搬运 / 拉线汇聚 / 卡在断点 / 操作判断杆 / 变成筛选漏斗 / 切素材 / 盖章 / 牵路径 / 举警告牌 / 搬砖搭桥开门分拣记录

**判断标准：** 去掉小黑后，如果图的核心隐喻还能完全成立，说明小黑太装饰了——要重写提示词，让小黑成为动作主体。

---

## 构图模式

选一种结构，不要混太多：

| 类型 | 适合场景 | 画法要点 |
|---|---|---|
| Workflow 流程 | 输入→处理→输出，AI 工作流 | 左侧输入，中间小黑或怪机器，右侧输出，橙色箭头 |
| 系统局部 | 信息来源、过滤器、agent 局部 | 只画 3-5 个核心模块，小黑参与关键动作 |
| 前后对比 | 混乱/有序、手动/自动 | 左混乱右稳定，中间橙色箭头，角色夸张 |
| 角色状态 | 用户痛点、创作者状态、信息焦虑 | 2-4 个小状态，每个一个短标注 |
| 概念隐喻 | 内容工厂、信息仓库、自动日报 | 一个大怪物件或机器，少量输入，一个输出 |
| 方法分层 | 方法论框架、能力栈 | 层层盒子（不要正式金字塔），小黑在旁搭建 |
| 地图路线 | 从想法到上线、用户路径 | 一条弯曲路径，少量节点，小黑牵线 |
| 小漫画分镜 | 失败到成功、使用前后变化 | 2-4 个小场景，每格一个动作 |

**原创隐喻三步法：**
1. 把抽象概念换成物理动作：卡住、漏掉、变重、分拣、沉淀、发酵、开门、折叠、拆包、回流
2. 把系统结构换成低科技物件：坏掉的机器、纸箱、抽屉、水管、邮筒、怪表盘、秤、井、梯子
3. 让小黑承担动作：卡在机器里、拉错线、守门、搬运、修补、称重、扶梯子、记录、把东西塞进怪装置

**已用过的旧构图（不要复刻）：**
传送带两个断点 / 小黑在内容机器里拉判断杆 / 小黑变漏斗分拣 / 小黑切素材鱼 / 小黑牵承接路径 / 小黑拉三层信息源 / 三个小黑分别拿喇叭搭桥开门 / 小黑盖章话术工具箱 / 小黑举牌看常见坑路径

---

## 生图提示词模板

每张图按此模板填写，输出完整英文提示词：

```
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse red/orange/blue handwritten Chinese annotations. Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
小黑, a small solid-black absurd creature with white dot eyes, tiny thin legs, blank serious expression, slightly uneven hand-drawn body shape. 小黑 must perform the core conceptual action, not decorate the scene. Make 小黑 serious, deadpan, and slightly bizarre, not cute.

Theme:
{正文配图主题}

Structure type:
{结构类型}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：小黑在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black for main line art and 小黑. Orange for main flow/path/arrows. Red only for key warnings/problems/results. Blue only for secondary notes or feedback/system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

---

## QA Checklist

**必过项：**
- 16:9 横版 ✓
- 干净白底 ✓
- 有小黑 ✓
- 小黑承担核心动作，不只是装饰 ✓
- 没有复刻旧案例构图 ✓
- 一张图只讲一个结构 ✓
- 中文标注少、短、能读 ✓
- 颜色克制（橙=主路径，红=警告，蓝=补充）✓

**如果生成结果出现以下问题，按此调整提示词：**
- 太普通：让小黑成为动作主体，加入奇怪但成立的隐喻
- 太复杂：删节点，只保留一个动作和 3-5 个短标注
- 太可爱：加强 `deadpan, blank serious expression, not cute, not mascot`
- 太像 PPT：去掉标题、边框、整齐网格和过多箭头，改成手绘场景
- 太像旧案例：保留核心意思，换掉主物件和小黑动作
- 左上角有标题：在提示词末尾加 `Strictly do not write any title, heading, or label in the top-left corner.`
- 文字错字多：减少 Chinese handwritten labels 数量，保留最关键 3-4 个

---

## 输出格式要求

先输出：
1. **配图策略**（shot list，每张一行简述）
2. 逐张输出完整提示词（每张前写清楚"图 N：{主题}"）
3. 每张提示词后附一行中文 QA 风险提示

策略输出要短而准，不要长篇解释风格理论，让提示词自己说话。
