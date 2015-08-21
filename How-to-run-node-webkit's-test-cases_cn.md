## 先决条件

* node-webkit没有传输测试所需的第三方需要安装的node模块。
* 我们使用的`nw-gyp`建立本机模块。
* 我们需要一个HTTP服务器的测试案例。我们已经建立了一个简单的nodejs服务器,打开的端口8123和8124。HTTP服务器文档根目录是`tests/server`。你可以在`tests/server/server.js`添加端口。

然后，运行下面的命令：

````bash
$ npm install -g nw-gyp
$ cd src/content/nw/tests
$ npm install -d
````

##如何运行测试

测试它是否为一个ode-webkit的应用程序，所以使用node-webkit运行它。

````bash
$ /path-to-node-webkit src/content/nw/tests
````
## 命令行选项

    $ /path-to-node-webkit src/content/nw/tests --help

      Usage: nw-test [options]

      Options:

        -h, --help             输出使用信息
        -V, --version          输出版本号
        -S, --silent           隐藏浏览器窗口，完成后退出（静默运行）
        -R, --reporter <name>  指定使用者使用
        -g, --grep <pattern>   仅运行测试匹配<模式>
        -i, --invert           反转--grep匹配
        -t, --timeout <ms>     以毫秒为单位设置测试用例超时[2000]
        -s, --slow <ms>        以毫秒为单位设置“慢”测试的阈值[75]
        -b, --bail             第一次测试失败后bail？
        -A, --async-only       强制所有测试回调（异步）

### -S, --silent
隐藏浏览器窗口（静默运行），并在测试完成后退出该应用程序。适用于自动测试系统。

### -o, --output <name>
把结果输出到一个文件，这通常是`json`格式的记录，所以我们可以编写测试结果的文件时使用格式化的JSON。

### -R, --reporter <name>