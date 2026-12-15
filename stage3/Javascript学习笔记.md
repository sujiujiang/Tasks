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



   ## 新学的补充 
1. JavaScript 的"语句"就是一行要执行的命令，并且对大小写极为敏感，变量名建议写为小驼峰

2. 注释
   - 单行注释用 `//`；
   - 多行注释用 `/* ... */`

3. 字符串、引号与模板
   - 字符串可以用单引号 `'...'` 或双引号 `"..."` 包起来
   - 字符串里如果要出现引号，可以用另一种引号包裹，例如 `'他说："你好"'`
   
4.  函数与回调函数
函数是"一段可以重复使用的代码"（类似一种事件），用 `function` 声明
   - **匿名函数**可作为事件的回调：不单独给函数起名字，而是直接把一段函数写在 `addEventListener` 的第二个参数位置，意思是"事件发生时，再执行这段代码"
   >javascript
   >按钮.addEventListener('click', function () {
   > // 点击后要做的事
   >});

5. 代码在html里的位置：`<script>` 标签
   - 类似css放在head作为总样式，js作为运动交互其应用元素需置于其前可放在body与html的关闭标签前
   - 也可以把 JS 写成单独的 `.js` 文件，用 `<script src="xxx.js"></script>` 引入（和 CSS 外部样式表类似）

6. DOM：用 JS 找到并操作页面元素
   DOM（Document Object Model，文档对象模型）把整个 HTML 页面看成一棵"节点树"，每个标签都是树上的一个节点。有了 DOM，JS 就能找到元素、改内容、改样式、绑定事件

7. 查找元素的常用方法

| 方法 | 作用 | 返回 |
| :--: | :--: | :--: |
| `document.getElementById('id名')` | 按 id 找**一个**元素 | 一个元素对象，找不到返回 `null` |
| `document.querySelector('选择器')` | 按 CSS 选择器找**第一个**匹配元素 | 一个元素对象 |
| `document.querySelectorAll('选择器')` | 按 CSS 选择器找**所有**匹配元素 | 一个类数组的 NodeList 集合 |
| `document.getElementsByClassName('类名')` | 按类名找一组元素 | HTMLCollection 集合 |

8. 父元素 parentElement
拿到一个元素后，可以用 `元素.parentElement` 拿到它的**直接父元素**(往上找一层)

9. 类名操作 classList
`元素.classList` 可以用来增、删、切换 CSS 类，比直接改 `className` 更方便：
   - `classList.add('open')`：添加一个类；
   - `classList.remove('open')`：移除一个类；
   - `classList.toggle('open')`：切换——有这个类就移除，没有就添加
   - `classList.contains('open')`：判断有没有这个类，返回 `true/false`

10. 遍历集合 forEach
`querySelectorAll` 返回的是一个类数组集合（NodeList），可以用`forEach` (类似打印机)逐个遍历，对每个元素执行同样的操作，会把集合里的每个元素依次传给回调函数

11. 事件绑定 addEventListener
`addEventListener(事件类型, 处理函数)` 用来给元素绑定事件，意思是"当某个事件发生时，执行某个函数"
   >javascript
   >元素.addEventListener('click', function () {
   >// 点击时执行
   >});
   - 第一个参数是事件名*不是 `'onclick'`*
   - 常用事件：
      - `click`（点击）
      - `mouseover`（鼠标移入）
      - `mouseout`（鼠标移出）
      - `scroll`（滚动）
      - `load`（加载完成）；

12. js就是：找元素 → 绑事件 → 改类名/样式
**先用选择器找到元素，再用 addEventListener 监听用户动作，最后在回调里改 DOM（类名、样式、内容）**