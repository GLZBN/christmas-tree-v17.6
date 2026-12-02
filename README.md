# 🎄 Grand Luxury Tree v17.6.5

一个单文件 3D 粒子圣诞树网页：Three.js 渲染 + MediaPipe 手势识别，支持聚合/散开两种形态、上传照片挂到树前、背景音乐、祝福语定制，桌面与手机同一份页面。

线上地址（部署完成后）：`https://<你的用户名>.github.io/christmas-tree-v17.6/`

![预览](preview.png)

## 功能

- **形态**：`聚合`（圣诞树）/ `散开`（星尘），空格切换，`Z` 散开
- **手势**：张开手掌 = 散开，握拳 = 聚合，拇指食指捏合 = 抓取照片；不设时间冷却，捏合按"合上瞬间"触发
- **隐私**：手机上摄像头画面默认隐藏，识别在后台运行，点底部「摄像头」可临时查看；隐私模式下只有底部状态文字提示是否识别到手
- **灵敏度**：所有判定按「掌长（腕→中指根）」归一化，手离镜头远近都成立——张开度 `腕→中指指尖/掌长 > 1.70` 散开、`< 1.30` 聚合，中间地带保持不动避免抖动；捏合 = `拇指尖-食指尖/掌长 < 0.30 且食指伸长度 > 1.25`（与握拳区分）。实测 4 张张手照 1.85–1.91、10 张握拳照 0.77–1.22、3 张捏合照 0.10–0.23，三档分得很开；`?debug=1` 时可用 `__mpGesture` 看实时数值
- **照片**：上传本地图片，按 `X` 抓取并挂到树上，数据存在浏览器 IndexedDB
- **定制**：祝福语文字/字体/颜色/字号、装饰密度、星尘、雪花数量与速度、背景音乐
- **移动端**：竖屏底部抽屉 + 5 键工具条，触控旋转与双指缩放

## 文件说明

```
index.html                  # 完整应用（单文件，含全部 CSS/JS）
assets/hand_landmarker.task # MediaPipe 手势模型（7.46MB，本地加载）
assets/mediapipe/wasm/      # MediaPipe WASM 运行时（本地同源，约 17MB）
preview.png                 # 预览截图
.nojekyll                   # 让 GitHub Pages 跳过 Jekyll 处理
部署说明.md                  # GitHub Pages 部署步骤
```

## 本地预览

摄像头/手势需要安全上下文，必须走 http 或 https，双击 `file://` 打开无法使用摄像头：

```powershell
cd christmas-tree-v17.6
python -m http.server 8321 --bind 127.0.0.1
start http://127.0.0.1:8321/index.html
```

## 与上游版本的差异

源码取自 https://github.com/Hwescon/christmas-tree-v17.6 （版本 v17.6.5，上游已修复飞书文档导出丢失换行导致的语法错误）。本仓库只做了部署适配，未改动渲染与交互逻辑：

| 项 | 上游 | 本仓库 |
| --- | --- | --- |
| three.js / addons | `cdn.jsdelivr.net` | `registry.npmmirror.com`（国内可达） |
| MediaPipe 运行时 | `cdn.jsdelivr.net` | 本地 `./assets/mediapipe/wasm/`（同源） |
| 手势模型 | `storage.googleapis.com` | 同源 + jsDelivr（fastly/gcore/cdn）+ Google 共 5 个源并发抢跑，先到先用，其余立刻中断；成功即写入 IndexedDB，下次秒开 |
| 手势初始化 | 首屏立即加载 7.6MB 模型，无超时 | 底部显示「正在下载手势模型 x 秒」，75 秒超时后自动换源/提示，点「重试」重新加载 |
| 字体 | `fonts.googleapis.com` | `fonts.googleapis.cn` |
| 手势初始化 | 首屏立即加载 7.6MB 模型 | 首屏渲染后、首次交互或 3 秒后加载 |
| 状态提示 | 加载失败只打 console | 启动加载页带进度条（百分比 + 已下载 MB），模型完全就绪后才进入圣诞画面；失败可「重试」或「先进入」 |

依赖版本保持 three@0.160.0、@mediapipe/tasks-vision@0.10.3 不变。

## 依赖与署名

- 代码来源：Hwescon/christmas-tree-v17.6，原始出处是一篇飞书文档《12.13号圣诞树代码🎄V17.6版本》，原作者未声明开源许可，**建议仅个人使用、不要商用**。
- [three.js](https://threejs.org/) MIT License
- [MediaPipe](https://developers.google.com/mediapipe) Apache License 2.0
