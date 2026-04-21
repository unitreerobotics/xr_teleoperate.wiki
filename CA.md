# 1. Certificate Deployment and Configuration Process
## 1.1 Generate Root CA (Self-Signed Certificate)

Create a root Certificate Authority (CA) by generating a private key and a self-signed certificate; this CA acts as the trust anchor in a Public Key Infrastructure (PKI), meaning any certificate signed by it can be trusted by clients that install this root.

生成一个根证书机构（CA），包含私钥和自签名证书；这个 CA 是整个 PKI 体系的信任根，只要客户端信任它，就会信任它签发的所有证书。

From a technical perspective, this step establishes a cryptographic root of trust: the private key is used to sign certificates, while the self-signed certificate binds the CA’s identity to its public key.

从专业角度看，这一步建立了一个“信任锚点”：私钥用于签名，根证书把“CA 身份”和“公钥”绑定在一起。

The command generates a CA private key (unitree_xr_teleoperate_ca.key) used for signing, and a root certificate (unitree_xr_teleoperate_ca.crt) used for distribution to clients.

该命令会生成 CA 私钥（用于签发证书）和根证书（用于分发到客户端作为信任依据）。

Conceptually, this is like creating your own “certificate authority office” that can officially approve identities.

通俗理解，就是你自己成立了一个“发证机构”，以后所有证书都由你盖章才算数。

```bash
openssl req -x509 -newkey rsa:2048 -nodes \
-keyout unitree_xr_teleoperate_ca.key \
-out unitree_xr_teleoperate_ca.crt \
-days 3650 -subj "/CN=xr_teleoperate"
```

---

## 1.2 Generate Server Private Key

Generate a private key for the server, which will be used for both certificate request generation and TLS encryption during secure communication.

生成服务器私钥，用于后续生成证书请求以及 TLS 加密通信过程。

Technically, this key is part of an asymmetric key pair: the private key remains on the server, while the corresponding public key will be embedded in the certificate.

从技术上讲，这是非对称加密的一部分：私钥保存在服务器端，对应的公钥会被写入证书中。

The output file key.pem is the server’s private key and must remain confidential; if leaked, attackers can impersonate the server.

输出文件 key.pem 是服务器私钥，必须严格保密，一旦泄露，攻击者可以伪装成服务器。

Conceptually, this is the server’s “secret identity credential” that proves it owns the certificate.

通俗理解，这是服务器的“核心秘密凭证”，只有它自己知道。

```bash
openssl genrsa -out key.pem 2048
```

---

## 1.3 Create Certificate Signing Request (CSR)

Create a Certificate Signing Request (CSR) that contains the server’s public key and identity information such as Common Name (CN) and optionally Subject Alternative Names (SAN).

生成证书签名请求（CSR），其中包含服务器公钥以及身份信息（如 CN、SAN）。

From a PKI perspective, the CSR is a structured request that asks a CA to certify that a given public key belongs to a specific identity.

从 PKI 角度看，CSR 是一个结构化请求，用来让 CA 证明“某个公钥属于某个身份”。

The command outputs server.csr, which includes the public key derived from key.pem and is signed by the private key to ensure integrity.

该命令生成 server.csr，其中包含从 key.pem 派生的公钥，并由私钥签名以保证内容未被篡改。

Conceptually, this is like submitting an application form with your identity and proof of ownership of the key.

通俗理解，就是提交一份“申请表”，说明你是谁，并证明这把公钥确实是你的。

```bash
openssl req -new -key key.pem \
-out server.csr \
-subj "/CN=localhost"
```

---

## 1.4 Sign Server Certificate with CA

Use the CA’s private key to sign the CSR and issue a server certificate, creating a trusted binding between the server’s identity and its public key.

使用 CA 私钥对 CSR 进行签名，生成服务器证书，从而建立“身份与公钥之间的可信绑定”。

Technically, this step verifies the CSR and produces an X.509 certificate (cert.pem) that includes issuer information (CA), subject information (server), validity period, and extensions such as SAN.

从技术上讲，这一步会生成一个 X.509 证书（cert.pem），包含签发者（CA）、主体（服务器）、有效期以及 SAN 等扩展信息。

The process also creates a serial number file (.srl) to uniquely identify issued certificates.

同时会生成序列号文件（.srl），用于唯一标识每一个签发的证书。

Conceptually, this is the CA officially “approving and stamping” the server’s identity.

通俗理解，就是 CA 给你的申请“盖章”，变成正式身份证。

