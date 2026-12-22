# 静态下载站 · 上手笔记

## 一、加一个文件

1. 把文件放进 `files/` 目录。
2. 打开 HTML，找到 `const FILES = [`，照着已有条目加一行。

```js
{ name: '新的文件', file: 'files/new-file.zip', type: 'archive', size: '12.4 MB', date: '2026.12.22' }
```

## 二、字段说明

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| name | 是 | 页面上显示的名字 |
| file | 是 | 相对路径，文件在哪就写哪 |
| type | 是 | image / archive / doc / other |
| size | 否 | 手动写的体积文本 |
| date | 否 | 显示用的日期 |

## 三、注意

- `type: 'image'` 的条目点缩略图会打开大图预览，其余类型直接下载。
- 路径一律用相对路径，部署到服务器后才会跟着一起走。
