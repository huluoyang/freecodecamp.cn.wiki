https://freecodecamp.cn/challenges/symmetric-difference#?solution=function%20sym()%20%7B%0A%0A%20%20var%20args%20%3D%20Array.prototype.slice.call(arguments)%3B%0A%0A%20%20return%20args.reduce(function%20(a%2C%20b)%20%7B%0A%0A%20%20%20%20return%20filterFunction(a%2C%20b)%0A%20%20%20%20%20%20.concat(filterFunction(b%2C%20a))%0A%20%20%20%20%20%20.filter(function(obj%2C%20index%2C%20arr)%20%7B%0A%20%20%20%20%20%20%20%20return%20arr.indexOf(obj)%20%3D%3D%3D%20index%3B%0A%20%20%20%20%20%20%7D)%3B%0A%20%20%20%20%0A%20%20%20%20function%20filterFunction(a%2C%20b)%20%7B%0A%20%20%20%20%20%20return%20a.filter(function(obj)%20%7B%0A%20%20%20%20%20%20%20%20return%20b.indexOf(obj)%20%3D%3D%3D%20-1%3B%0A%20%20%20%20%20%20%7D)%3B%0A%20%20%20%20%7D%0A%20%20%20%20%0A%20%20%7D)%3B%0A%20%0A%7D%0A%0Asym(%5B1%2C2%2C3%5D%2C%5B2%2C3%2C4%2C3%5D%2C%5B4%2C9%2C3%2C7%5D)%3B%2F%2F%5B1%2C9%2C3%2C7%5D%0A

举例:
sym([1,2,3],[2,3,4,3],[4,9,3,7]);//[1,9,3,7]


对等差分 ：所有只在两个集合其中之一的元素组成的集合

那么3  觉得不应该在结果里面。

***
多谢反馈，此处是wiki，下次请在Issue提交问题，多谢合作。

此题我查阅资料后，大部分文章介绍的都是简单的2个数组，求2个数组的之间的逻辑关系。

但此题，对函数参数没有要求，可能为2个以上的数组。

那么问题来了：如何处理多个数组之间的逻辑关系呢。

以[1,2,3],[2,3,4,3],[4,9,3,7]为例：

两两比对是正确的方式，否则无法处理。

请注意这里求的是多个数组间的逻辑关系，而不是值是否包含与被包含。