### 变量的定义
第一种：先声明后使用（和Java相似，java是类型在前，变量名在后，GO是变量名在前，类型在后）
var a int
a = 1

第二种：直接赋值
var a int = 1 
或者不指定类型根据值来判断
var a = 1

第三种：赋值声明(推荐方式，注：1、声明过的变量不可以使用赋值声明；2、仅适用于函数内部变量，不适用于全局变量)
a := 1

第四种：因式分解关键字（一般用于全局变量声明）

var (

a int

b bool //java中式Boolean，这里比较别扭

)

多变量可以在同一行声明：

a, b, c := 1, 2, "Q"

拓展：空标识符号_表示抛弃该值（一般用于函数的返回值），
例如：

`package main

import "fmt"

func main() {

  _,numb,strs := numbers() //只获取函数返回值的后两个

  fmt.Println(numb,strs)

}

//一个可以返回多个值的函数

func numbers()(int,int,string){

  a , b , c := 1 , 2 , "str"

  return a,b,c

}`

### 常量的定义
显式类型定义：const b string = "abc"

隐式类型定义：const b = "qwe"

多重赋值：const a, b, c = 1, "sun", flase

枚举类型：

const (

a = 0

b = 1

c = 2

)

常量可以用len(),cap(),unsafe(),Sizeof()函数表达式计算的值（必须是内置函数，否则编译不通过）

`package main

import "unsafe"

const (

	a = "abc"

	b = len(a)

	c = unsafe.Sizeof(a)

)

func main(){

	println(a, b, c)

}`

特殊常量iota：

iota是常量计数器只能在常量的表达式中使用。
iota在const关键字出现时被置为0，const中每新增一个常量iota计数加1。

例如：

`const a = iota // a=0

const (

b = iota //b=0

c //c=1

)`

可用于自定义枚举类型：

`package main

type Stereotype int

const (
	TypicalNoob Stereotype = iota // 0

	TypicalHipster                // 1

	TypicalUnixWizard             // 2
	
	_                             //3 这个值被跳过
	
    TypicalStartupFounder       //4

)

func main(){

	println(TypicalStartupFounder)

}`

定义数量级：

`type ByteSize float64

const (

    _           = iota                   // ignore first value by assigning to blank identifier

    KB ByteSize = 1 << (10 * iota) // 1 << (10*1)

    MB                                   // 1 << (10*2)

    GB                                   // 1 << (10*3)

    TB                                   // 1 << (10*4)

    PB                                   // 1 << (10*5)

    EB                                   // 1 << (10*6)

    ZB                                   // 1 << (10*7)

    YB                                   // 1 << (10*8)

)`

