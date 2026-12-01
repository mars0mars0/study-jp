# GitHub Pages 发布指南 — 片假名七日训练营

> [!info] 这份文档做什么
> 本目录已经准备好发布所需的全部文件，按下面步骤操作，就能得到一个免费、公开、手机电脑随时可访问的链接。
> 全程不需要买服务器，GitHub Pages 对个人公开仓库免费。

---

## 一、目录里的文件

| 文件 | 作用 |
|------|------|
| `index.html` | 网页本体，GitHub Pages 会把它作为首页 |
| `.nojekyll` | 空文件，告诉 GitHub 跳过 Jekyll 处理，保证页面原样发布 |

> [!warning] 不要重命名 `index.html`
> GitHub Pages 默认首页就是 `index.html`，改名会导致访问首页时出现 404。

---

## 二、操作流程（网页操作，不用敲命令）

```mermaid
flowchart TD
    A[注册/登录 GitHub] --> B[新建仓库 New repository]
    B --> C["仓库名填 katakana-7day<br/>选 Public，不要勾 README"]
    C --> D[上传 index.html 和 .nojekyll]
    D --> E[进入 Settings → Pages]
    E --> F["Source 选 Deploy from a branch<br/>Branch 选 main，目录选 / root"]
    F --> G[等待几分钟，出现访问链接]
    G --> H[手机浏览器打开验证]
```

### 步骤 1 — 新建仓库

1. 打开 <https://github.com>，登录（没有账号就先注册，邮箱验证即可，免费）。
2. 点右上角 **`+`** → **New repository**。
3. 填写：
   - **Repository name**：`katakana-7day`（可自定义，但记住这个名字）
   - **Description**：可选，随便写一句
   - 选 **Public**（免费方案要求公开仓库）
   - **不要**勾选 "Add a README file" 等任何初始化选项
4. 点 **Create repository**。

### 步骤 2 — 上传文件

在新建好的仓库页面：

1. 点 **Add file** → **Upload files**。
2. 把本目录里的 `index.html` 和 `.nojekyll` 两个文件拖进去。
   - `.nojekyll` 是隐藏文件，在访达里按 `Cmd + Shift + .` 可显示。
   - 如果上传后没看到它，可跳过——页面本身不依赖 Jekyll，影响不大。
3. 点 **Commit changes**。

### 步骤 3 — 开启 Pages

1. 在仓库页面点 **Settings** 标签。
2. 左侧菜单点 **Pages**。
3. 找到 **Build and deployment**：
   - **Source** 选 `Deploy from a branch`
   - **Branch** 选 `main`，右边目录选 `/ (root)`
   - 点 **Save**
4. 等 1–3 分钟刷新页面，顶部会出现一条绿色提示，并给出访问地址。

### 步骤 4 — 你的访问地址

地址格式是：

```
https://你的GitHub用户名.github.io/katakana-7day/
```

把 `你的GitHub用户名` 换成你注册时用的用户名，把 `katakana-7day` 换成你建的仓库名。
把这个链接发到手机上打开即可验证。

> [!tip] 想用更短的网址？
> 如果建一个名字叫 `用户名.github.io` 的仓库（用户名就是你的账号名），把 `index.html` 放进去，
> 访问地址就变成 `https://用户名.github.io/`，更短更正式。适合做个人主页。

---

## 三、以后怎么更新内容

```mermaid
flowchart LR
    A[本地改好 HTML] --> B[仓库里上传覆盖 index.html]
    B --> C[Commit changes]
    C --> D[等 1-2 分钟自动重新发布]
    D --> E[链接不变，内容已更新]
```

在 GitHub 仓库里点进 `index.html` → 点铅笔图标编辑，或者重新 **Upload files** 覆盖旧文件，
提交后 Pages 会自动重新构建。**链接始终不变**，别人收藏的地址不会失效。

---

## 四、常见问题

> [!question] 打开链接是 404？
> 1. 确认文件名是 `index.html`（全小写，没有多余空格）。
> 2. 确认文件在仓库根目录，不是某个子文件夹里。
> 3. 确认 Settings → Pages 里 Branch 选的是 `main` / `(root)`。
> 4. 刚开启时等几分钟再试。

> [!question] 仓库必须是 Public 吗？
> 免费方案下是的。Private 仓库开 Pages 需要付费账户。内容本身不会公开给陌生人以外的人——
> 但**任何拿到链接的人都能访问**，所以不要放敏感信息。

> [!question] 国内访问慢？
> GitHub Pages 在国内速度不稳定，没有加速。如果访问太慢，可以改用 Cloudflare Pages（拖拽上传，国内速度略好）。

---

## 五、方案对比回顾

| 方案 | 费用 | 国内速度 | 适合 |
|------|------|----------|------|
| WorkBuddy 内置发布 | 免费 | 可用 | 快速分享、单页面 |
| GitHub Pages | 免费 | 偶尔偏慢 | 长期管理、多站点、要自定义域名 |
| Cloudflare Pages | 免费额度充足 | 不稳定 | 拖拽上传、不想用命令行 |

> [!note] 文件多了怎么办
> 一个 GitHub 仓库就是一个站点。以后你有多个互不相关的 HTML 项目，
> 就建多个仓库，每个仓库独立开启 Pages，互不干扰。
