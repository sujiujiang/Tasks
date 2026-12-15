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

2. 定位 position：决定元素在页面里怎么摆放

   - `static`（默认）：正常文档流，按书写顺序排列，`top/left` 等不生效
   - `relative`（相对定位）：元素还在原来的位置，区别在于可用 `top/left/right/bottom` 相对自己原来的位置偏移，**可做参照物**让内部的绝对定位元素以它为基准
   - `absolute`（绝对定位）：脱离文档流，相对最近的一个 `position: relative/absolute/fixed` 的祖先元素定位；如果祖先都没定位，就相对整个页面
   - `fixed`（固定定位）：相对浏览器窗口定位，页面滚动时它不动（导航栏、回到顶部按钮、固定按钮）
   - 定位属性：`top`（上）、`bottom`（下）、`left`（左）、`right`（右），可以用像素或百分比
   - 用 `z-index` 控制什么元素在上方，数值越大越靠上
      > `z-index` 只对设置了 position（非 static）的元素生效。

3. Flex 弹性布局
给父元素写 `display: flex`，它的直接子元素就变成"弹性项目"，可以方便地控制排列方向、对齐和分配剩余空间
   1. 容器属性（写在父元素上）
      - `flex-direction`：主轴方向， `row`从左到右 `column` 从上到下
      - `justify-content`：主轴方向的对齐方式
      - `flex-start` 从头排；`center` 居中；`space-between` 两端对齐、中间间距相等；
      - `space-around` 每个项目两侧间距相等
      - `align-items`：交叉轴方向的对齐，`center` 表示垂直居中
      - `gap`：项目之间的间距
      - `flex-wrap: wrap`：一行放不下时允许换行
   2. 项目属性（写在子元素上）
      - `flex: 1`：让这个项目平分剩余空间
      - `flex: 0 0 34%`：不放大、不缩小、基础宽度固定比例

4. 变形 transform 与过渡 transition
   1. 变形
   - `translateX(-50%)`：沿 X 轴移动自身宽度的一半（可配合 `left:50%` 做水平居中）
   - `scale(1.08)`：放大到 1.08 倍 `scaleX(-1)` 水平翻转 `scaleY(-1)` 垂直翻转
   - `rotate(180deg)`：旋转 180 度
   - 多个变形可以叠加写在一起（ `transform: translateX(-50%) scale(1.08)`）
   2. 过渡

5. 伪元素 ::before 与内容生成
`::before` 会在元素内容的最前面插入一个"伪元素"，可以用 `content` 给它加内容，可做小图标、小圆点、小三角

6. 背景图 background
   - `background-image: url("images/xxx.png")`：设置背景图片
   - `background-repeat: no-repeat`：不重复平铺
   - `background-size: 100% 100%`：宽高都拉伸到和容器一样大
   - `background-position`：背景图位置

7. 颜色与透明度
   - 十六进制颜色（VS Code的好处是可以自定义图像化拖动来定制颜色）
   - `rgba(红,绿,蓝,透明度)`：最后一个值 0~1表示透明度

8. 其他小属性
   - `border-radius: 36px`：圆角，值越大越圆
   - `box-shadow: 0 6px 25px rgba(0,0,0,0.1)`：盒子阴影`(X偏移、Y偏移、模糊半径、颜色)`
   - `cursor: pointer`：鼠标移上去变成小手
   - `user-select: none`：禁止用户选中文字，连点时不会把文字选中变蓝；
   - `pointer-events: none`：让装饰图不响应鼠标事件
   - `overflow: hidden`：超出盒子边界的内容裁掉不显示
   - `display: none / block`：控制元素显示隐藏
   - `!important`：强制提高优先级，用来压过冲突的规则（减少使用）

9. 选择器补充
   - 后代选择器：如`.nav-list a` 选中 `.nav-list` 里面所有的 `<a>`；
   - 类选择器叠加：如`.qa-card.open .a` 表示"同时有 `qa-card` 和 `open` 两个类的元素里面的 `.a`"，用来写展开状态；
   - 属性选择器：如`a[target="_blank"]` 选中所有带 `target="_blank"` 属性的链接
   - 伪类 `:hover`：鼠标悬停状态，可做交互反馈

10. 层叠与优先级
      行内样式 `style=""` >ID 选择器 `#id` >类选择器 `.class`、属性选择器、伪类>标签选择器
   > 优先级相同时，后写的覆盖先写的

## 参考教程

1.  [前端入门教程](https://www.bilibili.com/video/BV1BT4y1W7Aw/?spm_id_from=333.1391.0.0&p=3&vd_source=55d46a5685dc926e8a5bbfd7be08a1c3)
2. [菜鸟教程]([HTML CSS | 菜鸟教程](https://www.runoob.com/html/html-css.html))

