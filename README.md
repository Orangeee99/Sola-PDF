<div align="center">

# Sola PDF

**轻快、纯粹、全本地的 Windows PDF / OFD 阅读、批注与 Markdown 深度笔记工作台**

[![Release](https://img.shields.io/github/v/release/Orangeee99/Sola-PDF?style=flat-square&color=8b4c33&label=最新版本)](https://github.com/Orangeee99/Sola-PDF/releases/latest)
[![Platform](https://img.shields.io/badge/平台-Windows%20x64-4a6b5d?style=flat-square)](https://github.com/Orangeee99/Sola-PDF/releases/latest)
[![Stack](https://img.shields.io/badge/内核-C%2B%2B20%20%2B%20MuPDF%201.28.4-6e5a49?style=flat-square)](#从源码构建)
[![Privacy](https://img.shields.io/badge/隐私-100%25%20本地离线%20·%20零广告零账号-3b6e5c?style=flat-square)](#为什么选择-sola-pdf)
[![License](https://img.shields.io/badge/开源协议-AGPL--3.0-555555?style=flat-square)](LICENSE)

[立即下载 V0.1.3](https://github.com/Orangeee99/Sola-PDF/releases/latest) · [官网主页](https://orangeee99.github.io/Sola-PDF/) · [Gitee 国内镜像](https://gitee.com/O-Orangeee/sola-pdf/releases) · [更新日志](https://github.com/Orangeee99/Sola-PDF/releases/tag/v0.1.3)

<br/>

<img src="docs/images/hero-annotation.png" alt="Sola PDF 阅读、目录与页外便签批注" width="96%" />

*左侧多级目录 · 多样化专业批注 · 右侧页外集中便签与精准彩色引线 · 温暖护眼阅读体验*

</div>

---

## 为什么选择 Sola PDF？

市面上的 PDF 工具要么臃肿弹窗、动辄收费订阅，要么只管“看”不管“记”。**Sola PDF**（原「阅记PDF」）采用原生 **C++20 + Direct2D (LUMENUI) + MuPDF 1.28.4** 打造，将 **PDF 深度阅读、国标 OFD 预览、PDF 编辑整理与所见即所得 Markdown 笔记** 融为一体：

| 核心优势 | 具体体验 |
| :--- | :--- |
| **极速轻快 · 纯原生架构** | 安装包仅约 **25 MB**，冷启动极快、大文档秒开，告别 Electron 内存占用与启动卡顿。 |
| **100% 本地 · 零广告零订阅** | 不强制登录、无广告弹窗、无云端上传，所有 PDF、批注、笔记与签名完全保存在本地磁盘。 |
| **阅读 × 笔记无缝联动** | 内置 **Milkdown (Crepe)** 所见即所得 Markdown 编辑器，支持公式、流程图、大纲目录与 `[第 N 页]` 一键回跳原文。 |
| **页外便签 · 审阅一目了然** | 所有高亮、删除线、便签与手绘注释自动汇总到页面右侧边缘并用彩色引线精准指向原文，告别遮挡正文。 |
| **同文件拆分对照** | 同一份合同、论文或教材支持左右分屏独立滚动与缩放，一边看正文条款、一边查附录索引。 |
| **开箱原生支持 OFD** | 内置 C++ 原生 OFD 只读引擎，电子发票与公文含 GM/T 0031 电子印章即开即看，一键「另存为 PDF」。 |

---

## 核心功能一览

### 1. PDF × Markdown 文档笔记深度联动（停靠 / 悬浮 / 独立窗三态切换）

一边精读 PDF，一边在右侧停靠栏、可自由拖动的悬浮卡片或副屏独立窗口中撰写结构化 Markdown 笔记：
- **完整富排版**：支持多级标题、字体颜色、背景高亮、代码块、表格、任务清单、**LaTeX 数学公式**与 **Mermaid 流程图**。
- **页码双向锚点**：一键插入 `[第 N 页]` 胶囊，点击即可瞬时跳回对应的 PDF 页面。
- **为阅读优化的细节**：支持拖动笔记栏至最多**屏幕一半宽度**、点击顶部「大纲」快速跳转笔记章节、底部单行自适应工具栏，并可在「设置 → 扩展」自定义正文/标题字号与 PDF 嵌入笔记缩放比例。

<div align="center">
  <img src="docs/images/feature-notes.png" alt="Sola PDF 文档笔记：右侧停靠与悬浮卡片" width="96%" />
</div>

---

### 2. 内置所见即所得 Markdown 编辑器

除了依附于 PDF 的文档笔记，Sola PDF 还可以直接作为清爽的本地 Markdown 编辑器使用：
- 支持在主页「笔记本」中一键新建或打开独立 `.md` 文件，与 PDF 标签页同窗管理、同屏对照。
- 底部居中自适应编辑工具栏（最左「大纲」、最右「添加到笔记本」），右下角一键切换纯文本「源码模式」，并支持在设置中自由定制工具栏位置与显示按钮。

<div align="center">
  <img src="docs/images/feature-markdown.png" alt="Sola PDF 内置 Milkdown Markdown 编辑器" width="96%" />
</div>

---

### 3. 同文件拆分对照查看

读长合同、学术论文、工程规范或教材时，无需反复来回翻页——一键开启**同文件拆分视图**，左右两栏独立翻页与缩放（也支持两个不同文件同屏对照）。

<div align="center">
  <img src="docs/images/feature-split-compare.png" alt="Sola PDF 同文件拆分对照视图" width="96%" />
</div>

---

### 4. PDF 正文编辑、签署与页面网格整理

覆盖日常办公与审阅高频编辑需求，不依赖云端转换：
- **正文与图像**：段落文字直接编辑（字号/字体/颜色/对齐实时调整）、插入/替换/拉伸图片。
- **签署与处理**：自定义手写/文字/图片签名与图章写入正文、表单填写、敏感内容涂黑、AES-256 加密与去密、合并/拆分/压缩与导出高清图片。
- **页面网格总览**：多页缩略图矩阵一目了然，支持拖拽重排、批量旋转、插入空白页/PDF、提取与删除选中页。

<div align="center">
  <img src="docs/images/feature-pdf-edit.png" alt="Sola PDF 正文段落编辑与页面网格整理" width="96%" />
</div>

---

### 5. 本地「笔记本」与视觉封面主页

把分散在电脑各处的 PDF 资料与 Markdown 笔记收拢到一个清爽的个人知识工作台：
- **最近打开**：视觉封面墙直观呈现近期文档与页数进度，支持固定常用文档与即时筛选。
- **本地笔记本**：按项目/学科分组与标签管理 PDF 和 `.md` 文件，支持一键归档副本到笔记本文件夹；移出笔记本时可安全同步清理库内副本，绝不误删外部原文件。

<div align="center">
  <img src="docs/images/feature-home-notebook.png" alt="Sola PDF 主页笔记本与最近打开封面墙" width="96%" />
</div>

---

### 6. 更多实用特性

- **原生 OFD 阅读引擎**：直接打开国标 OFD 电子发票与公文，还原矢量字形、中文字体映射与 GM/T 0031 电子印章，支持搜索复制与一键「另存为 PDF」。
- **选中文字一键添加书签**：选中 PDF 任意标题文字，悬浮条与右键菜单一键生成目录书签。
- **多样阅读模式与视觉主题**：支持传统 / 简洁悬浮双布局、纯净阅读、演示模式、朗读、浅色 / 暖色护眼 / 暗色与自定义配色方案。
- **多格式直接打开与合并**：拖入 Word、Excel、PPT、TXT 或图片即可自动转换为 PDF 查看或批量合并。

---

## 下载与安装（Windows x64）

前往 [GitHub Releases](https://github.com/Orangeee99/Sola-PDF/releases/latest) 或 [Gitee 发行版](https://gitee.com/O-Orangeee/sola-pdf/releases) 获取最新 **V0.1.3** 版本（均已默认内置 Milkdown 高级 Markdown 编辑器，无需额外下载扩展）：

| 版本 | 文件名 | 大小 | 适用场景 |
| :--- | :--- | ---: | :--- |
| **安装版（推荐）** | `SolaPDF-0.1.3-setup.exe` | 25.18 MiB | 一键按当前用户安装（无需管理员权限），支持右键菜单与文件关联 |
| **便携版** | `SolaPDF-0.1.3-portable-x64.zip` | 31.19 MiB | 解压即用，适合 U 盘或绿色软件管理 |

> **老用户平滑迁移**：原 **阅记PDF（YuejiPDF）** 与 **Sola PDF V0.1.2** 用户直接升级安装后，原有设置、历史记录、阅读位置、笔记本、文档笔记、签名与图章均会自动保留与迁移，同时支持软件内自动检查更新。

---

## 从源码构建

1. 将仓库克隆或解压到较短的本地路径（建议不含中文或空格）。
2. 安装 Visual Studio 2022 C++ x64 构建工具、Windows SDK、CMake 3.25+ 与 Ninja，确保 `cmake`、`ninja`、`tar` 可从命令行运行。
3. 在源码目录运行 `build.bat`，脚本将自动校验并构建固定版本的 MuPDF 1.28.4，随后编译主程序并运行测试。
4. 构建产物位于 `build/app/SolaPDF.exe`；运行 `scripts/build_md_extension.ps1` 与 `scripts/package.ps1` 可生成便携压缩包与 Inno Setup 安装程序。

---

## 开源许可与致谢

Sola PDF 基于 [LumenPDF 0.4.0](https://github.com/jimmgreen/LumenPDF) 演进开发，遵循 **GNU Affero 通用公共许可证第 3 版或更新版本（AGPL-3.0-or-later）**。许可证全文见 [LICENSE](LICENSE)，上游版权声明随源码与发行包完整保留：

- **MuPDF 1.28.4**：AGPL-3.0，组件声明见 `notices/MuPDF/`
- **LUMENUI**：MIT 许可证，见 `third_party/LUMENUI/LICENSE` 与 `notices/LUMEN-MIT.txt`
- **Paper Shaders**：Apache-2.0 许可证，见 `notices/PaperShaders/`
- **LumaText**：MIT 许可证，见 [jimmgreen/lumatext](https://github.com/jimmgreen/lumatext)
- **Milkdown (Crepe)**：MIT 许可证，驱动内置所见即所得 Markdown 编辑器
