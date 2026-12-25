# xThingLink-neonMiraTheme

Mira 荧光主题 · xThingLink-neon 霓虹主题

A neon cyberpunk theme plugin for [Mira](https://mirasim.ai): deep-space dark base, magenta × cyan neon accents, a liquid animated background with a beam running light, and a faint grid behind the conversation. Theme only — no pages, functions, permissions or network access.

![xThingLink-neon](pro.mira/assets/cover.png)

## 这是什么

`xThingLink-neon` 是一个 **Mira 主题插件**（Agent Plugins 1.0 包），只包含一份主题数据：

| 文件 | 说明 |
|---|---|
| `plugin.json` | 插件清单（名称 `xthinglink-neon`，版本 `1.0.0`，分类 `appearance`） |
| `pro.mira/themes/xthinglink-neon.json` | 主题本体：`label`、`family`、`colors`、`style`、`tokens`、`motion`、`images` |
| `pro.mira/assets/nexus-still.jpg` | 液态动效背景的静态底图（1920×1080） |
| `pro.mira/assets/nexus-grid.png` | 对话区背景网格（48×48 平铺） |
| `pro.mira/assets/icon.png` / `cover.png` | 插件图标与市场封面 |

主题 id：`xthinglink-neon--xthinglink-neon`（`<插件名>--<主题文件名>`），在 Mira 中显示为 **xThingLink-neon**。

### 主题内容

- **色板**：底色 `#0d0d1a`，面板 `#111122` / `#1a1a2e`，主色洋红 `#ff006e`，点缀青色 `#00e5ff`，成功绿 `#39ff14`，警告琥珀 `#ffc857`；含终端 16 色与语法高亮色。
- **风格**：`corners: standard`、`depth: flat`、`bubble: square`。
- **动效**：`scene: liquid`（颜色 `#07070f` → `#ff2d8a` → `#4b1596`，速度 0.38，静态底图 `nexus-still.jpg`）、`run: beam`（运行时光束）、`pointer: light`、`select: liquid`、`message: rise`、`switch: reveal`。
- **对话区背景**：`nexus-grid.png` 以 6% 大小平铺、不透明度 0.9。
- **仅深色**：`family: dark`，不含浅色版本；`跟随系统` 的浅色槽位仍使用 Mira 自带浅色主题。

## 安装

### 方式一：从 Mira 市场安装（上架审核通过后）

在 设置 › 插件 › Mira plugins 中搜索 **xThingLink-neon**（条目 `woohey.xthinglink-neonmiratheme`），或直接安装 `woohey.xthinglink-neonmiratheme@mira`。

> 市场由 Mira 团队人工审核每个版本，审核通过前可能搜不到或无法安装。

### 方式二：从 Git 地址安装（无需审核，仅自己可见）

设置 › 插件 › Mira plugins 标签页 › Add your own（添加自己的） › Add from Git，填入：

```
woohey/xThingLink-neonMiraTheme
```

### 方式三：从本地文件夹安装

```sh
git clone https://github.com/woohey/xThingLink-neonMiraTheme.git
```

然后在 设置 › 插件 › Mira plugins › Add your own › Add from local folder 选择克隆下来的文件夹（仓库根目录即插件包，无需构建）。

### 启用主题

安装后在 设置 › 外观与语言 的深色主题列表里选择 **xThingLink-neon**；也可以用命令行：

```sh
mirasim ui-cli theme use xthinglink-neon--xthinglink-neon
```

卸载插件时主题随之移除；主题不能从外观选择器或 `ui-cli theme set` 中删除或覆盖。

## 兼容性说明

- 需要支持插件主题（`extensions["pro.mira"].contributes.themes`）的 Mira 版本；已在 Mira 0.0.924 上验证显示效果。
- 主题只使用了 `themes/README.md` 列出的设计令牌，`plugin check` 无警告。
- 动效名称（`liquid` / `beam` / `light` / `rise` / `reveal`）在较旧的 Mira 上会被忽略，主题仍可正常加载。

## 许可

仓库暂未声明开源许可（未附 `LICENSE`）。如需转载、修改或再分发，请先通过 Issue 联系作者。
