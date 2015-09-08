### Install the SDK using a Library project


The Teads SDK is available in a library project available [here](https://github.com/teads/TeadsSDK-android/releases/download/v1.5.10/teads-sdk-1.5.10.zip). 
###Summary
- [Setup using Eclipse](#setup-using-eclipse)
- [Setup using Android Studio](#setup-using-android-studio)


-----------------------
#### Setup using Eclipse

1. Download and unzip the library project you've just downloaded

2. **Import** the project in your workspace (*File>Import*)

3. Add **AppCompat v7 dependencies** to your project : *Right-Click on the library>Configure>Android>Add>AppCompat v7*

4. Add **RecyclerView v7 dependencies** to your project : *Right-Click on the library>Configure>Android>Add>RecyclerView v7*. If you didn't already have the RecyclerView library in Eclipse, import it from `android-sdk/extras/android/support/v7/recyclerview`. 

5. As step 3, add this **library project** as a library on your main project

6. If not already done, add Google Play Services on your main project. See [Play Services Official setup](https://developer.android.com/google/play-services/setup.html#Setup) Select *Using Eclipse with ADT*

7. **Complete your Android Manifest**

    Add the following permissions

    ```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    ```

    Add the following activities as a child of the `<application>` element: 
    
    ```xml
    <activity
        android:name=".adContainer.activity.FullscreenActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:label="@string/teads_app_name"
        android:theme="@style/teads_NoActionBar"
        android:hardwareAccelerated="true">
    </activity>

    <activity
        android:name="tv.teads.sdk.adContainer.activity.BrowserActivity"
        android:theme="@style/teads_NoActionBar"
        android:configChanges="orientation|keyboardHidden|screenSize" >
    </activity>
    ```

-----------------------


#### Setup using Android Studio

It's not possible to use the library project in Android Studio. If you don't wan't to add the dependencies with gradle `'tv.teads.sdk:androidsdk:1.5.10@aar'`, You can still use the `aar` that you can found on Bintray, select version and download the `aar` in your project libs folder ([example](https://bintray.com/teads/TeadsSDK-android/AndroidSDK/1.5.10/view#files)). 

To use the `aar`, add the following code to your app `build.gradle`
```groovy
android {
    ...
    packagingOptions {
        exclude 'META-INF/NOTICE'
        exclude 'META-INF/LICENSE'
    }
}

repositories {
   flatDir {
       dirs 'libs'
   }
}

dependencies {

    compile 'com.google.android.gms:play-services:7.0.0'
    compile 'com.android.support:recyclerview-v7:22.2.0'
    compile 'com.squareup.okhttp:okhttp:2.3.0'
    compile 'com.loopj.android:android-async-http:1.4.6'
    compile 'com.fasterxml.jackson.core:jackson-core:2.5.1'
    compile 'com.fasterxml.jackson.core:jackson-databind:2.5.1'
    compile 'com.google.android.exoplayer:exoplayer:r1.3.3'
    compile 'com.squareup.picasso:picasso:2.5.0'
    ...
    compile 'tv.teads.sdk:androidsdk:1.5.10@aar'
}
```
By adding the tv.teads.sdk dependencies refering to a local aar, it will not add teads sdk dependencies, so you have to add it in your own gradle. 

This method is very closed to the [gradle setup](https://github.com/teads/TeadsSDK-android/wiki/Integration-gradle), and **you should think deeply before using this solution.** 


-----------------------


*Note: See [[Optimize your manifest in Good Pratices|Good-Practices]]*

**If your app still run, your good to implement one of our [[Ad Format Types|Ad-Format-Types]]**
