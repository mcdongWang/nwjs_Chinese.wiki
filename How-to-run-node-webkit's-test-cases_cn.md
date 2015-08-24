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
`--reporter`选项允许你指定要使用的reporter，默认是`html`。利用第三方
reporters也可以使用这个标志。例如，如果你想`npm install mocha-lcov-reporter`就可以用`--reporter mocha-lcov-reporter`。

### -g, --grep <pattern>

!!!!!什么鬼,完全不是人话!!指定`--grep`选项会触发mocha只测试在内部编译出的正则表达式与给定的模式匹配的。

例如,你有`api`相关的测试，以及`app`相关测试.人们可以使用`--grep api`或`--grep app`运行指定的那个。这同样适用于的任何其他套件或测试用例的标题，`--grep users`同样有效，甚至可以是`--grep GET`。

````javascript
describe('api', function(){
  describe('GET /api/users', function(){
    it('respond with an array of users')
  })
})

describe('app', function(){
  describe('GET /users', function(){
    it('respond with an array of users')
  })
})
````

### -t, --timeout <ms>
指定测试情况下的超时值，默认为2秒。你可以以毫秒为单位设置超时时间覆盖默认的，也可以用s为后缀，例如：`--timeout2s`或`--timeout2000`是等价的。

### -s, --slow <ms>
指定`slow`测试的阈值，默认是75ms。Mocha使用它来标记出花费的时间太长的测试用例。

### -b, --bail
只关心第一个异常？那使用`--bail`吧！

## 自动测试

为了自动化测试，我们需要做：

1. 把结果写到一个文件中。
2. 打印的结果需要是一个机器可读的格式，如JSON。
3. 完成测试后，静默退出。

在node-webkit的测试中，我们可以这样做：

````bash
$ /path-to-node-webkit src/content/nw/tests --silent --output result.json --reporter json
````
## 忽略需要太长时间运行的测试

有些测试比如访问html5test.com并获得其得分比运行正常任务的测试耗费太多的时间，这些测试通常标记为`long-to-run`，所以你可以用下面的命令将它们过滤掉：

````bash
$ /path-to-node-webkit src/content/nw/tests --grep long-to-run -i
````

## 提示
有的测试用例比如`node-remote`，我们需要打开一个HTTP服务器作为远程站点。当我们运行测试，它会自动打开。我们使用端口8123，8124测试。
HTTP服务器文档根目录是`tests/server`。我们把一些资源放到那里,例如`node_remote_test.html`。

##本地模块
当一个新的nw发布，我们希望您重建本机模块。

我们使用`tools/build_native_modules.py`建立我们的本机模块：

````bash
$ cd src/content/nw
$ python tools/build_native_modules.py`
```
同时,请用`npm install -d`更新 `node_modules` .