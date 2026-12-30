# 我的 AI 中英术语知识库

我想把 AI 术语写得更容易理解：先用普通话说明它解决什么问题，再给出一个可以修改使用的提示词模板。中英文名称一起保留，方便对照不同资料。

**[查阅术语](https://ygtemple.github.io/YGknowledgeBase/)**

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [index.html](index.html) | 首页 |
| [list.html](list.html) | 词条列表 |
| [detail.html](detail.html) | 词条详情 |
| [data/terms.json](data/terms.json) | 术语与提示词数据 |
| [js/main.js](js/main.js) | 交互逻辑 |
| [css/tailwind.css](css/tailwind.css) | 样式 |

## 使用方法

这是静态页面，没有构建步骤。下载后建议在仓库根目录启动静态服务器，再在浏览器中访问，例如已安装 Python 时运行：

```sh
python -m http.server 8000
```

然后打开 http://localhost:8000，确保 data/terms.json 能正常加载。新增内容时先修改数据文件，再检查列表与详情显示。

## 当前状态

我把它作为持续积累的术语与用法笔记。模板需要结合实际任务填写，词条说明也会随概念和工具的发展继续修订。
