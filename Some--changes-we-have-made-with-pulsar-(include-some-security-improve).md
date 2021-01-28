# 侵入式修改<a name="ZH-CN_TOPIC_0000001093290735"></a>

当前进展:下面功能已经在项目组内部完成基本测试

## 打包过程显示指定配置文件unix模式<a name="section83647655818"></a>

**文件路径:**/distribution/server/src/assemble/bin.xml

**修改说明：**

<lineEnding\>unix</lineEnding\>

指定unix，避免windows打包后部署linux上运行失败

## 所有zookeeper访问操作java文件<a name="section19957195695820"></a>

**文件路径:**太多了，不一一列举，可以搜索Ids.OPEN\_ACL\_UNSAFE

**修改说明：**

示例:

原始: zkc.create\(path + "/ledgers", new byte\[0\], Ids.OPEN\_ACL\_UNSAFE, CreateMode.PERSISTENT\);

修改后：zkc.create\(path +"/ledgers/available", new byte\[0\], Ids.OPEN\_ACL\_UNSAFE, CreateMode.PERSISTENT\);

Todo：平滑升级，需要在额外加个System properties开关

## 自动获取本地IP作为advertisedAddress<a name="section65911139909"></a>

**文件路径:**pulsar-broker-common/src/main/java/org/apache/pulsar/broker/ServiceConfiguration.java

**修改说明：**

由于没有内网DNS解析器，设置advertisedAddress为IP

+

+      public String getAdvertisedAddress\(\) \{

+          try \{

+            if \("ip".equals\(advertisedAddress\)\) \{

+                return getLocalIp\(\);

+            \}

+            return advertisedAddress;

+          \} catch \(Exception e\) \{

+            return advertisedAddress;

+          \}

+      \}

+

+      public static String getLocalIp\(\) \{

+          try \{

+              Enumeration<NetworkInterface\> netInterfaces = NetworkInterface.getNetworkInterfaces\(\);

+            while \(null != netInterfaces && netInterfaces.hasMoreElements\(\)\) \{

+                NetworkInterface nif = netInterfaces.nextElement\(\);

+                String name = nif.getName\(\);

+                if \("lo".equals\(name\) || name.startsWith\("lo:"\)\) \{

+                    continue;

+                \}

+

+                  Enumeration<InetAddress\> iparray = nif.getInetAddresses\(\);

+                while \(iparray.hasMoreElements\(\)\) \{

+                    InetAddress ia = iparray.nextElement\(\);

+                    if \(ia.getAddress\(\).length != 4\) \{

+                          continue;

+                    \}

+                    return ia.getHostAddress\(\);

+                \}

+            \}

+          \} catch \(SocketException e\) \{

+            throw new UnsupportedOperationException\("Can not get local IP"\);

+          \}

+          throw new UnsupportedOperationException\("Can not get local IP"\);

+      \}

## Prometheus客户端IP白名单限制（安全建议）+支持json格式<a name="section141745451104"></a>

**文件路径:**

pulsar-broker-common/src/main/java/org/apache/pulsar/broker/ServiceConfiguration.java

pulsar-broker/src/main/java/org/apache/pulsar/broker/stats/prometheus/PrometheusMetricsServlet.java

**修改说明：**

Prometheus 访问的IP限制（安全改进，虽说都是metrics日志，从安全角度，建议非合法客户端访问失败）

+

+      @FieldContext\(

+            category = CATEGORY\_METRICS,

+            doc = "limit prometheus client ip"\)

+      private Set<String\> limitPrometheusClientIps = null;

+                // ip limit

+                if \(limitClientIps != null && !limitClientIps.isEmpty\(\)\) \{

+                      String clientIp = getRemoteAddr\(request\);

+                    if \(StringUtils.isEmpty\(clientIp\) || !limitClientIps.contains\(clientIp\)\) \{

+                          log.warn\("clientIp \{\} not in the limitClientIps \{\} ", clientIp, limitClientIps\);

+

+                          res.setStatus\(HttpStatus.FORBIDDEN\_403\);

+                          res.setContentType\("text/plain"\);

+                          res.getOutputStream\(\).write\("illegal access ip".getBytes\(\)\);

+                        context.complete\(\);

+                        return;

+                    \}

+                \}

