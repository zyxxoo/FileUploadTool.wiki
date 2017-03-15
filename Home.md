Welcome to the FileUploadTool wiki!

将 项目打成 jar 包，这里用{jarName}代表 jar 包名称

服务端
1. 配置文件
config 指定一个配置文件，配置案例:

#config.properties
server.port=9090 #服务端绑定端口
server.store_path=D:\ #接收文件保存的路径
2. 启动
执行 java -classpath {jarName} com.blueware.service.Main --config=config.properties

客户端
1. 启动
执行 java -classpath {jarName} com.blueware.client.Main -h=127.0.0.1:9090 -f=D:\xx.mp3

参数解释
-h 指定服务器地址和端口
-f 指定要传输的文件或者文件夹(如果是文件夹，会将文件夹中所有的可读文件传输到服务端指定的路径下)


缺失功能：
 主要是方便自己用的，有些功能也就没有添加(未来可能会添加)
 1. 断点续传
 2. 多线程上传
 3. 更友好的提示
 




