_因为我们的包管理系统和 [LÖVE](https://love2d.org)类似，有些引导是改自它的[Wiki](https://love2d.org/wiki/Getting_Started)。_

`node-webkit`可以通过两种方式加载一个应用程序：

* 从一个文件夹。 启动路径指定该文件夹。
* 从一个 `.nw` 文件 (一个重命名的 .zip-file)。启动路径指定该文件。

在这两种情况下，在启动路径下会有一个叫`package.json `的文件或叫`.nw` 的压缩文件。在`node-webkit`启动时，该文件将会被解析。如果这个文件丢失，`node-webkit`将无法识别文件夹或 `.nw` 文件为一个应用程序，它会解释为一个错误打包的应用程序。压缩文件夹比它的内容更容易出现错误。这源于很早之前的实践（因为当你解压缩文件夹，你不想让它展开在你的当前目录），但`node-webkit`做那件事没有意义：你只需要把应用程序文件夹的内容，得到一个正确的`.nw`文件。

### 所有平台

你可以把node-webkit的文件与您的应用程序的文件打包在同一目录`package.json`下，然后就运行`nw`执行。

### Windows

在Windows上，最简单的运行应用程序的方法是将文件夹拖到`nw.exe`，或一个快捷方式拖到 `nw.exe`。记得拖动包含 `package.json`的文件夹，并且没有`package.json`本身。

你也可以从命令行调用它：

例如：

    nw C:\apps\myapp
    nw C:\apps\packagedapp.nw

### Linux

在Linux，你可以使用这些命令行：

    nw /home/path/to/appdir/
    nw /home/path/to/packagedapp.nw

如果你已经安装了`.deb`，你也可以在您的文件管理器中双击 `.nw`文件。

如果你看到这个错误：

    nw: error while loading shared libraries: libudev.so.0: cannot open shared object file: No such file or directory
请阅读 [The solution of lacking libudev.so.0](https://github.com/nwjs/nw.js/wiki/The-solution-of-lacking-libudev.so.0)

### Mac OS X

在 Mac OS X上，文件夹或`.nw`文件可以放到nw.app应用程序包。在MAC OSX终端（命令行），你可以像这样使用nw（假设它是安装到应用程序的目录）：

    open -n -a nwjs --args "/home/path/to/app"

在某些情况下，它可以更快地调用应用程序包内的 nw 二进制文件直接通过以下命令：

    /Applications/nwjs.app/Contents/MacOS/nwjs myapp

当您使用nw加入您的~/.bash_profile (open -a TextEdit ~/.bash_profile)时，您可以在终端会话调用二进制时设置一个别名:

    # alias to nw
    alias nw="/Applications/nwjs.app/Contents/MacOS/nwjs"

您需要刷新的bash shell环境：

    source ~/.bash_profile

现在您可以像在Linux和Windows上一样，从命令行运行nw：

    nw "/home/path/to/game"

### 用 npm `nw` 安装程序

[npmjs.com](https://www.npmjs.com/package/nw) 和 [github](https://github.com/nwjs/npm-installer)

全局安装：
```
sudo npm install -g nw
nw ./my_nwjs_app
```

本地安装：
```
npm install nw
node_modules/.bin/nw ./my_nwjs_app
```
