# xxx<a name="ZH-CN_TOPIC_0000001093290735"></a>

当前进展:下面功能已经在项目组内部完成基本测试

1.  侵入式修改

<a name="table2363215163117"></a>
<table><tbody><tr id="row974281553116"><td class="cellrowborder" valign="top" width="24.98%"><p id="p12742415193116"><a name="p12742415193116"></a><a name="p12742415193116"></a>文件</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p18742131513114"><a name="p18742131513114"></a><a name="p18742131513114"></a>修改说明</p>
</td>
</tr>
<tr id="row14744815103112"><td class="cellrowborder" valign="top" width="24.98%"><p id="p1574417159312"><a name="p1574417159312"></a><a name="p1574417159312"></a>/distribution/server/src/assemble/bin.xml</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p6744515113117"><a name="p6744515113117"></a><a name="p6744515113117"></a>&lt;lineEnding&gt;unix&lt;/lineEnding&gt;</p>
<p id="p974417155319"><a name="p974417155319"></a><a name="p974417155319"></a>指定unix，避免windows打包后部署linux上运行失败</p>
</td>
</tr>
<tr id="row16744515163114"><td class="cellrowborder" valign="top" width="24.98%"><p id="p4744151553111"><a name="p4744151553111"></a><a name="p4744151553111"></a>所有Zookeeper访问操作代码文件</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p187444152316"><a name="p187444152316"></a><a name="p187444152316"></a>示例:</p>
<p id="p13744615163115"><a name="p13744615163115"></a><a name="p13744615163115"></a>原始: zkc.create(path + "/ledgers", new byte[0], Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT);</p>
<p id="p37441515123113"><a name="p37441515123113"></a><a name="p37441515123113"></a></p>
<p id="p8744151514313"><a name="p8744151514313"></a><a name="p8744151514313"></a>修改后：zkc.create(path +"/ledgers/available", new byte[0], Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT);</p>
<p id="p17744171514316"><a name="p17744171514316"></a><a name="p17744171514316"></a></p>
<p id="p18744215113115"><a name="p18744215113115"></a><a name="p18744215113115"></a>Todo：平滑升级，需要在额外加个System properties开关</p>
</td>
</tr>
<tr id="row13744161515312"><td class="cellrowborder" valign="top" width="24.98%"><p id="p7744215103112"><a name="p7744215103112"></a><a name="p7744215103112"></a>pulsar-broker-common/src/main/java/org/apache/pulsar/broker/ServiceConfiguration.java</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p1274417158317"><a name="p1274417158317"></a><a name="p1274417158317"></a>由于没有内网DNS解析器，设置advertisedAddress为IP</p>
<p id="p12744715203115"><a name="p12744715203115"></a><a name="p12744715203115"></a>+</p>
<p id="p674461563113"><a name="p674461563113"></a><a name="p674461563113"></a>+      public String getAdvertisedAddress() {</p>
<p id="p177442158317"><a name="p177442158317"></a><a name="p177442158317"></a>+          try {</p>
<p id="p13744121518315"><a name="p13744121518315"></a><a name="p13744121518315"></a>+            if ("ip".equals(advertisedAddress)) {</p>
<p id="p1074491515311"><a name="p1074491515311"></a><a name="p1074491515311"></a>+                return getLocalIp();</p>
<p id="p15744151517317"><a name="p15744151517317"></a><a name="p15744151517317"></a>+            }</p>
<p id="p13744515183115"><a name="p13744515183115"></a><a name="p13744515183115"></a>+            return advertisedAddress;</p>
<p id="p6744171513317"><a name="p6744171513317"></a><a name="p6744171513317"></a>+          } catch (Exception e) {</p>
<p id="p157444156311"><a name="p157444156311"></a><a name="p157444156311"></a>+            return advertisedAddress;</p>
<p id="p207448154312"><a name="p207448154312"></a><a name="p207448154312"></a>+          }</p>
<p id="p374411563110"><a name="p374411563110"></a><a name="p374411563110"></a>+      }</p>
<p id="p1074421511311"><a name="p1074421511311"></a><a name="p1074421511311"></a>+</p>
<p id="p1874481510311"><a name="p1874481510311"></a><a name="p1874481510311"></a>+      public static String getLocalIp() {</p>
<p id="p2074491593117"><a name="p2074491593117"></a><a name="p2074491593117"></a>+          try {</p>
<p id="p197458154313"><a name="p197458154313"></a><a name="p197458154313"></a>+              Enumeration&lt;NetworkInterface&gt; netInterfaces = NetworkInterface.getNetworkInterfaces();</p>
<p id="p174531520313"><a name="p174531520313"></a><a name="p174531520313"></a>+            while (null != netInterfaces &amp;&amp; netInterfaces.hasMoreElements()) {</p>
<p id="p10745111583111"><a name="p10745111583111"></a><a name="p10745111583111"></a>+                NetworkInterface nif = netInterfaces.nextElement();</p>
<p id="p27451715143112"><a name="p27451715143112"></a><a name="p27451715143112"></a>+                String name = nif.getName();</p>
<p id="p0745151503117"><a name="p0745151503117"></a><a name="p0745151503117"></a>+                if ("lo".equals(name) || name.startsWith("lo:")) {</p>
<p id="p6745111503110"><a name="p6745111503110"></a><a name="p6745111503110"></a>+                    continue;</p>
<p id="p2745171510311"><a name="p2745171510311"></a><a name="p2745171510311"></a>+                }</p>
<p id="p874516159313"><a name="p874516159313"></a><a name="p874516159313"></a>+</p>
<p id="p3745171533114"><a name="p3745171533114"></a><a name="p3745171533114"></a>+                  Enumeration&lt;InetAddress&gt; iparray = nif.getInetAddresses();</p>
<p id="p57453157319"><a name="p57453157319"></a><a name="p57453157319"></a>+                while (iparray.hasMoreElements()) {</p>
<p id="p97456153317"><a name="p97456153317"></a><a name="p97456153317"></a>+                    InetAddress ia = iparray.nextElement();</p>
<p id="p1274551515317"><a name="p1274551515317"></a><a name="p1274551515317"></a>+                    if (ia.getAddress().length != 4) {</p>
<p id="p147458151318"><a name="p147458151318"></a><a name="p147458151318"></a>+                          continue;</p>
<p id="p14745615193114"><a name="p14745615193114"></a><a name="p14745615193114"></a>+                    }</p>
<p id="p17745181510312"><a name="p17745181510312"></a><a name="p17745181510312"></a>+                    return ia.getHostAddress();</p>
<p id="p187451915113120"><a name="p187451915113120"></a><a name="p187451915113120"></a>+                }</p>
<p id="p117450159311"><a name="p117450159311"></a><a name="p117450159311"></a>+            }</p>
<p id="p174521513115"><a name="p174521513115"></a><a name="p174521513115"></a>+          } catch (SocketException e) {</p>
<p id="p157451415113115"><a name="p157451415113115"></a><a name="p157451415113115"></a>+            throw new UnsupportedOperationException("Can not get local IP");</p>
<p id="p3745215183114"><a name="p3745215183114"></a><a name="p3745215183114"></a>+          }</p>
<p id="p4745141517319"><a name="p4745141517319"></a><a name="p4745141517319"></a>+          throw new UnsupportedOperationException("Can not get local IP");</p>
<p id="p16745141515313"><a name="p16745141515313"></a><a name="p16745141515313"></a>+      }</p>
</td>
</tr>
<tr id="row174513158312"><td class="cellrowborder" valign="top" width="24.98%"><p id="p11745161514310"><a name="p11745161514310"></a><a name="p11745161514310"></a>pulsar-broker-common/src/main/java/org/apache/pulsar/broker/ServiceConfiguration.java</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p19745515143112"><a name="p19745515143112"></a><a name="p19745515143112"></a>Prometheus 访问的IP限制（安全改进，虽说都是metrics日志，从安全角度，建议非合法客户端访问失败）</p>
<p id="p7745171553117"><a name="p7745171553117"></a><a name="p7745171553117"></a>+</p>
<p id="p47451215103113"><a name="p47451215103113"></a><a name="p47451215103113"></a>+      @FieldContext(</p>
<p id="p197451615103119"><a name="p197451615103119"></a><a name="p197451615103119"></a>+            category = CATEGORY_METRICS,</p>
<p id="p8745141503113"><a name="p8745141503113"></a><a name="p8745141503113"></a>+            doc = "limit prometheus client ip")</p>
<p id="p13745615113119"><a name="p13745615113119"></a><a name="p13745615113119"></a>+      private Set&lt;String&gt; limitPrometheusClientIps = null;</p>
<p id="p15745415203112"><a name="p15745415203112"></a><a name="p15745415203112"></a></p>
</td>
</tr>
<tr id="row20745131517318"><td class="cellrowborder" valign="top" width="24.98%"><p id="p14745715153115"><a name="p14745715153115"></a><a name="p14745715153115"></a>pulsar-broker/src/main/java/org/apache/pulsar/broker/stats/prometheus/PrometheusMetricsServlet.java</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p1974571523112"><a name="p1974571523112"></a><a name="p1974571523112"></a>参考上下2个修改，IP限制，json 格式</p>
<p id="p12745171515312"><a name="p12745171515312"></a><a name="p12745171515312"></a></p>
<p id="p9745615113110"><a name="p9745615113110"></a><a name="p9745615113110"></a>+                // ip limit</p>
<p id="p1745121510319"><a name="p1745121510319"></a><a name="p1745121510319"></a>+                if (limitClientIps != null &amp;&amp; !limitClientIps.isEmpty()) {</p>
<p id="p19745131519316"><a name="p19745131519316"></a><a name="p19745131519316"></a>+                      String clientIp = getRemoteAddr(request);</p>
<p id="p13745141553114"><a name="p13745141553114"></a><a name="p13745141553114"></a>+                    if (StringUtils.isEmpty(clientIp) || !limitClientIps.contains(clientIp)) {</p>
<p id="p18746131513316"><a name="p18746131513316"></a><a name="p18746131513316"></a>+                          log.warn("clientIp {} not in the limitClientIps {} ", clientIp, limitClientIps);</p>
<p id="p16746131583110"><a name="p16746131583110"></a><a name="p16746131583110"></a>+</p>
<p id="p187461015193110"><a name="p187461015193110"></a><a name="p187461015193110"></a>+                          res.setStatus(HttpStatus.FORBIDDEN_403);</p>
<p id="p14746131563119"><a name="p14746131563119"></a><a name="p14746131563119"></a>+                          res.setContentType("text/plain");</p>
<p id="p87461215173110"><a name="p87461215173110"></a><a name="p87461215173110"></a>+                          res.getOutputStream().write("illegal access ip".getBytes());</p>
<p id="p13746111510317"><a name="p13746111510317"></a><a name="p13746111510317"></a>+                        context.complete();</p>
<p id="p1574618156312"><a name="p1574618156312"></a><a name="p1574618156312"></a>+                        return;</p>
<p id="p14746111533114"><a name="p14746111533114"></a><a name="p14746111533114"></a>+                    }</p>
<p id="p6746515163110"><a name="p6746515163110"></a><a name="p6746515163110"></a>+                }</p>
<p id="p14746201593117"><a name="p14746201593117"></a><a name="p14746201593117"></a>+</p>
<p id="p274601515314"><a name="p274601515314"></a><a name="p274601515314"></a>res.setStatus(HttpStatus.OK_200);</p>
<p id="p57461115193115"><a name="p57461115193115"></a><a name="p57461115193115"></a>res.setContentType("text/plain");</p>
<p id="p874631517317"><a name="p874631517317"></a><a name="p874631517317"></a>-                  PrometheusMetricsGenerator.generate(pulsar, shouldExportTopicMetrics, shouldExportConsumerMetrics, res.getOutputStream());</p>
<p id="p1874618153311"><a name="p1874618153311"></a><a name="p1874618153311"></a>+                String isJsonFormat = request.getParameter("jsonFormat");</p>
<p id="p14746215123118"><a name="p14746215123118"></a><a name="p14746215123118"></a>+                if ("true".equals(isJsonFormat)) {</p>
<p id="p13746115123120"><a name="p13746115123120"></a><a name="p13746115123120"></a>+                      PrometheusMetricsJSONGenerator.generate(pulsar, shouldExportTopicMetrics, shouldExportConsumerMetrics,</p>
<p id="p47461215143114"><a name="p47461215143114"></a><a name="p47461215143114"></a>+                          res.getOutputStream());</p>
<p id="p117465159319"><a name="p117465159319"></a><a name="p117465159319"></a>+                } else {</p>
<p id="p127462015203111"><a name="p127462015203111"></a><a name="p127462015203111"></a>+                      PrometheusMetricsGenerator.generate(pulsar, shouldExportTopicMetrics, shouldExportConsumerMetrics,</p>
<p id="p2074612151313"><a name="p2074612151313"></a><a name="p2074612151313"></a>+                          res.getOutputStream());</p>
<p id="p1074661513318"><a name="p1074661513318"></a><a name="p1074661513318"></a>+                }</p>
</td>
</tr>
<tr id="row274611510317"><td class="cellrowborder" valign="top" width="24.98%"><p id="p674619154318"><a name="p674619154318"></a><a name="p674619154318"></a>Metrics servlet接口支持返回JSON格式，方便除了Prometheus系统外的其他监控、统计系统更好计算</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p5746141573112"><a name="p5746141573112"></a><a name="p5746141573112"></a>示例:</p>
<p id="p3746515183111"><a name="p3746515183111"></a><a name="p3746515183111"></a>[+      private static void metric(SimpleTextOutputStream stream, String cluster, String name, long value,</p>
<p id="p1674620156313"><a name="p1674620156313"></a><a name="p1674620156313"></a>+            boolean jsonFormat) {</p>
<p id="p3746131510313"><a name="p3746131510313"></a><a name="p3746131510313"></a>+          if (!jsonFormat) {</p>
<p id="p19746171519316"><a name="p19746171519316"></a><a name="p19746171519316"></a>+            TopicStats.metricType(stream, name);</p>
<p id="p18746181543110"><a name="p18746181543110"></a><a name="p18746181543110"></a>+              stream.write(name).write("{cluster=\"").write(cluster).write("\"} ").write(value).write(' ')</p>
<p id="p1974631515318"><a name="p1974631515318"></a><a name="p1974631515318"></a>+                    .write(System.currentTimeMillis()).write('\n');</p>
<p id="p8746181513112"><a name="p8746181513112"></a><a name="p8746181513112"></a>+</p>
<p id="p187461915103119"><a name="p187461915103119"></a><a name="p187461915103119"></a>+          } else {</p>
<p id="p7746171517313"><a name="p7746171517313"></a><a name="p7746171517313"></a>+            JSONObject json = new JSONObject();</p>
<p id="p1974661553118"><a name="p1974661553118"></a><a name="p1974661553118"></a>+            json.put("plugin_id", "broker");</p>
<p id="p7746201523112"><a name="p7746201523112"></a><a name="p7746201523112"></a>+            json.put("ip", LOCAL_IP);</p>
<p id="p674618152313"><a name="p674618152313"></a><a name="p674618152313"></a>+            json.put("type", "gauge");</p>
<p id="p77462154310"><a name="p77462154310"></a><a name="p77462154310"></a>+            json.put(name, value);</p>
<p id="p274631503114"><a name="p274631503114"></a><a name="p274631503114"></a>+            json.put("timestamp", System.currentTimeMillis());</p>
<p id="p274651543116"><a name="p274651543116"></a><a name="p274651543116"></a>+            json.put("cluster", cluster);</p>
<p id="p147461515193111"><a name="p147461515193111"></a><a name="p147461515193111"></a>+            stream.write(json.toString());</p>
<p id="p1774681518318"><a name="p1774681518318"></a><a name="p1774681518318"></a>+            stream.write('\n');</p>
<p id="p3746015163113"><a name="p3746015163113"></a><a name="p3746015163113"></a>+          }</p>
<p id="p1174761533111"><a name="p1174761533111"></a><a name="p1174761533111"></a>}</p>
</td>
</tr>
<tr id="row37475155318"><td class="cellrowborder" valign="top" width="24.98%"><p id="p77473156317"><a name="p77473156317"></a><a name="p77473156317"></a>/pulsar-broker/src/main/java/org/apache/pulsar/broker/BookKeeperClientFactoryImpl.java</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p674781517316"><a name="p674781517316"></a><a name="p674781517316"></a>支持Bookkeeper client可配置zookeeper session 超时配置</p>
<p id="p5747111510312"><a name="p5747111510312"></a><a name="p5747111510312"></a>+          bkConf.setZkTimeout((int)conf.getZooKeeperSessionTimeoutMillis());</p>
</td>
</tr>
<tr id="row9747191516316"><td class="cellrowborder" valign="top" width="24.98%"><p id="p207475151313"><a name="p207475151313"></a><a name="p207475151313"></a>/pulsar-zookeeper/src/main/java/org/apache/pulsar/zookeeper/ZooKeeperServerAspect.java</p>
</td>
<td class="cellrowborder" valign="top" width="75.02%"><p id="p47471415163111"><a name="p47471415163111"></a><a name="p47471415163111"></a>当前zookeeper开启安全模式时，链接数需要加上安全链接数</p>
<p id="p107471515103113"><a name="p107471515103113"></a><a name="p107471515103113"></a>-                            return cnxFactory.getNumAliveConnections();</p>
<p id="p1074791533114"><a name="p1074791533114"></a><a name="p1074791533114"></a>-                        } else {</p>
<p id="p8747121503115"><a name="p8747121503115"></a><a name="p8747121503115"></a>-                            return -1;</p>
<p id="p14747101511317"><a name="p14747101511317"></a><a name="p14747101511317"></a>+                            connections += cnxFactory.getNumAliveConnections();</p>
<p id="p774771510319"><a name="p774771510319"></a><a name="p774771510319"></a>}</p>
<p id="p1174781593119"><a name="p1174781593119"></a><a name="p1174781593119"></a>+</p>
<p id="p1747815193114"><a name="p1747815193114"></a><a name="p1747815193114"></a>+                        ServerCnxnFactory secCnxFactory = zkServer.getSecureServerCnxnFactory();</p>
<p id="p1374711593113"><a name="p1374711593113"></a><a name="p1374711593113"></a>+                        if (secCnxFactory != null) {</p>
<p id="p474791515315"><a name="p474791515315"></a><a name="p474791515315"></a>+                            connections += secCnxFactory.getNumAliveConnections();</p>
<p id="p147478159316"><a name="p147478159316"></a><a name="p147478159316"></a>+                        }</p>
<p id="p14747615133113"><a name="p14747615133113"></a><a name="p14747615133113"></a>+                        return connections;</p>
</td>
</tr>
</tbody>
</table>

