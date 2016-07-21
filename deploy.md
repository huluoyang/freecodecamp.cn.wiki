部署中经常遇到的就是：开发环境和线上环境的不一致的问题。

开发环境好好的，线上环境就有问题，而且问题非常诡异。

代码都是一样的，效果却不一致，这种问题经常让人非常崩溃。

举例：

开发环境中Bug弹出框中的按钮（求助，我发现了一个bug）指向的是[中文社区](https://github.com/huluoyang/freecodecamp.cn/wiki/Help-I've-Found-a-Bug);

线上环境中Bug弹出框中的按钮（求助，我发现了一个bug）指向的是[英文社区](https://github.com/freecodecamp/freecodecamp/wiki/Help-I've-Found-a-Bug);

控制此效果的代码位于：/client/commonFramework/binding.js中，
```
    $('#help-ive-found-a-bug-wiki-article').on('click', function() {
      window.open(
        'https://github.com/huluoyang/freecodecamp.cn/wiki/' +
          "Help-I've-Found-a-Bug",
        '_blank'
      );
    });

    $('#search-issue').on('click', function() {
      var queryIssue = window.location.href
        .toString()
        .split('?')[0]
        .replace(/(#*)$/, '');
      window.open(
        'https://github.com/huluoyang/freecodecamp.cn/issues?q=' +
        'is:issue is:all ' +
        (common.challengeName) +
        ' OR ' +
        queryIssue
          .substr(queryIssue.lastIndexOf('challenges/') + 11)
          .replace('/', ''), '_blank');
    });
```
代码是一样的，但效果却不一样，调试半天也没找到问题所在。

求助各路大神，如能解决，感激不尽啊。