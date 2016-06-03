很多小伙伴和我一样，开始都在freecodecamp英文社区上学习，学分也积累了不少。

随着freecodecamp中文社区的建立，活跃用户越来越多，

越来越多人希望能把英文社区的学习进度同步到中文社区。

但由于freecodecamp.com并没有开放API，所以之前我都是通过手动同步的。

无比辛苦，上万行数据看得人都要疯，而且容易出错。

在帮了几个小伙伴同步数据后，我就实在受不了这种手工操作了。

故而开始写脚本，来抓取类似：freecodecamp.com/huluoyang上的学习数据，

然后分析、转化数据，最后导入到数据库。

数据同步的脚本在这里：[dataAsync.js](https://github.com/huluoyang/freecodecamp.cn/blob/dev/dataAsync.js)