# PrintKit · 印刷设计助手

快速计算成品尺寸、制作稿像素、出血及安全区域。

Calculate trim dimensions, artwork pixels, bleed and safe areas.

**v0.1.0 · MIT · Local-first**

## 快速开始 / Quick start

下载源码后双击 `index.html`，使用现代浏览器打开。无需安装依赖、注册或联网。可点击 English / 中文切换界面。

Download the repository and open `index.html` in a modern browser. No installation, account or network connection required. Toggle English / 中文 in the header.

## 功能 / Features

- mm、cm、in、px 与 PPI 换算 / Unit and PPI conversion.
- 常用尺寸、出血、安全区、缩尺制作 / Presets, bleed, safe inset and artwork scale.
- 成品有效 PPI、CSV 与 SVG 参考线 / Effective final PPI, CSV and SVG guides.

公式 / Formula: artwork pixels = round((trim mm + 2 × bleed mm) / scale × PPI / 25.4). Effective final PPI = artwork PPI / scale.

限制 / Limits: SVG 为示意参考层，需印厂确认实际规格；不生成可直接交印的 PDF 或 ICC 配置。 / Guides are not press-ready artwork; confirm requirements with the printer.

## 隐私 / Privacy

所有输入均在浏览器内处理，不发送到服务器。 / Inputs are processed in the browser; no data is sent to a server.

## 贡献 / Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). MIT license, see [LICENSE](LICENSE).
