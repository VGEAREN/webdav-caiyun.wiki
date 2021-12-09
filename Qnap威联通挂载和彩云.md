# Qnap威联通挂载和彩云

通过Container Station部署Docker项目，然后再通过文件总管挂载。



## Cookie获取

[Cookie获取](https://github.com/VGEAREN/webdav-caiyun/wiki/Cookie获取)


## Docker Compose部署

##### 点击创建应用程序

![创建应用程序](https://raw.githubusercontent.com/VGEAREN/webdav-caiyun/master/image/qnap/pic1.png)



##### 粘贴以下代码

```yml
version: '3'
services:
  caiyun-webdav:
    image: vgearen/caiyun-webdav
    container_name: caiyun-webdav
    restart: unless-stopped
    volumes:
      - /etc/localtime:/etc/localtime
    ports:
      - "8080:8080"
    tty: true
    environment:
      - TZ=Asia/Shanghai
      - CAIYUN_ACCOUNT=<change me>
      - CAIYUN_TOKEN=<change me>
      - CAIYUN_ENCRYPT=<change me>
      - CAIYUN_TEL=<change me>
      # - CAIYUN_AUTH_USER_NAME=<change me>
      # - CAIYUN_AUTH_PASSWORD=<change me>
```

代码中相应的东西改成自己的

![代码](https://raw.githubusercontent.com/VGEAREN/webdav-caiyun/master/image/qnap/pic2.png)

Browser Station访问`localhost:8080`，如果有目录出来的话就没问题了



## HybirdMount挂载

##### 打开HybridMount，创建远程装载 -> 创建网络磁盘装载

![创建远程装载](https://raw.githubusercontent.com/VGEAREN/webdav-caiyun/master/image/qnap/pic3.png)



##### 填写装载信息

![装载信息](https://raw.githubusercontent.com/VGEAREN/webdav-caiyun/master/image/qnap/pic5.png)



看下装载成功了没

![pic6](https://raw.githubusercontent.com/VGEAREN/webdav-caiyun/master/image/qnap/pic6.png)



最后去看看文件总管上挂载好了

![pic7](https://raw.githubusercontent.com/VGEAREN/webdav-caiyun/master/image/qnap/pic7.png)

