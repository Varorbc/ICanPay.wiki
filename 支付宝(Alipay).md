# 1. 配置商户数据
## 1.在Startup中添加商户数据
        services.AddICanPay(a =>
        {
            var gateways = new Gateways();

            var alipayMerchant = new Alipay.Merchant
            {
                 AppId = "",
                 NotifyUrl = "",
                 ReturnUrl = "",
                 AlipayPublicKey = "",
                 Privatekey = ""
             };

            gateways.Add(new AlipayGateway(alipayMerchant));

            return gateways;
        });
## 2.在Startup中使用ICanPay
        app.UseICanPay();
以上就简单的完成了对ICanPay的配置操作
# 2.支付
ICanPay支持多种支付方式，下面就来讲解如何使用
## 1.获取支付网关
        private readonly IGateways gateways;

        public YourController(IGateways gateways)
        {
            this.gateways = gateways;
        }
## 2.创建订单
        var order = new Order()
        {
            Amount = 0.01,
            OutTradeNo = "订单号",
            Subject = "测试",
        };
## 3.设置支付方式
        var gateway = gateways.Get<AlipayGateway>(GatewayTradeType.Web);
## 4.支付
        gateway.Payment(order);
特殊说明：GatewayTradeType.Barcode支付方式，需要再实现PaymentSucceed和PaymentFailed事件
# 3.异步通知
## 1.获取支付网关
        private readonly IGateways gateways;

        public NotifyController(IGateways gateways)
        {
            this.gateways = gateways;
        }
## 2.实现支付通知事件
        PaymentNotify notify = new PaymentNotify(gateways);
        notify.PaymentSucceed += Notify_PaymentSucceed;
        notify.PaymentFailed += Notify_PaymentFailed;
        notify.UnknownGateway += Notify_UnknownGateway;

        private void Notify_PaymentSucceed(object sender, PaymentSucceedEventArgs e)
        {
            // 支付成功时时的处理代码
            /* 建议添加以下校验。
             * 1、需要验证该通知数据中的OutTradeNo是否为商户系统中创建的订单号，
             * 2、判断Amount是否确实为该订单的实际金额（即商户订单创建时的金额），
             * 3、验证AppId是否为该商户本身。
             */
            if (e.GatewayType == typeof(Alipay.AlipayGateway))
            {
                var alipayNotify = (Alipay.Notify)e.Notify;
            }
        }

        private void Notify_PaymentFailed(object sender, PaymentFailedEventArgs e)
        {
            // 支付失败时的处理代码
        }

        private void Notify_UnknownGateway(object sender, UnknownGatewayEventArgs e)
        {
            // 无法识别支付网关时的处理代码
        }
## 3.接收支付通知
        await notify.ReceivedAsync();