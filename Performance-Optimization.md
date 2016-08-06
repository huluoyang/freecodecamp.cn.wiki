## 性能优化
性能是考核一个网站或应用程序的用户体验的重要指标，它的重要性类似于CPU在电脑中的地位。

我们买电脑，首要看的就是CPU，网站和APP也不例外。

优化是一个迭代的过程，没有最好，只有更好。

也就是说性能优化是一个需要长期投入，不停演进的过程。

千万不要急功近利、想着一步到位，这都是不理智的想法。

## 性能测试

测试工具有很多：雅虎的YSlow，谷歌的Web Speed Rank，站长工具等。

当然最详细，也是程序员最熟悉的莫过于chrome开发者工具。

测试站点：https://freecodecamp.cn

测试环境：合肥，10M教育带宽。Win7 64. Chrome

问题发现：前端js加载耗时过长。


![首页加载速度还可以](https://github.com/huluoyang/freecodecamp.cn/blob/dev/public/images/fcc-performance-1.png)

首页加载速度还可以
***

![课程页加载速度缓慢](https://github.com/huluoyang/freecodecamp.cn/blob/dev/public/images/fcc-performance-2.png)

课程页加载速度缓慢

vendor-challenges-da14e37495.js 大小1.2MB 加载用时43.61秒，这个js不加载完毕，无法点击前进按钮。

这个js文件的大小仅为1.2MB，为何加载需要用时43.61秒呢？



当前这个引导页将后面几张ppt的图片都一次都加载完成了，上图可以看见一张400kb的图片用时24秒。


问题总结：服务器带宽稍低。

优化建议：基于现有服务器带宽。可有效加速。

将css 和js都放在CDN上。像七牛云一个月估计也就10块钱左右。

图片启用懒加载。http://www.jq22.com/jquery-info390
