# Coolors 配色方案生成器 · 网站功能需求文档 v1.0

> 目标网站：coolors.co（月访问约 391 万，SimilarWeb 2026-09；35K+ 付费用户）
> 项目目录：`02-coolors-配色方案生成器`，产物目录：`site/`
> 技术基线：纯静态 HTML + 原生 CSS + 原生 JS，零构建，零后端，localStorage 存储，Cloudflare Pages 直接部署
> 制定日期：2026-12-10

---

## 1. 项目定位与复刻边界

### 1.1 一句话定位
一个在浏览器本地运行的配色方案生成器：按空格键即时生成 5 色调色板，锁定心仪颜色，导出 HEX/RGB/HSL/CSS 代码；配套图片取色器、对比度检查器等 SEO 长尾工具页。

### 1.2 复刻目标（与参考站一致的功能点）
| 参考站功能 | 是否复刻 | 实现方式 |
|---|---|---|
| 空格键 / 刷新按钮生成新配色 | ✅ | HSL 随机 + 和谐色算法（互补/类似/三色/分裂互补） |
| 单色锁定（Lock） | ✅ | 点击卡片锁定，锁定色不参与重新生成 |
| 点击色值复制 HEX | ✅ | Clipboard API + 复制反馈动画 |
| HEX / RGB / HSL 格式切换 | ✅ | 顶部格式切换器，全站联动 |
| 调色板历史（最近生成） | ✅ | localStorage 保存最近 30 组 |
| 收藏调色板 | ✅ | localStorage，最多 10 组（免费用户限制，对齐原站） |
| 图片取色器（Image Picker） | ✅ | Canvas 读取图片像素 + 中位切分提取主色 |
| 对比度检查器（Contrast Checker） | ✅ | WCAG 2.1 对比度算法，AA/AAA 判定 |
| 从图片生成配色长尾页 | ✅ | 独立 `/image-picker.html` |
| 对比度检查独立页 | ✅ | 独立 `/contrast-checker.html` |
| 渐变生成器 / 字体搭配 | ⚠️ 简化 | 仅首页展示入口，详细页后续迭代 |
| 账号云同步 / Color Bot AI | ❌ |  violations 后端依赖，改为本地演示 + 升级引导 |
| 广告位 | ✅ | 预留 AdSense 容器位（enabled=false 时不渲染脚本） |

### 1.3 合理补充的需求（参考站未明确但本站增强）
- **离线可用**：所有算法本地运行，无网络请求，部署后纯静态即可用。
- **深浅双主题**：对齐 qrcode-ai 的主题系统，跟随系统 + 手动切换。
- **可访问性**：色卡键盘可达（Tab + Enter 锁定），对比度州标注 WCAG 等级。
- **SEO 静态化**：每个长尾页有独立 title/description/JSON-LD，正文为纯文本（AdSense 爬虫可读）。

---

## 2. 页面结构（Sitemap）

| 路径 | 页面 | 职责 |
|---|---|---|
| `/index.html` | 首页（生成器） | 核心工具：调色板生成 + 锁定 + 导出，首屏即工具 |
| `/image-picker.html` | 图片取色器 | 上传图片 → 提取主色 → 生成调色板 |
| `/contrast-checker.html` | 对比度检查器 | 前景/背景色输入 → WCAG 对比度与等级判定 |
| `/palettes.html` | 调色板探索 | 分类展示预设调色板（按色彩/情绪/季节） |
| `/saved.html` | 我的收藏 | localStorage 收藏与历史调色板管理 |
| `/pricing.html` | 定价页 | Free vs Pro 功能对比，Freemium 转化 |
| `/about.html` | 关于 | 站点故事、算法说明 |
| `/faq.html` | FAQ | 常见问题 + FAQPage JSON-LD |
| `/contact.html` | 联系 | 站内联系表单（mailto 用站内路由，不用 example.com） |
| `/404.html` | 404 | 自定义错误页 |
| `/privacy.html` `/terms.html` | 法律页 | 隐私政策 / 服务条款 |

配套静态文件：`robots.txt`、`sitemap.xml`、`llms.txt`、`llms-full.txt`、`ads.txt`（未开通广告时为注释占位）、`assets/css/*.css`、`assets/js/*.js`、`assets/img/*`。

---

## 3. 核心功能详细需求

### 3.1 首页生成器（F-01）
**输入**：无（首次按算法生成）；空格键触发重新生成。
**输出**：5 个色卡，每张含 HEX 值。

**生成算法**（本地实现，需保证和谐度）：
1. 随机基准色相 H ∈ [0,360)，饱和度 S ∈ [65,90]，亮度 L ∈ [45,70]。
2. 提供 5 种和谐模式切换：Analogous（±30°）、Complementary（+180°）、Triadic（+120°/+240°）、Split-complementary（+150°/+210°）、Tetradic（+90°/+180°/+270°）。
3. 每张色卡的 S/L 做小幅扰动（±8），避免呆板。
4. 锁定色保持原值，其余色按当前基准色相重新计算。

**交互流程**：
- 页面加载 → 自动生成首组配色 → 用户可空格键/点击「Generate」按钮换一组。
- 点击色卡 → 复制 HEX 值到剪贴板，出现「Copied!」提示（1.5 秒消失）。
- 点击锁形图标 → 锁定该色（图标变实心态），重新生成时该色不变。
- 全部锁定后再生成 → 提示「All colors locked」。
- 格式切换器 → 点击 RGB/HSL，色卡下方同时显示对应格式值。
- 「Copy all CSS」→ 复制 `:root{--color-1:#xxx;...}` 代码块。
- 「Save palette」→ 存入 localStorage 收藏（免费上限 10，超出弹升级提示）。

