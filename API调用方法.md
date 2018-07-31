#	OpenApi说明文档

## 快速入门

#### 关键字说明

	token: token令牌, 申请获得，唯一用户账号ID
	timestamp: 时间校验, 进行超时校验 一般 60s
	nonce: 唯一的请求ID (可选), 防止请求重复提交
	sign: 数据签名，签名后生成
	
	privateKey私钥: RSA私钥，数字签名使用，保障数据安全勿泄露
	signStr：被签名字符串
	signMd5：对signStr进行MD5加密后的数据
	params： 用户提交的参数

## 使用文档

#### 申请D2C开放平台权限

	向客服申请权限获得token和加密私钥
	
	token: 3b446a5b-9607-4e09-8c3d-12047e82764b
	加密私钥: MIICdgIBADANBgkqhkiG9w0BAQEFAA....4qqJ74Q2ofSAvsAA

#### 如何签名

	1.	对参数params进行筛选排序
		
		获取所有请求参数， 对参数按key值ASCII码升序排列，排除token， timestamp， nonce， sign
	
	2.	生成signStr需要签名字符串
		
		nonce 存在:	  ${token}_${timestamp}_${nonce}_${params}
		nonce 不存在：${token}_${timestamp}_${params}
	
	3. 对signStr进行MD5加密，生成signMd5
	
	4.	使用privateKey私钥对signMd5进行数字签名
	
		对privateKey私钥进行Base64.decode解码，然后进行RSA私钥加密，获得密文进行Base64.encodeBase64URLSafe 保证URL安全的Base64编码，即可获得sign签名密文
		
	5. 提交请求 可支持 HEAD提交（推荐）和参数提交
	
	HEAD提交: 将token, timestamp, nonce, sign 放入Http的Header中提交
	参数提交: 将token, timestamp, nonce, sign 放入参数中提交