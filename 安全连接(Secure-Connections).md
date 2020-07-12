## 安全连接(Secure Connections)

> 保护你的网络流量

一旦你的在线游戏有了一定的人气后，人们就要尝试作弊了，你需要在游戏层和网络层考虑到这一点。RakNet通过提供安全连接处理了网络层问题。  

RakNet提供与256位TLS相当的数据安全性，具有前向保密(Forward secrecy)的高效256位椭圆曲线(Elliptic Curve)密钥协议保护服务端的每个连接。  
* Cookies：在握手包中使用无状态的cookie，类似SYN的cookie，其确保远端IP地址不会被欺骗。  
* 高效：过去2年发布和改进的现代技术被应用于提供安全性而无性能缺陷。  
* 前向保密：使用Tunnel Key Agreement的“Tabby”协议。如果未来某时服务端受到威胁，则之前交换的数据不能被解码。  
* 保护：每个消息都被消息认证码(message authentication code，MAC)和独一无二的标识符所编码和戳记，以此来保护敏感数据和阻止重发送(replay)。  
* 如果服务端key是预知的，就可以免疫活跃攻击(中间人)。  
* 椭圆曲线：Over finite field Fp, p = 2^n - c，c small。曲线形状：a' * x^2 + y^2 = 1 + d' * x^2 * y^2, a' = -1 (square in Fp)，d' (non square in Fp) -> order of curve = q * cofactor h, order of generator point = q. Curves satisfy MOV conditions and are not anomalous. Point operations performed with Extended Twisted Edwards group laws.  

安全连接会给每个包增加11字节且需花费时间计算，因此可能希望将使用限制为发行模式。  

> 使用

1. 在NativeFeatureIncludesOverrides.h添加#define LIBCAT_SECURITY 1。重新编译全部(Rebuild all)。
2. 引用Source/SecureHandshake.h。**不要从Source/cat引用任何文件。**
3. 提前创建公有和私有密钥。
```c++
cat::EasyHandshake::Initialize()
cat::EasyHandshake handshake;
char public_key[cat::EasyHandshake::PUBLIC_KEY_BYTES];
char private_key[cat::EasyHandshake::PRIVATE_KEY_BYTES];
handshake.GenerateServerKey(public_key, private_key);
```
4. 将公有和私有密钥保存到硬盘
```c++
fwrite(private_key, sizeof(private_key), 1, fp);
fwrite(public_key, sizeof(public_key), 1, fp);
```
5. 服务端应加载公有和私有密钥并将其传递给RakPeerInterface::InitializeSecurity()。不要发布私有密钥，其应该保密。
6. 客户端应加载公有密钥。公有密钥应跟随客户端程序一同发布，或从一安全地址下载。将公有密钥传递给RakPeerInterface::Connect()。
7. 正常连接服务端到客户端。  

可能的错误返回在packet->data[0]：  
**ID_REMOTE_SYSTEM_REQUIRES_PUBLIC_KEY：**未将公有密钥传递给RakPeerInterface::Connect()。  
**ID_OUR_SYSTEM_REQUIRES_SECURITY：**已将公有密钥传递给RakPeerInterface::Connect()，但是InitializeSecurity()在服务端未调用。  
**ID_PUBLIC_KEY_MISMATCH：**客户端与服务端的公有密钥不匹配。  

> 公有密钥传输

在尝试连接远端系统之前，应该在远端系统之上提前生成公有密钥，原因在于公有密钥是用来识别远端系统的，因此才知道作出回应的系统就是实际尝试连接的系统。攻击者可能知道公有密钥，但是他们不会知道私有密钥，因此他们就不能和你建立连接。  

对于P2P，应该运行一个自身安全的独立服务器，将公有密钥分发给服务器事先已知的客户端，连接到该服务器，上传端(peer)的公有密钥到数据库，然后等待连接进入。相应的，当某个端(peer)想要连接服务端的时候，连接服务端，下载该端的公有密钥，然后使用该公有密钥进行连接。  

你可以从[http://www.dx.net/raknet_dx.php](http://www.dx.net/raknet_dx.php)租借打折的独立服务器。  

备用方案：  
1. 可以使用PHPDirectoryServer传输公有密钥，尽管不安全，但它仅需要一个启用PHP的webhost(一般每月$5~$10)，比方案2要安全些。
2. 在RakPeer::Connect()中，将acceptAnyPublicKey设置为True以默认使用publicKey参数，这和3.0版本的RakNet中将InitializeSecurity()所有参数设为0很相似，这样就不必提前传输公有密钥了。  

参阅样例工程Samples\Encryption。  

## 参阅

* [Index](http://jenkinssoftware.com/raknet/manual/index.html)