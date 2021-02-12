## Creating the Interstitial

The **HyBidInterstitialAd** should be created inside a script which is linked to a **GameObject**. It must be created using the HyBidInterstitialAdFactory **`createInterstitialAd()`** method which creates an interstitial based on the platform that the application is being built for.

```csharp
public static HyBidInterstitialAd createInterstitial(MonoBehaviour parent) 
```
A sample of this instantiation is the following:

```csharp
HyBidInterstitialAd interstitial = HyBidInterstitialAdFactory.createInterstitialAd(this);  
```

In the previous sample **`this`** is an object which inherits from MonoBehaviour so it’s linked to a **GameObject**.

After creating the Interstitial you must set the **appToken** and **placement** properties:

```csharp
interstitial.appToken = “App Token obtained from PubNative dashboard”;
interstitial.placement = “Placement Name configured and obtained from the PubNative Dashboard”; 
```

Setting the listener is also recommended to check the correct behaviour of the ads. You should implement the **`IInterstitialListener`** for **HyBidInterstitialAd**.

```csharp
public interface IInterstitialListener
{
    void OnInterstitialLoaded ();

    void OnInterstitialLoadFailed (Exception error);

    void OnInterstitialImpression ();

    void OnInterstitialClick ();

    void OnInterstitialDismissed ();
}
```

Adding an **InterstitialListener** to the ** HyBidInterstitialAd** is mandatory since it will send callbacks when the ad was loaded or failed. After the ad is loaded then it can be displayed.

Here’s an implementation sample:

```csharp
interstitial.InterstitialListener = INTERSTITIAL_LISTENER_INSTANCE;
```

## Loading the interstitial

To load the Interstitial you should use the **`Load()`** method. This method must be invoked in the following way:

```csharp
interstitial.Load();  
```
The result of this method will be received in the ** InterstitialListener** callbacks.

## Showing the Interstitial

After the ad is loaded successfully, the method **`Show()`** must be used to display the ad.

Here’s is the sample of how to show interstitial on screen.

```csharp
interstitial.Show(); 
```

_**Keep in mind, this method should be called always after receiving confirmation that the ad was loaded successfully. Otherwise, it’ll result in an error and nothing will be displayed.**_

**[Here](https://github.com/pubnative/pubnative-unity-sdk/wiki/Unity-Plugin-Interstital-Integration-Code-Sample)** is a complete code sample about how you can integrate the Interstitial.

***
**[<- Unity Plugin Banner Integration](https://github.com/pubnative/pubnative-unity-sdk/wiki/Unity-Plugin-Banner-Integration)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Unity Plugin Rewarded Integration](https://github.com/pubnative/pubnative-unity-sdk/wiki/Unity-Plugin-Rewarded-Integration)**