# 永劫无间 · 个人战绩主页

> ⚠️ **非官方项目。** 与网易 / 24 Entertainment 无关，不含任何官方素材，不提供任何游戏数据接口。站内数据全部来自玩家本人手动录入。

一个**单页滚动**的个人战绩展示站：把你的段位、常用英雄、武器与魂玉搭配、征神进度、招募入口，做成一个能直接发给队友看的页面。

![首屏](public/hero-poster.webp)

---

## 这东西解决什么问题

游戏里想知道「这人什么水平」，只能看个段位。
想招人组队，只能截几张图发群里，图还被压缩得看不清数字。

这个页面把散落在各个界面的信息收在一处，按 **Hero → 玩家档案 → 天选之人 → 征神之路 → 无间镖客 → 收尾招募** 六段往下滚，一条线读完一个人。

设计上只坚持两件事：

1. **数据与视图彻底分离**——全站数字只存在 `src/data/stats.js` 一个文件里，换人换号只改数据，不动组件。
2. **动效服务于信息**——翻卡是"再看一种数据"，运镜是"带你去下一段"，没有纯装饰的动画。

---

## 页面结构

| 段落 | 内容 |
| --- | --- |
| Hero | 水墨加载屏 → 立绘 + 标题 + 「查看主页」磁性按钮 |
| 玩家档案 | ID / 服务器 / 入坑时间 / 总时长 / 段位纹章 / 常用英雄 / 武器 / 社交 |
| 天选之人 | 单排 / 双排 / 三排 Tab 切换，14 张数据卡（场次、天选率、KD、场均伤害……） |
| 征神之路 | 征神等级、十殿门历史最高层级（纵向可滚列表）、英雄印与 build |
| 无间镖客 | 分境数据 + 三境合计、藏品墙 |
| 收尾招募 | 一句招募文案 + 复制游戏 ID |

---

## 技术栈

| 项 | 版本 | 用途 |
| --- | --- | --- |
| React | 18.3 | 组件层 |
| Vite | 6.0 | 开发与构建 |
| GSAP + ScrollTrigger | 3.15 | 滚动编排、时间轴、补间 |
| Lenis | 1.3 | 平滑滚动 |
| motion | 13.2 | 磁性按钮等指针跟随（渲染外更新，不触发 React 重渲染） |

**没有 UI 框架，没有动画库之外的运行时依赖，没有引入组件库。**
AnimatedList、MagicBento 这类效果是**内联源码 + 改写配色**接入的，零新增依赖。

---

## 快速开始

```bash
npm install
npm run dev        # 开发服务器 → http://127.0.0.1:5173

npm run check:data # 校验 stats.js 结构（字段缺失 / 类型错误会报出来）
npm run build      # 产出 dist/
npm run preview    # 预览产物 → http://127.0.0.1:4173
```

`serve-main.mjs` 是给「只想看构建产物」准备的静态服务器，固定 **5175** 端口：

```bash
npm run build
node serve-main.mjs   # → http://127.0.0.1:5175/
```

> 改完源码必须 `npm run build` 才会反映到 5175，它伺服的是 `dist`。

---

## 数据驱动：只改一个文件

`src/data/stats.js` 是唯一的档案库，353 行，结构是平铺的对象和数组，不是数据库也不经过任何图表库。

```js
export const player = {
  id: "你的游戏ID",
  slogan: "我身无拘，武道无穷",
  playHours: 1700,
  joinDate: "2023-12-01",
  rank: "无相龙王",
  server: "steam国服",
  avatar: null,                          // null = 用占位
  heroPortrait: "/profile-rank-crest.png",
  favHeroes: [
    { name: "哈迪", color: ["#5b7c99", "#0f141c"], avatar: "/hero-avatar-hadi.png" },
  ],
};
```

天选战绩 14 张卡的字段与顺序是固定的：

```
场次 / 天选次数 / 天选率 / 前五数 / 击败 / 场均伤害 / 最高击杀 / KD
/ 最长生存 / 场均生存 / 最长移动 / 场均移动 / 场均救援 / 场均治疗
```

时间一律存**秒**，`format: "time"` 的卡片自动渲染成 `mm:ss`；值为 `null` 的卡片显示「—」而不是 0——**宁可缺，不造假**。

一套「主题色」贯穿到底：数据里给 `themeColor`，组件在卡片根节点写 `--hero-theme`，边框、内层皮肤框、进度条末端、标签字色全部读同一个变量。**改一处，四个地方同时变**，不存在第二份写死的颜色。

