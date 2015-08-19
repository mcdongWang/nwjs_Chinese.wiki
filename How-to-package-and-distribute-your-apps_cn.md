## 快速启动

把文件与NW文件放在同一个目录中，然后将其传给您的用户。
nw.exe和package.json应在同一目录下。

在OSX上是不同的：把你的应用程序树放在`nwjs.app/Contents/Resources/app.nw`目录。

有关更多信息和其他方式的打包，请阅读。

## 准备额外的文件

下面的子目录可以放在应用程序的根目录中：

* **node_modules** - 您希望部署到您的应用程序的任何Node模块。
* **plugins** - NPAPI插件文件

你不需要把` nwsnapshot `文件放在下载用的压缩文件里。

**注意**：不要假设你的` node_modules `，在目标平台有效_就认为_在所有平台都可以。例如`node-email-templates`在Windows和MAC OS X上有不同的 ` npm install `命令。此外，它需要安装合适的Python，而不是Windows默认的。

在每个平台上用一种法则`npm install` 你的 `package.json`，你需要确保一切正常运行。

## Step 1: 打包

_因为我们的包管理系统和 [LÖVE](https://love2d.org)类似，有些指南是改自它的[Wiki](https://love2d.org/wiki/Getting_Started)。_

一个应用程序的软件包是用`.nw`存档作为拓展的一个zip。三个注意事项：

* 必须有一个`package.json` 文件的描述包，看到 [[Manifest format]]。
* `package.json` 文件必须在文件的根目录。
* 在`.nw`，文件和目录路径名是区分大小写的。这是令Windows和MAC OS X用户困扰的，因为其文件系统是不区分大小写，所以那些应用程序可以在解压缩时运行而在包装后不可以。

下面是介绍如何生成一个可运行的 `.nw`文件 ：

### Windows 

1. 创建一个zip文件（在XP，Vista和7下）
2. 复制所有文件到压缩文件，保留目录结构并且要确保 `package.json` 文件在根目录（如果你做了一个包含你的东西的文件夹的压缩文件，那么它就不能工作）
3. 将文件扩展名 `.zip` 换成 `.nw` 。默认情况下，文件扩展名可能被隐藏。你需要（按 `alt`），去文件夹选项，取消选中“隐藏已知文件类型的扩展名”然后就可以重命名你的压缩文件了。

### Linux / OS X 

去命令行：

1. 进入你的项目目录的La `cd ~/Projects/my_app`
2. 运行 `zip -r ../${PWD##*/}.nw *`
3. 一个完整的 `.nw` 文件应该已经在你的项目目录外面了
4. 完成！

## 步骤 2a：把你的应用程序变成nw可执行文件

* 您可以压缩您的文件，并将其命名为 `package.nw` ，并将其与nw可执行文件放置在同一个目录下。
* 或者你可以把你的webkit文件与你的包放在同一个目录下。当nw可执行文件启动时他会在同一目录寻找package.json。（在OSX是与 ` node-webkit.app `在同级目录）。**如果您的文件比较大，推荐用这种方式。**
* [nodebob](https://github.com/geo8bit/nodebob) 是一个node-webkit构建工具，它可以在Windows环境下自动发布你的node-webkit应用程序。目前在v0.1，写在Windows批处理脚本。
* [node-webkit-builder](https://github.com/mllrsohn/node-webkit-builder) & [grunt-node-webkit-builder](https://github.com/mllrsohn/grunt-node-webkit-builder) 在mac, win 和 linux 下，用grunt编译您的node-webkit应用程序。他们将下载预编译的特异性版本二进制文件，释放他，创建一个发布文件夹，创建 app.nw 文件到指定的目录并且把 app.nw 文件复制到它所属的目录。
