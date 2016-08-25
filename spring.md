`<bean id="weiXinClient" class="com.runssnail.weixin.api.DefaultWeixinClient" init-method="init"`
          `destroy-method="close">`
        `<constructor-arg name="appId" value="${weixin.appId}"/>`
        `<constructor-arg name="appSecret" value="${weixin.appSecret}"/>`
    `</bean>`

    `<bean id="accessTokenService" class="com.runssnail.weixin.api.service.RedisAccessTokenService">`
        `<property name="weiXinClient" ref="weiXinClient"/>`
        `<property name="redisClient" ref="redisService"/>`
    `</bean>`

    `<bean id="ticketService" class="com.runssnail.weixin.api.service.RedisJsApiTicketService">`
        `<property name="weiXinClient" ref="weiXinClient"/>`
        `<property name="accessTokenService" ref="accessTokenService"/>`
        `<property name="redisClient" ref="redisService"/>`
    `</bean>`


    `<!--<bean id="accessTokenService" class="com.runssnail.weixin.api.service.MemoryAccessTokenService">-->`
        `<!--<property name="weiXinClient" ref="weiXinClient"/>-->`
    `<!--</bean>-->`

    `<!--<bean id="ticketService" class="com.runssnail.weixin.api.service.MemoryJsApiTicketService">-->`
        `<!--<property name="weiXinClient" ref="weiXinClient"/>-->`
        `<!--<property name="accessTokenService" ref="accessTokenService"/>-->`
    `<!--</bean>-->`


    `<bean id="weiXinService" class="com.runssnail.weixin.api.service.DefaultWeiXinService">`
        `<property name="weixinClient" ref="weiXinClient"/>`
        `<property name="accessTokenService" ref="accessTokenService"/>`
        `<property name="ticketService" ref="ticketService"/>`
        `<property name="weixinPayClient" ref="weixinPayClient"/>`
    `</bean>`

    `<bean id="weixinPayClient" class="com.runssnail.weixin.api.DefaultWeixinPayClient" init-method="init" destroy-method="close">`
        `<constructor-arg name="appId" value="${weixin.pay.appId}" />`
        `<constructor-arg name="mchId" value="${weixin.pay.mchId}" />`
        `<constructor-arg name="paySignKey" value="${weixin.pay.signKey}"/>`
        `<constructor-arg name="certPath" value="${weixin.pay.certPath}"/>`
        `<constructor-arg name="certPassword" value="${weixin.pay.certPassword}"/>`
    `</bean>`
