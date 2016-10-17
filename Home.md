* [Getting started](https://github.com/Flymob/Unity-Plugin/wiki#getting-started)
    * [Requirements and Dependencies](https://github.com/Flymob/Unity-Plugin/wiki#requirements-and-dependencies)
    * [Integration](https://github.com/Flymob/Unity-Plugin/wiki#integration)
       * [Android](https://github.com/Flymob/Unity-Plugin/wiki#android)
       * [iOS](https://github.com/Flymob/Unity-Plugin/wiki#ios)
* [Interstitial](https://github.com/Flymob/Unity-Plugin/wiki#interstitial)
    * [C#](https://github.com/Flymob/Unity-Plugin/wiki#c)
    * [JavaScript](https://github.com/Flymob/Unity-Plugin/wiki#c)
* [Rewarded Video](https://github.com/Flymob/Unity-Plugin/wiki#javascript)
    * [C#](https://github.com/Flymob/Unity-Plugin/wiki#c-1)
    * [JavaScript](https://github.com/Flymob/Unity-Plugin/wiki#javascript-1)


Getting started
=====
Requirements and Dependencies
-----------------------
* Unity 4.0.0 and up;

Integration
-----------------------
Get latest plugin and add it to your project. (Just click on FlyMobSdkUnity_version.unitypackage when your project is opened in Unity).

You can enable detailed logs by setting **FlyMob.SetDebugMode(true)**, or creating empty folder **FlyMobSdkLog** in the root of the external storage of the device (android).

### Android

All should work from the box.
***
Log error: **The Google Play services resources were not found. Check your project configuration to ensure that the resources are included.**

<i>You can safely ignore this message. Your app will still fetch and serve banner ads.</i>

This is play services 7095000 bug. We use this version to support as many devices as possible. This version supports Android Advertising ID. Not using Android Advertising ID may result your submission to the Play Store being rejected. We don't recommend to use lower version.

Anyway you can use other version, download and replace google-play-services.jar (don't forget to update com.google.android.gms.version in AndroidManifestTemplate.xml).
***

### iOS

#### Requirements and Dependencies
* iOS 8+
* Allow arbitrary loads for iOS 9+ in project **info.plist** file:
![](https://cloud.githubusercontent.com/assets/1261116/16084221/051bb8a6-3329-11e6-998b-c62ff5239e57.png)

#### Installation
1. Download and unzip the FlyMob iOS SDK
2. Drag and drop **FlyMob.framework** into your project (check the *"Copy items into destination group's folder"* option)
3. Add FlyMob.framework to **Embedded Binaries** section
![](https://cloud.githubusercontent.com/assets/1261116/16084222/06ee55a8-3329-11e6-9815-68039e73d52f.png)

Interstitial
=====
#### C♯
1.The FlyMob SDK provides a custom class, FlyMobInterstitial, that handles fetching and displaying fullscreen interstitial ads.
To ensure a smooth experience, you **should pre-fetch** the content as soon **as possible**, then display it if the fetch was successful.

Declare a FlyMobInterstitial instance variable:
```java
FlyMobInterstitial flyMobInterstitial;
```
2.In your Start method instantiate the FlyMobInterstitial:
```java
flyMobInterstitial = new FlyMobInterstitial (YOUR_ZONE_ID/*605778 for example*/);
```
3.Add listener to your FlyMobInterstitial (you can add more than one listener if it is necessary):
```java
public class FlyMobInterstitialMenu : MonoBehaviour, IFlyMobInterstitialListener{
    public int zoneId = 605778;
    private FlyMobInterstitial flyMobInterstitial;
 
    // Use this for initialization
    void Start(){
        flyMobInterstitial = new FlyMobInterstitial (zoneId);
        flyMobInterstitial.AddListener (this);
    }
 
    public void Loaded(FlyMobInterstitial interstitial){
        Debug.Log ("Loaded");
    }
 
    public void Failed(FlyMobInterstitial interstitial){
        Debug.Log ("Failed");
    }
 
    public void Shown(FlyMobInterstitial interstitial){
        Debug.Log ("Shown");
    }
 
    public void Clicked(FlyMobInterstitial interstitial){
        Debug.Log ("Clicked");
    }
 
    public void Closed(FlyMobInterstitial interstitial){
        Debug.Log ("Closed");
    }
 
    public void Expired(FlyMobInterstitial interstitial){
        Debug.Log ("Expired");
    }
}
```
4.Now you can display your ad.
Use **load()** to load add. And **show()** for showing it.
You should follow the following steps:
* When you receive load in your listener, you can display your ad. Also you can check if your ad is loaded by IsLoaded(). If the ad was loaded, but expired by time, you'll receive Expired event in your listener.
* You can add logic to the other interstitial lifecycle methods to handle what should happen when your user interacts with the ad.
* Don't forget to call **OnDestroy()** on the interstitial, if it is no longer needed.
* You can enable writing logs by FlyMob.SetDebugMode(true). By default it is switched off.

See our **FlyMobInterstitialTestScene**. 

#### JavaScript

Rewarded Video
=====
#### C♯
1.The FlyMob SDK provides a custom class, FlyMobRewardedVideo, that handles fetching and displaying rewarded videos.
To ensure a smooth experience, you **should pre-fetch** the content as soon **as possible**, then display it if the fetch was successful.

Declare a FlyMobRewardedVideo instance variable:
```java
FlyMobRewardedVideo flyMobRewardedVideo;
```
2.In your Start method instantiate the FlyMobRewardedVideo:
```java
flyMobRewardedVideo = new FlyMobRewardedVideo (YOUR_ZONE_ID/*759265 for example*/);
```
3.Add listener to your FlyMobRewardedVideo (you can add more than one listener if it is necessary):
```java
public class FlyMobRewardedVideoMenu : MonoBehaviour, IFlyMobRewardedVideoListener{
    public int zoneId = 759265;

    private FlyMobRewardedVideo flyMobRewardedVideo;

    // Use this for initialization
    void Start(){
        flyMobRewardedVideo = new FlyMobRewardedVideo (zoneId);
        flyMobRewardedVideo.AddListener (this);
    }

    public void Loaded(FlyMobRewardedVideo rewardedVideo){
        Debug.Log ("Loaded");
    }

    public void Failed(FlyMobRewardedVideo rewardedVideo){
        Debug.Log ("Failed");
    }

    public void Shown(FlyMobRewardedVideo rewardedVideo){
        Debug.Log ("Shown");
    }

    public void Closed(FlyMobRewardedVideo rewardedVideo){
        Debug.Log ("Closed");
    }

    public void Started(FlyMobRewardedVideo rewardedVideo){
        Debug.Log ("Started");
    }

    public void Completed(FlyMobRewardedVideo rewardedVideo){
        Debug.Log ("Completed");
        //reward user here
    }

    public void Expired(FlyMobRewardedVideo rewardedVideo){
        Debug.Log ("Expired");
    }
}
```
4.Now you can display your ad.
Use **load()** to load add. And **show()** for showing it. 
Reward user in **Completed** method of listener;
You should follow the following steps:
* When you receive load in your listener, you can display your ad. Also you can check if your ad is loaded by IsLoaded(). If the ad was loaded, but expired by time, you'll receive Expired event in your listener.
* You can add logic to the other RewardedVideo lifecycle methods to handle what should happen when your user interacts with the ad.
* Don't forget to call **OnDestroy()** on the RewardedVideo, if it is no longer needed.
* You can enable writing logs by FlyMob.SetDebugMode(true). By default it is switched off.

See our **FlyMobRewardedVideoTestScene**. 

#### JavaScript