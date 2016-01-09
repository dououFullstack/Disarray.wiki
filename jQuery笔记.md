#### 效果

1. $(selector).animate({params},speed,callback);
 - CSS position 属性要设置为 relative、fixed 或 absolute！
 - 当使用animate时必须使用 paddingLeft 而不是 padding-left(Camel标记法)

1. $(selector).stop(stopAll,goToEnd);

1. Callback 函数在当前动画 100% 完成之后执行。

1. $("#p1").css("color","red").slideUp(2000).slideDown(2000);
 - Chaining 允许我们在一条语句中运行多个 jQuery 方法

#### jQuery Html

1. 删除元素/内容
 - 如需删除元素和内容，一般可使用以下两个 jQuery 方法：
    - remove() - 删除被选元素（及其子元素）.remove(".italic")删除选中的class
    - empty() - 从被选元素中删除子元素