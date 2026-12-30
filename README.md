# 小栖学习空间 · 交互作品集

**[打开在线作品集](https://t2dfy5nj76-sys.github.io/Xiaoqi-Preview/)**　·　[进入实时 3D 房间](https://t2dfy5nj76-sys.github.io/Xiaoqi-Preview/room.html)　·　[直接试做四级](https://t2dfy5nj76-sys.github.io/Xiaoqi-Preview/practice.html)

![小栖的书桌](art/environment-sunset.png)

## 一分钟体验

1. 在桌面 Chrome 或 Edge 中打开房间，按 **4** 或点击底部「进入四级学习台」。
2. 选择仔细阅读并开始练习，选一个答案，试试高亮或手写批注。
3. 点击「休息一下」回到沙发，再次进入学习台，查看保留的答案。
4. 交卷查看解析，点击「回到桌前」。

[查看实机录像和分镜](https://t2dfy5nj76-sys.github.io/Xiaoqi-Preview/flow/) · [从白模到最终灯光](https://t2dfy5nj76-sys.github.io/Xiaoqi-Preview/#build) · [角色绑定和动作](https://t2dfy5nj76-sys.github.io/Xiaoqi-Preview/#motion) · [装修编辑器开发实录](https://t2dfy5nj76-sys.github.io/Xiaoqi-Preview/#decor)

| 进入学习台 | 答题与批注 | 提交与复盘 |
|---|---|---|
| ![学习台](flow/live/lobby.jpg) | ![作答](flow/live/answer.jpg) | ![结果](flow/live/result.jpg) |

## 网页版实现与范围

Three.js 实时房间与四级学习台通过同源 iframe 通信。进入学习台暂停房间绘制，退出前执行保存检查并记录续答位置。在线预览将学习台的演示数据保存在当前标签页的 sessionStorage 中，不需要启动 Python 后端、千问或语音服务。请勿输入真实个人资料。

交互练习使用仔细阅读样题。其他题型、桌面端考试计时与装修系统通过原项目截图或录屏展示。建议开启 WebGL 2。低配或移动设备可直接看视频或打开独立练习页。

下载仓库 ZIP 后完整解压，双击 index.html 即可预览。保留 [环境音许可及署名](sounds/CREDITS.md) 和房间文件中附带的 Three.js 许可。
