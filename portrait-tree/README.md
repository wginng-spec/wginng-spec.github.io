# Portrait Tree · 人物 3D 圣诞装置

一页式 Web 3D 交互装置：把一张照片抠成角色，挂满一棵玻璃质感的圣诞树。

- 纯静态单文件，无构建步骤：`index.html` + CDN 依赖（three.js r128 / canvas-confetti）
- 桌面与移动端都适配（1440 / 390 断点）

## 在线 / 本地预览

- 在线：<https://wginng-spec.github.io/portrait-tree/>
- 本地：见下方命令

```bash
# 方式一：直接双击 index.html
# 方式二：起个静态服务（推荐，避免个别浏览器对 file:// 的限制）
python -m http.server 8000
# 打开 http://localhost:8000/
```

## 交互

| 操作 | 效果 |
|---|---|
| 拖空白处 | 旋转视角 |
| 滚轮 | 缩放 |
| 点挂件（轻点） | 弹跳 + 彩带 + 铃音，并按「原色 → 四套星色 → 原色」循环换色，取色源是顶部发光星星 |
| 按住挂件拖 | 拽出来、体积守恒地拉长（最远 3.8 世界单位，最长 2.1 倍），金色吊线连回原位，松手弹簧式慢回弹 |
| 底部工具条 | 三种布局（圣诞树 / 心形 / 环舞）、四套色板、雪量四档（静雪 / 小雪 / 中雪 / 大雪） |
| 右上角 | 音效、截图下载 PNG、管理入口 |

## 管理后台

- 入口：右上角锁图标 → 演示账号 **zyy / zyyttkx**（会话存 sessionStorage）
- 上传一张人物照片（≤ 8MB）→ 自动抠像 → 生成 3D 浮雕角色 → 全树挂件替换成这个角色
- 取景滑杆 35%–100%，在头部特写与半身之间连续调
- 角色库存 localStorage（`pt-lib-v1`），刷新不丢；可切换、可删除

> 注意：账号密码写在 `index.html` 前端里（`doLogin()`），只适合演示。要正式对外用，必须改成服务端账号体系（账号表 + 哈希 + 会话/Token + 上传鉴权）。

## 抠像策略（三级降级）

1. MediaPipe Selfie Segmentation（需要能访问 Google CDN）
2. 本地泛洪抠像：边框取背景色 → 四边泛洪 → 取最大连通域
3. 椭圆软边裁切兜底

角色本身是「程序化 CanvasTexture」：alpha 轮廓 + 34×34 网格隆起做体积阴影，正面 1:1、侧面有厚度，属于浮雕而非真 mesh。

## 目录

```
index.html            单页应用（场景 / 挂件 / 交互 / 后台 全在这一个文件）
shot.mjs              桌面端截图自测（Playwright）
mobile.mjs            移动端截图自测（Playwright）
```

跑自测：

```bash
npm i
node shot.mjs    # 截图输出到 shots/
node mobile.mjs
```

## 后续可升级

- 服务端账号体系 + 图片对象存储（多活动一链接）
- 需要人物可 360° 环绕时，接 Tripo3D / Rodin 这类单图重建，换成真 mesh（约 30–90s/次）
