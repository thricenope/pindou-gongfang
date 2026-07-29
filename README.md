# 拼豆工坊 (Pindou Gongfang)

> 拼豆手工辅助 App · 图片转图纸 · 智能色号识别 · 库存管理 · 拼装辅助

面向拼豆（fuse beads / 熨斗豆）手工爱好者的开源工具。导入图片自动生成拼豆图纸，匹配官方色号、统计用量、管理库存，辅助逐颗拼装。

## ✨ 功能

- **智能图纸识别** — 导入图片自动像素化，匹配主流拼豆品牌色号，统计每色用量
- **CIEDE2000 精准配色** — 采用 ISO/CIE 标准色差算法，相似色 / 蓝紫色还原准确
- **图纸创作** — 画笔 / 填充 / 吸管 / 橡皮 / 撤销重做 / 镜像翻转
- **库存管理** — 套装录入 / 手动录入 / 智能录入（CSV）/ 出入库预警
- **拼装辅助** — 色号高亮、逐颗 / 拖动批量标记进度
- **3D 立体预览** — 等距投影圆豆 / 方豆预览，可旋转视角
- **分板切割导出** — 按实体拼豆板尺寸切割多张分板图纸
- **导出分享** — 高清 PNG 图纸、用量清单图
- **蓝牙下发** — 通用 BLE 串口协议，支持刷开源固件的自制 LED 板（见下文）
- **离线可用** — Service Worker PWA，数据本地存储

## 🎨 色号库

内置两大品牌真实色卡（社区对实物测量，非编造）：

| 品牌 | 色数 | 数据来源 | 来源协议 |
|------|------|---------|---------|
| **Artkal S 系列** (5mm) | 199 色 | [maxcleme/beadcolors](https://github.com/maxcleme/beadcolors) | MIT |
| **MARD** (国产主流，含 COCO/漫漫/盼盼/咪小窝映射) | 185 色 | [Zippland/perler-beads](https://github.com/Zippland/perler-beads) | AGPL-3.0 |

## 📡 蓝牙下发（开源 PBP 协议）

App 定义了开源的 **PBP（PinDou Board Protocol）** 文本协议，通过蓝牙串口下发图纸，支持刷开源固件的自制 LED 拼豆板点亮引导。

**预设板类型**：通用 BLE 串口（`0xFFE0`/`0xFFE1`）、Pixelix、Nordic UART、自定义 UUID。

**协议格式**：
```
PBP1              协议头
S:29,29           尺寸 宽,高
P:0,203,53,49     像素 序号,R,G,B（序号 = y*宽 + x）
H:255,0,0,5,12    逐色模式：点亮这些序号
E                 结束
```

⚠️ **关于闭源品牌板**：Pixdou / smART Pixelator 等品牌板的蓝牙协议是商业机密，未公开，本 App 无法适配。这些板子可用 App 导出的 PNG 在其官方 App 里导入。

## 🚀 本地运行

无需任何构建工具，源码即产物。直接浏览器打开 `index.html` 即可。

```bash
# 本地预览
open index.html
# 或用任意静态服务器
npx serve .
```

## 📦 打包 Android APK

项目根目录使用 Capacitor 打包：

```bash
bash 打包APK.sh   # 首次编译约 5-15 分钟，产出 拼豆工坊.apk
```

## 🌐 部署

```bash
bash 部署.sh   # Vercel（主）+ GitHub Pages（备）
```

## 🏗️ 技术栈

- 单文件 `index.html`（原生 HTML/CSS/JS，零运行时依赖，无构建步骤）
- OKLCH 设计系统 + 4pt 间距 + 安全区适配
- Capacitor 6 → Android APK
- Service Worker（Stale-While-Revalidate）离线缓存

## 📄 许可证

**AGPL-3.0 + 非商用补充声明**（见 [LICENSE](./LICENSE)）。

- ✅ 允许：个人学习、研究、自行拼豆使用、修改、非盈利分享
- ❌ 禁止：任何商业用途（销售、收费服务、商业产品内嵌等）未经授权一律禁止
- 📌 衍生作品必须保留 AGPL-3.0 协议与本非商用声明

> 项目色卡数据来自 AGPL-3.0 上游项目，故本项目采用 AGPL-3.0 以履行 copyleft 义务。

## 🙏 致谢

- [Zippland/perler-beads](https://github.com/Zippland/perler-beads) — MARD 色卡数据
- [maxcleme/beadcolors](https://github.com/maxcleme/beadcolors) — Artkal 色卡数据
- [Jett-Wu/Perler_Beads_Generator](https://github.com/Jett-Wu/Perler_Beads_Generator) — 3D 预览灵感

---

© 2026 thricenope
