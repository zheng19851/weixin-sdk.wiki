## DefaultWeixinPayClient
DefaultWeixinPayClient是所有微信支付请求的入口

### 创建预支付订单(UnifiedOrderRequest)

```
        String appId = "";
        String merchantId = "";
        String paySignKey = "";

        WeixinPayClient client = new DefaultWeixinPayClient(appId, merchantId, paySignKey);

        try {

            UnifiedOrderRequest req = new UnifiedOrderRequest();

            req.setBody("耳机");
            req.setOutTradeNo("1229282");
            req.setTotalFee(1L);
            req.setIp("127.0.0.1");
            req.setNotifyUrl("www.google.com");
            req.setTradeType(TradeType.JSAPI);
            req.setOpenId("230fu0aifaofa09f9fi");

            UnifiedOrderResponse res = client.execute(req);

            System.out.println(res);

        } finally {
            if (client != null) {
                client.close();
            }
        }
```
 