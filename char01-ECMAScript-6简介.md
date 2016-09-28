##1.ECMAScript和JavaScript的关系
ECMAScript是JavaScript的规范，JavaScript是ECMAScript的一种实现，ECMAScript的方言还有Jscript和ActionScript。
##2.ECMAScript的历史
1997年发布了ECMAScript1.0，1998年2.0，1999年3.0。3.0沿用至今，巨大成功。
2007年ECMAScript4.0酝酿，08年ECMAScript3.1改名为ECMAScript5,09年12月正式发布
11年5.1发布，13年6草案冻结。13年12月ECMAScript6 草案发布，15年6月，ECMAScript6正式通过。
##3.部署进度
各浏览器对ES6的支持：`kangax.github.io/es5-compat-table/es6/`
Node.js是JavaScript语言的服务器运行环境，对ES6的支持度比浏览器更高。建议使用版本管理工具nvm，来安装Node，因为可以自由切换版本。nvm不支持windows系统。windows系统可以改用nvmw或nvm-windows代替。
##4.Babel转码器
Babel是一个广泛使用的ES6转码器，可以将ES6代码转为ES5代码。
```
//转码前
input.map(item=>item+1)
//转码后
input.map(function(item){
return item+1;
})
```
###配置文件`.bablrc`
Babel的配置文件是`.babel`，存放在项目的根目录下。使用Babel的第一步，就是配置这个文件。
这个文件用来设置转码规则和插件，基本格式如下：
```
{"presets":[],
"plugins":[]
}
```
`presets`字段设定转码规则，官方提供以下的规则集，可以根据需要安装
```
# ES2015转码规则
$ npm install --save-dev babel-presets-es2015

# react转码规则
$ npm install --save-dev babel-presets-react

#ES7不同阶段语法提案的转码规则（共有4个阶段），选装一个
$ npm install --save-dev babel-presets-stage-0
$ npm install --save-dev babel-presets-stage-1
$ npm install --save-dev babel-presets-stage-2
$ npm install --save-dev babel-presets-stage-3
```
然后，将这些规则加入.babel
```
{
"presets":[
    "es2015",
    "react",
    "stage-2"
],
"plugins":[]
}
```
注意，以下所有Babel工具和模块的使用，都必须先写好`.babelrc`
###命令行转码`babel-cli`
Babel提供`babel-cli`工具，用于命令行转码
它的安装命令如下
```
$ npm install --global babel-cli
```
基本用法如下
```
# 转码结果输出到标准输出
$ babel example.js

# 转码结果写入一个文件
# --out-file 或 -o参数指定输出文件
$ babel example.js --out-file compiled.js
# 或者
$ babel example.js -o complied.js

#整个目录转码
# --out-dir 或-d 参数指定输出目录
$ babel src --out-dir llib
# 或者
$ babel src -d lib

# -s  参数生成source map 文件
$babel src -d lib -s
```
上面的代码是在 全局环境下，进行Babel转码。这意味着，如果项目要运行，全局环境必须有Babel。另一方便，这样做也无法支持不同项目使用不同版本的Babel
一个解决方法是将`babel-cli`安装在项目之中
```
npm install --save-dev babel-cli
```
然后，改写`package.json`
```
{
"devDependencies":{
    "babel-cli":"^6.0.0"
},
"scripts":{
    "build":"babel src -d lib"
},
}
```
转码的时候，就执行下面的命令
`$ npm run build`
### babel-node
`babel-cli`工具自带一个`babel-node`命令，提供一个支持ES6的REPL环境。它支持Node的REP环境的所有功能，而且可以直接运行ES6代码。
它不用单独安装，而是随`babel-cli`一起安装。然后执行`babel-node`就进入REPL环境
```
$ babel-node
> (x=>x*2)(1)
2
```
`babel-node`命令可以直接运行ES6脚本。将上面代码放入脚本文件`es6.js`，然后直接运行
```
$babel-node es6.js
2
```
`babel-node`也可以安装在项目中
`$npm install --save-dev babel-cli`
然后 改下`pageckage.json`
```
{
    "scripts":{
        "script-name":"babel-node scripts.js"
    }
}
```
上面代码中，使用`babel-node`替代`node`，这样`script.js`本身就不用做任何转码处理
###babel-register
`babel-register`模块改写`require`命令，为它加上一个钩子。此后，每当使用`require`加载`.js,.jsx,.es和.es6`后缀名的文件，就会先用Babel进行转码
`$ npm install --save-dev babel-register`
使用时，必须首先加载`babel-register`
```
require('babel-register');
require('./index.js');
```
需要注意的是，`babel-register`只会对`require`命令加载的文件转码，而不会对当前文件转码。另外，由于它是实时转码，所以只适合在开发环境使用
###babel-core
如果某些代码需要调用Babel的API进行转码，就要使用`babel-core`模块
安装命令如下
`$ npm install babel-core --save`
然后，在项目中就可以调用`babel-core`
```
var babel=require('babel-core');

//字符串转码
babel.transform('code();',options);
//=>{code,map,ast}

//文件转码（异步）
babel.transformFile('filename.js',options,function(err,result){
    result;//=>{code,map,ast}
})

//文件转码（同步）
babel.transformFileSync('filename.js',options);

//Babel AST转码
babel.transformFromAst(ast,code,options);
//=>{code,map,ast}
```
配置对象`options`，可以参考官方文档http://babeljs.io/docs/usage/options/。
下面是一个例子
```
var es6Code='let x=n=>n+1';
var es5Code=require('babel-core')
    .transform(es6Code,{
        presets:['es2015']
})
.code;
// '"use strict";\n\nvar x = function x(n) {\n return n + 1;\n};'
```
上面代码中，`transform`方法的第一个参数是一个字符串，表示需要被转换的ES6代码，第二个参数是转换的配置对象。
###babel-polyfill
Babel默认只转换新的JavaScript句法（syntax），而不转换新的API，比如Iterator、Generator、Set、Maps、Proxy、Reflect、Symbol、Promise等全局变量，以及一些定义在全局对象上的方法（比如Object.assign）都不会转码
举例来说，ES6在`Array`对象上新增了`Array.from`方法。Babel就不会转码这个方法。如果想让这个方法运行，必须使用`babel-polyfill`，为当前环境提供一个垫片
安装命令如下
`$ npm install --save babel-polyfill`
然后，在脚本头部，加入如下一行代码
```
import 'babel-polyfill';
//或者
require('babel-polyfill');
```
Babel默认不转码的API非常多，详细清单可以查看`babel-plugin-transform-runtime`模块的`definitions.js`文件
###浏览器环境
Babel也可以用于浏览器环境。但是从Babel6.0开始，不再直接提供浏览器版本，而是要用构建工具构建出来。如果不想使用构建工具，可以通过安装5.x版本的`babel-core`模块获取
`$ npm install babel-core@5`
运行上面的命令以后，就可以在当前目录的`node-modules/babel-core/`子目录里面，找到babel的浏览器版本`browser.js`和`browser.min.js`
然后，将下面的代码插入网页
```
<script src="node_modules/babel-core/browser.js"></script>
<script type="text/babel">
// Your ES6 code 
</script>
```
上面代码中，`browser.js`是Babel提供的转换器脚本，可以在浏览器运行。用户的ES6脚本放在`script`标签中，但是要注明`type="text/babel"`
另一种方法是使用`babel-standalone`模块提供的浏览器版本，将其插入网页
```
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/6.4.4/babel.min.js">
<script type="text/babel">
// Your ES6 code
</script>
```
注意，网页中实时将ES6代码转为ES5，对性能会有影响。生产环境需要加载已经转码完成的脚本。
下面是如何将代码打包成浏览器可以使用的脚本，以`Babel`配合`Browserify`为例，首先安装`babalify`模块
`$ npm install --save-dev babelify babel-preset-es2015`
然后，再用命令行转换ES6脚本
```
$ browserify script.js -o bundle.js \ 
-t [ babelify --presets [es2015 ] ]
```
上面代码讲ES6脚本`script.js`转为`bundle.js`，浏览器直接加载后者就可以了
在`package.json`设置下面的代码，就不用每次命令行都输入参数了
```
{
"browserify":{
    "transform":[["babelify",{"presets":["es2015"]}]]
    }
}
```
###在线转换
Babel提供一个REPL在线编译器https://babeljs.io/repl/。可以在线将ES6代码转为ES5代码，转换后的代码，可以直接作为ES5代码插入网页运行
###与其他工具的配合
许多工具需要Babel进行前置转码，这里举两个例子：ESLint和Mocha
ESLint用于静态检查代码的语法和风格，安装命令如下
`$ npm install --save-dev eslint babel-eslint`
然后，在项目根目录下，新建一个配置文件`.eslintrc`，在其中加入`parser`字段
```
{
    "parser":"babel-eslint",
    "rules":{
        ……
    }
}
```
再在`package.json`之中，加入相应的`scripts`脚本
```
{
    "name":"my-module",
    "scripts":{
        "lint":"eslint my-files.js"
    },
    "deDependencies":{
    "babel-eslint":"...",
    "eslint":"..."
    }
}
```
Mocha则是一个测试框架，如果需要执行使用ES6语法的测试脚本，可以修改`package.json`的`scripts.test`
```
"scripts":{
    "test":"mocha --ui qunit --compilers js:babel-core/register"
}
```
上面命令中，`--compilers`参数指定脚本的转码器，规定后缀名为`js`的文件，都需要使用`babel-core/register`先转码
##5.Traceur转码器
Google公司的Traceur转码器，也可以将ES6代码转为ES5代码
###直接插入网页
Traceur允许将ES6代码直接插入网页。首先，不想在网页头部加载Traceur库文件
```
<script src="https://google.github.io/traceur-compiler/bin/traceur.js">
<script src="https://google.github.io/traceur-compiler/bin/BrowserSystem.js">
<script src="https://google.github.io/traceur-compiler/src/bootstrap.js">
<script type="module">
  import './Greeter.js';
</script>
```
上面代码中，一共有4个`script`标签。第一个是加载Traceur的库文件，第二个和第三个是将这个库文件用于浏览器环境，第四个则是加载用户脚本，这个脚本里面可以使用ES6代码。
注意，第四个`script`标签的`type`属性的值是`module`，而不是`text/javascript`。这是Traceur编译器识别ES6代码的标志，编译器会自动将所有`type=module`的代码编译为ES5，然后再交给浏览器执行
除了引用外部ES6，也可以直接在网页中放置ES6代码
```
<script type="module">
    class Calc{
        constructor(){
            console.log('Calc constructor');
        }
    add(a,b){
        return a+b
       }
    }
    var c=new Calc();
    console.log(c.add(4,5))
</script>
```
正常情况下，上面代码会在控制台打印出9
如果想对Traceur的行为有精确控制，可以采用下面参数配置的写法。
###在线转换 略
###命令行转换
作为命令行工具使用时，Traceur是一个Node的模块，首先需要用Npm安装
`$ npm install -g traceur`
Traceur直接运行ES6脚本文件，会在标准输出显示运行结果，以前面的`calc.js`为例
```
$ traceur calc.js
Calc constructor
9
```
如果要将ES6脚本转为ES5保存，要采用下面的写法
`$ traceur --script calc.es6.js --out calc.es5.js`
上面代码的`--script`选项表示指定输入文件，`--out`选项表示指定输出文件
为了防止有些特性编译不成功，最好加上`--experimental`选项
`$ traceur --script calc.es6.js --out calc.es5.js --experimental`
###Node.js环境的用法
Traceur的Node.js用法如下（假定已安装traceur模块）
```
var traceur = require('traceur');var fs = require('fs');
// 将ES6脚本转为字符串
var contents = fs.readFileSync('es6-file.js').toString();var result = traceur.compile(contents, {
  filename: 'es6-file.js',
  sourceMap: true, // 其他设置
  modules: 'commonjs'});if (result.error)throw result.error;
// result对象的js属性就是转换后的ES5代码
fs.writeFileSync('out.js', result.js);
// sourceMap属性对应map文件
fs.writeFileSync('out.js.map', result.sourceMap);
```
##6.ECMAScript7





















