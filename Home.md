#语法规则

查看mannual-zh.md以获取完整文档

或者直接查看Latte-lang源代码：

`src/test/resources/lang-demo` 中包含了语法说明

* [advanced.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/advanced.lt) 有关 `内部方法`, `过程`, 和 `lambda`
* [literals.lts](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/literals.lts) 有关Latte-lang的所有字面量
* [ltFileStructure.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/ltFileStructure.lt) Latte-lang文件的大体结构
* [operator.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/operator.lt) 有关运算符绑定的一些信息
* [statements.lts](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/statements.lts) Latte-lang中可用的表达式，例如 for, if, while 之类
* [typeDef.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/typeDef.lt) 类和接口的定义方式

##REPL

在`mvn clean package`后，执行根目录生成的`latte`或者`latte.bat`（可能需要先`chmod +x latte`）。你将会看到：

    lt>
   
输入表达式,然后按两次`Enter`就可以获得结果