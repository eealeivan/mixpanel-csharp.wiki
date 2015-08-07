##Getting started
####Create an instance of MixpanelClient
There are two constructors in [`MixpanelClient`](https://github.com/eealeivan/mixpanel-csharp/blob/master/src/Mixpanel/Mixpanel/MixpanelClient.cs) class:
```csharp
MixpanelClient(string token, MixpanelConfig config = null, object superProperties = null)
MixpanelClient(MixpanelConfig config = null, object superProperties = null)
```
Mostly you will use a first option because `token` is a required property for all messages. It can be avoided if you use only [`Send`](https://github.com/eealeivan/mixpanel-csharp/wiki/Sending-messages#send) method, because in this case `token` is already contained in message. For now we will not provide `config` and `superProperties` parameters. You can read about them in corresponding wiki pages.

```csharp
IMixpanelClient mc = MixpanelClient("e3bc4100330c35722740fb8c6f5abddc");
```
Notice that `mc` is of type [`IMixpanelClient`](https://github.com/eealeivan/mixpanel-csharp/blob/master/src/Mixpanel/Mixpanel/IMixpanelClient.cs). It's often better to use interface which allows to have loose coupling and test code more easily.
####Configuration
This step is optional. Default JSON serializer in `mixpanel-csharp` is [`JavaScriptSerializer`](https://msdn.microsoft.com/en-us/library/system.web.script.serialization.javascriptserializer(v=vs.110).aspx). It was chosen to keep library dependency free and it's **highly recommended** to substitute it with something more appropriate. In this example we will use Json.NET:
```csharp
MixpanelConfig.Global.SerializeJsonFn = JsonConvert.SerializeObject;
```
You might also want to configure error logging because otherwise all error will disappear in void. We will use NLog.
```csharp
private static readonly Logger MixpanelLogger = LogManager.GetLogger("Mixpanel");

MixpanelConfig.Global.ErrorLogFn = (message, exception) => MixpanelLogger.Error(exception, message);
``` 
That's enough for initial configuration. Read more at [_Configuration_ wiki page](https://github.com/eealeivan/mixpanel-csharp/wiki/Configuration).
####Send messages to Mixpanel
TODO