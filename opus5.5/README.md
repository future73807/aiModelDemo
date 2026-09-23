# 鹈鹕骑单车 · Pelican on a Bike（离线扒站副本）

来源站点：<https://claude-opus-5-5.riba2534.cn>

## 文件清单

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `index.html` | 815,241 B | 完整站点（单文件 SPA，HTML + CSS + JS 全部内联） |
| `pelican-ride-og.jpg` | 117,187 B | OG 分享缩略图（已从线上地址改为本地相对路径引用） |

## 站点性质

这是一个**完全自包含的单文件页面**：

- 只有 1 个 `<script>`、1 个 `<style>`、1 个 `<link>`（favicon 是内联 data URI SVG）
- 没有任何外部 JS / CSS / 字体 / 贴图 / 模型文件，所有素材（3D 模型、海浪、布料、音效、音乐）都是运行时程序化生成的
- 服务器对任意未知路径（`/robots.txt`、`/main.js`、`/assets/` …）都返回同一份 HTML，属于 SPA 回落，不存在其他资源
- 部署在 Cloudflare 上

所以「扒站」只需要这 2 个文件。

## 页面内容

一个实时 3D 交互小游戏：戴头盔、围红围巾的白鹈鹕骑着复古单车沿海岸线追鱼。

技术点（页面自述）：

- 程序化建模（无外部模型文件）
- 双骨骼 IK 踩踏
- Verlet 布料围巾
- Gerstner 海浪
- 昼夜循环
- 合成音效 + 生成式音乐（Web Audio，无音频文件）
- 抓鱼小游戏 + 14 项成就

## DOM 结构概览

```
#app            WebGL 画布容器
#cut            转场遮罩
#fallback       不支持 WebGL 时的降级提示
#intro          开场页（开始骑行 / 静音进入）
  .hud
    .brand      左上角标题
    .cams       镜头切换：自由环绕 / 追随 / 侧面跟拍 / 电影运镜 / 鹈鹕视角
    .tools      截图 K / 音乐 M / 分享 / 全屏 F / 参数面板 / 帮助
    #fps        帧率面板（隐藏）
    .dash       左下角速度表
    .hints      底部按键提示
    .score      右下角鱼数 + 成就 + 时间滑块 + 时间流动开关
    .touch      移动端虚拟按键
#toasts         提示气泡
#guiHost        调参面板挂载点（lil-gui 风格）
#help           帮助弹窗
```

## 操作

| 按键 | 功能 |
| --- | --- |
| `W` / `S` | 加速 / 刹车 |
| `A` / `D` | 变道抓鱼 |
| `空格` | 跳跃 |
| `T` | 放手特技 |
| `B` | 按铃 |
| `H` | 鹈鹕大叫 |
| `C` | 切换镜头 |
| `N` | 快进 3 小时 |
| `K` | 截图 |
| `M` | 音乐开关 |
| `F` | 全屏 |
| `U` | 隐藏界面 |

点击鹈鹕 / 车铃 / 海面都有彩蛋。

## 运行

直接双击 `index.html` 即可（已验证 `file://` 协议下 WebGL、音频、全部 UI 均正常工作）。

如需通过 HTTP 访问：

```powershell
cd D:\Desktop\aiModelDemo\opus5.5
python -m http.server 8080
# 或
npx serve .
```

## 调试接口

页面暴露了 `window.__pelican`：

```js
__pelican.view(dx, dy, dz, fov, tx, ty, tz)  // 手动摆放镜头
__pelican.setCamMode('orbit'|'chase'|'side'|'cine'|'pov')
__pelican.jump()      __pelican.trick()    __pelican.honk()
__pelican.ringBell()  __pelican.spawnFish() __pelican.launchJumper()
__pelican.S           // 运行时状态（speed / pedaling / cadence / night / airborne …）
__pelican.settings    // 可调参数
__pelican.renderer    // THREE.WebGLRenderer
__pelican.fps         // 实时帧率
```

## 抓取备注

- 本机 DNS 被污染，`claude-opus-5-5.riba2534.cn` 解析到假 IP `28.0.0.71`，需用 `--resolve` 指定真实 Cloudflare IP 才能访问：
  ```
  curl --resolve claude-opus-5-5.riba2534.cn:443:104.21.21.17 https://claude-opus-5-5.riba2534.cn/
  ```
- 抓取时间：2026-09-23
- 已把 `<meta property="og:image">` 从线上绝对地址改为本地相对路径 `pelican-ride-og.jpg`，整站不再有任何外部请求
- 改动前 `index.html` 与线上原始响应字节完全一致（MD5 `9819DB15298E9D12E03709FC53FC26E4`）；改动后为 `1BAAFEE8C51D7DE01FEFC354546B7B7F`
