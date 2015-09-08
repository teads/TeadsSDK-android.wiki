### Install the SDK using gradle

In your IDE :

1. Open your application `build.gradle` (not the project build.gradle file, but the one with `apply plugin: 'com.android.application'` on top)
2. Add our Maven Repository:
    ```groovy
    repositories{
        maven {
            url  "http://dl.bintray.com/teads/TeadsSDK-android"
        }
    }
    ```

3. Add the SDK dependencies in the `dependencies` part, which should be containing `compile fileTree(dir: 'libs', include: ['*.jar'])` : 
    ```groovy
    compile ('tv.teads.sdk:androidsdk:1.5.8@aar') {
        transitive = true;
    }
    ```
4. Be sure to ave google play services library, at least the `ads` and `base`
    ```groovy
        compile 'com.google.android.gms:play-services:7.8.0'
    ```

5. Add this `packagingOptions` 
    ```goovy
    android {
        compileSdkVersion 22
        buildToolsVersion "22.0.1"

        ...*

        packagingOptions {
            exclude 'META-INF/NOTICE'
            exclude 'META-INF/LICENSE'
        }
        ... 
    }
    ```

    *Note: We internaly use Jackson parser and due to issue when building the app, we have to exclude the two files from the gradle build task. A new faster parser will be replacing Jackson in upcoming release.*

6. Sync gradle (via Sync Now button, or clean/rebuild gradle)

7. Complete your AndroidManifest.xml

    Add this attributes to your application AndroidManifest.xml

    ```xml
        <activity
            ...

            android:configChanges="keyboardHidden|orientation|screenSize"
            android:hardwareAccelerated="true">
        </activity>
    ```

The AndroidManifest merger will automaticaly add two activities and three permissions as following. **You do not have to add this to your manifest**

```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

    <application android:allowBackup="true" android:label="@string/app_name">
    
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

    </application>
```


*Note: See [[Optimize your manifest in Good Pratices|Good-Practices]]*


**If your app still run, your good to implement one of our [[Ad Format Types|Ad-Format-Types]]**



**Full buid.gradle example :** 
*rootProjet/yourApp/build.gradle*
```groovy
apply plugin: 'com.android.application'

android {
    compileSdkVersion 22
    buildToolsVersion "22.0.1"

    defaultConfig {
        applicationId "tv.teads.teadssdkdemo"
        minSdkVersion 16
        targetSdkVersion 22
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }

    packagingOptions {
        exclude 'META-INF/NOTICE'
        exclude 'META-INF/LICENSE'
    }
}

repositories{
    maven {
        url  "http://dl.bintray.com/teads/TeadsSDK-android"
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.google.android.gms:play-services:7.8.0'

    // Teads SDK
    compile ('tv.teads.sdk:androidsdk:1.5.8@aar') {
        transitive = true;
    }
}
```



**Next step** :  [[Ad Format Types|Ad-Format-Types]]