---

## 工程上踩过的坑（都是量出来的）

写下来是因为这些坑在文档里搜不到，但会实实在在咬人。

### 1. 加载屏退场时 hero 黑屏闪一下

摘掉 `overflow:hidden` 解锁滚动 → 滚动条出现 → 视口窄 10px → canvas 触发 resize → **改 `canvas.width` 会清空绘制缓冲**，而不透明上下文里的空缓冲就是纯黑。

修法是两件事一起做：`html { scrollbar-gutter: stable }` 让滚动条槽位常驻（**解锁不再改变视口宽度**），以及 `resize()` 在改尺寸后**同一任务内用现有纹理补画一帧**。
修复前 6 轮冷启动复现 5 次，修复后 0 次。

### 2. 弹窗里的长图滚不动

全站 Lenis 开着 `smoothWheel`，它会把滚轮事件 `preventDefault` 掉，内层容器永远收不到。
解法不是关掉 Lenis，而是给滚动容器加 `data-lenis-prevent`——Lenis 见到它就提前 `return`，放行原生滚动。

### 3. 铺满卡片的透明按钮点不动

卡片是 `preserve-3d` 场景，**命中测试按深度排序**，卡内 `translateZ(44px)` 的内容永远排在 `z=0` 的浮层之前。
`elementsFromPoint` 说按钮在最上层，但真实点击的 target 是卡片本体。
最后把 `onClick` 挂到卡片上，按钮只留键盘可达。

### 4. 高光扫过会飞出卡片边界

裁剪层加了 `translateZ(60px)`，而卡片处在 `perspective:1000px` 的 3D 场景里，**z > 0 的子层被透视放大 6.4%**——裁剪框实际是 690×243，卡片只有 651×230，高光就顺着这个「更大的框」露出来了。
改法是把裁剪层改成共面 `transform: none`。**不能**改用卡片自身 `overflow:hidden`，那会把 `preserve-3d` 压平，卡内景深分层直接消失。

### 5. 卡片 3D 变换与 GSAP 抢同一个 transform

铁律：**一个元素只能有一个 transform 源**。
翻面旋转落在内层 `.card-3d` 上，指针倾斜的 `quickTo` 归卡片本身，两者互不覆盖。

---

## 目录结构

```
index.html                 页面骨架；水墨加载屏内联在此（CSS + 原生 JS）
src/
  App.jsx                  段落编排
  main.jsx                 入口
  index.css                全站样式与设计变量
  data/stats.js            ★ 唯一数据源
  components/              22 个组件
    Hero.jsx  Profile.jsx  TianxuanSection.jsx
    ZhengshenSection.jsx  WujianSection.jsx  ContactSection.jsx
    HeroCard.jsx  WeaponCard.jsx  StatCard.jsx  RankBadge.jsx  TabGroup.jsx
    MagneticButton.jsx  BuildDetailModal.jsx  Dock.jsx  Reveal.jsx
    AnimatedList/  MagicBento/  CountUp/  DepthCarousel/  LoadoutCarousel/
  lib/
    choreo.js              段落入场编排
    fx.js                  卡片倾斜、品质光晕、呼吸描边
    fluid.js               Hero 水波媒体层（rVFC 上传纹理）
    join.js                段落接缝、Tab 指示块
    animations.js  sectionBg.js  segments.js
public/                    立绘、纹章、英雄头像、武器图、皮肤图、视频
scripts/                   构建清理、数据校验
docs/项目交接文档.md        完整开发记录（每一处改动的实测数据都在这）
```

---

## 已知限制

- 仅适配现代桌面浏览器，移动端做了断点但没有为触屏重做交互。
- Hero 立绘位 `artPortrait` 仍为空，用纹章 + 视频垫着。
- 无间镖客的**分境**数据缺来源，卡片显示「—」，只有三境合计是完整口径。
- 加载屏必须留在 `index.html` 内联，搬进 React 会自己闪白一下——这是刻意保留的结构，不是没整理。

---

## 免责声明

- 本站为**个人非商业**项目，与游戏官方无任何关联。
- 不含官方美术素材、字体或数据接口；图片由玩家本人提供或自制。
- 《永劫无间》《Naraka: Bladepoint》及相关商标归其权利人所有。

## License

代码 MIT。站内图片与视频请勿转载。
