# 🎄 手势圣诞树 · Gesture Christmas Tree

**隔空挥手，就能玩的 3D 粒子圣诞树。**

一棵由几万个发光粉尘粒子组成的圣诞树，立在极光与星空之下。
不用安装任何东西，打开网页、点一下允许摄像头，握拳它聚成树，张掌它散成银河，比心它亮成一颗心。
还能把你自己的照片变成金色泡泡挂上树，生成一份专属版本，一键转发给朋友。
手机、电脑都能玩；没有摄像头，用按钮一样玩。

## ✨ 功能清单

- 🖐 **隔空手势**：握拳 / 张掌 / 比心 / 捏合 / OK，五种手势控制形态与照片
- 🎄 **三形态**：圣诞树、银河星系、爱心，挥手或点按钮切换
- ✨ **三套主题**：粉树（粉白星尘）、经典绿金红、银白星尘
- 🖼 **照片挂件**：最多 40 张照片变金色泡泡挂上树，点开就是金色相框
- 💾 **刷新不丢**：照片存在浏览器本地，刷新、重开都还在
- 🔗 **一键转发**：把带自己照片的版本生成单文件发给朋友，对方还能换照片继续转
- 📦 **免安装**：单个 HTML 文件，打开即玩

## ▶ 在线体验

上传到 GitHub Pages 后，把下面这行换成你的真实链接：

```
https://inspiration-smuggler.github.io/gesture-christmas-tree/
```
- [星轨绘树 · Star-Track Tree](https://inspiration-smuggler.github.io/gesture-christmas-tree/star-track.html)
- [圣诞卧室 · Christmas Bedroom](https://inspiration-smuggler.github.io/gesture-christmas-tree/bedroom.html)
- [空白模板 · Blank Template（转发给朋友用）](https://inspiration-smuggler.github.io/gesture-christmas-tree/template.html)

> 注意：手势要用摄像头，浏览器只允许在 **https 链接**或本机 localhost 下调用摄像头，直接双击打开本地文件玩不了手势（按钮玩法不受影响）。手机请用 **Safari / Chrome** 打开链接，不要在微信、抖音等 App 的内置浏览器里打开（内置浏览器会拦截摄像头）。

## 🎮 怎么玩

### 手势模式（先点页面上的「开启摄像头手势」，弹窗点「允许」）

| 手势 | 效果 |
| --- | --- |
| ✊ 握拳 | 聚拢成圣诞树 |
| 🖐 张开手掌 | 散开成银河星系（星云） |
| 🤲 双手比心 / 单手比心 | 亮成一颗爱心 |
| 🤏 捏合（拇指碰食指） | 放大一张照片 |
| 👌 OK 手势 | 同样放大照片 |

没有摄像头也没关系，页面下方有等价的按钮：**聚成圣诞树 / 散开星云 / 爱心**，点按效果一样。

### 照片玩法

- 点「放入我的照片」，可以一次选多张（最多 40 张），照片会变成金色圆环泡泡挂在树上；
- 点任意泡泡（或捏合 / OK 手势）把照片放大到金色相框里，左右切换、点背景收回；
- 照片只在你自己的浏览器里处理，**不会上传到任何服务器**；而且会存在浏览器本地，**刷新、关掉重开都不会丢**（换设备或换浏览器打开时重新传一次即可）。

### 转发给朋友

- 点「转发给朋友」：会把你的照片嵌进一份新的单文件，调起系统分享直接发出去；对方打开就能看到你的版本，还能换成他自己的照片继续往下转；
- 点「保存成品图」：导出一张高清图，发朋友圈正好。

### 三套主题

设置里可以切换三套配色：**粉树**（默认，粉白星尘）、**经典绿金红**、**银白星尘**。

## 🛠️ 技术栈

- **Three.js** — 3D 粒子渲染 + UnrealBloom 后期辉光 + InstancedMesh 实例化
- **MediaPipe Hands** — 摄像头手势识别（模型文件运行时从 jsDelivr CDN 加载，首次约 12 MB，需联网）
- **原生 JavaScript** — 单文件、无框架、无构建步骤

## 🙏 致谢与出处

- 渲染与性能路线（真 Bloom 后期、实例化渲染、画质分档）的思路，参考了 MIT 开源项目 [Timo8848/gesture-Christmas_tree-3d_with_photo](https://github.com/Timo8848/gesture-Christmas_tree-3d_with_photo)，在此致谢。
- 手势识别使用 Google [MediaPipe](https://developers.google.com/mediapipe) Hands 模型。

## 📄 License

MIT，见 [LICENSE](LICENSE)。欢迎 fork 改成你喜欢的样子。
