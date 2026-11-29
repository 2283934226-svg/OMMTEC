[Uploading README.md…]()
# OMMTEC

### 上海应用技术大学 · 现代制造技术实验中心

**From ideas to motion. 从想法出发，用真实机器验证。**

[访问网站](https://2283934226-svg.github.io/OMMTEC/) · [最新动态](https://2283934226-svg.github.io/OMMTEC/#news) · [实验室影像](https://2283934226-svg.github.io/OMMTEC/#gallery)

OMMTEC 是上海应用技术大学现代制造技术实验中心的网站。本仓库记录和展示团队的研究方向、机器人实验、竞赛成果与实验室日常。

我们的特色是把机械设计、感知、智能控制与机器人学习连接起来，通过实机测试和竞赛实践，让研究走出屏幕。

## 研究方向

| 方向 | 内容 |
| --- | --- |
| [RoboMaster Engineering](https://2283934226-svg.github.io/OMMTEC/robomaster.html) | 竞赛机器人设计、硬件集成与工程实践 |
| [Robot Reinforcement Learning](https://2283934226-svg.github.io/OMMTEC/reinforcement-learning.html) | 机器人模型准备、仿真与学习控制探索 |
| [Intelligent Manufacturing Systems](https://2283934226-svg.github.io/OMMTEC/manufacturing.html) | 喷砂设备设计与 ProCAST 铸造仿真 |
| [SLAM & Robotic Mapping](https://2283934226-svg.github.io/OMMTEC/slam.html) | 定位建图、点云可视化与实机测试 |
| [Robot Motion](https://2283934226-svg.github.io/OMMTEC/robot-motion.html) | 人形机器人迈步、动作协调与运动观察 |

各页面以实际展示的素材和说明为准，记录持续推进中的工程与研究工作。

## 网站内容与体验

- **About / People**：实验室介绍、学校归属与团队成员。
- **Latest News / Honors**：按时间展示最新消息、竞赛成果与获奖证书。
- **Gallery**：实验室与团队照片，支持折叠展开和点击放大。
- **视频展示**：静音播放、循环展示；研究页带有音量控制的视频可由访客手动开启声音。
- **视觉与适配**：手动切换明暗主题、轻量粒子动效、移动端布局，以及减少动态效果的辅助支持。

这是使用 HTML、CSS 和原生 JavaScript 构建的静态展示网站，通过 GitHub Pages 发布，无需安装项目依赖或执行构建命令。本仓库并非机器人训练代码或控制系统的软件发行包。

## 文件结构

```text
OMMTEC/
├── index.html                    # 首页、News、Gallery 与团队介绍
├── robomaster.html               # RoboMaster
├── reinforcement-learning.html   # 机器人强化学习
├── manufacturing.html            # 智能制造
├── slam.html                     # SLAM 建图
├── robot-motion.html             # 机器人的运动
├── styles.css / flow.css         # 基础样式与研究页布局
├── surface-design.css            # 首页视觉、News、照片与影像卡片
├── theme.css / theme.js          # 明暗主题
├── script.js                     # 首页交互、Gallery 与实验室影像播放
├── rm-video.js                   # 研究页视频控制
├── hero-flow.css / particles.js  # 首页粒子背景
├── immersive.css / immersive.js  # 页面分区导航与交互
├── robot-motion.css              # 机器人运动页面样式
├── images/                      # 图片素材
├── media/                       # 视频素材
└── README.md
```

部分图片和视频直接位于仓库根目录，例如 `ommtec-brand-film.mp4`。它们由页面直接引用，请保留现有文件名及相对路径。

## 本地查看

下载仓库后，可直接打开 `index.html` 查看网站。

如果电脑已安装 Python 3，也可以在网站文件夹运行：

```bash
python -m http.server 8000
```

然后访问 [http://localhost:8000](http://localhost:8000)。

## 更新网站

1. 解压更新包，将**包内文件**上传到本仓库根目录，覆盖同名文件；不要只上传 ZIP，也不要额外套一层文件夹。
2. 保留 `images/`、`media/` 和根目录素材的原有路径。
3. 提交更改后，在仓库 **Actions** 中查看 Pages 部署结果。
4. 部署成功后打开网站检查；若仍显示旧内容，可使用无痕窗口或强制刷新。

常见更新位置：

| 需要更新的内容 | 相关文件 |
| --- | --- |
| 新闻与成员资料 | `index.html`，以及新增图片或证书 |
| Gallery 图片 | `index.html`，以及缩略图与放大图 |
| 页面外观 | 对应 CSS 文件 |
| 研究页视频 | 对应 HTML 页面，以及视频和封面 |
| 首页实验室影像 | `index.html`、`script.js`、相关样式及视频素材 |

新增 News 时，将最新消息放在列表上方，时间与事件分别填写。压缩图片和视频时应保持文字与实验细节可辨认。

## 联系与交流

欢迎围绕机器人、现代制造、工程实践和实验室合作交流。

- 学校：上海应用技术大学 · 奉贤校区
- 邮箱：[2283934226@qq.com](mailto:2283934226@qq.com)

## 素材使用

校徽、照片、视频、证书与其他标识各自的权利归相应权利人所有。需要转载、改编或商业使用相关素材时，请先联系确认授权。