`openssl_san.conf` is an OpenSSL configuration file. It is used to define the SAN (Subject Alternative Name) field in a certificate. The SAN field specifies which IP addresses or domain names the certificate is valid for. If a certificate does not include a SAN, modern clients (such as browsers, WebRTC, and many TLS libraries) will reject it or mark it as invalid, even if the certificate is signed by a trusted CA. This is because SAN is now the standard field used for hostname or IP verification. The role of SAN is to list all valid domain names or IP addresses that the certificate can represent during a TLS connection.

`openssl_san.conf` 是一个 OpenSSL 配置文件，用于定义证书中的 SAN（主题备用名称）字段。SAN 字段用于指定证书适用于哪些 IP 地址或域名。如果证书中没有 SAN，现代客户端（如浏览器、WebRTC 和许多 TLS 库）通常会拒绝或判定该证书无效，即使该证书是由受信任的 CA 签发的。这是因为现在主机名或 IP 的校验是基于 SAN 字段完成的。SAN 的作用是在 TLS 连接过程中列出证书可以代表的所有有效域名或 IP 地址。


This is an example configuration for `openssl_san.conf`. Please fill in the IP address according to your requirements.

这是`openssl_san.conf`的参开示例内容，请根据您所需要的ip地址进行填写

```
subjectAltName = @alt_names

[alt_names]
DNS.1 = localhost
IP.1 = 192.168.123.2
IP.2 = 192.168.123.3
IP.3 = 192.168.123.4
IP.4 = 192.168.123.5
IP.5 = 192.168.123.6
IP.6 = 192.168.123.7
# The following section is partially omitted according to a pattern.
# 下方部分内容按规律省略
IP.252 = 192.168.123.253
IP.253 = 192.168.123.254
```

```bash
openssl x509 -req -in server.csr \
-CA unitree_xr_teleoperate_ca.crt \
-CAkey unitree_xr_teleoperate_ca.key \
-CAcreateserial \
-out cert.pem -days 3650 -sha256 \
-extfile openssl_san.cnf
```


---

## 1.5 Deploy Certificate on Server

Configure the server to use the signed certificate (cert.pem) together with the private key (key.pem) to enable TLS-based secure communication such as HTTPS or WebRTC.

将服务器证书 cert.pem 和私钥 key.pem 一起配置到服务中，用于开启基于 TLS 的安全通信（如 HTTPS/WebRTC）。

During a TLS handshake, the server presents its certificate to the client and proves possession of the private key, establishing an encrypted channel.

在 TLS 握手过程中，服务器会出示证书并证明自己拥有对应私钥，从而建立加密通信通道。

The certificate provides identity, while the private key enables cryptographic operations like key exchange and decryption.

证书用于证明身份，私钥用于执行加密操作（如密钥交换和解密）。

Conceptually, the server is now showing an “official ID card” and proving it is genuine.

通俗理解，就是服务器拿出身份证，同时证明“这个身份证确实是我的”。

```bash
Server uses: cert.pem + key.pem
```

---

## 1.6 Client Trust Installation & Verification

Install the root CA certificate on client devices so they trust it, and during connection, verify that the server certificate is signed by this trusted CA and matches the requested host.

在客户端安装根 CA 证书建立信任，并在连接时验证服务器证书是否由该 CA 签发且与访问目标匹配。

Technically, the client validates the certificate chain, checks the signature against the trusted CA, verifies the validity period, and ensures the hostname/IP matches the certificate’s SAN.

从技术上讲，客户端会验证证书链、检查签名是否来自受信任 CA、确认有效期，并校验域名/IP 是否与证书中的 SAN 匹配。

If all checks pass, a secure TLS session is established; otherwise, the connection is rejected or marked insecure.

如果所有检查通过，则建立安全连接；否则会拒绝或提示不安全。

Conceptually, the client first trusts the “authority,” then trusts any identity approved by it.

通俗理解，就是客户端先认可“发证机构”，再认可这个机构发的身份证。

```bash
Client installs CA → verifies server certificate
```

# 2. Copy unitree_xr_teleoperate_ca.crt to the Pico device

```bash
sudo apt install -y android-tools-adb
adb devices
# If the output shows:
# * daemon not running; starting now at tcp:5037
# * daemon started successfully
# List of devices attached
# XXXXXXXXXXXXXXXX    unauthorized
# Then wear the PICO 4 Ultra Enterprise device and tap "Allow" on the USB debugging authorization prompt.
# After that, run the command again:
adb devices
# If the output shows something like the following, it means the connection is successful:
# List of devices attached
# XXXXXXXXXXXXXXXX    device
# Open security settings
adb shell am start -n com.android.settings/.Settings$CredentialStorage
# and, please refer this video 
# 然后，请参考该视频
https://oss-global-cdn.unitree.com/static/3bd05366d7a44fbab1722d75d669e055.mp4
```

