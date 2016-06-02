#语法规则

`src/test/resources/lang-demo` 中包含了语法说明

* [advanced.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/advanced.lt) 有关 `内部方法`, `过程`, 和 `lambda`
* [literals.lts](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/literals.lts) 有关Latte-lang的所有字面量
* [ltFileStructure.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/ltFileStructure.lt) Latte-lang文件的大体结构
* [operator.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/operator.lt) 有关运算符绑定的一些信息
* [statements.lts](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/statements.lts) Latte-lang中可用的表达式，例如 for, if, while 之类
* [typeDef.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/typeDef.lt) 类和接口的定义方式

大体而言语法看起来很像 `Python`, 强制4空格缩进 , 它不需要行末的`;`

注释由`;`开始 , 所以如果你喜欢在每行的最后加上一个`;`也完全没问题

多行注释由 `/*` 开始, 以 `*/` 结束.

##语法高亮
在[这里](https://atom.io/packages/Atom-Latte-lang-Highlighting)有一个针对`Latte-lang`的语法高亮.  
您可以直接在`atom`中搜索`Atom-Latte-lang-Highlighting`来完成安装, 也可以按照链接中的指示进行安装.

![](http://latte.cassite.net/images/highlight.png)

--

##运算符绑定

`Latte`支持运算符的重载  
除了已有的运算符行为之外，还有一些运算符可以用来重载， 将会被转换为方法调用

e.g.

	list + o
	; 和如下表达式相同
	list.add(o)
	
>在[operator.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/operator.lt)中获取更多信息

--

##DSL

`Latte`支持“看起来像运算符的方法调用”这种语法。它对于构建DSL非常有用。

e.g.

    db select id, name from User where id > 10 and name != 'cass' orderBy id.desc
    
它将被转化为如下方法调用

    db.select(id,name).form(User).where(id>10).and(name!='cass').orderBy(id.desc)
    
>在[statements.lts](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/statements.lts)中获取更多信息

--

##define/undef
    
`Latte`支持`define`/`undef`预处理

e.g.

    define 'CREATE TABLE' as 'class'
    define 'VARCHAR' as ':String'
    define 'NUMBER' as ':int'
    
    CREATE TABLE User(
        id NUMBER
        name VARCHAR
    )
    
    undef 'CREATE TABLE'
    undef 'VARCHAR'
    undef 'NUMBER'
   
>在[ltFileStructure.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/ltFileStructure.lt)中获取更多信息

--

##内部方法

`内部方法`指的是在方法中定义的另一个方法

e.g.

	outer()
		i=1
		j=2
		inner()
			return i + j + 3
		; 内部方法返回值是 i + j + 3
		res = inner()
		; res 的值应当为 6
		i=4
		res = inner()
		; res 的值应当为 9

**注意** 与许多其他语言不同，内部方法仅*捕获*局部变量的*值*， 但是*不能*改变它们。 在内部方法中对这些值所做的修改不会影响外部的局部变量。

--

##过程

`过程`是指由小括号括起来的一系列的表达式

e.g.

	res = (
		if a is null
			return null
		else
			return a+b
	)

如果a是`null`，那么这个过程的结果为`null`。否则，结果将为`a+b`。最终结果将被赋值给`res`

--

##Lambda

在`Latte`中, lambda表达式不仅能够在`函数式接口`上进行, 还能在`函数式抽象类`上进行.

`函数式抽象类`指的是一个“带有无参可访问的构造函数且只有一个未实现方法的抽象类”

e.g.

	abstract class Func
		abstract apply(o)=...  ; defines an abstract method
		
	func1 : Func = (x) -> x+x
	func2 : java::util::function::Function = (o) -> o+1
	func3 = (o) -> o + 1

	func1 is type Func  
	func2 is type java.util.function.Function  
	func3 is type lt.lang.function.Function1

在`lt.lang.function`中定义了27种Function，从Funcion0到Function26. 如果没有指定类型，那么将生成这些接口的实现类。

>在[advanced.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/advanced.lt)里查看更多有关`内部方法`, `过程` 和 `lambda` 的信息

--

##类型

`Latte`由强弱类型混合而成

	variable : Type
	method() : ReturnType
	
	; 或者这么写
	
	obj = 1
	method()=2

##JSON字面量

	map = {
		"id" : 23333,
		"name" : "cass",
		"repositories" : ["Latte-lang", "Style", "JSONBind"]
	}

末尾的`,`可以省略

>查看 [literals.lts](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/literals.lts) 获取更多信息

--

##类的定义

	class Foo(bar : int)
		field : int
		method()=...
	
定义了一个类. 如果在java中，我们会这么写：

	public class Foo {
		private int bar;
		private int field;
		
		public Foo(int bar){
			this.bar=bar;
		}
		
		public Object method(){
			return null;
		}
	}

--

##Data Class

	data class User(id, name)

定义了一个Data Class. Data Class 自动生成 `getters/setters/toString/equals/hashCode` 以及一个无参的构造函数.

你可以像其他类一样构造一个data class。你也可以这样构造之：

	User(id=1, name='my-name')

这种构造方式调用无参构造函数，并根据给出的值来调用setter。

>查看 [typeDef.lt](https://github.com/wkgcass/Latte-lang/blob/master/src/test/resources/lang-demo/typeDef.lt) 获取更多信息

--

##REPL

执行 `lt.repl.REPL`,或者执行 `maven package` 后的`jar`文件，你将会看到

    lt>
   
输入表达式,然后按两次`Enter`就可以获得结果