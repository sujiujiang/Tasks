# CSS学习笔记

## 我目前学到的内容

CSS，层叠样式表，用以美化页面

1. 语法结构：

> 选择器{
>
> ​		属性1:属性值1；
>
> ​		属性2:属性值2；
>
> }

2. 应用：在html的head中添加一对`<style>`然后开始写入css语法（即上方形式）
3. 三种导入：优先级：内联样式（直接用`style=""`属性放在html的标签里（span相当于多个标签选中））>内部样式表（head里定义，应用本文件内全部）>外部样式表（将css写成一个文件并以`<link>`导入，好处是可以使多个页面应用同一个效果）

> <link rel(relationship表示当前html与链接的关系（样式表关系stylesheet）)> href="(链接的目标)"

3. 选择器：选择针对的特定元素或一组元素
   - 元素选择器：顾名思义（同上）
   - 类选择器：所选类前加`.`，选择一类
   - ID选择器：前加`#`
   - 通用选择器：直接一个`*`

4. 属性：
   - color颜色
   - background-color背景颜色
   - font字体，这是一个复合属性，其后可以一次性设置完
   - font-size字体大小
   - font-family字体形式
   - font-weight字体粗细
   - line-height行高（行间距）
   - border-style边框样式（复合，遵循上右下左）
   - border-width边框粗细（复合，遵循上右下左）
   - border-color边框颜色（复合，遵循上右下左）
   - border-left左边框（上下左右类举）（复合）
   - width宽
   - high高（快捷键：“w值+h值”+tab）
5. 盒子模型：内容→padding内边距（内容与边框的距离）→border边框→margin外边距（边框与其他元素的距离）（三个都是复合属性）
   - 边框：样式（solid实线、dashed虚线、dotted点线、double双实线）、粗细、颜色
6. 布局：
   - 标准流（普通流、文档流）：严格按元素规定布局，元素书写顺序依次排列
   - 浮动（仅在父元素内浮动移动）
   - 定位
   - Flexbox和Grid：复杂自适应



## 补充

1. *{margin:0;padding:0}可以清除网页留白



## 参考教程

1.  [前端入门教程](https://www.bilibili.com/video/BV1BT4y1W7Aw/?spm_id_from=333.1391.0.0&p=3&vd_source=55d46a5685dc926e8a5bbfd7be08a1c3)
2. [菜鸟教程]([HTML CSS | 菜鸟教程](https://www.runoob.com/html/html-css.html))

