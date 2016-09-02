I'm exercising at the the URL:

https://www.freecodecamp.cn/challenges/check-for-palindromes

and found something looks like in trouble: 
 
palindrome("0_0 (: /-\ :) 0-0")前面为下划线，后面为-,前后不一致

***

欢迎你的反馈。

此题考察的是验证一个字符串是否为回文。

前提是忽略掉特殊符号和大小写。

下划线和连接符都是特殊符号，应该忽略掉。

如何忽略掉特殊符号呢？

用正则是最简单的方式：

/[0-9a-zA-Z]/ 匹配常见字符

/^[0-9a-zA-Z]/ 匹配特殊字符

希望对你有用。

温馨提示：这里是wiki，提问请到Issue中。

