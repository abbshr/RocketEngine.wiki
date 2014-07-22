fSlider_ws是一个Node.js的超轻量级的WebSocket扩展框架。

#### 诞生历史
诞生于项目fSlider。最初目的是为了给fSlider增加移动终端实时控制HTML5幻灯片播放功能，本不想重造轮子，但目前已有的框架如Socket.IO等过于重量级，有太多不需要的功能，由于轻量级质量的原因而不敢拿来使用。再加上那时正在研究WebSocket协议，于是打算自己写一个小型框架，不仅仅是使用，也当做是对知识的理解。由于目标很小，当初仅支持极少量utf8编码的文本传输。后来这学期学了计算机网络觉得很有意思，忽然记起来自己以前实现的这个不完整的应用层协议，于是头脑一热：不如把它变成一个独立的完整的开源项目。

#### 特色
+ 本着易于使用的原则，当然以容易使用为首～
+ 无论客户端还是服务器仅支持WebSocket协议，并且绝对轻量级。
+ 性能高不高，一试便知道～
+ 全面升级的事件驱动支持
+ 文本/二进制数据传输全部可用，而且提供了方便快捷的语法糖～
+ 命名空间支持，也就是说如果你想搞个多频道app，绝对没问题的～
+ 支持自定义事件（这个想法参考Socket.IO）
+ 自带配合Server的浏览器端框架
+ 框架很小，不过功能可不弱哦～
+ 详细的日志输出
+ 无第三方模块依赖（modules中的模块全是从这个项目分离出来的）
+ 适合newbies学习Node.js和WebSocket

#### 测试一下

```sh
npm install fslider_ws

npm test
```

#### 例子

这里用fSlider_ws写了一个简单的服务器，你会发现很像Socket.IO是不是…：

```js

  var fs = require('fs'),
      util = require('util'),
      http = require('http'),
      path = require('path');
  var wsf = require('../index.js'),
      WServer = wsf.Server;

  // statics hash
  var statics = {
    '/': './ws.html',
    '/event.js': '../node_modules/event.js/event.js',
    '/wsf.js': '../lib/browser/wsf.js'
  }

  // http server
  var httpd = http.createServer(function(req, res) {
    var dir = statics[req.url] || statics['/'];
    fs.readFile(path.join(__dirname, dir), function (err, file) {
      res.end(file);
    });
  });

  // listen on upgrade request
  wsf.listen(httpd, function(){
    util.log('wsf server start');
    console.log('open localhost:3000 to see what happened~')
  });

  // websocket server
  var ws = new WServer(httpd);

  ws.on('connected', function(socket) { 
    // no timeout limit
    //socket.setTimeout(0);
    
    // manual set the timeout to 10s
    socket.setTimeout(10 * 1000);
    
    // send binary data
    // listen on app-level event "data" from client
    socket.recive(function(data) {
      // every time when connected, send a random picture ^_^
      data = fs.readFileSync("" + parseInt(Math.random() * 5));
      socket.send(data);
    });

    // listen on app-level custom event from client
    socket.on('geek', function (data) {
      console.log(data);
      // emit app-level custom event to client
      socket.emit('geekcomming', data + ' Aizen');
    });

    // disconnect
    socket.on('disconnected', function (socket) {
      util.log('client id: ' + socket.id + ' offline');
    });
  });

  // start the http server
  httpd.listen(3000);
```

对应的客户端是这样的：

```html

  <body>
    <img id="ws"></img>
    <script src="fSlider_ws/node_modules/event.js/event.js"></script>
    <script src="fSlider_ws/lib/browser/wsf.js"></script>
    <script>
      /* reference usage */
      wsf.connect('ws://localhost:3000', function (socket) {
        // in default setting, 'reconnect' is enabled
        // invoke `socket.autoreconnect = false` to disabled
        console.log('connected');
        // set "normal-reconnect" no-delay
        // in "error-reconnect", once expire is set to 0, 
        // it'll automatic revalued to 6000
        socket.expire = 0;
        var bin = new Blob(['hihihi']);
        socket.send(bin);

        socket.on('error', function (data) {
          socket.close();
        });
        socket.on('close', function (info) {
          console.log('bye', info);
        })
        socket.recive(function (data) {
          bloburl = URL.createObjectURL(data);
          document.querySelector('#ws').src = bloburl;
        });
        socket.on('geekcomming', function (data) {
          console.log(data);
          socket.close();
        });
        socket.emit('geek', 'Ran');
    </script>
  </body>
```

### Server参考手册
Ok，下面进入正题。以下内容是fslider_ws提供的全部功能、详细配置参数以及全部系统级事件。

+ wsf对象
  - `wsf.listen`方法
    @httpServer，\[@callback\]  
    绑定fslider_ws的核心逻辑到一个http.Server实例，同时（全局模式）监听它的`upgrade`事件。
  - `wsf.close`方法
    @httpServer  
    取消对httpServer上`upgrade`事件的监听。
  - `wsf.connect`方法
+ wsf.Server类：\[@httpServer\],\[@options\]，创建wsfServer实例
  - `server.getSocketIdCluster`方法
    => Array  
    返回连接到当前server的客户端组成的数组。
  - `server.getClient`方法
    @id  
    => Client  
    根据给定id返回客户端实例
  - `server.getSocketsLength`方法
    => Number  
    返回连接到当前server的客户端数量
  - `server.bind`方法
    @server，\[@options\]  
    手动为server添加监听的HTTP服务器
  - `server.unbind`方法
    取消当前server的HTTP服务器绑定
  - `server.sysEmit`方法
    继承自EventEmitter.prototype.emit
  - `server.on`方法
    继承自EventEmitter.prototype.on
  - `server.emit`方法
    @client，@event，@data  
    覆盖了继承的.emit方法。向指定客户端发送event
  - `server.broadcast`方法
    @event，@data  
    向客户端广播event
  - `server.removeListener`方法
    继承自EventEmitter.prototype.removeListener
