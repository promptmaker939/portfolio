# 毛建烨个人主页 — 部署与改造记录

> 2026-06-01 · 由 Claude Code 辅助完成

---

## 一、项目概述

| 项目 | 详情 |
|------|------|
| 网页标题 | 毛建烨 \| 独立开发者 |
| 文件 | `index.html`（单文件，内嵌 CSS + JS） |
| 风格 | 黑客终端 / 赛博朋克 |
| 特效 | 打字机动画、Canvas 粒子背景、扫描线叠加、毛玻璃卡片 |
| 功能 | 三项服务展示 + 微信联系弹窗（`MJY_Builder`） |

---

## 二、部署历程

### 2.1 方案探索（失败记录）

| 序号 | 方案 | 结果 | 失败原因 |
|------|------|------|----------|
| 1 | `surge.sh` (npx surge) | ❌ | 需要交互式邮箱注册，非交互终端无法完成 |
| 2 | GitHub Gist 匿名 API | ❌ | GitHub 不再允许未认证创建 Gist（401） |
| 3 | `cloudflared` Tunnel | ❌ | GitHub 下载链接被墙，无法获取二进制 |
| 4 | `serveo.net` SSH 隧道 | ⚠️ | 隧道建立成功但访问返回 502 |
| 5 | `bore` (npx bore-cli) | ❌ | 命令卡住无输出 |
| 6 | `pinggy.io` SSH 隧道 | ❌ | SSH 连接失败（exit code 255） |
| 7 | `expose` (npx expose-sh) | ❌ | npm 包不存在（404） |

### 2.2 半成功方案

| 方案 | 结果 | 说明 |
|------|------|------|
| `localtunnel` (npx localtunnel) | ✅ 获得 URL | `https://hungry-moons-sin.loca.lt` 可用，但首次访问需要访客输入公网 IP 验证，体验不理想 |

### 2.3 最终方案：GitHub Pages

```
https://promptmaker939.github.io/portfolio/
```

**部署步骤：**

1. **安装 GitHub CLI** — `winget install GitHub.cli` → v2.93.0
2. **安装 Git** — `winget install Git.Git` → v2.54.0
3. **登录 GitHub** — `gh auth login --web` → 账号 `promptmaker939`
4. **初始化仓库** — `git init` + `git commit`
5. **创建远端仓库** — `gh repo create portfolio --public --push`
6. **开启 Pages** — `gh api` 调用 GitHub REST API，指定 `master` 分支 `/` 根目录

**优势：**
- 永久有效，免费 HTTPS
- 推送即自动部署
- 无广告、无跳转、无需访客操作

---

## 三、主题改造：黑客绿 → 科技蓝

### 3.1 颜色映射

| 色值 | 原始（绿） | 替换（蓝） | 用途 |
|------|-----------|-----------|------|
| 主色 | `#00ff41` | `#0099ff` | CSS 变量 `--green`（核心色） |
| 主色-半透明 | `#00ff4166` | `#0099ff66` | 徽章、标签、分区标题 |
| 主色-微光 | `#00ff4188` | `#0099ff88` | CSS 变量 `--green-glow` |
| 深色 | `#00cc33` | `#0088dd` | 标语文字、提示符 `>>` |
| 中色 | `#00bb33` | `#0077cc` | 卡片描述文字 |
| 粒子/光晕 | `rgba(0, 255, 65, …)` | `rgba(0, 153, 255, …)` | 扫描线、Canvas 粒子、悬停光效、按钮发光 |

### 3.2 改动范围

- 共替换 **17 处**颜色引用
- 涉及：3 个 CSS 变量 + 14 处硬编码色值
- `replace_all` 批量替换重复值（`#00ff4166` 出现 5 次、`#00cc33` 出现 2 次、`rgba(0,255,65,0.015)` 出现 2 次）
- 其余为逐一精确替换

---

## 四、技术细节

### 4.1 文件结构

```
E:\deepseek  1\
├── index.html    # 主页面（458 行，自包含 HTML/CSS/JS）
├── DEPLOY.md     # 本文件
└── .git/         # Git 仓库
```

### 4.2 页面技术要点

- **CSS 变量体系**：`:root` 中定义 `--green`（主色）、`--green-dim`（暗色）、`--green-glow`（光晕），全局复用
- **Canvas 粒子**：根据窗口面积动态计算粒子数量 `(w*h)/14000`，支持 resize 重建
- **打字机动画**：CSS `@keyframes typing` + `steps()` 实现逐字显示
- **Toast 通知**：点击「联系我」弹出微信号（4.2 秒自动消失）
- **响应式**：600px 断点，卡片单列、按钮全宽

### 4.3 GitHub Pages 配置

```json
{
  "source": { "branch": "master", "path": "/" },
  "build_type": "legacy",
  "https_enforced": true
}
```

---

## 五、后续维护

| 操作 | 命令 |
|------|------|
| 本地修改后推送 | `git add . && git commit -m "..." && git push` |
| 查看 Pages 状态 | `gh api repos/promptmaker939/portfolio/pages` |
| 更换主题色 | 参考本文第三章颜色映射表，全局替换即可 |

---

## 六、会话时间线

```
14:10  分析 index.html，了解页面结构
14:11  尝试 surge / Gist / cloudflared / serveo / bore / pinggy — 逐一失败
14:14  安装 GitHub CLI + 登录
14:15  安装 Git，初始化仓库，创建 GitHub 仓库
14:16  开启 GitHub Pages，获得永久链接
14:17  绿色 → 蓝色主题改造（17 处替换）
14:18  推送上线，完成
```

---

*Built with Claude Code · Anthropic*
