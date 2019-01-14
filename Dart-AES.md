今天用Dart重构一个移动端的网络框架，因为涉及到安全问题，我们的网络框架需要完成一下功能：

1、校验服务端证书；--- 只允许我们白名单的证书允许访问，避免域名劫持和Charles/Fiddler这些软件抓包；

2、数据传输要经过AES对称加密和GZip压缩；

3、支持GET和POST的Format格式；

第一步：在网络GET和POST请求部分还是很容易实现的，只要在pubspec.yaml里引入依赖库 http: ^0.12.0 就可以完成基础的http request；

第二步：数据压缩与解压：

                这部分也很容易，dart提供了现成的库：

                import 'dart:convert';

                import 'dart:io';

通过GZipDecoder和UTF8Decoder配合就可以完成，网上也有很多现成的例子，在这里就不赘述了。

第三步：数据加密/解密：

            本来觉得这部分也会很简单，类似cipher，encrypt这样的开源库都可以实现；但其实不然，

            1）cipher不支持dart2.0，如果添加了cipher的依赖，在执行package get命令时会提示cipher依赖需要dart2.0一下版本才可以；

            2）后面又转投encrypt，结果也是大失所望

  最终，在cipher的论坛里发现，Dart2.0以后cipher转向pointycastle了，于是兴冲冲的投入了pointycastle的怀抱；pointycastle没有让我失望，但是过程也有一点点的崎岖；

1、如何实现带向量因子的加解密？

String encrypt(String plainTxt) {

    final keyParams = KeyParameter(_key);

    final params = new ParametersWithIV(keyParams, _iv);

    var encryptCipher = new PaddedBlockCipher("AES/CBC/PKCS7");

    encryptCipher.init(true, new PaddedBlockCipherParameters(params, null));

    List<int> encypted = encryptCipher.process(utf8.encode(plainTxt));



    return base64.encode(encypted);

  }

切记，加密后的数据一定要进行base64编码；以前对加密没概念，所以经常会犯一些低级错误；

其实加解密是一个标准的过程，加密算法都是对int数组操作，所以整个过程是这样的：string --(utf8 encoding)--> int[]  ---(Algorithm)--> encrypt ---(base64)--> string

最后一定要将加密数据通过base64转换为string。

2、加密后的数据序列化

开始我用了String.fromCharCodes将Uint8List转换为String对象，但是考虑到这个方法没有编码相关，可能会有中文乱码问题，实际测试果然中文乱码；

于是换了个方式：utf8.decode，完美搞定！