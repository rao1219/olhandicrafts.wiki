## 使用php自行完成框架的开发
----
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
+ 部分个人信息采用md5加密，能有效防止XSS注入等恶意行为引起信息泄露，更加安全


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
~~ 用户选中商品加入购物车，数据以JSON的形式存入SESSION，查看购物车时从$_SESSION[‘orderlist’]里面拿出商品清单，将每条JSON解析出来发送给前端页面用以展示~~
+ 用户选中商品加入购物车，数据以数组的形式存入SESSION，查看购物车时从$_SESSION[‘orderlist’]里面拿出商品清单，发送给前端页面用以展示


#### [产品搜索](http://localhost/olhandicrafts/category.php?k_template=0&keywords=%E6%89%8B%E5%B7%A5)
#### [区域分类](http://localhost/olhandicrafts/category.php?k_template=0&keywords=%E6%89%8B%E5%B7%A5)
#### [产品众筹](http://localhost/olhandicrafts/groupchou.php)
#### [位置周边](http://localhost/olhandicrafts/nearby.php)
#### [论坛交流](http://localhost/olhandicrafts/communicate.php)
#### [轻松一刻](http://localhost/olhandicrafts/game.php)
#### [管理员权限](http://localhost/olhandicrafts/member.php)