+

res.setStatus\(HttpStatus.OK\_200\);

res.setContentType\("text/plain"\);

-                  PrometheusMetricsGenerator.generate\(pulsar, shouldExportTopicMetrics, shouldExportConsumerMetrics, res.getOutputStream\(\)\);

+                String isJsonFormat = request.getParameter\("jsonFormat"\);

+                if \("true".equals\(isJsonFormat\)\) \{

+                      PrometheusMetricsJSONGenerator.generate\(pulsar, shouldExportTopicMetrics, shouldExportConsumerMetrics,

+                          res.getOutputStream\(\)\);

+                \} else \{

+                      PrometheusMetricsGenerator.generate\(pulsar, shouldExportTopicMetrics, shouldExportConsumerMetrics,

+                          res.getOutputStream\(\)\);

+                \}

Metrics servlet接口支持返回JSON格式，方便除了Prometheus系统外的其他监控、统计系统更好计算

示例:

\[+      private static void metric\(SimpleTextOutputStream stream, String cluster, String name, long value,

+            boolean jsonFormat\) \{

+          if \(!jsonFormat\) \{

+            TopicStats.metricType\(stream, name\);

+              stream.write\(name\).write\("\{cluster=\\""\).write\(cluster\).write\("\\"\} "\).write\(value\).write\(' '\)

+                    .write\(System.currentTimeMillis\(\)\).write\('\\n'\);

+

+          \} else \{

+            JSONObject json = new JSONObject\(\);

+            json.put\("plugin\_id", "broker"\);

+            json.put\("ip", LOCAL\_IP\);

+            json.put\("type", "gauge"\);

+            json.put\(name, value\);

+            json.put\("timestamp", System.currentTimeMillis\(\)\);

+            json.put\("cluster", cluster\);

+            stream.write\(json.toString\(\)\);

+            stream.write\('\\n'\);

+          \}

\}

## 支持Bookkeeper Client可配置zookeeper session timeout<a name="section65861471809"></a>

**文件路径:**/pulsar-broker/src/main/java/org/apache/pulsar/broker/BookKeeperClientFactoryImpl.java

**修改说明：**

+          bkConf.setZkTimeout\(\(int\)conf.getZooKeeperSessionTimeoutMillis\(\)\);

## Prometheus统计zookeeper链接数建议加上安全连接数<a name="section2811103210314"></a>

**文件路径:**/pulsar-zookeeper/src/main/java/org/apache/pulsar/zookeeper/ZooKeeperServerAspect.java

**修改说明：**

+          bkConf.setZkTimeout\(\(int\)conf.getZooKeeperSessionTimeoutMillis\(\)\);

## 支持Bookkeeper Client可配置zookeeper session timeout<a name="section12235434736"></a>

**文件路径:**/pulsar-broker/src/main/java/org/apache/pulsar/broker/BookKeeperClientFactoryImpl.java

**修改说明：**

当前zookeeper开启安全模式时，链接数需要加上安全链接数

-                            return cnxFactory.getNumAliveConnections\(\);

-                        \} else \{

-                            return -1;

+                            connections += cnxFactory.getNumAliveConnections\(\);

\}

+

+                        ServerCnxnFactory secCnxFactory = zkServer.getSecureServerCnxnFactory\(\);

+                        if \(secCnxFactory != null\) \{

+                            connections += secCnxFactory.getNumAliveConnections\(\);

+                        \}

+                        return connections;



# 非侵入式修改<a name="ZH-CN_TOPIC_0000001093291087"></a>

## Zookeeper安全加固<a name="section2811103210314"></a>

