
## DefaultWeixinClient

DefaultWeixinClient是所有接口请求发起入口

**获取access token(GetAccessTokenRequest)**
```
String appId = "";
String appSecret = "";

WeixinClient weiXinClient = new DefaultWeixinClient(appId, appSecret);
try {
  GetAccessTokenRequest req = new GetAccessTokenRequest();
  GetAccessTokenResponse res = weiXinClient.execute(req);
            
  System.out.println(res.getAccessToken());
} finally {
    if (weiXinClient != null) {
        weiXinClient.close();
    }
}
```
