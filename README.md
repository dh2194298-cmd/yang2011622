# 文件架・纯静态下载页（GitHub Pages）

一个只有 HTML + CSS + JS 的下载站：无后端、无登录、无数据库。放上 GitHub Pages 就能跑，访客只能浏览和下载。

## 文件结构



```
gh-pages-site/
├── index.html          # 全部页面（样式和脚本都内联在这一个文件里）
├── files/              # 你的文件都放这里
│   ├── wallpaper-01.jpg
│   ├── wallpaper-02.jpg
│   ├── wallpaper-03.jpg
│   ├── icon-pack.zip
│   ├── font-list.txt
│   └── notes.md
└── README.md           # 本说明
```

## 一、部署（3 步）



1. 在 GitHub 新建一个 **public** 仓库，比如 `my-files`。

2. 把 `index.html` 和 `files/` 整个上传到仓库根目录（网页上 Add file → Upload files，或 `git push`）。

3. 仓库 → Settings → Pages → Source 选 **Deploy from a branch** → 分支 `main`、目录 `/ (root)` → Save。

等 1～2 分钟，访问：



```
https://你的用户名.github.io/my-files/
```

> 之后每次 
>
> `git push`
>
> ，站点会自动重新发布，不用手动操作。

## 二、加一个新文件



1. 把文件传进仓库的 `files/` 目录（网页上传、客户端、命令行都行）。

2. 打开 `index.html`，找到 `const FILES = [`，照格式加一行，注意上一行末尾要有逗号：



```
const FILES = [
  { name:'雾港 · 壁纸 01', file:'files/wallpaper-01.jpg', type:'image', dim:'1600 × 1000', size:'86 KB', date:'2026.12.18' },
  { name:'我的新文件',     file:'files/new-file.zip',     type:'archive', dim:'安装包',        size:'12 MB', date:'2026.12.23' }
];
```



1. 提交，等一分钟刷新页面。

字段含义：



| 字段     | 必填 | 说明                                                     |
| ------ | -- | ------------------------------------------------------ |
| `name` | 是  | 卡片上显示的名字，中文随便写                                         |
| `file` | 是  | 相对路径，文件在 `files/` 里就写 `files/xxx`                      |
| `type` | 是  | `image` / `archive` / `doc` / `other`，只有 `image` 能点开大图 |
| `dim`  | 否  | 尺寸或内容说明，比如 `2560 × 1440`、`3 个 SVG`                     |
| `size` | 否  | 显示用的体积，需要自己按实际大小填                                      |
| `date` | 否  | 显示用的日期                                                 |

## 三、几个必须知道的事



* **路径一律用相对路径**：`files/x.jpg` ✅，`/files/x.jpg` ❌，`https://...` ❌。写绝对路径后，站点放在 `用户名.github.io/仓库名/` 这种子目录下会 404。

* **单文件上限 100 MB**（GitHub 硬限制），仓库建议控制在 1 GB 以内；大文件多的话用 Git LFS 或外部对象存储。

* **免费账号的 Pages 只支持公开仓库**，所以文件和前端代码对所有人可见（前端本来就没有秘密，但别把密码、密钥写进代码）。

* 更新后如果看不到变化，按 `Ctrl + F5` 强刷；GitHub Pages 的 CDN 缓存通常 5～10 分钟。

* 中国大陆访问 `github.io` 经常不稳定，需要的话绑自定义域名或套一层 CDN。

* 上传新文件后忘了改 `FILES` 数组，文件虽然传上去了但页面上不会出现 —— 这是最常见的 "没生效" 原因。

* 不要放侵权、违法或来路不明的文件，GitHub 会按服务条款处理仓库。

## 四、为什么访客不能上传

GitHub Pages 只负责把仓库里的静态文件 "读" 出来发给浏览器，没有任何接收写入的服务端接口。页面上所有按钮要么是打开图片预览，要么是 `<a download>` 直接下载，不存在上传入口。

要给别人上传能力，就得换方案（Cloudflare Pages + Functions、对象存储直传等），那已经不是纯静态站了。