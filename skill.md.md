# 技術調查

## 介面

* Bootstrap 4
* http://fabien-d.github.io/alertify.js/

## Database

* http://lokijs.org/ -- 很像 MongoDB 風格的記憶體資料庫
  * https://github.com/techfort/LokiJS/wiki
* https://github.com/kripken/sql.js -- sql 風格的記憶體資料庫。
* https://github.com/mapbox/node-sqlite3
* https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/Sqlite.jsm
* http://sqlfiddle.com/

希望能提供統一的 CURD 介面，然後後端可以選擇連 Redis, MongoDB, PostgreSQL, ....，當我們更換資料庫系統時，程式不需要做任何修改，只要連接的伺服器換掉就好了。

後端部分我們目前打算先搭配 mongodb ，之後再用 lokijs 加速 。

類似候選者：

* https://github.com/share/sharedb
* https://github.com/mapbox/node-sqlite3
* redis : 
  * [資料庫的好夥伴：Redis](http://blog.techbridge.cc/2016/06/18/redis-introduction/)
  * [Redis 教程](http://www.runoob.com/redis/redis-transactions.html)
  * http://openmymind.net/2011/11/8/Redis-Zero-To-Master-In-30-Minutes-Part-1/
  * http://tylerstroud.com/2014/11/18/storing-and-querying-objects-in-redis/


## gRPC (不採用)

* https://grpc.io/docs/quickstart/node.html
* https://www.facebook.com/fred.chien.9/posts/1843747805638552
* https://github.com/tmc/grpc-websocket-proxy

## GraphQL (不採用)

* https://github.com/chentsulin/awesome-graphql#lib-js
* [Day 18：GraphQL 入門 Part I - 從 REST 到 GraphQL](http://ithelp.ithome.com.tw/articles/10188294)

## TDD

本專案預計使用 (mocha and supertest) + chai BDD

* https://mochajs.org/
* http://chaijs.com/
* https://github.com/visionmedia/supertest
   * 競爭對手 : [Automating Google Chrome with Node.js](https://tutorialzine.com/2017/08/automating-google-chrome-with-node-js)
* [喝杯 Mocha 輕鬆打造 Node.js 的 TDD 生產線 (一群人協作就是要測試一下)](https://blog.ivanwei.co/2016/07/25/2016-07-25-getting-started-with-expressjs/)


## Google Map

* [Google Maps API](https://developers.google.com/maps/?hl=zh-tw)

* [Google Maps JavaScript API](https://developers.google.com/maps/documentation/javascript/?hl=zh-tw)
  * https://developers.google.com/maps/documentation/javascript/examples/
  * [取得金鑰/驗證](https://developers.google.com/maps/documentation/javascript/get-api-key)
  * [搜尋框](https://developers.google.com/maps/documentation/javascript/examples/places-searchbox)
  * [路徑導引](https://developers.google.com/maps/documentation/javascript/examples/directions-simple)
  * [路徑導引 - 有文字指示](https://developers.google.com/maps/documentation/javascript/examples/directions-panel)
  * [路徑導引 - 複雜版](https://developers.google.com/maps/documentation/javascript/examples/directions-complex)
  * [路徑導引 - 汽車、腳踏車、走路](https://developers.google.com/maps/documentation/javascript/examples/directions-travel-modes)
  * [在地圖上做各種繪製標示](https://developers.google.com/maps/documentation/javascript/examples/drawing-tools)
  * [街景](https://developers.google.com/maps/documentation/javascript/examples/streetview-embed)
  * [標記群集技術 (Marker-Clustering)](https://developers.google.com/maps/documentation/javascript/marker-clustering)
  * [追蹤定位技術](https://developers.google.com/maps/documentation/javascript/geolocation)
  * [範例專案:展示 Marker-Cluster 技術](https://github.com/googlemaps/js-marker-clusterer)
  * [DOM 事件偵測](https://developers.google.com/maps/documentation/javascript/examples/event-domListener)
  * [按下事件 click 處理](https://developers.google.com/maps/documentation/javascript/examples/event-simple)
  * [提示訊息 event-closure](https://developers.google.com/maps/documentation/javascript/examples/event-closure)
  * [放置標記 addMarker](https://developers.google.com/maps/documentation/javascript/examples/marker-labels)
  * [放置標記 placeMarkerAndPanTo](https://developers.google.com/maps/documentation/javascript/examples/event-arguments)
  * [放置可修改大小的矩形框](https://developers.google.com/maps/documentation/javascript/examples/rectangle-event)
  * [顯示、隱藏與清除標記 marker](https://developers.google.com/maps/documentation/javascript/examples/marker-remove)
  * [顯示縮放層級 zoomLevel 於某位置](https://developers.google.com/maps/documentation/javascript/examples/event-properties)
  * [標記的新增與移除](https://developers.google.com/maps/documentation/javascript/markers#add)
  * [自訂標記](https://developers.google.com/maps/documentation/javascript/custom-markers)
  * [資訊視窗](https://developers.google.com/maps/documentation/javascript/examples/infowindow-simple)
  * [語言國別本地化](https://developers.google.com/maps/documentation/javascript/examples/map-language)

* [Google Maps Android API](https://developers.google.com/maps/documentation/android-api/?hl=zh-tw)

