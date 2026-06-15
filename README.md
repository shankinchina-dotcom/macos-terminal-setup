# 🎨 macOS 终端美化教程

> **iTerm2 + tmux + powerlevel10k + Catppuccin Mocha** 完整安装配置指南

---

## 📋 组件总览

| 组件 | 说明 |
|------|------|
| **iTerm2** | macOS 终端模拟器，支持 256 色、分屏、热键 |
| **tmux** | 终端多路复用器，会话保持、分屏管理 |
| **oh-my-zsh** | Zsh 配置框架，管理插件和主题 |
| **powerlevel10k** | Zsh 主题，实时显示路径、Git 状态、执行时间 |
| **zsh-autosuggestions** | 命令自动建议（灰色提示，→ 键补全） |
| **zsh-syntax-highlighting** | 命令语法高亮（绿色=有效，红色=无效） |
| **Catppuccin Mocha** | 暗色调配色方案，统一 iTerm2、tmux、p10k 视觉 |
| **Meslo Nerd Font** | 图标字体，powerlevel10k 图标显示所必需 |

---

## 🚀 安装步骤

### 第一步：安装 Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

验证：

```bash
brew --version
```

### 第二步：安装 iTerm2

```bash
brew install --cask iterm2
```

### 第三步：安装 tmux

```bash
brew install tmux
```

> 💡 **什么是 tmux？** tmux 让你在一个终端窗口里管理多个会话和分屏。即使关闭终端窗口，程序也会继续运行，重新连接后一切如初。

### 第四步：配置 oh-my-zsh + powerlevel10k

#### 4.1 安装 oh-my-zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

#### 4.2 安装 powerlevel10k 主题

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
```

#### 4.3 安装插件

```bash
# zsh-autosuggestions
git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions \
  ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# zsh-syntax-highlighting
git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting.git \
  ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

#### 4.4 配置 ~/.zshrc

```bash
# p10k instant prompt (必须在文件最顶部)
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"

# 插件列表
plugins=(git z zsh-autosuggestions zsh-syntax-highlighting extract web-search copypath copyfile sudo)

source $ZSH/oh-my-zsh.sh

# 加载 p10k 配置
[[ ! -f ~/.p10k.zsh ]] || source ~/.p10k.zsh
```

> ⚠️ 首次执行 `source ~/.zshrc` 时会自动启动 **p10k 配置向导**，按提示选择样式即可。

### 第五步：Catppuccin Mocha 配色

#### 5.1 iTerm2 配色

```bash
curl -o ~/Downloads/Catppuccin-Mocha.itermcolors \
  https://raw.githubusercontent.com/catppuccin/iterm/main/colors/catppuccin-mocha.itermcolors
```

然后在 iTerm2 中导入：
1. iTerm2 → **Settings** → **Profiles** → **Colors**
2. 右下角 **Color Presets...** → **Import...**
3. 选择下载的 `Catppuccin-Mocha.itermcolors`
4. 再次点击 **Color Presets...** → 选中 **Catppuccin-Mocha**

#### 5.2 powerlevel10k 配色

本仓库提供了 `p10k.zsh` 配置文件，已使用 Catppuccin Mocha 色系：

| 元素 | 颜色 | 色值 |
|------|------|------|
| 目录路径 | Blue | `#89b4fa` |
| Git 分支 | Mauve | `#cba6f7` |
| Git 干净 | Green | `#a6e3a1` |
| Git 脏 | Yellow | `#f9e2af` |
| 提示符 | Mauve | `#cba6f7` |
| 错误状态 | Red | `#f38ba8` |

```bash
cp p10k.zsh ~/.p10k.zsh
```

#### 5.3 tmux 配色

本仓库提供了 `tmux.conf` 配置文件，已配置 Catppuccin Mocha 配色 + 优化快捷键。

```bash
cp tmux.conf ~/.tmux.conf
```

### 第六步：安装 Meslo Nerd Font 字体

```bash
mkdir -p ~/Library/Fonts
curl -o ~/Library/Fonts/"MesloLGS NF Regular.ttf" \
  "https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Regular.ttf"
curl -o ~/Library/Fonts/"MesloLGS NF Bold.ttf" \
  "https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold.ttf"
```

在 iTerm2 中设置字体：
1. iTerm2 → **Settings** → **Profiles** → **Text**
2. **Font** → 选择 **MesloLGS NF**
3. 推荐字号：13-14px

### 第七步：生效验证

```bash
source ~/.zshrc
brew --version    # Homebrew 版本
tmux -V           # tmux 版本
echo $ZSH_THEME   # 应输出 powerlevel10k/powerlevel10k
```

---

## ⌨️ 日常使用速查

### Shell 增强命令

| 命令/快捷键 | 功能 |
|-------------|------|
| `z 目录名` | 智能跳转到常用目录 |
| `x 压缩包` | 解压任意格式压缩包 |
| `copypath` | 复制当前目录绝对路径 |
| `google 关键词` | 浏览器打开 Google 搜索 |
| **→ 方向键** | 接受 zsh-autosuggestions 建议 |
| **Ctrl+E** | 接受整行建议 |
| **Esc Esc** | 行首按两下 ESC，补上 sudo |

### tmux 快捷键 (prefix: Ctrl-a)

| 快捷键 | 功能 |
|--------|------|
| `Ctrl-a \|` | 水平分屏 |
| `Ctrl-a -` | 垂直分屏 |
| `Alt+h/j/k/l` | 在 pane 之间切换 |
| `Alt+Shift+h/j/k/l` | 调整 pane 大小 |
| `Ctrl-a r` | 重新加载 tmux 配置 |
| `Ctrl-a d` | 断开会话（程序继续运行） |
| `Ctrl-a c` | 新建窗口 |
| `Ctrl-a 1/2/3` | 跳到指定窗口 |
| `Ctrl-a x` | 关闭当前 pane |

### tmux 会话管理

```bash
tmux new -s dev          # 创建名为 dev 的会话
tmux attach -t dev       # 重新连接到 dev 会话
tmux ls                  # 列出所有会话
tmux kill-session -t dev # 删除 dev 会话
```

### 典型工作流

```bash
# 1. 进入项目，创建会话
cd ~/my-project
tmux new -s work

# 2. 左右分屏：一边写代码，一边看日志
Ctrl-a |                 # 垂直分屏（左右）
# 左 pane 用 vim，Alt+l 切到右 pane
# 右 pane 跑 tail -f log

# 3. 下班断开会话，程序继续运行
Ctrl-a d

# 4. 第二天恢复
tmux attach -t work      # 分屏布局、程序状态原封不动
```

---

## 📁 本仓库文件

| 文件 | 用途 |
|------|------|
| `README.md` | 本教程 |
| `p10k.zsh` | powerlevel10k 主题配置（Catppuccin Mocha 配色） |
| `tmux.conf` | tmux 配置（Catppuccin Mocha 配色 + 快捷键） |
| `Catppuccin-Mocha.itermcolors` | iTerm2 Catppuccin Mocha 配色文件 |

---

## 📄 飞书文档

完整教程也在飞书文档中：https://my.feishu.cn/docx/BFEOdoPOWoYHpex97LKcxXIznue
