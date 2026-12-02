# heyating-hci 网站

这是一个由 GitHub Pages 托管的静态研究网站。

## 页面结构

- `index.html` 已恢复为原来的极简首页，包含“工作项目加载中”和眨眼表情
- `history.html` 是历史项目集合
- `micro-drama-study.html` 是 Generative AI in Micro-Drama 的归档项目记录
- `vtuber-identity-study.html` 是 VTuber 项目记录
- `styles.css` 管理全部排版和响应式样式
- `script.js` 管理复制邮箱、年份和图片弹窗
- `site-config.js` 保存联系邮箱
- `assets/` 保存网站图片
- `backups/homepage-2026-11-11/` 完整保留更新前的首页和依赖文件，包含原来的眨眼表情

## 原首页备份

原首页保存在 `backups/homepage-2026-11-11/index.html`，其中的样式、脚本、图片和导航页面也已一并保留。该备份没有加入顶栏的历史项目列表。

2026 年 12 月 2 日，Generative AI in Micro-Drama 已移入历史，根目录的 `index.html` 已从该备份完整恢复。现有样式和脚本继续供首页与历史项目共用，无需覆盖。

## 修改邮箱

打开 `site-config.js`，修改这一行即可。

```js
contactEmail: "renkeho21@gmail.com",
```

## 修改文字

首页文字在 `index.html`。

历史列表文字在 `history.html`。

VTuber 项目详情在 `vtuber-identity-study.html`。

Generative AI in Micro-Drama 项目详情在 `micro-drama-study.html`，状态为已归档。更新时请保持历史记录语境，不添加进行中的招募入口。

修改完成后提交到 `main` 分支。GitHub Pages 通常会在几分钟内更新。

## 增加历史项目

1. 复制 `vtuber-identity-study.html`，并改成新的文件名。
2. 替换页面中的项目标题、年份、状态、所属和正文。
3. 把项目预览图放进 `assets/`。
4. 在 `history.html` 中复制一份 `<article class="archive-card">`。
5. 修改卡片图片、标题、摘要和详情页链接。
6. 更新 `PROJECTS` 后面的数量，目前为 `02`。

如果项目仍在招募，不要放进历史。可以先在首页增加一个当前项目入口。项目结束后再移动到历史，并明确写上“招募结束”。

## 本地预览

在项目文件夹中运行下面的命令。

```powershell
python -m http.server 4173
```

然后打开 `http://127.0.0.1:4173/`。

## 发布

在 GitHub 仓库中提交文件后，进入 `Settings`，再进入 `Pages`。确认发布来源是 `main` 分支和根目录。

网站地址为：

https://renke21.github.io/Data-Research-Network-hyt/
