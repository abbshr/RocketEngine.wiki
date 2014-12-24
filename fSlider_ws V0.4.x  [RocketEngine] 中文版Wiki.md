fSlider_ws是一个Node.js的超轻量级的WebSocket扩展框架。

####[诞生缘由](https://github.com/abbshr/fSlider-WebSocketFramework/wiki/%E8%AF%9E%E7%94%9F%E7%BC%98%E7%94%B1)

#### 特色
+ 本着易于使用的原则，当然以容易使用为首～
+ 无论客户端还是服务器仅支持WebSocket协议，并且绝对轻量级。
+ 性能高不高，一试便知道～
+ 全面升级的事件驱动支持
+ 文本/二进制数据传输全部可用，而且提供了方便快捷的语法糖～
+ 命名空间支持，也就是说如果你想搞个多频道app，绝对没问题的～
+ 支持自定义事件（这个想法参考Socket.IO）
+ 自带配合Server的浏览器端框架
+ 附带一个WebSocket non-browser客户端
+ 框架很小，不过功能可不弱哦～
+ 详细的日志输出
+ 无第三方模块依赖（modules中的模块全是从这个项目分离出来的）
+ 适合newbies学习Node.js和WebSocket

#### 依赖模块

+ [execQ](https://github.com/abbshr/execQ): 异步执行命令队列
+ [event.js](https://github.com/abbshr/event.js): Node-style前端Pub/Sub事件驱动编程框架
+ [colorlogger](https://github.com/abbshr/colorlogger): 保存/加载/输出彩色终端日志

### 测试一下

```bash
npm install fslider_ws

npm test
```
###[例子](https://github.com/abbshr/fSlider-WebSocketFramework/wiki/%E4%BE%8B%E5%AD%90)

###[参考手册-Server端](https://github.com/abbshr/fSlider-WebSocketFramework/wiki/Server%E7%AB%AF%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C)

###[参考手册-Browser端](https://github.com/abbshr/fSlider-WebSocketFramework/wiki/Browser%E7%AB%AF%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C)