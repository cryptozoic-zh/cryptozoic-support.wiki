

## 一、基本说明

1.Cryptozoic公链是基于Ethererum公链升级改造的独立公链，目前所有的技术接入方式跟Ethererum相同，匿名有特殊差异，下文会详细说明。

2.VCC是Cryptozoic公链内部的基本流通币，不是任何其他链的代币。VCC与Cryptozoic的关系 跟 ETH与Ethererum的关系一样，币精度也是18位。

3.目前Cryptozoic公链未完全开源，只上线了区块链浏览器和数据同步节点客户端。

## 二、接入准备

### 1.软件准备

#### 1.1 gvc客户端

gvc客户端下载链接：[https://github.com/cryptozoic-io/support/tree/master/downloads/gvc](https://github.com/cryptozoic-io/support/tree/master/downloads/gvc) ，目前只有linux版本

gvc客户端英文说明：[https://github.com/cryptozoic-io/go-cryptozoic/wiki/Quick-Start](https://github.com/cryptozoic-io/go-cryptozoic/wiki/Quick-Start)

gvc特殊说明：

1.Cryptozoic公链的数据节点客户端叫做gvc，好比Ethererum公链的数据客户端叫做geth

2.gvc内部的指令和geth的内部指令相同，如果有geth操作经验，将无门槛使用gvc客户端

#### 1.2 cryptozoic区块链浏览器

浏览器地址：[http://www.vccscan.com/](http://www.vccscan.com/home)

浏览器说明：浏览器当前版本是基础版本，可以查到基础的地址信息、区块信息、交易信息、算力、挖矿难度等。

#### 1.3.web3 库

与geth客户端相同，gvc客户端目前通过rpc api与外部通信。用与geth通信相同web3库就可以完全跟gvc通信，api完全相同。

web3源码以及相关介绍：[https://github.com/ethereum/web3.js](https://github.com/ethereum/web3.js)

json rpc api介绍：[https://github.com/ethereum/wiki/wiki/JSON-RPC\#json-rpc-api](https://github.com/ethereum/wiki/wiki/JSON-RPC#json-rpc-api)

#### 1.4 vcc app

vcc app是vcc的手机端钱包。

下载地址：

* 官网下载 : [https://www.cryptozoic.io/](https://www.cryptozoic.io/)
* 中国社区下载：android: [https://fir.im/19bq](https://fir.im/19bq)；iOS：[https://fir.im/3a26](https://fir.im/3a26)

### 2.服务器准备

需要准备一台 linux服务器，建议配置：

操作系统要求：任选其一即可

* 64位 centos 7 以上 
* 64位 ubuntu 18.04以上 

服务器硬件要求：

* CPU：4核+
* 内存：8G+

## 三、接入流程

##### step 1.下载并运行gvc客户端，开启rpc，同步区块。可以参考

启动选项可以跟geth启动选项相同。
如果未搭建ETH节点，gvc启动选项可以参考以下启动指令：

```
nohup ./gvc --rpc --ws --rpcapi "db,eth,net,personal,web3,txpool" --rpccorsdomain "*" --wsorigins="*" --syncmode fast --allow-insecure-unlock &
```

注意：
1. --allow-insecure-unlock 选项是打开rpc 中account权限指令。
如果rpc中用到 personal.lockAccount,或者personal.unlockAccount，必须加上该选项。
2. 同步模式请用fast模式同步，这样意外退出之后，不会出现区块同步异常

##### step 2.使用web3 rpc-api 接入并验证数据

这个步骤和ETH的接入监听完全相同。

##### step 3.使用 vcc-app 在手机端转账进行充值测试。



