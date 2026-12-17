# William 的小屋 · William's Room

> 一间能走进去的 3D 小屋：教育、实习、作品和爱好，都摆在屋里。

3D 个人主页。进来是一个小人，屋里的书架、车模、外卖箱、老电视都能点，小人会替你走过去，到了就打开那一页。每段经历里还塞了几个能上手的小东西，不只是滚动阅读。纯网页实现（React + three.js），由 GitHub Pages 发布，不需要安装。

**▶ [在线访问：https://william-wzp.github.io/](https://william-wzp.github.io/)**（推荐 Chrome / Edge 桌面浏览器，手机也能打开）

[![在线访问](https://img.shields.io/badge/在线访问-william--wzp.github.io-E9A23B?style=flat-square)](https://william-wzp.github.io/)
[![Vibe Coding 作品](https://img.shields.io/badge/Vibe_Coding_作品-3_个-D9641E?style=flat-square)](#老电视三盘卡带)
[![技术栈](https://img.shields.io/badge/技术栈-React--three.js-5B7A4A?style=flat-square)](#技术实现)

| | |
|:--:|:--:|
| ![白天的屋子](docs/screenshots/02_room.jpg) | ![关灯以后](docs/screenshots/08_night.jpg) |
| ![腾讯 · 元宝实习页](docs/screenshots/04_tencent.jpg) | ![滴滴 · 选门策略](docs/screenshots/05_didi.jpg) |
| ![老电视 · 三盘卡带](docs/screenshots/06_tv.jpg) | ![冰箱里爱吃的](docs/screenshots/07_fridge.jpg) |

## 屋里有什么

| 分组 | 物件 | 点开是什么 |
|---|---|---|
| 关于我 | 书架 | 教育背景：时间线、交换、一个数字 |
| 关于我 | 软木板 | 我是谁：现在在做什么、工作版足迹、关键词 |
| 关于我 | 门 | 集齐 9 枚火漆印章后开，里面是一封信和联系方式 |
| 实习 | 元宝公仔 | 腾讯 · 元宝：评测体系、机评怎么校准、唱歌缺口、前台与后台、模型选型 |
| 实习 | 车顶灯 | 滴滴 · 地图策略：步骑行「小区选门」、评测方法、行业研究 |
| 实习 | 小米 SU7 车模 | 小米汽车：试验验证平台、样车的一生 |
| 实习 | 奥迪 A8 车模 | 奥迪中国：创新漏斗、四个 demo |
| 实习 | Keeta 外卖箱 | 美团 Keeta：判责链路、抽 case 归因、骑手取消专项 |
| 爱好 | 明信片墙 | 20 个国家 |
| 爱好 | 运动角 | 跑、跳、投；篮球点一下就投 |
| 作品 | 老电视 | 三盘卡带：三个 Vibe Coding 作品，都能直接试玩 |
| 作品 | 木箱 | 贴着封条，2027 春节启封 |
| 彩蛋 | 冰箱、窗、唱片机、沙发、地毯、抽屉、挂钟 | 爱吃的、你那边的天气、一首合成的小曲、几句闲话 |

## 怎么逛

1. 点封面进屋。
2. 点地上的任意位置，小人走过去；点屋里的东西，小人替你走过去，到了就打开那一页。
3. 不想等就点右上角「索引」，名字一点就跳过去。`Esc` 关掉当前页。
4. 9 枚火漆印章藏在屋里，集齐了门会开。
5. 右上角还能关灯、关声音。晚上 7 点以后、早上 6 点以前进屋，默认就是关着灯的。

## 不是一页静态简历

每段经历里都放了一两个能动手的小东西：

- **腾讯页**：当一回标注员，判 4 道最容易判混的对话；拖一拖裁判的松紧，看指标怎么跟着变；把六句话分给前台或后台。
- **滴滴页**：同一条路，三种选门逻辑，点切换看网约车怎么走。
- **美团页**：150 个 case 的归因环形图，点扇区看对应的解法。
- **运动角**：篮球点一下就投，进了有声音。
- **窗**：看访客那边的实时天气。浏览器定位 3 秒没结果，就回退到 IP 粗定位。
- **老电视**：三个作品各带一个小互动，见下面。

## 老电视：三盘卡带

三个作品都是工作之外用 Vibe Coding 做的。卡带页里放的是外链（整屏体验，所以不做嵌入），另外各配了一个规则照搬原项目源码的小互动。

| 作品 | 类型 | 在线 | 源码 | 卡带页里的小互动 |
|---|---|---|---|---|
| 水豚外卖 · Capybara Delivery | 3D 物理小游戏 | [试玩](https://william-wzp.github.io/capybara-delivery/) | [GitHub](https://github.com/William-wzp/capybara-delivery) | 货塔倒立摆：调箱数、货物属性、加速度，看它什么时候掉货 |
| 天工问剑 · Tiangong Wenjian | 3D 国风肉鸽 | [试玩](https://william-wzp.github.io/tiangong-wenjian/) | [GitHub](https://github.com/William-wzp/tiangong-wenjian) | 请剑：由 SHA-256 派生一把剑，能当场验算 |
| 慧报 InsightDesk | 保险 × AI 工作台 | [Demo](https://william-wzp.github.io/insightdesk/demo/InsightDesk.html) | [GitHub](https://github.com/William-wzp/insightdesk) | 逐句查引用：把一版评论改到校验器放行 |

## 技术实现

- **技术栈**：React 19、three.js（@react-three/fiber + drei）、zustand、Vite。`npm run build` 产出纯静态文件。
- **模型全部由代码生成**：SU7 和 A8 车模是侧面轮廓挤出，再加上认得出来的品牌件（水滴灯、黄色卡钳 / 六边形格栅、四环）；元宝和 Keeta 用图标贴图。没有外部 3D 模型。
- **等轴视角**：正交相机，打开内容页时镜头推近对应物件，关掉就退回全景。
- **内容和场景分离**：可交互的物件在 `src/content/objects.js` 里一条配置，对应一个内容面板。新增一个物件 = 加一条配置、摆一个模型、写一页。
- **任意静态托管都能放**：构建用了相对路径（`base: './'`）。印章进度存在 localStorage。
- **窗户的天气**：open-meteo 的实时数据，定位失败不会卡住页面。

## 怎么做出来的

这间屋子也是 Vibe Coding 做出来的：屋里摆什么、每一页讲什么、文案的口径是我定的，代码是在和 AI 的对话里一轮轮写出来的。花时间最多的不是建模，是把每段经历想清楚该怎么讲。

## 内容口径

页面里的数字用简历已经公开过的口径。公司内部经营数据不上，未发布产品的信息不上，内部系统截图一律重绘成示意图。

## 关于这个仓库

- 这里只放构建产物（`dist/`）、README 和截图，GitHub Pages 从 `main` 分支根目录发布，`.nojekyll` 关掉了 Jekyll。
- 源码在本地，暂未公开。
- 更新流程：改源码 → `npm run build` → 把 `dist/` 推上来，一分钟左右生效。

## 版权与授权

本仓库不设开源协议，内容仅用于展示。站内的照片、文字和 3D 模型版权归我所有，请勿未授权转载或二次使用。依赖库（three.js、React 等）沿用各自的开源协议。

## 联系

- 邮箱：wangzipeng2024@163.com
- LinkedIn：[linkedin.com/in/william-wang-3b67b3392](https://www.linkedin.com/in/william-wang-3b67b3392)
- 微信：见站内门后那封信
