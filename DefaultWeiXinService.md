## DefaultWeiXinService
DefaultWeiXinService封装了access token，由AccessTokenService来提供access token的保存和刷新

### 获取自定义菜单(GetMenuRequest)

```
        String appId = "";
        String appSecret = "";

        WeixinClient weiXinClient = new DefaultWeixinClient(appId, appSecret);

        // 内存保存access token
        MemoryAccessTokenService accessTokenService = new MemoryAccessTokenService();
        accessTokenService.setWeiXinClient(weiXinClient);

        // WeiXinService默认实现
        DefaultWeiXinService weiXinService = new DefaultWeiXinService();
        weiXinService.setWeixinClient(weiXinClient);

        weiXinService.setAccessTokenService(accessTokenService);

        // 获取菜单
        GetMenuResponse getMenuResponse = weiXinService.execute(new GetMenuRequest());
        if (getMenuResponse.isSuccess()) {
            //
        }

        System.out.println(getMenuResponse);
```