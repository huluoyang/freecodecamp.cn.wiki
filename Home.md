欢迎参与freecodecamp翻译志愿者计划。

为了满足更多人对中文翻译的强烈需求，同时为了避免重复翻译，现在引入翻译流程。

翻译规范：

1、简单词汇可不翻译，例如：freecodecamp、web，保持原样输出即可。

2、重点翻译难以理解词汇，例如：portfolio。

3、语句通顺，一定要考虑阅读习惯。

翻译课程：

打开https://github.com/huluoyang/freecodecamp.cn/tree/dev/seed/challenges

更改课程对应的.json文件中的discription 和 tests 部分即可，title请不要翻译，

因为title会附加在url后面，如果是中文会有问题。

另外翻译时请万分注意标点符号，少一个符号或多一个符号都会造成课程录入数据库报错。

例如：
```
"description": [
  "现在让我们来改变某些文本的颜色。",
  "我们可以通过修改<code>h2</code>元素的<code>style</code>来达到目的。",
  "负责颜色（color）的样式（style）是color样式。",
  "以下是如何将你的<code>h2</code>元素的文本颜色设置为蓝色的方法："    //错误
  "以下是如何将你的<code>h2</code>元素的文本颜色设置为蓝色的方法：",   //正确
  "<code>&#60;h2 style=\"color: blue\"&#62;CatPhotoApp&#60;/h2&#62;</code>",
  "修改你的<code>h2</code>元素的style，让文本的颜色变为红色。"
],
"tests": [
 - "assert($(\"a\").attr(\"href\") === \"#\", 'message: Your <code>a</code> element should be a dead link with a <code>href</code> attribute set to \"#\".');"
 + "assert($(\"a\").attr(\"href\") === \"#\", 'message: 通过把<code>href</code>属性设置为\"#\"，你的<code>a</code>元素应该是一个死链接。 ');"
],
```

翻译过程中遇到问题，请参阅课程第一章节的翻译记录。

多谢参与，^-^，一边学编程，一边练英文，何乐而不为。

任务分配：根据自己正在学的章节或已经学过的章节来领取翻译任务

进度要求：每个json文件内容都不少，为了让大家看到你的翻译进展，同时提高自身的翻译成就感，请你边翻译边提交。

详细进度：

| 课程            | 章节           |  领取人         | 翻译进度
| :------------- | :------------- | :------------- | :------------- |
| 00-getting-started|getting-started.json| @huluoyang       | 100%       |
| 01-front-end-development|html5-and-css.json  | @huluoyang @tEgRaT    | 70%       |
| 01-front-end-development|bootstrap.json  |  @Hopsken @HQ-Dev  |  20%      |  
| 01-front-end-development|gear-up-for-success.json  | @jhonny-me    | 100%       |
| 01-front-end-development|jquery.json  |  @gilldong  | 0      |
| 01-front-end-development|basic-ziplines.json  |  @xxks-kkk  | 0       |
| 01-front-end-development|base-javascript.json  |  @workcheng  | 0       |
| 01-front-end-development|object-oriented-and-functional-programming.json  | @KevinHu-1024   | 0       |
| 01-front-end-development|basic-bonfires.json  |    | 0       |
| 01-front-end-development|json-apis-and-ajax.json  |  @armysheng  |     40%   |
| 01-front-end-development|intermediate-ziplines.json  |    | 0       |
| 01-front-end-development|intermediate-bonfires.json  |    | 0       |
| 01-front-end-development|advanced-bonfires.json  |    | 0       |
| 01-front-end-development|advanced-ziplines.json  |    | 0       |
| 01-front-end-development|front-end-development-certificate.json  |    | 0       |
| 02-data-visualization|sass.json  |    | 0       |
| 02-data-visualization|react.json  |    | 0       |
| 02-data-visualization|react-projects.json  |    | 0       |
| 02-data-visualization|d3.json  |    | 0       |
| 02-data-visualization|data-visualization-projects.json  |    | 0       |
| 02-data-visualization|data-visualization-certificate.json  |    | 0       |
| 03-back-end-development|automated-testing-and-debugging.json  |    | 0       |
| 03-back-end-development|git.json  |    | 0       |
| 03-back-end-development|nodejs-and-express.json  |    | 0       |
| 03-back-end-development|mongodb.json  |    | 0       |
| 03-back-end-development|api-projects.json  |    | 0       |
| 03-back-end-development|dynamic-web-application.json  |    | 0       |
| 03-back-end-development|back-end-development.json  |    | 0       |
| 04-video-challenges|computer-basics.json  |    | 0       |
| 04-video-challenges|dom.json  |    | 0       |
| 04-video-challenges|jslingo.json  |    | 0       |
| 04-video-challenges|chromedevtools.json  |    | 0       |
| 04-video-challenges|bigonotation.json  |    | 0       |

各位感兴趣想参与翻译的可以在表格上签上你的大名，

一边学编程、一边练英文、还能帮到人，何乐而不为。

提交方式：

1、fork此项目，创建分支，本地更改后pullrequest。

2、边学习边翻译，翻译好后直接发邮件给我即可(huluoyang@freecodecamp.cn)。

wish you go go go!
