---
title: 文章
# icon: pen
# layout: BlogHome
index: false
article: false
timeline: false
icon: book
category: ""
---
```shell
title: Mysql基本使用        # 页面/浏览器标题
article: false             # 不进文章列表、RSS
icon: fa6-brands:docker    # 该页在侧边栏/面包屑的图标
index: true                # 是否被侧边栏收录（false = 隐身）
order: 1                   # 同级文件排序，正数靠前
dir:
  text: Mysql              # ★ 目录分组名，默认取 README 的 title
  icon: fa6-solid:database # 分组图标
  order: 1                 # 分组在上级里的排序
  collapsible: true        # 默认为 true
  expanded: false          # 默认是否展开
  link: true               # 分组标题可点 = 指向本 README，且 README 不再单列
  index: true              # false = 整个目录不出现在侧边栏
```

<Catalog />