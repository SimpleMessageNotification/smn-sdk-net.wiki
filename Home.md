# C# SDK 使用说明

欢迎使用SMN服务C# SDK。SMN服务C# SDK 能简化你使用SMN服务的复杂程度。这里向您介绍如何使用C# SDK 并开始调用。

# 环境准备

* 1、C# SDK 适用于.NET 4.0及以上版本。
* 2、您需要一个华为云账号。

# SDK 获取和安装

##  获取SDK dll 包
* SMN 服务的dll 包可以在本项目里获取:[SDK的dll下载地址](https://github.com/SimpleMessageNotification/smn-sdk-net/tree/master/smn-sdk-net-example/lib)  <br/>

## 第三方依赖包
* 使用SDK需要引入Newtonsoft.Json.dll.可以在本项目里获取:[依赖包下载地址](https://github.com/SimpleMessageNotification/smn-sdk-net/tree/master/smn-sdk-net-example/lib)  <br/>

## 引入dll包
* 在您的应用程序需要引入smn-sdk-net.dll，Newtonsoft.Json.dll

# 开始使用

以下这个代码示例向您展示了调用SMN服务C# SDK的3个主要步骤：

* 创建服务client

* 设置配置对象和请求对象

* 发送请求并处理

## 发送短信样例
```
using Smn;
using Smn.Request.Sms;
using Smn.Response.Sms;
using System;

namespace Smn.Example
{
    class SmnDemo
    {
        public static void Main(string[] args)
        {
            // 初始化client
            SmnClient smnClient = new SmnClient(
                "YourUserName",
                "YourDomainName",
                "YourPlainPassword",
                "YourRegionName");
            // 设置请求对象
            SmsPublishRequest request = new SmsPublishRequest
            {
                // 发送手机号码 号码格式 (+)(国家码)(手机号码)
                Endpoint = "+86136*****587",  
                // 短信签名必填,需要在消息通知服务的自助页面申请签名，申请办理时间约2天
                SignId = "6be340e91e5*********37e6709104", 
                Message = "您的验证码是:1234，请查收" 
            };
            try
            {
                // 发送请求并返回响应
                SmsPublishResponse response = smnClient.SendRequest(request);
                string result = response.MessageId;
                Console.WriteLine("{0}", result);
            }
            catch (Exception e)
            {
                // 处理异常
                Console.WriteLine("{0}", e.Message);//
            }
        }
    }
}
```

# API参考
API或输入参数相关问题，请查阅[API文档](http://support.hwclouds.com/api-smn/zh-cn_topic_0036017317.html)


