# 杨钦然 · 十九岁生日快乐

一个纯静态、零外部依赖的生日祝福网站。深墨蓝夜色、香槟金与灰粉玫瑰，核心是一只手绘质感的三层生日蛋糕。页面收件人为「杨钦然」，年龄为「19」，是电影《你的名字。》主题版。

## 当前公网地址

<https://kathris612.github.io/yangqinran18birthday/>

> 说明：公网地址中的 `18` 是初始版本路径，线上页面内容现为十九岁。

站点发布在 GitHub Pages，其他电脑可直接访问，不依赖本地电脑保持开机。源码仓库：

<https://github.com/Kathris612/yangqinran18birthday>

## 这一版的特别设计

- **人物插画顶饰**：用户提供的橙色原野人物画作嵌入手绘金色圆角相框，立在蛋糕最上层，并配暖橙色光晕
- **点亮蜡烛的照片卡片**：点亮蜡烛时，电影《你的名字。》的立花泷、宫水三叶照片与竖版海报卡片从蛋糕两侧跳出，同时出现红线、彗星和「YOUR NAME.」片名；吹灭蜡烛后卡片退场，重新点亮会再次出现
- **主题音乐**：右上角「音乐」播放《你的名字。》主题曲《前前前世》（Zenzenzense）的八音盒编配版；由 Web Audio 实时合成，不依赖外部音频
- **吹蜡烛暗场特效**：按下「许个愿 · 吹蜡烛」后，一阵暖光扫过蛋糕，烛火熄灭、轻烟升起，整页环境光渐暗
- **3D 翻转效果**：右下角「翻转」按钮让整个蛋糕连同相框完成一次 360° 翻转，翻到侧面时会扫过一层金色光晕
- **轻微 3D 视差**：桌面端移动鼠标时，蛋糕与相框会随视角轻轻倾斜
- 点击「许个愿 · 吹蜡烛」：烛火熄灭、轻烟升起、烟花与彩纸落下
- 点击蛋糕：撒下一小簇金色星光
- 右上角「音乐」：《前前前世》主题旋律，钢琴式八音盒音色，约 51 秒循环
- 响应式布局，支持手机、平板与桌面
- 尊重系统「减少动态效果」设置

## 本地预览

```bash
cd yangqinran18birthday
python -m http.server 8097
```

打开 <http://127.0.0.1:8097/>。

## 文件结构

```text
yangqinran18birthday/
├─ index.html              页面结构 + 手绘 SVG 蛋糕 + 金色相框 + 电影照片卡片
├─ 404.html                同风格 404 页面
├─ css/
│  └─ style.css            视觉、翻转动画与响应式布局
├─ js/
│  └─ main.js              星光、烟花、吹蜡烛、翻转、音乐与视差
├─ assets/
│  ├─ avatar.jpg           蛋糕顶部的人物插画
│  ├─ taki.jpg             《你的名字。》立花泷剧照
│  ├─ mitsuha.jpg          《你的名字。》宫水三叶剧照
│  ├─ your-name-poster.jpg 《你的名字。》竖版海报
│  ├─ favicon.svg
│  └─ grain.svg
├─ og-image.png            1200 × 630 社交分享图
├─ robots.txt
├─ sitemap.xml
├─ _headers                Cloudflare Pages / Netlify 安全响应头
└─ README.md
```

## 修改名字和年龄

全局搜索 `杨钦然`，替换成新的名字。年龄出现在：

- `index.html` 中的 `19`、`NINETEEN`、`01 / 19`
- `404.html` 的标题与装饰数字
- `README.md` 与 `robots.txt` / `sitemap.xml` 中的地址

## 更换顶饰图片与照片卡片

1. 顶饰图片在 `assets/avatar.jpg`，竖向肖像比例显示效果最好；在 `index.html` 中搜索 `avatar.jpg` 即可找到引用位置。
2. 相框使用金色圆角矩形；如需调整，修改 `portraitClip` 和相框的 `rect` 坐标。
3. 点亮蜡烛时出现的三张照片分别是 `assets/taki.jpg`、`assets/mitsuha.jpg`、`assets/your-name-poster.jpg`，对应 `index.html` 中 `.movie-card--taki`、`.movie-card--mitsuha`、`.movie-card--poster`。
4. 照片卡片由 CSS 的 `.cake-scene:not(.is-wished)` 控制：点亮（包括页面初始状态和重新点亮）时播放弹出动画，吹灭时由 `.cake-scene.is-wished` 隐藏；整体暗场仍由 `body.is-dimmed` 控制。

照片卡片素材为电影《你的名字。》官方宣传图，来源：Cinema Today 新闻图集（© 2016「君の名は。」製作委員会）：

<https://www.cinematoday.jp/news/N0081427>

## 更换或调整音乐

- 当前音乐为《你的名字。》主题曲《前前前世》的**八音盒编配版**，旋律取自 PianoGlow 的 Animenz QWERTY 曲谱开头主题段：<https://pianoglow.com/c/qeqUDEob>
- 音符序列在 `js/main.js` 的 `AudioEngine` 中，`melody` 的每一项是一拍（数组为和弦，空数组为休止），`STEP = 0.09` 是一拍的秒数。
- 旋律由 Web Audio 实时合成，不包含原曲录音；可自行替换 `melody`、`STEP` 或改用 `<audio>` 播放本地音频。

## 调整翻转动画

- 翻转时长：`css/style.css` 中 `.cake-3d.is-flipping .cake-svg` 的 `1.75s`，以及 `js/main.js` 中 `flipCake()` 的 `1820` 毫秒收尾时间。
- 翻转角度：修改 `@keyframes cakeFlip` 中的 `rotateY(...)`。
- 关闭翻转按钮：删除 `index.html` 中的 `#flip-btn`，或保留按钮但移除 `js/main.js` 中的 `flipButton.addEventListener("click", flipCake);`。

## 改祝福语与配色

在 `index.html` 中搜索：

- `十九岁，是风开始有了方向，`
- `愿你此后的每一天，`
- `愿望已被星光收好。十九岁的你，请继续发光。`

配色在 `css/style.css` 顶部的 `:root`：

```css
--ink: #090b11;          /* 背景 */
--gold: #d6b37a;         /* 金色 */
--ivory: #f7ede1;        /* 象牙白 */
--rose: #d6a39d;         /* 灰粉 */
```

## 绑定自定义域名（可选）

目前公网地址是 GitHub Pages 子路径。如之后注册了独立域名：

1. 在域名服务商处添加 CNAME：`www` → `kathris612.github.io`。
2. 在 GitHub 仓库的 **Settings → Pages → Custom domain** 填入域名并保存。
3. 开启 **Enforce HTTPS**。
4. 如需让分享图和 canonical 使用新域名，同步修改 `index.html`、`robots.txt`、`sitemap.xml` 中的地址。

## 技术说明

- 无构建步骤、无第三方 CDN、无外部字体请求；断网也能完整打开。
- 音乐通过 Web Audio API 实时合成，首次点击「音乐」后才创建音频上下文，符合浏览器自动播放限制。
- 所有动画使用 CSS / Canvas，并为 `prefers-reduced-motion: reduce` 提供静态版本。
- 没有 Cookie、统计脚本或表单，不收集访问者数据。
