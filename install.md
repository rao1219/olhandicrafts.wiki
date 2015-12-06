

	cd 到服务器根目录(/opt/apache/)
	git clone https://github.com/rao1219/olhandicrafts

###  添加 conn/connect.php里的数据库信息  

	echo "$link=@mysql_connect("localhost","root","自己数据库的密码");" >>conn/connect.php
	echo "mysql_query('use **');" >>conn/connect.php //**这里填新建的数据库名

### data写入数据库
```sql
	LOAD DATA LOCAL INFILE './data.txt' INTO TABLE `crafts` Fields Terminated By '\t' Lines Terminated By '\n';
```

###  打开浏览器: [https://localhost/olhandicrafts](https://localhost/olhandicrafts) 就可以看了

###  手势识别
需要先安装intel RealSense SDK [戳这里下载](https://software.intel.com/zh-cn/intel-realsense-sdk/download)    
安起来比较费时间，几个包加起来2G左右，安之前要确认下电脑是否支持RealSense   
如果不安装，可以把程序切换到跳过手势识别而直接登陆的版本：

	git checkout dev-nocamera
	LAMPP restart


	