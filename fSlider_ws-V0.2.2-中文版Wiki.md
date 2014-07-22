fSlider_ws是一个Node.js的超轻量级的WebSocket扩展框架。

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

###[参考手册-Server端](https://github.com/abbshr/fSlider-WebSocketFramework/wiki/Server%E7%AB%AF%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C)

###[参考手册-Browser端](https://github.com/abbshr/fSlider-WebSocketFramework/wiki/Browser%E7%AB%AF%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C)