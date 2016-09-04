I'm exercising at the the URL:

https://www.freecodecamp.cn/challenges/check-for-palindromes

and found something looks like in trouble:

题目要求palindrome("0_0 (: /-\ :) 0-0") 而str传的值却为("0_0 (: /- :) 0-0") 前后不一致

***
没有不一致，你测试下便知。
这只是测试用例，你所关注的应该是如何过滤掉这些特殊符号和空格。
提示:用正则/[^a-zA-Z0-9]/g 找出所有需要过滤的字符，然后通过replace替换为空字符串。
最后请移交问题到Issue。