## Creating the Banner

The **PNBanner** should be created inside a script which is linked to a **GameObject**. It must be created using the PNBannerFactory **`createBanner()`** method which created a banner based on the platform that the application is being built for.

```csharp
public static PNBanner createBanner(MonoBehaviour parent);
```

A sample of this instantiation is the following:

```csharp
PNBanner banner = PNBannerFactory.createBanner(this);
```

In the previous sample **`this`** is an object which inherits from MonoBehaviour so it’s linked to a **GameObject**.

After creating the Banner you must set the **appToken** and **placement** properties:

```csharp
banner.appToken = “App Token obtained from PubNative dashboard”;
banner.placement = “Placement Name configured and obtained from the PubNative Dashboard”;
```

Setting the listeners is also recommended to check the correct behavior of the ads. There are two listeners for **PNBanner**: **`ILoadListener()`** and **`ITrackListener()`**.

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
```

Adding a **LoadListener** to the **PNBanner** is mandatory since it will send callbacks when the ad was loaded or failed. After the ad is loaded then it can be displayed.

**TrackListener** is optional in case you want to receive callbacks when the ad has been impressed on screen or when the ad has been clicked.

Here’s an implementation sample:

```csharp
banner.LoadListener = LOAD_LISTENER_INSTANCE;
banner.TrackListener = TRACK_LISTENER_INSTANCE; 
```

## Loading the Banner

To load the Banner you should use the **`Load()`** method. This method must be invoked in the following way:

```csharp
banner.Load(); 
```

The result of this method will be received in the **LoadListener** callbacks.

## Showing the Banner

The Banner can be displayed in two positions on the screen: TOP or BOTTOM. After the ad is loaded successfully, the **`Show(Position position)`** method must be used to display the ad.

Here’s are samples of how to show the Banner on top or bottom of the screen.

```csharp
banner.Show (PNBanner.Position.TOP); 
banner.Show (PNBanner.Position.BOTTOM);
```

_**Keep in mind this method should be called always after receiving confirmation that the ad was loaded successfully. Otherwise, it’ll result in an error and nothing will be displayed.**_

**[Here](https://github.com/pubnative/pubnative-unity-sdk/wiki/Unity-iOS-Plugin-Banner-Integration-Code-Sample)** is a complete code sample about how you can integrate the Banner.

***
**[<- PubNative Unity Plugin Integration](https://github.com/pubnative/pubnative-unity-sdk/wiki/PubNative-Unity-Plugin-Integration)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Unity iOS Plugin Interstitial Integration](https://github.com/pubnative/pubnative-unity-sdk/wiki/Unity-iOS-Plugin-Interstitial-Integration)**