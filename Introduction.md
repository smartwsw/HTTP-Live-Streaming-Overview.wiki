#简介
如果你对以下任何一项感兴趣
- iPhone, iPod touch, iPad的音视频流
- 不需要特殊服务器软件的视频直播流
- 加密和验证的发送视频
那么你应该阅读这份文档.
HTTP流媒体能够让你从普通网络服务器通过HTTP发送音视频到iOS设备（包括iPhone, iPad, iPod touch和Apple TV）和桌面电脑(Mac OS X)用以播放. HTTP流媒体同时支持直播和回放预先录制内容.HTTP流媒体支持多种比特率的切换, 同时客户端也可以根据网络带宽自动切换. HTTP 同时提供通过HTTPS的媒体加密和用户验证使发布者保护他们的网络.
![](https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/StreamingMediaGuide/art/transport_stream_2x.png)

所有运行iOS3.0及更新版本的设备都内置一个支持HTTP流媒体的客户端. Safari浏览器能够在iPad和桌面电脑上的网页中播放视频流，或者在例如iPhone和iPod的小屏幕iOS设备上为HTTP视频流加载一个全屏的媒体播放器. Apple TV 2以及更新的版本包含了一个HTTP流媒体客户端.

> **重要:**通过移动蜂窝网络发送大量视频或音频数据的iPhone和iPad应用*被要求*使用HTTP流媒体。参见[应用要求]
(https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/StreamingMediaGuide/UsingHTTPLiveStreaming/UsingHTTPLiveStreaming.html#//apple_ref/doc/uid/TP40008332-CH102-SW5)

Safari会将含有`<video>`标签的资源以HTTP流媒体本地播放. Mac OS X开发者可以使用`QTKit`和`AVFoundation`框架来创建播放HTTP流媒体的桌面应用. iOS开发者可以使用`MediaPlayer`和`AVFoundation`框架来创建iOS应用.

> **重要：**当可能时，使用`<video>`标签来嵌入HTTP流媒体，仅在
