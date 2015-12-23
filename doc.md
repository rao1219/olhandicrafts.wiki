## 使用php自行完成框架的开发
----

### 底层框架

+ 网站从底层数据库，后端框架，前端页面都采用自主设计和开发
+ 相比于opencart等厚重的框架，我们自主开发的这套框架具有代码结构简单，部署方便，响应速度更快的优点
+ 需求发布，购物车，订单处理等基础功能完备
+ 创新性地嵌入了Intel RealSense 手势识别技术用以登陆验证，代替繁复的验证码输入，提高用户体验


### 数据库

+ 编写爬虫程序获取了淘宝近四万条手工艺产品的数据，数据库信息庞大，包含各类手工艺产品，地域几乎覆盖到全国，以及部分海外地区
+ 具有完备的站内搜索功能，可按照用户、产地、产品信息等进行搜索和排序
+ 信息存储用到md5加密技术，使重要信息的存储更安全


### 前端页面
+ 前端使用了html5的一些新特性如canvas,animation,CSS3自适应窗口等
+ 使用jQuery和一些原生js操作达到ajax的交互效果，增强用户体验
+ 嵌入了一些h5小游戏，订单抽奖，节日欢迎页，自动问答机器人等，增强趣味性


### API包括

+ 底层数据操作  
+ 用户管理  
+ 订单管理  
+ 需求管理  
+ Session management   

### 网站功能
#### [个人账户](http://localhost/olhandicrafts/member.php)
+ 提供登陆注册、设定收件地址等初始信息、可对密码邮箱手机，用户头像等进行修改
+ 可查看订单、众筹记录、我的发布
+ 部分个人信息采用md5加密，能有效防止信息泄露，更加安全


#### [手势登录](http://localhost/olhandicrafts/camera.php)
+ 手势识别使用Intel RealSense SDK，能对V字手势进行识别并返回结果
+ 取代繁复的登陆验证码操作，提高用户体验
+ 应用程序在本地，使用ActiveX的方式将C++的QT主程序嵌入浏览器


#### [需求发布](http://localhost/olhandicrafts/member.php?act=rent)
+ 可以对用户需求进行个性定制
+ 发布框使用jQuery实现，支持文本格式，图片，视频，超链接，小文件，qq表情
+ upload里用户上传的文件同样采用md5加密，防止用户信息泄露
+ 缓存管理，对上传的文件先进行文件头查重，避免重复内容文件的上传


#### [订单处理](http://localhost/olhandicrafts/items.php?id=1)

+ 用户选中商品加入购物车，数据以数组的形式存入SESSION，查看购物车时从$_SESSION[‘orderlist’]里面拿出商品清单，发送给前端页面用以展示


#### [产品搜索](http://localhost/olhandicrafts/category.php?k_template=0&keywords=%E6%89%8B%E5%B7%A5)

+ 使用java Jsoup爬虫程序对淘宝上以不同地域关键字和不同分类的手工艺商品信息（商品名，价格，描述，成交记录，店铺信息，淘宝url，图片链接等）进行获取，得到大约4万条商品信息按相关度进行排序写入本地数据库
+ 前端js预检查输入的合法性，只允许以空格分开的最多两个字段信息
+ 字符串匹配数据库中的商品名或地址


#### [区域分类](http://localhost/olhandicrafts/category.php?k_template=0&keywords=%E6%89%8B%E5%B7%A5)

+ 可以按照地名进行搜索，数据库信息比较庞大，几乎覆盖到全国，以及部分海外地区

#### [产品众筹](http://localhost/olhandicrafts/groupchou.php)
#### [位置周边](http://localhost/olhandicrafts/nearby.php)

+ 位置信息使用高德提供的地图API
+ 通过IP判断所处城市信息，视图定位到当前区域并展示周边产品信息

#### [论坛交流](http://localhost/olhandicrafts/communicate.php)

+ 论坛采用discuz！可动态评论，点赞，转发等


#### [轻松一刻](http://localhost/olhandicrafts/game.php)

+ 轻松一刻内嵌了3个h5小游戏
+ 贪吃蛇是原生js-dom操作，除了jquery外没有用到其他框架 
+ 后两个移植自android平台，原项目是基于javascript语言，cocos2d-x游戏引擎 从安卓平台移植到h5 修改参数把视图适配成浏览器端

#### [订单抽奖]()
#### [机器人客服](http://localhost/olhandicrafts/robot.php)
#### [管理员权限](http://localhost/olhandicrafts/member.php)
+ 管理员拥有高级权限,可以查看订单表，查看众筹表，查看产品表，查看评价表