## Creating the Interstitial

The **PNInterstitial** should be created inside a script which is linked to a **GameObject**. It must be created using the PNInterstitialFactory **`createInterstitial()`** method which created an interstitial based on the platform that the application is being built for.

```csharp
public static PNInterstitial createInterstitial(MonoBehaviour parent) 
```
A sample of this instantiation is the following:

```csharp
PNInterstitial interstitial = PNInterstitialFactory.createInterstitial(this);  
```

In the previous sample **`this`** is an object which inherits from MonoBehaviour so it’s linked to a **GameObject**.

After creating the Interstitial you must set the **appToken** and **placement** properties:

```csharp
interstitial.appToken = “App Token obtained from PubNative dashboard”;
interstitial.placement = “Placement Name configured and obtained from the PubNative Dashboard”; 
```

Setting the listeners is also recommended to check the correct behavior of the ads. There are three listeners for **PNInterstitial**: **`ILoadListener()`**, **`ITrackListener()`** and **`IViewListener()`**.

```csharp
public interface ILoadListener
{
    void OnLoadFinished();
    void OnLoadFailed(Exception error);
} 

public interface ITrackListener
{
    void OnImpressionTracked();
    void OnClickTracked();
} 

public interface IViewListener
{
    void OnShown();
    void OnHidden();
} 
```

Adding a **LoadListener** to the **PNInterstitial** is mandatory since it will send callbacks when the ad was loaded or failed. After the ad is loaded then it can be displayed.

**TrackListener** is optional in case you want to receive callbacks when the ad has been impressed on screen or when the ad has been clicked.

**ViewListener** is optional in case you want to receive callbacks when the Interstitial has been shown and hidden.

Here’s an implementation sample:

```csharp
interstitial.LoadListener = LOAD_LISTENER_INSTANCE;
interstitial.TrackListener = TRACK_LISTENER_INSTANCE; 
interstitial.ViewListener = VIEW_LISTENER_INSTANCE; 
```

## Loading the interstitial

To load the Interstitial you should use the **`Load()`** method. This method must be invoked in the following way:

```csharp
interstitial.Load();  
```
The result of this method will be received in the **LoadListener** callbacks.

## Showing the Interstitial

After the ad is loaded successfully, the method **`Show()`** must be used to display the ad.

Here’s is the sample of how to show interstitial on screen.

```csharp
interstitial.Show(); 
```

_**Keep in mind, this method should be called always after receiving confirmation that the ad was loaded successfully. Otherwise, it’ll result in an error and nothing will be displayed.**_

**[Here](https://github.com/pubnative/pubnative-unity-sdk/wiki/Unity-iOS-Plugin-Interstital-Integration-Code-Sample)** is a complete code sample about how you can integrate the Interstitial.

***
**[<- PubNative Unity Plugin Integration](https://github.com/pubnative/pubnative-unity-sdk/wiki/PubNative-Unity-Plugin-Integration)**