
参考：
https://www.runoob.com/jquery/jquery-selectors.html
在jquery中，元素选择可以使用字典方式 $("tag[attr = 'value']").attrfunc
$(document).ready(function(){
  $("button").click(function(){
    alert($("a[id='runoob']").attr("href"));
  });


页面中元素的 id 应该是唯一的，所以您要在页面中选取唯一的元素需要通过 #id 选择器。
如下的一个html页面，包含了一个关于button.click的事件响应，该事件响应函数隐藏了id=test的tag，但是html中包含了两个id==test的tag，点击按钮后，只有第一个元素被隐藏。
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8"> 
<title>菜鸟教程(runoob.com)</title> 
<script src="https://cdn.staticfile.org/jquery/1.10.2/jquery.min.js">
</script>
<script>
$(document).ready(function(){
  $("button").click(function(){
    $("#test").hide();
  });
});
</script>
</head>

<body>
<h2>这是一个标题</h2>
<p id="test">这是一个段落</p>
<p id="test">这是另外一个段落</p>
<button>点我</button>
</body>

</html>