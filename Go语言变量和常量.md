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

拓展：空标识符号_表示抛弃该值（一般用于函数的返回值），例如：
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
