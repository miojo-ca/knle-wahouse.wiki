
![image](https://github.com/miojo-ca/knle-wahouse/assets/140274600/b5287da1-2d37-44fe-a917-186763236d0b)
---
Welcome to the knle-wahouse wiki!

## Background
当项目文档比较长的时候， README.md等项目文档的阅读体验可能就不是那么理想，于是github引入了wiki

## What is wiki
> Wiki是一种在网络上开放且可供多人协同创作的超文本系统，由沃德·坎宁安于 1995 年首先开发，这种超文本系统支持面向社群的协作式写作，同时也包括一组支持这种写作。Wiki 站点可以有多人（甚至任何访问者）维护，每个人都可以发表自己的意见，或者对共同的主题进行扩展或者探讨。
实际上百度百科也是一个 Wiki，最著名的 Wiki 大概是是维基百科了吧

## The github wiki
GitHub 每一个项目都有一个独立完整的 Wiki 页面，我们可以用它来实现项目信息管理，为项目提供更加完善的文档。我们可以把 Wiki作为项目文档的一个重要组成部分，将冗长、具体的文档整理成 Wiki，将精简的、概述性的内容，放到项目中或是 README.md 里。

## How do I use a wiki in github
* 开启关闭wiki
* GitHub 项目的 Wikis 功能，可在项目 Setting 中设置
* 创建和编辑页面
    1. 在Wiki 选项卡点击 Create the first page 按钮后会进入 Create new page 页面
    2. 编辑模式一般用markdown
    3. 点击右上角的 Edit 按钮可以对当前页面进行编辑
    4. 点击 New Page 按钮继续添加新的页面
    5. 编辑完成后点击 Save Page 按钮即可保存（保存前可以先切换到 Preview 选项卡下进行预览）
    6. 如果不存在标题为 Home 的页面，切换到项目的 Wiki 选项卡时，会显示一个所有页面组成的列表。所以我们的主页必须以 Home 为标题。

## Add footer
* 点击 Wiki 页面底部的 Add a custom footer 按钮，进入新建页脚页面
* 新建页脚页面实际上就是一个普通的 Create new page 页面，不过标题需要设为 _Footer 并且不能修改（如果修改了就不会被当作页脚来处理了）
* 可以参考 Kingfisher 的页脚代码，放置多个超链接在这里供读者在阅读完某一页后快速跳转到关键的章节或页面去
``` [Installation](https://github.com/onevcat/Kingfisher/wiki/Installation-Guide) - [Cheat Sheet](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet) - [FAQ](https://github.com/onevcat/Kingfisher/wiki/FAQ) - [API Reference](http://onevcat.github.io/Kingfisher/)
![image](https://github.com/miojo-ca/knle-wahouse/assets/140274600/8c30c72d-981f-4497-8ab6-bf628819d478)```
* 当然也可以放一些奇怪的东西
![image](https://github.com/miojo-ca/knle-wahouse/assets/140274600/770f6b09-262c-471b-b072-a7e4ec858ed6)

## Add sidebar
* 点击右侧的 Add a custom sidebar 按钮可以添加侧边栏，和页脚同理，页面名为特殊的 _Sidebar：
* 参考示例
``` ## Getting Started

* [Getting Started with Kingfisher](https://github.com/onevcat/Kingfisher/wiki/Getting-Started-with-Kingfisher)
    * [Install Kingfisher](https://github.com/onevcat/Kingfisher/wiki/Installation-Guide)
    * [Cheat Sheet](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet)
* [API Reference](http://onevcat.github.io/Kingfisher/)

## Migration Guide
* [3.0 Migration Guide](https://github.com/onevcat/Kingfisher/wiki/Kingfisher-3.0-Migration-Guide)
* [2.0 Migration Guide](https://github.com/onevcat/Kingfisher/wiki/Kingfisher-2.0-Migration-Guide)```
![Uploading image.png…]()

## View edit history
点击右上角的 Page History 按钮，可以查看该页面的编辑历史

## Autority control
GitHub Wiki 是可以开放给所有人编辑权限的，不过默认是只有项目所有者和合作者才有权限编辑的，只要到 Setting 中将 Restrict editing to collaborators only 选项去除勾选即可,这样的话，只要有 GitHub 账号的用户，都可以对该项目的 Wiki 进行编辑。如果怕被胡乱篡改，不想开放编辑权限的话，还是保持勾选好了

## Local edit
实际上 Wiki 是一个单独的 Git 仓库，可以 Clone 到本地进行操作
1. Wiki 仓库下载
    * Wiki 的右下角处有当前 Wiki 的 Git 仓库地址（我们也可以通过该方法下载他人所属的 Wiki 页面的源代码）
    * 接下来就可以直接对 Wiki 页面源文件进行编辑了，实际上就是一堆 Markdown 文件的组合（或者其他比标记语言，看你选的是啥了)
2. 本地预览
在本地手动编辑编辑完成后，只能通过 push 到 GitHub 的方式进行预览，非常不方便，这个时候，就需要借助一个叫 [gollum](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fgollum%2Fgollum) 的工具了
Gollum 是 GitHub 上用到的 Wiki 引擎，使用它可以在本地上搭建一个类似的GitHub Wiki 的网站，对本地的 Wiki 页面进行快速预览。
    * 安装命令：```sudo gem install gollum```
    * 安装完成后，将路径切换到 Wiki 的 Git 仓库下然后执行 gollum 命令，然后访问 http://127.0.0.1:4567/ 即可进行预览。

## Others
Wiki 不仅仅可以作为项目辅助工具来用，你也可以把它当作一个个人信息知识库来使用，不需要搭建，不需要部署，无需付费，方便快捷，更多功鞥大家可以自行开发。

