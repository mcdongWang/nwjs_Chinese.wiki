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
* [Nuwk!](http://codeb.it/nuwk/)Nuwk！可以很容易地根据node-webkit创建Mac应用程序，从而简化了测试和运行过程。它需要创建可执行文件、应用程序图标，并配置相应地plist文件。 （最初的阶段）
* [generator-node-webkit](https://www.npmjs.org/package/generator-node-webkit) 是自动开发node-webkit应用程序并且可以在Mac，Linux和windows上打包的工具。
* [lein-node-webkit-builder](https://github.com/wilkerlucio/lein-node-webkit-build) 他与`grunt-node-webkit-builder`类似,但它运行是像[Leiningen](http://leiningen.org/)一样插入的，更适合大家使用[ClojureScript](https://github.com/clojure/clojurescript)。
* [Web2Executable](https://github.com/jyapayne/Web2Executable)这是一个完整的，跨平台的，开放源码的GUI打包的应用程序，它使一个单一的二进制文件从Web应用程序分离出来，可以直接在封装外使用。它大量简化了打包的应用程序，并可以在Phaser的游戏库运行。Pyside可以在Mac OSX，Linux和Windows上运行。在测试阶段，试用者都给了很好的反馈。
* [nwjs-shell-builder](https://github.com/Gisto/nwjs-shell-builder) - nwjs shell脚本生成nwjs（node-webkit）应用程序。该脚本可以很容易地集成到您的构建过程中，它会根据不同的平台Linux，Windows和OSX,下载32位/ 64位的nwjs,并且可以在所有的平台从给定的源目录中的构建软件包。

## 步骤 2b: 另一种方式 - 把一个可执行文件从.nw文件拿出来

很多人都（可以理解）关注最终用户为了运行一个应用程序需要做什么。如果用户只收到一个`.nw`，他们自然会需要`nw`安装（或至少是解压缩），以便运行它。但是，用`nw`，您可以把`.nw`文件与`nw`可执行文件合并在一起。

在一般情况下，会建议提供一个可以用来下载的`.nw`,并且可以任选在各种平台上不同版本的“合并”的，这会把事情变得更简单。

有两件事情需要注意:

*最终的结果将不会是一个单一的可执行文件，压缩文件还必须要包括某些DLL。
*从合并生成的可执行文件仍然要可以被归档软件访问，比如WinZip。

### Windows

下面是介绍在Windows上如何做到这一点。在控制台，输入：

    copy /b nw.exe+app.nw app.exe 

然后，你需要做的就是压缩 app.exe 和所需的DLL,然后分发。是的;这并不意味着该应用程序将有`nw`专用副本，但没有什么不妥。这也意味着你必须为每一个你想支持的平台创建一个包，或者是为其他平台提供一个`.nw` 。

而且需要注意，`nw.pak`也必须随着`app.exe`分发。

**重要提示**：如果您在使用本机模块，你的`.exe`文件应该命名为`nw.exe`,细节在[Using Node modules](https://github.com/rogerwang/node-webkit/wiki/Using-Node-modules)。更多信息在[#199](https://github.com/rogerwang/node-webkit/issues/199)。

### Linux 

在Linux上,是相似的:

    cat /usr/bin/nw app.nw > app && chmod +x app 

然后，你就必须为各种不同的包装系统做出各种`nw`包的依赖包。举个例子,假如你做成.deb软件包这种方式,用户就不必单独安装`nw`包。

而且需要注意，`nw.pak`文件也必须与`app`文件同一目录下，否则某些功能可能不能按照预期实现。

最后，你自己必须提前弄清楚,我们将提供哪些能自动为各种封装系统的脚本。

### Mac OS X 

_下面的指南只支持 nw >= 0.2.4 的版本_

在OS X中，`node-webkit.app` 是可以很容易改变的一个目录。为了使nw自动打开你的应用程序，你需要把你的应用程序文件下的`Contents/Resources`命名为'app.nw`。在其他平台上的好处是，'app.nw`并不需要是一个压缩文件，如果你想加快启动，你可以把`app.nw`放到你应用程序的目录上。

你需要修改下列文件来实现真正的分发:

* `Contents/Resources/nw.icns`: 你的应用程序的图标。
* `Contents/Info.plist`: 苹果打包的描述文件。

关于`Info.plist`文件，你可以查看[Implementing Cocoa's Standard About Panel](http://cocoadevcentral.com/articles/000071.php) 来了解该文件将如何影响你的应用程序，并且了解你应该修改哪些字段。

## 那些文件应该被传输?

**从v0.10.0开始，`icudtl.dat` 需要传输到的所有的3个平台，而不再需要传输`icudt.dll`。**

除了二进制文件，还有是一些其他的文件，你也应该传输，请参见下面的不同平台的说明。

而且，由于二进制是基于Chromium的，所以需要多个开源许可声明，包括麻省理工学院的许可，LGPL，BSD的，MS-PL和MPL/ GPL/ LGPL三证。 _（这并不适用于你的代码，你不必开源）_

### Windows

该`nw.pak`和`icudt.dll`必须与'nw.exe`一起传输，前者包含了重要的javascript lib文件，而后者是一个重要的网络库。

`ffmpegsumo.dll`是一个媒体库，如果你想使用 `<video>` 和 `<audio>` 标签，或其他媒体的相关功能，你应该传输它。

`libEGL.dll`和`libGLESv2.dll`用于WebGL的和GPU加速，你最好传输他们。如果你想确保WebGL可以工作在更多的硬件上，也还传输`D3DCompiler_43.dll`和`d3dx9_43.dll`。这两个文件是来自于DirectX redistributable。

### Linux

`nw.pak`必须和`nw`一起传输。如果你想使用媒体功能，要附带上`libffmpeg.so`。

### Mac OS X

只传输 `node-webkit.app` 就可以了，你不需要在意其他的东西。

## 在Windows上创建可执行文件的另一种方式

在用上述方法后把 `app.nw` 打包进 `nw.exe` 之后，你还是需要传输 `app.exe` 和 `nw.pak` 还有部分的`*.dll`文件到最终用户那里。这仍然可以被优化。

[Enigma Virtual Box](http://enigmaprotector.com/en/aboutvb.html) 是一个“允许把应用程序文件和注册表合并成一个可执行文件”的软件。无论个人或是商业用途都是免费的，[free](http://forum.enigmaprotector.com/viewtopic.php?f=20&t=5334)。

__注意__！ "Enigma Virtual Box"和所有附带的文件的许可都没有对性能或适销性或任何其他保证明示或暗示的保证。 __你可以使用这个方法但是需要自担风险！__也许生成的程序会有一些问题。

1. [Download](http://enigmaprotector.com/assets/files/enigmavb.exe) 并且安装软件
2. 从开始菜单或程序文件夹中打开 'Enigma Virtual Box' 。
3. 浏览并在`Enter Input File Name`空白处选择`app.exe`主程序文件。
4. 拖动（或使用 'add' 按钮，选择并添加）所有其他`*.dll`文件和`nw.pak`进入 'Files' 的空白处。当 'Select Folder' 的面板报警，选择'%DEFAULT FOLDER'（实际上是默认值），然后点击'OK'按钮。
5. 如果你喜欢还可以按'File Options'，选择'Compress Files'，并点击'OK'。
6. 如果你知道你在做什么的话，它还提供一些其他的配置。
7. 在主面板点击大大的'Process'按键。
8. 做完所有的事情之后，你可以点击'Close'退出"Enigma Virtual Box"。
9. 现在将会有一个新的`app_boxed.exe`在你的程序文件夹里了。

现在，你可以在任何地方移动和分发单独的`app_boxed.exe`，而不需要附带`nw.pak`和`*.dll`文件。

对于批次绑定，也有一个小的Node集成模块。
[enigmavirtualbox](https://www.npmjs.org/package/enigmavirtualbox).
它甚至自动下载并在本地解压"Enigma Virtual Box"分发。对于安装 Node和NPM和在Windows上运行
终端：

1. `npm install -g enigmavirtualbox`
2. `enigmavirtualbox gen app.evp app_boxed.exe app.exe nw.pak icudtl.dat ffmpegsumo.dll libEGL.dll libGLESv2.dll` (初始配置)
3. `enigmavirtualbox gui app.evp` (可选后期编辑配置)
4. `enigmavirtualbox cli app.evp` (执行批量捆绑过程)

生成的配置文件`app.evp`可以被存储，所以你
可以在任意时间重复步骤（4）。

## 在Windows上安装程序

你的应用程序不是包装在一个exe文件，你可以创建一个包含了所有必要的文件的安装文件。这里有一个可以轻松创建安装文件的免费软件[Inno Setup](http://www.jrsoftware.org/isinfo.php) 

这里有一个安装配置的例子：https://github.com/SSilence/sum/blob/master/setup.iss




























