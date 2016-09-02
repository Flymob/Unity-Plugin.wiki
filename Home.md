* [Getting started](https://github.com/Flymob/Unity-Plugin/wiki#getting-started)
    * [Requirements and Dependencies](https://github.com/Flymob/Unity-Plugin/wiki#requirements-and-dependencies)
    * [Integration](https://github.com/Flymob/Unity-Plugin/wiki#integration)
       * [Android](https://github.com/Flymob/Unity-Plugin/wiki#android)
       * [iOS](https://github.com/Flymob/Unity-Plugin/wiki#ios)
* [Interstitial](https://github.com/Flymob/Unity-Plugin/wiki#interstitial)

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
Before building apk, you should update plugin AndroidManifest.xml by your **bundle**, just click  'Tools/FlyMob/Update bundle for Android', follow the instructions:

![screen shot 2016-06-17 at 13 29 29](https://cloud.githubusercontent.com/assets/6950591/16148019/fab1e9c4-3497-11e6-87fc-3f82a06bc029.png)

Normally, this is all you need to do.
***
You can check, if all is ok:

For example: if your package name is  **com.flymob.sample.unity**, plugin AndroidManifest.xml (Assets/Plugins/Android/FlyMobSdk/AndroidManifest.xml) should look something like this:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
	xmlns:tools="http://schemas.android.com/tools"
	    package="com.flymob.sdk"
	    android:versionCode="147"
	    android:versionName="1.4.7" > 

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

    <!--for MRAID store picture-->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <!--for MRAID store picture end-->

    <uses-feature
        android:name="android.hardware.location"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.location.gps"
        android:required="false" />

    <!--override facebook min sdk version 11 to our min sdk version-->
    <uses-sdk tools:overrideLibrary="com.facebook.ads" />

    <permission
        android:name="com.flymob.sample.unity.flymob.sdk.broadcast"
        android:label="FlyMob sdk permission"
        android:protectionLevel="signature" />
    <uses-permission android:name="com.flymob.sample.unity.flymob.sdk.broadcast" />

    <application>
        <activity
            android:name="com.flymob.sdk.common.ads.interstitial.activity.FlyMobActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <!--MRAID video-->
        <activity
            android:name="com.flymob.sdk.common.ads.interstitial.activity.FlyMobVideoActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <!--MRAID video end-->
        <service
            android:name="com.flymob.sdk.common.server.FlyMobService"
            android:exported="false" />
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="7095000" />

        <!--AdMob-->
        <activity
            android:name="com.google.android.gms.ads.AdActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
            android:theme="@android:style/Theme.Translucent" />
        <!--AdMob end-->

        <!--MoPub-->
        <activity
            android:name="com.mopub.mobileads.MoPubActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.mobileads.MraidActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.common.MoPubBrowser"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <!--MoPub end-->

        <!--Facebook-->
        <activity android:name="com.facebook.ads.InterstitialAdActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
        <!--Facebook end-->
    </application>
</manifest>
```
**For reference:** editor script copies all from 'Assets/Plugins/Android/FlyMobSdk/AndroidManifestTemplate.xml' to 'Assets/Plugins/Android/FlyMobSdk/AndroidManifest.xml', replaces **${applicationId}** by your bundle.

**Note:** ACCESS_COARSE_LOCATION or ACCESS_FINE_LOCATION are only needed if you want the device to automatically send the user's location for targeting (not required).

WRITE_EXTERNAL_STORAGE is only needed for mraid banners, with save picture function (not required).

**You can edit Assets/Plugins/Android/FlyMobSdk/AndroidManifestTemplate.xml and remove these permissions.**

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
public class FlyMobMenu : MonoBehaviour, IFlyMobInterstitialListener{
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

See our **FlyMobTestScene**. 