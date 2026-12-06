# 地图图鉴

十张地图的逐一档案：玩法、按键、技术要点、素材出处。按上线日期排列。

通用操作约定：绝大多数地图支持**左键拖拽环绕 / 滚轮缩放 / 右键平移**，触屏支持单指旋转与双指缩放。下表只列各图特有的按键。

---

## 🎄 圣诞快乐 · Merry Christmas

- **上线**：2026-12-04　**slug**：`merry-christmas-miss-ranran`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/merry-christmas-miss-ranran/) · [腾讯云镜像](https://merry-christmas-godfather-d5gue4af7d05465c7.webapps.tcloudbase.com/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/merry-christmas-miss-ranran)

宇宙警备队行星观测站的圣诞夜。舷窗外是发光地球，舱内有挂满彩球的圣诞树、六个能拆的礼盒和一台一直放圣诞黑胶的唱机。

![圣诞舱内](https://karlmoriaty.github.io/3d-map-everywhere/media/merry-christmas-miss-ranran/cockpit.jpg)

**特有按键**

| 按键 | 功能 |
| :--- | :--- |
| `V` | 穿窗飞到舱外，360° 绕飞飞船与月球 |
| `G` | 全舱零重力悬浮 |
| `E` | 工程线框 + 点云透视模式 |
| `H` | 隐藏全部 HUD（录屏模式） |
| `C` | 蹲下 / 站起 |
| `F` | 锁定准星 FPS 自由漫游，`Esc` 退出 |
| `WASD` | 舱内漫游 / 深空飞行，`Shift` 加速 |

另有 9:16 与 16:9 两套导演演示，一键自动运镜。

**技术要点**：Three.js 0.180 + SparkJS 3D 高斯泼溅 + Web Audio 实时合成。1 号礼盒是真实 Gaussian Splatting 模型（`woobles.spz`），其余 5 个是优化后的 `.glb` 潮玩。Three.js 与全部依赖**已内嵌单文件**，无 CDN。

> ⚠️ 这张图曾因打包器把 `Reflector` 构造里的 `this.camera` 当成死代码删掉而启动失败，见[常见问题](FAQ)。

---

## 🏙 山城重庆 · Chongqing 8D Rain Box

- **上线**：2026-12-05　**slug**：`myhometown-chongqing`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/myhometown-chongqing/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/myhometown-chongqing)

1:150 博物馆级重庆山城立体剖面。地下是穿山地铁与 1969 年防空洞老火锅，地面是青石梯坎、吊脚楼与黄色出租车，空中是李子坝单轨穿楼与长江索道。

![山城重庆](https://karlmoriaty.github.io/3d-map-everywhere/media/myhometown-chongqing/cover.jpg)

**特有按键**

| 按键 | 功能 |
| :--- | :--- |
| `1` / `2` / `3` | 微缩全景 / 梯坎街景 / 地铁与地下剖面 |
| `4` | 三层垂直拆解，投影 8 张 CAD 标注卡 |
| `Space` | 单轨、索道、出租车、地铁同步交汇 |
| `M` | WebAudio 程序化山城原声开关 |

三档气候：巴山夜雨（默认）、江城晴午、山城初雪。气候切换时雨伞、落叶、积雪、泛光会联动变化。

**技术要点**：TypeScript + Three.js 0.172 + Vite 6 + `vite-plugin-singlefile`。全部几何、Canvas2D 纹理、GLSL 着色器、PMREM 环境贴图和音效均本地程序化生成，零网络请求。`dist-wall/index.html` 是离线单文件版。

---

## 🍥 一乐面馆 · Naruto Uzumaki House

- **上线**：2026-12-05　**slug**：`narutouzumaki-house`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/narutouzumaki-house/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/narutouzumaki-house)

摆在旧木推车台面上的体素微缩拉面摊。外卖摩托循环取餐、煮面篓起落、师傅抻面、竹竿吊臂挂灯笼，食客与流浪猫往来。

![一乐面馆](https://karlmoriaty.github.io/3d-map-everywhere/media/narutouzumaki-house/cover.jpg)

**特有操作**

- 点击推车台面前方的**三个实体旋钮**：调摊位运转速度 / 昼夜循环开关 / 蒸汽强度
- 四套天色 + 模拟夜雨（`Space`）
- 右上角 ⌖ 重置视角；鼠标拖拽环视，闲置时自动缓慢环绕

**技术要点**：Three.js r160 **内嵌**，`preview.html` 是最终单文件。全部模型、纹理、粒子由代码生成。自定义 ShaderMaterial 处理蒸汽、雨丝、涟漪、湿地面光带与暖帘摆动。

**验证亮点**：`audit-ramen.cjs` 用 OBB + SAT 分离轴，覆盖 480.3 秒全周期 1921 个采样点，逐一体检测 240 个运动网格与 433 个静态障碍——**穿模 0 次、运动体互撞 0 次、越界 0 次**（见 `collision-report.json`）。

> 注意：`preview.html` 是构建产物，真正的模板源是 `shell.html`；改标题要改后者。

---

## 🌸 樱花街角 · Kyoto Street

- **上线**：2026-12-05　**slug**：`kyoto-street`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/kyoto-street/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/kyoto-street)

日式乡村车站街角微缩沙盘：单线电车与站台、24 小时便利店（整面落地玻璃，店内货架 / 冷藏柜 / 商品全部可见）、自动贩卖机、自行车置场、电线杆与三株持续落樱的樱花树。画面内**不出现文字标注、水印或控件**。

![樱花街角](https://karlmoriaty.github.io/3d-map-everywhere/media/kyoto-street/cover.jpg)

**特有按键**

| 按键 | 功能 |
| :--- | :--- |
| `1`–`5` | 晴 / 曇 / 雨 / 夕 / 夜 五档天气 |
| `W` / `Shift+W` | 顺序 / 逆序循环天气 |
| `?style=toon` | 切三渲二 + 反壳描边 + 景深/Bloom |
| `?fps=0` | 关闭右上角帧率读数 |
| `?weather=rain` | 指定起始天气 |

**技术要点**：这是整个作品集里工程化最重的一张——Three.js r186 + Vite 7 + TypeScript。**102 个资产模块文件**，一物一文件，`import.meta.glob` 静态收集后按落位总表异步装配。零外部贴图，全部 Canvas2D 程序化生成。`tools/` 下有 39 个无头验证脚本（包围盒核对、越框检测、逐资产消融、逐帧抖动、启动耗时归因、像素基线比对等）。

**实测数据**：RTX 4060 + 无头 Chrome，启动到看见成品本地 6.15 s / 公网 7.2–7.5 s；场景 20,044 Mesh，4,225 唯一几何，1,129 张贴图。详见源码内 `README.md` 的「实测」章节。

---

## 🕍 科隆教堂 · Cologne Cathedral

- **上线**：2026-12-05　**slug**：`colognecathedral-germanylegacy`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/colognecathedral-germanylegacy/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/colognecathedral-germanylegacy)

按真实尺寸（1 单位 = 1 米）建模的科隆大教堂。157.3 米双塔、飞扶壁、石构细节，外围是大教堂广场台地、莱茵河水景与霍亨索伦桥。

![科隆教堂](https://karlmoriaty.github.io/3d-map-everywhere/media/colognecathedral-germanylegacy/cover.jpg)

**特有操作**：六组精选镜头（全景、西立面双塔、镂空塔尖、飞扶壁与南耳堂、东端唱诗班、广场仰视），点击建筑任意部位平滑聚焦。日间 / 蓝调夜景切换时，建筑投光、彩窗与广场照明联动。

**技术要点**：单文件 HTML，程序化石材与金属材质 + 世界空间三向盒式 UV 映射。夜景参考真实 *Licht Kunst Licht* 灯光理念，2700K 暖金擦墙洗光。Three.js 0.170 及后处理链**已内嵌**，无 CDN。

---

## ⛪ 奇迹再现 · Great Miracle

- **上线**：2026-12-05　**slug**：`great-miracle`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/great-miracle/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/great-miracle)

以巴塞罗那圣家堂为原型的程序化建筑。默认蓝调夜景，可沿 1882—2026 年时间线看主要构件逐层生长，也能切到含 18 座塔楼的规划全貌。

![奇迹再现](https://karlmoriaty.github.io/3d-map-everywhere/media/great-miracle/cover.jpg)

**特有按键**

| 按键 | 功能 |
| :--- | :--- |
| `Space` | 播放 / 暂停建造历程 |
| `D` / `N` | 日间 / 蓝调夜景 |
| `O` / `R` | 自动环绕 / 恢复全景 |

选中时间线后可用方向键逐年调整。触屏支持单指旋转与双指缩放。

**技术要点**：单文件 HTML，Three.js 0.170 + OrbitControls + BufferGeometryUtils 内嵌。时间线按公开里程碑组织，阶段之间的生长为示意性插值。"2026" 指耶稣塔外部落成，不代表全堂竣工。

---

## 🍜 木叶祭典 · Konoha Night Festival

- **上线**：2026-12-01　**slug**：`konoha-night-festival`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/konoha-night-festival/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/konoha-night-festival)

入夜后的忍者村。火影岩俯瞰村子，主街挂满红灯笼，一乐拉面的暖光从门帘透出，樱花树下的秋千还在轻晃。

![木叶夜景](https://karlmoriaty.github.io/3d-map-everywhere/media/konoha-night-festival/panorama.webp)

**特有按键**

| 按键 | 功能 |
| :--- | :--- |
| `M` | 赏景模式 ⇄ 第三人称漫步 |
| `WASD` / `Shift` / `Space` | 漫步移动 / 疾跑 / 跳跃 |
| `H` / `R` | 隐藏界面 / 重播开场运镜 |

四个机位：一乐、大门、夜樱、全景。灯笼、招牌、祭典摊位都是实体，会挡路。

**技术要点**：Three.js + Draco 压缩模型 + Blender 烘焙光照。主角运行模型含待机、步行、疾跑、跳跃四段动画。部分地面 / 建筑 / 树皮基础纹理来自 Poly Haven（CC0），详见[素材与许可](Assets-Licensing)。

---

## 🌃 赛博朋克 · Future Dream Street

- **上线**：2026-12-05　**slug**：`futuredream-street`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/futuredream-street/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/futuredream-street)

三维赛博雨夜街区氛围图：霓虹招牌在雨幕里发光，湿滑路面映出斑驳倒影，雨丝斜落，远处雾气弥漫。

![雨港霓虹夜](https://karlmoriaty.github.io/3d-map-everywhere/media/futuredream-street/cover.jpg)

**特有操作**

| 操作 | 功能 |
| :--- | :--- |
| 鼠标移动 | 轻微镜头视差 |
| `Space` / 暂停按钮 | 暂停或继续动画 |
| `F` / 全屏按钮 | 切换全屏 |
| `H` | 显示 / 隐藏界面 |
| 保存按钮 | 导出不含 UI 的 PNG |

**技术要点**：**唯一不用 Three.js 的一张**——原生 WebGL 2，单文件，无 CDN、无外部模型 / 图片 / 字体 / 音频。几何、材质、贴图、可见字形全部程序化生成。平面反射、积水分区、雨滴涟漪、距离雾、泛光、边缘平滑都手写。动画上限 60 fps，暂停与后台状态停止连续调度。

---

## 🫧 海底世界 · Atlantis Resort

- **上线**：2026-11-27　**slug**：`atlantis-resort`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/atlantis-resort/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/atlantis-resort)

三座玻璃穹顶浮在海底的彩色小镇，穹顶间由金色拱廊连通。钟楼、暖黄吊灯、窗台花盆，水母从头顶漂过，鲸鱼在远处掠过礁石。

![海底世界](https://karlmoriaty.github.io/3d-map-everywhere/media/atlantis-resort/panorama.png)

**特有按键**

| 按键 | 功能 |
| :--- | :--- |
| `1`–`5` | 五个机位切换 |
| `WASD` / 方向键 | 第一或第三人称行走 |
| `Shift` / `Space` | 奔跑 / 跳跃 |
| `E` | 靠近店门与摩托时互动 |
| `H` | 界面显隐 |

五个机位：隧道、穹顶全景、海面鲸影等。可以骑冒泡摩托车、进冰淇淋店、去贝壳邮局寄明信片。

**技术要点**：Three.js + three-mesh-bvh + Draco 解码器。水面着色器、烘焙光照、可漫游第三人称角色。主角、海马、摩托、小丑鱼以 GPT 生成图片为基础经 codex 生成 3D 模型，运行动画含 Mixamo 数据。

---

## 🏮 三坊七巷 · Ordinary Alley

- **上线**：2026-12-05　**slug**：`ordinary-alley`
- [试玩](https://karlmoriaty.github.io/3d-map-everywhere/play/ordinary-alley/) · [源码](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/ordinary-alley)

基于真实 OpenStreetMap 街巷与建筑轮廓的福州三坊七巷三维导览。白墙瓦顶、窗棂山墙与树木为风格化建模，**不是摄影全景，也不是测绘级实景**。

![三坊七巷](https://karlmoriaty.github.io/3d-map-everywhere/media/ordinary-alley/cover.jpg)

**特有操作**

- 左键拖拽旋转、右键平移、滚轮缩放；触屏单指旋转 + 双指缩放
- 点击景点标签或左侧目录，镜头平滑飞过去并展开介绍
- 按名称 / 街巷 / 地址 / 介绍搜索；按名人故居 / 文化古迹 / 街巷筛选
- 3D / 俯视切换、朝北、标签显隐、日夜切换
- 内置五站空中漫游，可暂停、继续、手动跳站

**技术要点**：Three.js 0.180 + Vite 6 + TypeScript。901 个建筑轮廓、107 段道路、294 个庭院内孔来自保存的 OSM 快照；20 个导览地点各带来源与精度标识。近似坐标标注"位置示意"，地图数据 © OpenStreetMap contributors（ODbL）。20 张实景照片来自 Wikimedia Commons（CC BY-SA），详见[素材与许可](Assets-Licensing)。

---

**返回**：[Wiki 首页](Home)