1.  非侵入式修改（拓展jar包）

<a name="table241381563114"></a>
<table><tbody><tr id="row6747715163117"><td class="cellrowborder" valign="top" width="24.2%"><p id="p1174716157318"><a name="p1174716157318"></a><a name="p1174716157318"></a>优化项</p>
</td>
<td class="cellrowborder" valign="top" width="40.99%"><p id="p117471015153116"><a name="p117471015153116"></a><a name="p117471015153116"></a>示例代码</p>
</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
<tr id="row197471515173110"><td class="cellrowborder" valign="top" width="24.2%"><p id="p1074741514314"><a name="p1074741514314"></a><a name="p1074741514314"></a>Zookeeper安全加固</p>
</td>
<td class="cellrowborder" valign="top" width="40.99%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
<tr id="row1074841514311"><td class="cellrowborder" valign="top" width="24.2%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="40.99%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
<tr id="row1574816154316"><td class="cellrowborder" valign="top" width="24.2%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="40.99%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
<tr id="row1374811153316"><td class="cellrowborder" valign="top" width="24.2%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="40.99%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
<tr id="row87480156319"><td class="cellrowborder" valign="top" width="24.2%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="40.99%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
<tr id="row1748171503113"><td class="cellrowborder" valign="top" width="24.2%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="40.99%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
<tr id="row147481715143110"><td class="cellrowborder" valign="top" width="24.2%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="40.99%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
<tr id="row1474991520317"><td class="cellrowborder" valign="top" width="24.2%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="40.99%">&nbsp;&nbsp;</td>
<td class="cellrowborder" valign="top" width="34.81%">&nbsp;&nbsp;</td>
</tr>
</tbody>
</table>

