# 问题征集+解决

提交问题到issues会进行回复解决并同步更新到本页面

## no such file or directory

<img width="872" alt="image" src="https://user-images.githubusercontent.com/52586866/157864718-085c6e88-fbc1-482b-974c-48921dae576c.png">

### 解决

```
chmod 777 -r logs

或者

logs目录删掉重新创建（包括logs目录下的子目录）
```

## libpcap.so.0.8

<img width="1592" alt="image" src="https://user-images.githubusercontent.com/52586866/157865162-9c6c0395-adaf-47ba-b1c0-c34f6b9c2f36.png">

### 解决

```
yum install libpcap-devel
然后locate一下，发现了安装的是1.5.3版本，定位出/usr/lib64目录下的三个文件：
locate libpcap

/usr/lib64/libpcap.so
/usr/lib64/libpcap.so.1
/usr/lib64/libpcap.so.1.5.3

然后cd到/usr/lib64目录下，ls看一下那三个文件，发现libpcap.so和libpcap.so.1都是libpcap.so.1.5.3的软链接文件。
既然这样，那就再建一个软链接文件就好了：
ln -s libpcap.so.1.5.3 libpcap.so.0.8
```

## httpx结果为空

<img width="506" alt="image" src="https://user-images.githubusercontent.com/52586866/157870296-4a589d9c-ea47-4b07-99a4-d89dfc53a0ca.png">

## 解决

单纯的就是目标不存活 所以为空。

# Could not read providers from /root/.config/subfinder/provider-config.yaml: open /root/.config/subfinder/provider-config.yaml: no such file or directory

<img width="1089" alt="image" src="https://user-images.githubusercontent.com/52586866/157895617-fc9eb112-b3f9-4a23-84ad-4329b32d8dee.png">

## 解决

第一次运行会提示 后面在运行就不会提示这个了