Sometimes you need to add some properties to every message that is sent to Mixpanel. In such case you can use _Super Properties_. 
##Provide super properties to MixpanelClient
You can pass super properties object to `MixpanelClient` constructor or use `SetSuperProperties` method:
```csharp
// Constructor
var mc = new MixpanelClient("e3bc4100330c35722740fb8c6f5abddc", superProperties: new 
{
    DistinctId = "12345",
    ClientVersion = "1.5"
});

// SetSuperProperties method
mc.SetSuperProperties(new 
{
    DistinctId = "12345",
    ClientVersion = "1.5"
})
```
Super properties object is parsed using the same rules as [message data](https://github.com/eealeivan/mixpanel-csharp/wiki/Message-data) passed to other methods.

##Rules
Super properties are handled differently for different messages. Let's say that we instantiated the following client:
```csharp
var mc = new MixpanelClient("e3bc4100330c35722740fb8c6f5abddc", superProperties: new 
{
    DistinctId = "12345",
    ClientVersion = "1.5"
});
```
####Track
All valid properties will be added to message. If we run this code:
```csharp
await mc.TrackAsync("Level Complete", new { LevelNumber = 5 });
```
Then the following JSON will be sent to Mixpanel:
```json
{
  "event": "Level Complete",
  "properties": {
    "token": "e3bc4100330c35722740fb8c6f5abddc",
    "distinct_id": "12345",    
    "LevelNumber": 5,
    "ClientVersion": "1.5"
  }
}
```
####All other messages (Alias and People*)
**Only** ``distinct_id` will be added. Other properties are not valid for these messages. If we run this code:
```csharp
await mc.PeopleSetAsync(new { Level = 5 });
```
Then the following JSON will be sent to Mixpanel (note that `ClientVersion` is not included):
```json
{
    "$token": "e3bc4100330c35722740fb8c6f5abddc",
    "$distinct_id": "12345",   
    "$set": {     
        "Level": 5
    }
}
```