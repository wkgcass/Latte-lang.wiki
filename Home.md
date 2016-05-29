#Syntax Help

check `src/test/resources/lang-demo` for syntax tutorials.

here's what every file explains

* [advanced.lt](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/advanced.lt) -- something about `inner method`, `procedure`, and `lambda`
* [literals.lts](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/literals.lts) -- about all literals in LessTyping
* [ltFileStructure.lt](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/ltFileStructure.lt) -- the general idea of a LessTyping file structure
* [operator.lt](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/operator.lt) -- info about operator binding
* [statements.lts](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/statements.lts) -- available statements in LessTyping, e.g. for, if, while...
* [typeDef.lt](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/typeDef.lt) -- things about definition of classes and interfaces

Generally the syntax looks like `Python`,  4 spaces indentation is forced , and it doesn't require `;` at the end of a statement/expression

comments are started by `;` , so it's ok if you like writing a `;` at the end of a line

multiple line comments are started with `/*` and end with `*/`

##Syntax Hightlighting
click [here](https://github.com/wkgcass/Atom-LessTyping-Highlighting) for highlighting on ATOM.   
You can search for `Atom-LessTyping-Highlighting` in `atom`, or follow the instructions in the link to have the plugin installed.

![](http://lesstyping.cassite.net/images/highlight.png)

--

##Operator Binding

`LessTyping` supports operator override  
besides built in operator behavior, there are several operators can be overridden, which will be converted to method invocation

e.g.

	list + o
	; same as
	list.add(o)
	
>check [operator.lt](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/operator.lt) for more info

--

##DSL

`LessTyping` supports a syntax that makes method invocation looks like using operators. It's useful for DSL programming.

e.g.

    db select id, name from User where id > 10 and name != 'cass' orderBy id.desc
    
which would be converted into method invocation

    db.select(id,name).form(User).where(id>10).and(name!='cass').orderBy(id.desc)
    
>check [statements.lts](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/statements.lts) for more info

--

##define/undef
    
`LessTyping` supports pre processing `define` and `undef`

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
   
>check [ltFileStructure.lt](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/ltFileStructure.lt) for more info

--

##Inner Method

an `Inner Method` means methods inside another method

e.g.

	outer()
		i=1
		j=2
		inner()
			return i + j + 3
		; the inner method returns i + j + 3
		res = inner()
		; res should be 6
		i=4
		res = inner()
		; res should be 9

NOTE THAT unlike may other languages, the inner method only captures the local variable values, but *cannot* change them. the changes made in the inner method cannot effect the local variables in the outer one

--

##Procedure

a `Procedure` is a list of statements surrounded by parenthese

e.g.

	res = (
		if a is null
			return null
		else
			return a+b
	)

if a is null, then the procedure's result would be null, otherwise, the result would be `a+b`. and the result would be assigned to variable `res`

--

##Lambda

in `LessTyping`, lambda can not only perform on `Functional Interfaces`, but also on `Functional Abstract Classes`.

a `Functional Abstract Class` means an abstract class with public constructor whose parameter count is 0, and the class have 1 and only 1 unimplemented method.

e.g.

	abstract class Func
		abstract apply(o)=...  ; defines an abstract method
		
	func1 : Func = (x) -> x+x
	func2 : java::util::function::Function = (o) -> o+1
	func3 = (o) -> o + 1
	
	list.stream().map((e)->e.toString).collect(Collectors.toList())

>func1 is type Func    
>func2 is type java.util.function.Function    
>func3 is type lt.lang.function.Function1

there are 27 Functions defined in `lt.lang.function`, ranges from Function0 to Function26. if no type is required, the lambda expression generates these functional interfaces' implementations.

>for more info about `inner method`, `procedure` and `lambda`, check [advanced.lt]([advanced.lt](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/advanced.lt))

--

##Types

`LessTyping` is a hybrid of strong and weak type language.

	variable : Type
	method() : ReturnType
	
	; or simple write :
	
	obj = 1
	method()=2
	
--

##JSON Literal

	map = {
		"id" : 23333,
		"name" : "cass",
		"repositories" : ["LessTyping", "Style", "JSONBind"]
	}

`,` at the end can be omitted

>check [literals.lts](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/literals.lts) for more info

--

##Class Definition

	class Foo(bar : int)
		field : int
		method()=...
	
defines a class. in java, we write :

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

Defines a data class. A data class automatically generates `getters/setters/toString/equals/hashCode` and a constructor with 0 parameters.

You can construct a data class just like other classes, or you can construct in this way:

	User(id=1, name='my-name')

This kink of construction invokes 0-parameter constructor, and invoke setters with given values.

>check [typeDef.lt](https://github.com/wkgcass/LessTyping/blob/master/src/test/resources/lang-demo/typeDef.lt) for more info

--

##REPL

run `lt.repl.REPL`, or start `jar` file generated via `maven package`, you will see

    lt>
   
Type expressions and double `Enter`, you will get the result