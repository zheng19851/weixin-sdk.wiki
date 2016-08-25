
## DefaultWeixinClient
**获取access token**
```
String appId = "";
String appSecret = "";

WeixinClient weiXinClient = new DefaultWeixinClient(appId, appSecret);
try {
  GetAccessTokenRequest req = new GetAccessTokenRequest();
  Response res = weiXinClient.execute(req);
            
  System.out.println(res);
} finally {
    if (weiXinClient != null) {
        weiXinClient.close();
    }
}
```