**快捷键**：Space=生成新配色；C=复制当前全部；数字键 1–5=锁定对应色卡；方向键在色卡间移动焦点。

### 3.2 图片取色器（F-02）
- 拖拽或点击上传图片（PNG/JPG/WebP，≤5MB），FileReader 读取。
- 渲染到隐藏 Canvas，缩放到最大 200px 以加速。
- 中位切分算法（Median Cut）提取 5 个主色，按出现频率排序。
- 展示提取结果色卡，支持复制与「Open in generator」跳回首页。
- 未上传时展示示例图（内置 base64 小图）作为演示。

### 3.3 对比度检查器（F-03）
- 前景色、背景色两个颜色选择器 + HEX 输入框，双向同步。
- WCAG 对比度公式：L = 0.2126R + 0.7152G + 0.0722B（线性化后），ratio = (L1+0.05)/(L2+0.05)。
- 输出：对比度数值（x.xx:1）、AA 小字（≥4.5）、AA 大字（≥3）、AAA 小字（≥7）、AAA 大字（≥4.5）四项通过/不通过徽章。
- 色块预览区展示实际文字效果。

### 3.4 调色板探索页（F-04）
- 预设调色板数据（至少 40 组），按分类（Vintage / Pastel / Neon / Earth / Ocean / Monochrome）筛选。
- 每组展示 5 色条，点击复制单色，点击「Use this palette」载入首页生成器。
- 分类筛选为纯前端过滤，无后端。

### 3.5 收藏与历史（F-05）
- localStorage 存储：收藏调色板数组、最近生成历史数组（最多 30 条）。
- 收藏页可删除、重命名（Prompt 或内联输入）、导出全部为 JSON。
- 数据结构：`{id, colors:[hex...], createdAt, name}`。

---

## 4. 数据存储设计

| 存储项 | Key | 结构 | 上限 |
|---|---|---|---|
| 主题 | `coolors-theme` | `"light"|"dark"` | — |
| 收藏 | `coolors-saved` | `[{id,colors,name,createdAt}]` | 10（免费） |
| 生成历史 | `coolors-history` | `[{colors,createdAt}]` | 30 |
| 当前格式 | `coolors-format` | `"hex"|"rgb"|"hsl"` | — |
| 当前和谐模式 | `coolors-harmony` | 模式字符串 | — |

所有读写包 try/catch，隐私模式下静默降级为内存存储，不报错。

---

## 5. 响应式体验

| 断点 | 布局 |
|---|---|
| ≥1024px | 5 色卡横向铺满，每卡等高约 55vh，工具条悬浮顶部 |
| 768–1023px | 5 色卡横向但缩窄，工具条换行 |
| <768px | 色卡 2 列网格（最后一张跨列），生成按钮固定底部，弹出式工具条 |

- 触屏：色卡点击锁定/复制使用 touch 事件兼容，避免 300ms 延迟。
- 键盘：全站支持 Tab 导航，focus-visible 描边清晰。
- 减少动画偏好（prefers-reduced-motion）时关闭色卡过渡动画。

---

## 6. SEO 与变现结构

- 每页 `<title>`、`<meta description>`、canonical、OG/Twitter 卡片齐全，域名用 Cloudflare 分配的 `*.pages.dev`。
- JSON-LD：首页 WebSite + WebApplication + FAQPage；工具页 HowTo；FAQ 页 FAQPage。
- 正文含 ≥300 词纯文本说明（AdSense 爬虫可读），不依赖 JS 渲染。
- sitemap.xml 收录全部 12 页，robots.txt 用绝对 URL 指向 sitemap。
- llms.txt / llms-full.txt 提供 GEO 内容摘要。
- AdSense 位：色卡区下方、探索页侧栏，用容器占位，`site.config.json` 中 `adsense.enabled=false` 时不注入脚本。
- Affiliate 位：定价页「推荐托管」区块（占位链接，待老板提供真实链接）。

---

## 7. 验收标准（Definition of Done）

| 编号 | 检查项 | 通过条件 |
|---|---|---|
| A1 | 首屏生成器可用 | 空格键能生成新配色，5 张卡显示 HEX |
| A2 | 锁定功能 | 锁定的色在重新生成后不变 |
| A3 | 复制功能 | 点击色卡能复制 HEX 到剪贴板并提示 |
| A4 | 图片取色 | 上传示例图能提取出 5 个主色 |
| A5 | 对比度算法 | 已知色对（#000/#fff=21:1）计算结果正确 |
| A6 | 本地存储 | 刷新后收藏/历史仍在 |
| A7 | 响应式 | 375px 与 1440px 下无横向溢出 |
| A8 | SEO | 每页有 JSON-LD，sitemap 收录全部页面 |
| A9 | 占位符 | 全站 `__XXX__` 命中数 = 0 |
| A10 | 线上验证 | Cloudflare Pages 部署后首页 200，核心功能浏览器实测通过 |

---

## 8. 交付物清单

- `site/index.html` 及 11 个页面 HTML
- `site/assets/css/`（tokens.css / site.css / tools.css）
- `site/assets/js/`（generator.js / image-picker.js / contrast.js / palettes.js / storage.js / theme.js）
- `site/sitemap.xml` `robots.txt` `llms.txt` `ads.txt`
- `site.config.json`（品牌/URL/广告配置）
- 部署后线上 URL
