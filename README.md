# LinkHub · 开发与效率资源导航

一个纯静态的链接聚合页：分类筛选、多关键词搜索、深浅色切换，全部塞在一个 `index.html` 里，改数据就是改一个数组。

线上地址（开启 Pages 后）：`https://<你的用户名>.github.io/link-hub/`

## 特性

- **单文件**：HTML + CSS + JS 全部内联，不装依赖、不跑构建，双击也能用
- **数据驱动**：所有链接写在 `index.html` 底部的 `LINKS` 数组，加一行就多一个卡片
- **搜索**：按 `/` 聚焦搜索框，支持多关键词（空格分隔），会匹配名称、描述、域名、标签、分类
- **分类**：卡片按 `cat` 字段分组筛选，分类名和数量自动统计
- **深色模式**：默认跟随系统，手动切换后记在 localStorage
- **响应式**：宽屏三到四列，窄屏自动收成一列
- **链接体检**：`.github/workflows/links.yml` 每周自动跑一遍 lychee，失效链接会开 issue 提醒

## 本地打开

直接双击 `index.html`，或者在目录里起一个静态服务：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 怎么加一条链接

打开 `index.html`，找到 `const LINKS = [`，按格式加一行：

```js
{ name: "站点名", url: "https://example.com/", desc: "一句话说明它能干什么。", tags: ["标签一", "标签二"], cat: "dev" },
```

`cat` 取值：`dev` 开发 / `design` 设计 / `tools` 效率工具 / `ai` AI / `learn` 学习 / `read` 阅读。

想加新分类，改两处：

1. `CATS` 里加 `新key: "显示名"`；
2. `COLORS` 里加 `新key: ["#起始色", "#结束色"]`，卡片头像的渐变色就从这里取。

## 部署到 GitHub Pages

1. 新建仓库 `link-hub`，公开（Public）即可；
2. 把本目录的文件推到 `main` 分支；
3. 仓库 **Settings → Pages → Build and deployment**，Source 选 `Deploy from a branch`，Branch 选 `main` / `/ (root)`，保存；
4. 等一两分钟，访问 `https://<你的用户名>.github.io/link-hub/`。

## 目录结构

```
link-hub/
├── index.html                      # 全部内容都在这里
├── README.md
├── LICENSE
└── .github/workflows/links.yml     # 每周链接体检
```

## License

MIT