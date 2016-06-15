# Getting started
## Requirements and Dependencies:
* Unity 4.0.0 and up;

## Integration
* Get latest plugin and add it to your project. (Just click on FlyMobSdkUnity_version.unitypackage when your project is opened in Unity)
* Android.

Upgrade Android Manifest (Assets/Plugins/Android/FlyMobSdk/AndroidManifest.xml) by your package name (replace  **${applicationId}** by your package name):

If your package name is com.package.name, your manifest should look something like this:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
        package="com.flymob.sdk"
        android:versionCode="132"
        android:versionName="1.3.2" >
 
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
 
    <permission
        android:name="com.package.name.flymob.sdk.broadcast"
        android:label="FlyMob sdk permission"
        android:protectionLevel="signature" />
    <uses-permission android:name="com.package.name.flymob.sdk.broadcast" />
 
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
    </application>
</manifest>
```

* You can enable detailed logs by setting **FlyMob.SetDebugMode(true)**, or creating empty folder **FlyMobSdkLog** in the root of the external storage of the device.

## Interstitial
* The FlyMob SDK provides a custom class, FlyMobInterstitial, that handles fetching and displaying fullscreen interstitial ads.
To ensure a smooth experience, you **should pre-fetch** the content as soon **as possible**, then display it if the fetch was successful.
Declare a FlyMobInterstitial instance variable:
```java
FlyMobInterstitial flyMobInterstitial;
```
* In your Start method instantiate the FlyMobInterstitial:
```java
flyMobInterstitial = new FlyMobInterstitial (YOUR_ZONE_ID/*605778 for example*/);
```