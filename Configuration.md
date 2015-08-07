`mixpanel-csharp` provides a set of configuration options. Configuration is done using [`MixpanelConfig`](https://github.com/eealeivan/mixpanel-csharp/blob/master/src/Mixpanel/Mixpanel/MixpanelConfig.cs) class. You can set configuration options in two ways:

1. Using static `MixpanelConfig.Global` instance. Because it's static you can call it whenever you want in your code, but usually it will be done in some startup method. Example:   

use global configuration with  or create an instance of ```MixpanelConfig```and pass it to constructor of ```MixpanelClient```. In case when same property is set in global and local configuration, local one is used.