+ Client类：@socket，以net.Socket实例为参数实例化一个客户端Socket引用
  - `client.emit`方法
  @event，@data，\[@mask\]  
  覆盖了集成的.emit方法。向这个客户端发送event。
  - `client.on`方法  
  继承自EventEmitter.prototype.on。
  - `client.send`方法
  @data  
  `client.emit`的语法糖，向客户端触发`'data'`事件，等价于`client.emit('data', data)`。
  - `client.recive`方法
  @callback  
  `client.on`的语法糖，监听来自客户端的`data`事件，等价于`client.on('data', callback)`。
  - `client.emitCtrl`方法
  @Opcode，@statusCode，@Payload_data，\[@MASK\]  
  向客户端发送控制帧。一般该方法不需要应用程序去调用，应该由fslider_ws自己的逻辑控制调用。
  - `client.sysEmit`方法
  @event，@data  
  在服务器端触发系统级事件。常用于socket接收到来自客户端的事件消息时通知给应用程序。一般该方法不需要应用程序去调用，应该由fslider_ws自己的逻辑控制调用。
  - `client.setTimeout`方法
  @timeout  
  设置该socket的超时等待
  - `client.destory`方法
  强制关闭连接。即服务器自主断开底层TCP连接。
  - `client.close`方法
  正常关闭连接。发送`CLOSE HandShake Frame`。
  
##### System-Level Events

**Note：应用程序里定义的事件名称尽量不要与这些预定义的事件名称冲突**

+ wsf: 
  - `#listen`
    回调参数：绑定的http.Server实例。  
    当全局绑定一个http.Server实例时触发。
  - `#close`
    回调参数：解绑定的http.Server实例。  
    解除绑定一个http.Server实例时触发。
+ server
  - `#uptolimit`
    回调参数：server.MAX。  
    （全局）已连接的已达到最大连接数时，有新的请求时触发
  - `#connected`
    回调参数：client。  
    握手阶段完成时触发。
  - `#closing`
    回调参数：client。  
    （全局）当接收到来自客户端的关闭连接请求时触发。
  - `#disconnected`
    回调参数：client。  
    （全局）当底层连接完全关闭时触发。
  - `#drained`
    回调参数：socket.bufferSize。  
    （全局）当系统内核缓存清空时触发。
  - `#timeout`
    回调参数：undefined。  
    （全局）socket超时触发。
  - `#exception`
    回调参数：error。  
    （全局）当连接发生错误时触发。
+ client
  - `#uptolimit`
    回调参数：server.MAX。  
    已连接的已达到最大连接数时，有新的请求时触发
  - `#connected`
    回调参数：client。  
    握手阶段完成时触发。
  - `#closing`
    回调参数：client。  
    当接收到来自客户端的关闭连接请求时触发。
  - `#disconnected`
    回调参数：client。  
    当底层连接完全关闭时触发。
  - `#drained`
    回调参数：socket.bufferSize。  
    当系统内核缓存清空时触发。
  - `#timeout`
    回调参数：undefined。  
    socket超时触发。
  - `#exception`
    回调参数：error。  
    当连接发生错误时触发。
  - `#ping`
    回调参数：client。  
    收到Ping包时触发
  - `#pong`
    回调参数：client。
    收到Pong包时触发。  
  
### Browser参考手册
这部分是浏览器上的fslider_ws框架的详细使用说明。浏览器端的wsf依赖event.js模块。event.js为其提供了Custome-DOM事件驱动。

+ wsf对象
  - `wsf.connect`方法
    @ws_url，@callback  
    连接到fslider服务器
  - `wsf.emit`方法
    继承自event.js提供的EventEmitter.emit  
    触发系统级事件
  - `wsf.on`方法
    继承自event.js提供的EventEmitter.emit  
    监听系统级事件
  - `wsf.ref`属性
    页面中所有websocket连接的重连计时器的引用
+ socket对象
  - `socket.url`属性
    fslider服务器的url
  - `socket.cb`属性
    `connect`事件回调函数
  - `socket.expire`属性
    重新连接的等待时间（ms）
  - `socket.id`属性
    系统分配给每个socket的唯一标识
  - `socket.autoreconnect`属性
    是否自动重连
  - `socket.sysEmit`方法
    继承自event.js提供的EventEmitter.emit  
    触发系统级事件
  - `socket.emit`方法
    @event，@data
    覆盖event.js提供的EventEmitter.emit  
    向服务器发送event
  - `socket.on`方法
    监听来自服务器的事件
  - `socket.send`方法
    `socket.emit('date', data)`的语法糖。
  - `socket.recive`方法
    `socket.on('data', callback)`的语法糖。
  - `socket.close`方法
    发送关闭连接请求。

##### System-Level Events

**Note：应用程序里定义的事件名称尽量不要与这些预定义的事件名称冲突**

+ wsf
  - `#disconnect`
  回调参数：client。  
  （全局）有连接与服务器断开时触发。
+ socket
  - `#open`
    回调参数：client。  
    连接成功建立时触发。
  - `#close`
    回调参数：close_info。  
    连接关闭时触发。
  - `#error`
    回调参数：error。
    当连接中发生错误时触发。  