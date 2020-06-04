Welcome to the XLoad Ad Partner

### Note
To proceed on this documentation, kindly contact support@xload.io to get the necessary keys and to setup/promote your awesome application

# XLoad Ad App Partner Setup
**Add this to your project build.gradle file**

```
repositories { 
  mavenCentral()
}

{
  allprojects {
     repositories {
        ...
	maven { url 'https://jitpack.io' }
   }
}
```

**Add the dependency**
 - You can find the latest version of XLoadAd sdk [here](https://github.com/XLDTechLabs/XLoadAd/releases)
```
dependencies {
     implementation 'com.github.XLDTechLabs:XLoadAd:0.1.0'
     implementation 'com.appsflyer:af-android-sdk:5.0.0'
}
```

***

### Android Install Referrer
**Add the Android Install Referrer as a dependency. You can find the latest version [here](https://mvnrepository.com/artifact/com.android.installreferrer/installreferrer/1.0)**
```
dependencies {
     implementation 'com.android.installreferrer:installreferrer:1.1'

}
```

**Proguard Rule** `-dontwarn com.android.installreferrer`

***

### Setting Required Permission
**Add the following permissions to AndroidManifest.xml**
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<!-- Optional : -->
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
```

 - If you do not have a receiver listening on the `INSTALL_REFERRER`, in AndroidManifest.xml, add the following receiver within the application tag
```
<application>
   <receiver android:name="com.appsflyer.SingleInstallBroadcastReceiver" android:exported="true">
	<intent-filter>
	     <action android:name="com.android.vending.INSTALL_REFERRER" />
	</intent-filter>
   </receiver>
</application>
```

***
# Implementing and initializing the XLoad Ad Partner SDK
**Asked your XLoad account manager about**
 - SDK Dev Key

**Inside the global class, assign your dev key to a variable, preferably named XLOAD_DEV_KEY.**
```
public class XLoadAdApplication : Application() {
    private val XLOAD_DEV_KEY = "XLoadDevKey123";
    //...
}
```
Inside the global class, after the call to super.onCreate(), initialize the XLoadAdPartner, See the code below
```
class XLoadAdApplication : Application() {

    private val XLOAD_DEV_KEY = "Your xload dev key"

    override fun onCreate() {
        super.onCreate()
        initXLoadAdPartner()
    }

    private fun initXLoadAdPartner() {
        // Param1 - Your xload dev key
        // Param2 - The application (this)
        // Param3 - Set true if you want to see the sdk logs
        // Param4 - XLoad Ad partner listener
        XLoadAdPartner.init(XLOAD_DEV_KEY, this, true, object : XLoadAdPartnerListener {
            override fun convertionDataError(err: String) {
                   // Log the error here for debugging
            }

            override fun convertionDataSuccess() {
                   // XLoad Ad Partner successfully initialize
            }

        })
    }
}
```
**Also don't forget to add it in AndroidManifest file**
```
 <application
     android:name=".XLoadAdApplication"
     ...
 >
     ...
 </application>
```

**Backup rules**

If you add `android:fullBackupContent="true"` inside the <application> tag in the AndroidManifest.xml, you might get the error:

`Manifest merger failed : Attribute application@fullBackupContent value=(true)`

To fix this error, add `tools:replace="android:fullBackupContent"` in the <application> tag in the AndroidManifest.xml file.

***

## ProGuard warning
If you are using ProGuard and you encounter a warning regarding our AFKeystoreWrapper class, then add the following code to your ProGuard rules file:
```
-keep class com.appsflyer.** { *; }
```

***


## ALL SET Yehey!
**Kindly send development build to XLoad team for testing :D **




