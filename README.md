# macOS UI Design Skill

为 Qoder 打造的 macOS 风格 UI 设计系统，包含完整的设计 token、组件模式和动画规范。

## 特性

### 双主题支持
- **深色主题**：基于 Catppuccin Mocha 配色方案，柔和的紫色调
- **浅色主题**：基于 Apple 系统颜色，原生 macOS 观感
- 一键切换，平滑过渡动画

### 设计 Token
- 完整的颜色系统（背景、边框、文字、强调色、状态色）
- 统一的圆角规范（6px / 8px / 12px）
- 排版系统（Inter + Noto Sans SC + JetBrains Mono）
- 阴影和动效规范

### macOS 原生组件
- **标题栏**：44px 高度，红绿灯按钮（关闭/最小化/全屏）
- **工具栏**：34x34px 透明按钮，hover 上浮效果
- **状态栏**：26px 高度，强调色背景
- **分隔条**：可拖拽，圆点手柄
- **面板头部**：11px 大写字母标签（Finder/Xcode 风格）

### 动画系统
- 标准缓动：`cubic-bezier(0.4, 0, 0.2, 1)`
- Hover 上浮：`translateY(-1px)`
- 菜单入场：淡入 + 位移

## 安装

```bash
# 克隆到 Qoder skills 目录
git clone https://github.com/你的用户名/macos-ui-design-skill.git ~/.qoder-cn/skills/macos-ui-design
```

安装后重启 Qoder 会话，或运行 `/skills reload`。

## 使用

### 自动触发

当你要求创建以下类型的界面时，会自动应用此设计系统：
- 桌面风格的 Web 应用（编辑器、IDE、仪表盘）
- 需要 macOS 窗口装饰的 UI（标题栏、红绿灯按钮）
- 需要深色/浅色双主题的项目
- 带有侧边栏、工具栏、状态栏的布局

### 手动调用

```
/macos-ui-design
```

### 示例场景

**场景 1：创建代码编辑器**
> "帮我写一个代码编辑器，要有侧边栏文件树和预览面板"

AI 会自动应用：
- 44px 标题栏 + 红绿灯按钮
- 260px 侧边栏（`--sidebar-bg`）
- 可拖拽分隔条
- 26px 状态栏（`--accent` 背景）

**场景 2：创建仪表盘**
> "做一个数据仪表盘，要深色主题"

AI 会自动应用：
- Catppuccin Mocha 配色
- 卡片式布局（`--radius-lg: 12px`）
- 精致的阴影和过渡动画

## 设计系统预览

### 深色主题（Catppuccin Mocha）

```
背景色：#1e1e2e（主）/ #181825（侧边栏）
边框色：#313244
文字色：#cdd6f4（主）/ #6c7086（次要）
强调色：#89b4fa（蓝色）
成功色：#a6e3a1（绿色）
错误色：#f38ba8（红色）
```

### 浅色主题（Apple System）

```
背景色：#ffffff（主）/ #f5f5f7（侧边栏）
边框色：#d1d1d6
文字色：#1d1d1f（主）/ #86868b（次要）
强调色：#007aff（系统蓝）
成功色：#34c759（绿色）
错误色：#ff3b30（红色）
```

### 组件示例

#### 标题栏
```
┌─────────────────────────────────────────┐
│ ● ● ●  App Title                        │
└─────────────────────────────────────────┘
  44px 高度，红绿灯按钮，user-select: none
```

#### 工具栏按钮
```css
.toolbar-btn {
  width: 34px;
  height: 34px;
  border-radius: 8px;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}
.toolbar-btn:hover {
  background: var(--hover);
  transform: translateY(-1px);
}
```

#### 状态栏
```
┌─────────────────────────────────────────┐
│ ✓ 就绪                    Mermaid v11  │
└─────────────────────────────────────────┘
  26px 高度，--accent 背景，白色文字
```

## 实际项目效果

### Mermaid 流程图编辑器

使用此设计系统构建的 Mermaid 编辑器：

![深色主题 - Mermaid 编辑器](static/images/case1.png)

**深色模式**
- 柔和的紫色调背景（Catppuccin Mocha）
- 蓝色强调色按钮（#89b4fa）
- 代码编辑器使用 JetBrains Mono
- 预览区白色卡片 + 阴影

![浅色主题 - Mermaid 编辑器](static/images/case​2.png)

**浅色模式**
- Apple 系统蓝强调色（#007aff）
- 原生 macOS 观感
- 平滑的主题切换动画

### Code Manager

完整的代码管理应用：
- 260px 侧边栏文件树
- 可拖拽分隔条
- 标签页系统（顶部圆角）
- 状态栏显示文件信息

## 技术细节

### 字体栈
```css
font-family: 'Inter', 'Noto Sans SC', -apple-system, BlinkMacSystemFont, 
             'Segoe UI', Roboto, sans-serif;
```

### 字体平滑
```css
-webkit-font-smoothing: antialiased;
-moz-osx-font-smoothing: grayscale;
```

### 滚动条（macOS Overlay 风格）
```css
::-webkit-scrollbar { width: 10px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb {
  background: var(--border);
  border-radius: 5px;
  border: 2px solid transparent;
  background-clip: padding-box;
}
```

## 文件结构

```
macos-ui-design/
├── SKILL.md                      # 技能定义
├── README.md                     # 本文档
├── references/
│   └── design-tokens.md          # 完整设计 token 参考
└── static/
    └── images/                   # 示例截图
        ├── case1.png             # 深色主题示例
        └── case2.png             # 浅色主题示例
```

## 扩展

如需添加新组件或修改设计 token，编辑 `references/design-tokens.md`。

## 许可证

修改版 MIT 许可证 - 禁止 Anthropic（Claude）及其员工使用。详见 [LICENSE](LICENSE) 文件。
