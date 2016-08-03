I'm exercising at the the URL:

https://www.freecodecamp.cn/challenges/target-a-specific-child-of-an-element-using-jquery

and found something looks like in trouble:  

this task ask me add a class "bounce" to the 2nd child of $(".target")  

but when I add this line:"$(".target:nth-child(2)").addClass("bounce");" 
 
the window tips me "The second element in your target elements should bounce."

until I change it to "$(".target:nth-child(2)").addClass("animated bounce");",

the window alert me pass

***
你好，请将此问题迁移到Issue中。

此题要求添加bounce反弹效果，但单纯的bounce是没有反弹效果的，

前面必须先添加annimated动画。

所以正确如下：

$(".target:nth-child(2)").addClass("animated bounce");