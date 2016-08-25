# weixin-sdk


## 1. DefaultWeixinClient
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


## 2. 整合spring
```
<?xml version="1.0" encoding="GB2312"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-3.0.xsd">

<bean id="weiXinClient" class="com.runssnail.weixin.api.DefaultWeixinClient" init-method="init"
          destroy-method="close">
        <constructor-arg name="appId" value="${weixin.appId}"/>
        <constructor-arg name="appSecret" value="${weixin.appSecret}"/>
    </bean>

    <bean id="accessTokenService" class="com.runssnail.weixin.api.service.RedisAccessTokenService">
        <property name="weiXinClient" ref="weiXinClient"/>
        <property name="redisClient" ref="redisService"/>
    </bean>

    <bean id="ticketService" class="com.runssnail.weixin.api.service.RedisJsApiTicketService">
        <property name="weiXinClient" ref="weiXinClient"/>
        <property name="accessTokenService" ref="accessTokenService"/>
        <property name="redisClient" ref="redisService"/>
    </bean>


    <!--<bean id="accessTokenService" class="com.runssnail.weixin.api.service.MemoryAccessTokenService">-->
        <!--<property name="weiXinClient" ref="weiXinClient"/>-->
    <!--</bean>-->

    <!--<bean id="ticketService" class="com.runssnail.weixin.api.service.MemoryJsApiTicketService">-->
        <!--<property name="weiXinClient" ref="weiXinClient"/>-->
        <!--<property name="accessTokenService" ref="accessTokenService"/>-->
    <!--</bean>-->


    <bean id="weiXinService" class="com.runssnail.weixin.api.service.DefaultWeiXinService">
        <property name="weixinClient" ref="weiXinClient"/>
        <property name="accessTokenService" ref="accessTokenService"/>
        <property name="ticketService" ref="ticketService"/>
        <property name="weixinPayClient" ref="weixinPayClient"/>
    </bean>

    <bean id="weixinPayClient" class="com.runssnail.weixin.api.DefaultWeixinPayClient" init-method="init" destroy-method="close">
        <constructor-arg name="appId" value="${weixin.pay.appId}" />
        <constructor-arg name="mchId" value="${weixin.pay.mchId}" />
        <constructor-arg name="paySignKey" value="${weixin.pay.signKey}"/>
        <constructor-arg name="certPath" value="${weixin.pay.certPath}"/>
        <constructor-arg name="certPassword" value="${weixin.pay.certPassword}"/>
    </bean>

</beans>
```