以下是Non-Browser客户端使用手册

伪装浏览器连接到一个Websocket Server.目前可以模拟浏览器进行WebSocket连接等等,未来将用于fSlider服务器的远程控制.

+ `wsf.connect`方法 @wsurl,@callback(client)
+ `client.fragmentSize`属性,设置分片大小(byte)
+ `client.close`方法 @code,@reason
   发送close frame  
+ `client.recive`
+ `client.send`
+ `client.emit`
+ `client.emitCtrl`
+ `client.on`