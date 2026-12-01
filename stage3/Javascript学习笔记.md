# Javascript学习笔记

Javascript是一种轻量级、解释型、面向对象的脚本语言，用以实现网页的动态效果、增加交互性

1. 导入方式：

   - 内联式：放在`<script>`标签中，而该标签可放在head或body里
   - 外部引入：保存在外部文件中，通过script的src属性引入（和css的外部样式表相似）
     - 按代码的顺序执行

2. 基础语法：

   - 变量的声明：（函数外声明的是作用于全局，内声明的则作用于局部）

     - `var(variable)`声明一个正常的变量
     - `let`（这个更好用、更常用）
     - `count`声明一个常量
       - undefined是变量**未被赋**值；null是明确变量**赋值**为空或不在

   - 控制语句：

     - 条件语句：

       1. if：执行一块代码块
       2. else：两条分支，选择执行
       3. else if：多个分支，为真执行

     - 循环语句：

       1. for：有限循环

          > for(初始化表达式；循环条件；迭代器（计算循环次数）){
          >
          > 		//循环体，即所执行的代码
          >
          > }

       2. while：达成条件前执行无限循环

          > while(循环条件){
          >
          > 		//循环体
          >
          > }

       3. do while

       4. 循环关键字：

          - break跳出循环结束执行
          - continue跳出当前循环剩下的代码但继续执行下一次循环

   - 函数：

     > function function_name函数名(参数1,参数2,参数3,...<s>可不写，表示不传参</s>){
     >
     > 		//函数体，所执行的代码块
     > 	
     > 		return 返回值;	//可选
     >
     > }

   - `console.log('控制台的日志显示');`相当于打印
   - `alert('弹窗内容显示')`

3. 事件处理：

   |    事件     |       描述       |
   | :---------: | :--------------: |
   |   onClick   |       点击       |
   | onMouseOver |     鼠标经过     |
   | onMouseOut  |     鼠标移出     |
   |  onChange   | 文本内容改变事件 |
   |  onSelect   |    文本框选中    |
   |   onFocus   |     光标聚集     |
   |   onBlur    |     移开光标     |

4. 事件绑定：

   1. HTML属性：script写一个函数，在html的标签里添加属性并引用函数

   2. DOM属性：

      - DOM(Document Object Model)

        &emsp;HTML或XML文件可以被视为一个文档树，具有层次结构然后会有很多个节点，

        ![Screenshot_20261130_154408_tv.danmaku.bili](D:\Huawei Share\Huawei Share\Screenshot_20261130_154408_tv.danmaku.bili.jpg)

   3. addEventListener方法