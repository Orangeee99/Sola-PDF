# Sola PDF V0.1.2

**Sola PDF**（原「阅记PDF」）是一款面向 Windows x64 的本地 PDF 阅读、批注、文档笔记与页面整理应用，基于 [LumenPDF 0.4.0](https://github.com/jimmgreen/LumenPDF) 与 MuPDF 1.28.4 构建。

- **GitHub**：[https://github.com/Orangeee99/Sola-PDF](https://github.com/Orangeee99/Sola-PDF)
- **Gitee（国内镜像）**：[https://gitee.com/O-Orangeee/sola-pdf](https://gitee.com/O-Orangeee/sola-pdf)

## 核心功能

- **多模式阅读**：支持传统布局与简洁悬浮布局、纯净阅读、演示模式、多标签与双文档分屏、节气/暖色/暗色与自定义外观主题。
- **批注与页外便签**：支持高亮、下划线、删除线、手绘、备注、文字框、页外集中便签与按页/类型/颜色筛选。
- **文档笔记与笔记本**：内置 Markdown 文档笔记（支持侧栏停靠与独立弹窗、点击页码回跳原文），支持按目录或按文件归档保存。
- **PDF 编辑与签署**：支持段落编辑与格式调整、图片插入/替换、自定义手写/文字/图片签名与图章、页面组织、合并/拆分/压缩、涂黑、表单填写与打印预览。
- **平滑迁移**：原「阅记PDF」用户升级至 Sola PDF 后，原有设置、历史记录、阅读位置、笔记本、文档笔记、签名与图章将自动迁移。

## 下载

前往 [GitHub Releases](https://github.com/Orangeee99/Sola-PDF/releases) 或 [Gitee 发行版](https://gitee.com/O-Orangeee/sola-pdf/releases) 下载：

- `SolaPDF-0.1.2-setup.exe`（Windows x64 安装版，无需管理员权限）
- `SolaPDF-0.1.2-portable-x64.zip`（Windows x64 便携版）

## 从源码构建

1. 将仓库克隆或解压到较短的本地路径。
2. 安装 Visual Studio 2022 C++ x64 构建工具、Windows SDK、CMake 3.25 或更新版本和 Ninja。确保 `cmake`、`ninja`、`tar` 可从命令行运行。
3. 在源码目录运行 `build.bat`。脚本会校验、解包并编译 `build/deps/` 内固定版本的 MuPDF 1.28.4，随后编译应用并运行自动化测试。
4. 构建产物位于 `build/app/SolaPDF.exe`。运行 `scripts/package.ps1` 可生成便携压缩包与安装程序。

## 开源许可

Sola PDF 遵循 GNU Affero 通用公共许可证第 3 版或更新版本（AGPL-3.0-or-later）。许可证全文见 [LICENSE](LICENSE)，上游版权声明随源码保留。

- **MuPDF 1.28.4**：AGPL-3.0，组件声明见 `notices/MuPDF/`。
- **LUMENUI**：MIT 许可证，见 `third_party/LUMENUI/LICENSE` 与 `notices/LUMEN-MIT.txt`。
- **Paper Shaders**：Apache-2.0 许可证，见 `notices/PaperShaders/`。
- **LumaText**：MIT 许可证，SDK 声明见 `third_party/LUMENUI/third_party/lumatext/licenses/`，上游仓库见 [jimmgreen/lumatext](https://github.com/jimmgreen/lumatext)。
