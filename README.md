# ClaudeCN Windows - Claude Desktop 汉化助手

一键将 Claude Desktop 切换为中文界面的 Windows 桌面工具。

基于 Rust 开发，单文件 exe，无需安装运行时。

## 功能

- 自动检测 Claude Desktop 安装路径（MSIX 包）
- 一键汉化（注入翻译文件 + 语言白名单 + 设置 locale）
- 一键恢复（从备份还原原始文件）
- 翻译文件与 en-US.json 合并，未翻译的 key 自动回退英文
- 自动备份原始 index.js 文件，支持版本检测
- GUI 窗口界面，带状态显示和进度反馈

## 翻译覆盖率

- 前端 UI 翻译：13,800+ 条（完整覆盖 en-US 全部 key）
- 桌面菜单翻译：355 条
- 功能特性描述翻译：46 条
- 覆盖 Cowork、Connectors、Claude Code、隐私设置等全部新功能

## 使用方法

1. 从 [Releases](../../releases) 页面下载 `Claude汉化助手.exe`
2. **右键 → 以管理员身份运行**（必须，Claude 安装在受保护目录）
3. 程序会自动检测 Claude Desktop 的安装状态
4. 点击「一键汉化」即可
5. 汉化完成后 Claude Desktop 会自动重启为中文界面

如需恢复，点击「一键恢复」即可还原为英文版本。

## 工作原理

1. 自动检测 `C:\Program Files\WindowsApps\Claude_*` 安装路径
2. 使用 `takeown` + `icacls` 获取 MSIX 受保护目录的写入权限
3. 将中文翻译文件写入 Claude 的 i18n 目录（与 en-US.json 合并）
4. 在 `index-*.js` 的语言白名单中添加 `zh-CN`（唯一的 JS 修改，仅添加一个数组元素）
5. 设置 `%APPDATA%\Claude-3p\config.json` 的 `locale` 为 `zh-CN`

## 系统要求

- Windows 10/11（x64）
- Claude Desktop 已安装（MSIX 版本）
- 管理员权限

## 从源码构建

需要 Rust 工具链。

```bash
# 本机编译
cargo build --release

# 从 macOS 交叉编译
rustup target add x86_64-pc-windows-gnu
brew install mingw-w64
cargo build --release --target x86_64-pc-windows-gnu
```

## 相关项目

- [ClaudeCN (macOS)](https://github.com/Win-Hao/ClaudeCN) - macOS 版汉化助手

## 声明

本项目为社区开源工具，与 Anthropic 公司无关，非官方产品。

## 许可证

[MIT License](LICENSE)