**加固说明：**

1.  client-server之间开启SASL/DIGEST认证
2.  server-server之间开启SASL/DIGEST认证
3.  初始化时加固默认路径
4.  敏感信息加密\(业务自己实现加密解密类）

5、增加Prometheus监听ip限制，类似broker，加ip白名单

为什么不采用SASL/Kerberos?

zookeeper SASL/kerberos需要引入KDC，增加系统组网复杂度

可是SASL/DIGEST-MD5,由于DIGEST签名算法不安全，目前建议开启TLS通道加密

**修改示例：**

1.  环境变量

    -Djava.security.auth.login.config=$\{ZOOBINDIR\}/../conf/zookeeper\_server\_jaas.conf

    -Dzookeeper.serverCnxnFactory=org.apache.zookeeper.server.NettyServerCnxnFactory

    -Dzookeeper.ssl.keyStore.location=$\{ZOOBINDIR\}/../keystore/zookeeper.jks

    -Dzookeeper.ssl.trustStore.location=$\{ZOOBINDIR\}/../keystore/truststore.jks

    -Dzookeeper.ssl.protocol=TLSv1.2

    -Dzookeeper.ssl.clientAuth=none

    -Dzookeeper.ssl.hostnameVerification=false -Dzookeeper.ssl.ciphersuites=TLS\_ECDHE\_ECDSA\_WITH\_AES\_128\_GCM\_SHA256,TLS\_ECDHE\_ECDSA\_WITH\_AES\_256\_GCM\_SHA384,TLS\_ECDHE\_RSA\_WITH\_AES\_128\_GCM\_SHA256,TLS\_ECDHE\_RSA\_WITH\_AES\_256\_GCM\_SHA384

    -Dzookeeper.sslQuorum=true

    -Dzookeeper.ssl.quorum.keyStore.location=$\{ZOOBINDIR\}/../keystore/zookeeper.jks

    -Dzookeeper.ssl.quorum.trustStore.location=$\{ZOOBINDIR\}/../keystore/truststore.jks

    -Dzookeeper.ssl.quorum.protocol=TLSv1.2

    -Dzookeeper.ssl.quorum.clientAuth=none

    -Dzookeeper.ssl.quorum.hostnameVerification=false

    -Dzookeeper.ssl.quorum.ciphersuites=TLS\_ECDHE\_ECDSA\_WITH\_AES\_128\_GCM\_SHA256,TLS\_ECDHE\_ECDSA\_WITH\_AES\_256\_GCM\_SHA384,TLS\_ECDHE\_RSA\_WITH\_AES\_128\_GCM\_SHA256,TLS\_ECDHE\_RSA\_WITH\_AES\_256\_GCM\_SHA384

2.  zoo.conf

    authProvider.1=org.apache.zookeeper.server.auth.SASLAuthenticationProvider

    requireClientAuthScheme=sasl

    jaasLoginRenew=3600000

    admin.enableServer=false

    quorum.auth.enableSasl=true

    quorum.auth.learnerRequireSasl=true

    quorum.auth.serverRequireSasl=true

    quorum.auth.learner.loginContext=QuorumLearner

    quorum.auth.server.loginContext=QuorumServer

    quorum.cnxn.threads.size=20

    4lw.commands.whitelist==stat,ruok,mntr,stat

    clientPortAddress=127.0.0.1

3.  jaas.conf

    Server \{

    xxx.DigestLoginModule required

    username="admin"

    password="xxx"

    user\_admin="xxx";

    \};

    Client \{

    xxx.DigestLoginModule required

    username="admin"

    password="xxx";

    \};

    QuorumServer \{

    xxx.DigestLoginModule required

    username="Quorum"

    password="xxx"

    user\_Quorum="xxx";

    \};

    QuorumLearner \{

    xxx.DigestLoginModule required

    username="Quorum"

    password="xxx";

    \};

4.  初始化脚本

    sh zkCli.sh -server 127.0.0.1:2181 setAcl /zookeeper/config sasl:admin:cdrwa,world:anyone:r

    sh zkCli.sh -server 127.0.0.1:2181 setAcl /zookeeper/quota sasl:admin:cdrwa,world:anyone:r

    sh zkCli.sh -server 127.0.0.1:2181 setAcl /zookeeper sasl:admin:cdrwa,world:anyone:r

    sh zkCli.sh -server 127.0.0.1:2181 setAcl / sasl:admin:cdrwa,world:anyone:r


## Broker安全加固<a name="section77110388718"></a>

**加固说明：**

1.  新增认证模块：
    1.  TCP采用SASL/SCRAM-SHA256（我们将salt、storekey、serverkey、iterations加密后保存到zookeeper ）
    2.  HTTP 管理接口采用OAuth2.0 token模式/或者签名模式（HTTP目前好像不支持一次认证分多次情况，因此可以采用）


为什么要使用SASL/SCRAM？

我们基于以下几点考虑：

1、尽量不要引入额外的组件，导致组网变复杂

2、尽量保证在不开启TLS的时候，尽可能保证认证过程安全

因此我们排除了kerberos、oauth2 token等

**修改示例：**

**SASL/SCRAM-SHA256示例代码：**

class: AuthenticationStateSCRAM implements AuthenticationState

@Override

public AuthData authenticate\(AuthData authData\) throws AuthenticationException \{

String clientAddress;

if \(!authenticationDataSource.hasDataFromPeer\(\)\) \{

throw new AuthenticationException\("pulsar server scrame auth does not have a client address "\);

\}

SocketAddress socketAddress = authenticationDataSource.getPeerAddress\(\);

clientAddress = socketAddress.toString\(\);

if \(ScramStage.INIT.equals\(stage\)\) \{

if \(authData == null\) \{

throw new AuthenticationException\(

"pulsar server scrame auth does not have a client message, from client: " + clientAddress\);

\}

String clientFirstMessage = new String\(authData.getBytes\(\), UTF\_8\);

if \(clientFirstMessage.isEmpty\(\)\) \{

throw new AuthenticationException\(

"pulsar server scrame auth client\_first\_message is empty, from client: " + clientAddress\);

\}

Matcher m = CLIENT\_FIRST\_MESSAGE.matcher\(clientFirstMessage\);

if \(!m.matches\(\)\) \{

throw new AuthenticationException\(

"pulsar server scrame auth client\_first\_message is invalid, format error " + clientAddress\);

\}

// n,,n=user,r=fyko+d2lbbFgONRv9qkxdawL

clientFirstMessageBare = m.group\(5\);

credential = m.group\(6\);

String clientNonce = m.group\(7\);

String salt = Base64.getEncoder\(\).encodeToString\(getSaltByUser\(credential\)\);

int iteration = getIterationByUser\(credential\);

mixNonce = clientNonce + mServerPartNonce;

serverFirstMessage = String.format\(Locale.ROOT, "r=%s,s=%s,i=%d", mixNonce, salt, iteration\);

stage = ScramStage.FIRST;

LOG.info\(

"pulsar server scrame auth handler client\_first\_message success and return server\_first\_message \{\}",

credential\);

return AuthData.of\(serverFirstMessage.getBytes\(StandardCharsets.UTF\_8\)\);

\} else if \(ScramStage.FIRST.equals\(stage\)\) \{

try \{

if \(authData == null\) \{

throw new AuthenticationException\(

"pulsar server scrame auth does not have a client\_final\_Message, from client: " + credential\);

\}

String clientFinalMessage = new String\(authData.getBytes\(\), UTF\_8\);

Matcher m = CLIENT\_FINAL\_MESSAGE.matcher\(clientFinalMessage\);

if \(!m.matches\(\)\) \{

stage = ScramStage.FINISH;

throw new AuthenticationException\(

"pulsar server scrame auth  client\_final\_Message invalid, from client: " + credential\);

\}

String clientFinalMessageWithoutProof = m.group\(1\);

String clientNonce = m.group\(3\);

String proof = m.group\(4\);

if \(!mixNonce.equals\(clientNonce\)\) \{

stage = ScramStage.FINISH;

throw new AuthenticationException\(

"pulsar server scrame auth  client\_final\_Message  mixNonce not equal, from client: "

+ credential\);

\}

String authMessage =

clientFirstMessageBare + "," + serverFirstMessage + "," + clientFinalMessageWithoutProof;

byte\[\] expectedStoredKey = getStoredKeyByUser\(credential\);

byte\[\] clientSignature = sf.hmac\(expectedStoredKey, authMessage.getBytes\(StandardCharsets.UTF\_8\)\);

byte\[\] decodedProof = Base64.getDecoder\(\).decode\(proof\);

byte\[\] computedStoredKey = sf.storedKey\(clientSignature, decodedProof\);

if \(!Arrays.equals\(computedStoredKey, expectedStoredKey\)\) \{

throw new AuthenticationException\(

"pulsar server scrame auth  client\_final\_Message  is invalid, storekey authentication failed"

+ credential\);

\}

byte\[\] serverKey = getServerKeyByUser\(credential\);

byte\[\] serverSignature = sf.hmac\(serverKey, authMessage.getBytes\(StandardCharsets.UTF\_8\)\);

String serverFinalMessage = "v=" + Base64.getEncoder\(\).encodeToString\(serverSignature\);

// TODO clear

stage = ScramStage.FINAL;

LOG.info\(

"pulsar server scrame auth  client\_final\_Message handle success and return  server\_final\_message : \{\}",

credential\);

return AuthData.of\(serverFinalMessage.getBytes\(StandardCharsets.UTF\_8\)\);

\} catch \(AuthenticationException aue\) \{

throw aue;

\} catch \(Exception e\) \{

throw new AuthenticationException\("ScramStage.FIRST failed"\);

\}

\} else if \(ScramStage.FINAL.equals\(stage\)\) \{

stage = ScramStage.FINISH;

LOG.info\("pulsar server scrame auth finish with success"\);

return null;

\} else \{

LOG.error\("pulsar server scrame auth error with invalid stage"\);

throw new AuthenticationException\(

"Authentication datasource stage is invalid: " + stage + ", from client: " + credential\);

\}

\}

**HTTP Admin Request示例代码：**

class :AuthenticationProviderSCRAM implements AuthenticationProvider

@Override

public String authenticate\(AuthenticationDataSource authDataSource\) throws AuthenticationException \{

if \(!authDataSource.hasDataFromHttp\(\)\) \{

throw new AuthenticationException\("Authentication failed: not a HTTP request"\);

\}

String clientAddress = authDataSource.getPeerAddress\(\).toString\(\);

String httpHeaderValue = authDataSource.getHttpHeader\(HTTP\_REQ\_HEADER\_NAME\);

if \(\(httpHeaderValue == null\) || !httpHeaderValue.startsWith\(HTTP\_REQ\_HEADER\_VALUE\_PREFIX\)\) \{

throw new AuthenticationException\(

"Authentication datasource have invalid HTTP Authorization header: " + clientAddress\);

\}

String token = httpHeaderValue.substring\(HTTP\_REQ\_HEADER\_VALUE\_PREFIX.length\(\)\);

if \(token.isEmpty\(\)\) \{

throw new AuthenticationException\(

"Authentication datasource does not have a client message: " + clientAddress\);

\}

return validateToken\(token\);

\}

## Bookkeeper安全加固<a name="section859915246458"></a>

**加固说明：**

1.  新增认证模块：
    1.  TCP采用SASL/SCRAM-SHA256


2、metrics 接口设置监听IP、Client IP白名单、支持JSON风格

为什么要使用SASL/SCRAM？

我们基于以下几点考虑：

1、尽量不要引入额外的组件，导致组网变复杂

2、尽量保证在不开启TLS的时候，尽可能保证认证过程安全

因此我们排除了kerberos等

**修改示例：**

**SASL/SCRAM-SHA256示例代码：**

class SASLBookieAuthProvider implements BookieAuthProvider

@Override

public void process\(AuthToken authData, AuthCallbacks.GenericCallback<AuthToken\> cb\) \{

try \{

// 处理客户端首次认证请求

if \(ScramStage.INIT.equals\(stage\)\) \{

if \(authData == null\) \{

throw new AuthenticationException\(

"ScramStage.INIT:bookie server sasl scrame init handle client\_first\_message and authData is null."\);

\}

String clientFirstMessage = new String\(authData.getData\(\), UTF\_8\);

if \(clientFirstMessage.isEmpty\(\)\) \{

throw new AuthenticationException\(

"ScramStage.INIT:bookie server sasl scrame init handle client\_first\_message is empty"\);

\}

Matcher m = CLIENT\_FIRST\_MESSAGE.matcher\(clientFirstMessage\);

if \(!m.matches\(\)\) \{

throw new AuthenticationException\(

"ScramStage.INIT:bookie server sasl scrame init handle client\_first\_message is invalid, format error "\);

\}

// n,,n=user,r=fyko+d2lbbFgONRv9qkxdawL

clientFirstMessageBare = m.group\(5\);

credential = m.group\(6\);

String clientNonce = m.group\(7\);

String salt = Base64.getEncoder\(\).encodeToString\(getSaltByUser\(credential\)\);

int iteration = getIterationByUser\(credential\);

mixNonce = clientNonce + mServerPartNonce;

serverFirstMessage = String.format\(Locale.ROOT, "r=%s,s=%s,i=%d", mixNonce, salt, iteration\);

stage = ScramStage.FIRST;

LOG.info\(

"ScramStage.INIT:bookie server sasl scrame init handle client\_first\_message success and resturn server\_first\_message ,client username is : \{\}",

credential\);

cb.operationComplete\(BKException.Code.OK,

AuthToken.wrap\(serverFirstMessage.getBytes\(StandardCharsets.UTF\_8\)\)\);

\}

// 校验客户端签名，并返回服务端签名

else if \(ScramStage.FIRST.equals\(stage\)\) \{

if \(authData == null\) \{

throw new AuthenticationException\(

"ScramStage.FIRST:bookie server sasl scrame  handle client\_final\_message and authData is null."

+ credential\);

\}

String clientFinalMessage = new String\(authData.getData\(\), UTF\_8\);

Matcher m = CLIENT\_FINAL\_MESSAGE.matcher\(clientFinalMessage\);

if \(!m.matches\(\)\) \{

stage = ScramStage.FINISH;

throw new AuthenticationException\(

"ScramStage.FIRST:bookie server sasl scrame  handle client\_final\_message invalid, from client: "

+ credential\);

\}

String clientFinalMessageWithoutProof = m.group\(1\);

String clientNonce = m.group\(3\);

String proof = m.group\(4\);

if \(!mixNonce.equals\(clientNonce\)\) \{

stage = ScramStage.FINISH;

throw new AuthenticationException\(

"ScramStage.FIRST:bookie server sasl scrame  handle client\_final\_message mixNonce not equal, from client: "

+ credential\);

\}

String authMessage =

clientFirstMessageBare + "," + serverFirstMessage + "," + clientFinalMessageWithoutProof;

byte\[\] expectedStoredKey = getStoredKeyByUser\(credential\);

byte\[\] clientSignature = sf.hmac\(expectedStoredKey, authMessage.getBytes\(StandardCharsets.UTF\_8\)\);

byte\[\] decodedProof = Base64.getDecoder\(\).decode\(proof\);

byte\[\] computedStoredKey = sf.storedKey\(clientSignature, decodedProof\);

if \(!Arrays.equals\(computedStoredKey, expectedStoredKey\)\) \{

throw new AuthenticationException\(

"ScramStage.FIRST:bookie server sasl scrame  handle client\_final\_message is invalid, authentication failed "

+ credential\);

\}

byte\[\] serverKey = getServerKeyByUser\(credential\);

byte\[\] serverSignature = sf.hmac\(serverKey, authMessage.getBytes\(StandardCharsets.UTF\_8\)\);

String serverFinalMessage = "v=" + Base64.getEncoder\(\).encodeToString\(serverSignature\);

stage = ScramStage.FINAL;

LOG.info\(

"ScramStage.FIRST:bookie server sasl scrame  handle client\_final\_message success and return server\_final\_message \{\}",

credential\);

cb.operationComplete\(BKException.Code.OK,

AuthToken.wrap\(serverFinalMessage.getBytes\(StandardCharsets.UTF\_8\)\)\);

\}

// 处理成功

else if \(ScramStage.FINAL.equals\(stage\)\) \{

stage = ScramStage.FINISH;

LOG.info\("ScramStage.FINAL:bookie server sasl scrame handle \{\}", credential\);

completeCb.operationComplete\(BKException.Code.OK, null\);

\} else \{

LOG.info\("ScramStage.UNKNOW:bookie server sasl scrame handle failed \{\}", credential\);

cb.operationComplete\(BKException.Code.UnauthorizedAccessException,

AuthToken.wrap\("error=unknowStage".getBytes\(StandardCharsets.UTF\_8\)\)\);

completeCb.operationComplete\(BKException.Code.UnauthorizedAccessException, null\);

\}

\} catch \(Exception err\) \{

LOG.error\("bookie server sasl scrame handle failed \{\}", err\);

cb.operationComplete\(BKException.Code.UnauthorizedAccessException,

AuthToken.wrap\(\("error=" + err.getMessage\(\)\).getBytes\(StandardCharsets.UTF\_8\)\)\);

completeCb.operationComplete\(BKException.Code.UnauthorizedAccessException, null\);

\}

\}

**Metrics示例代码：**

@Override

public void start\(Configuration conf\) \{

boolean httpEnabled = conf.getBoolean\(PROMETHEUS\_STATS\_HTTP\_ENABLE, DEFAULT\_PROMETHEUS\_STATS\_HTTP\_ENABLE\);

boolean bkHttpServerEnabled = conf.getBoolean\("httpServerEnabled", false\);

// only start its own http server when prometheus http is enabled and bk http server is not enabled.

if \(httpEnabled && !bkHttpServerEnabled\) \{

int httpPort = conf.getInt\(PROMETHEUS\_STATS\_HTTP\_PORT, DEFAULT\_PROMETHEUS\_STATS\_HTTP\_PORT\);

String httpHost = conf.getString\(PROMETHEUS\_STATS\_HTTP\_HOST, "0.0.0.0"\);

InetSocketAddress httpEndpoint = InetSocketAddress.createUnresolved\(httpHost, httpPort\);

this.server = new Server\(httpEndpoint\);

ServletContextHandler context = new ServletContextHandler\(\);

context.setContextPath\("/"\);

server.setHandler\(context\);

context.addServlet\(new ServletHolder\(new PrometheusServlet\(this, false\)\), "/metrics"\);

context.addServlet\(new ServletHolder\(new PrometheusServlet\(this, true\)\), "/metricsjson"\);

try \{

server.start\(\);

LOG.info\("Started Prometheus stats endpoint at \{\}", httpEndpoint\);

\} catch \(Exception e\) \{

throw new RuntimeException\(e\);

\}

\}

## 其他一些工具类：<a name="section1487712818499"></a>

SCRAM签名、验签算法、敏感信息加密解密AES-GCM算法、curator watch zookeeper sasl用户信息（salt、storekey、serverkey、iterations）工具

