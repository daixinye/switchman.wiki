Welcome to the switchman wiki!

# Switchman v0.0.0
## 基本用例：HTTP代理v1
### 输入
1. config.yaml
```
example.daixinye.com
    host: 127.0.0.1
    port: 8000

example.daixinye.com/online
    host:example.daixinye.com
```
### 输出
1. 启动代理服务器，端口：9000
2. （打开浏览器，将HTTP代理绑定为 127.0.0.1:9000）访问 `example.daixinye.com`，网页内容显示为本地 `127.0.0.1:8000` 提供的内容
3. 访问`example.daixinye.com/online`，仍旧显示线上内容

