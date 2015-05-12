# Pal+ SDK

## Prerequisite

 * Android Studio >= 1.1
 * Android SDK >= 2.3.3 (API level 10)

## Installation

 * Download aar

   * Go to https://github.com/palplus-api/palplus-sdk-android/releases and download the latest aar. The file is `palplus-sdk-android-xx.xx.xx.aar`
 
   * Copy aar to `project/app/libs`

 * Configure SDK dependencies in build.gradle
  
   * add directory `libs` as a repository in `project/build.gradle`

    ```
    allprojects {
      repositories {
        jcenter()
        flatDir {
          dirs 'libs'
        }
      }
    }
    ```

   * add dependency in `project/app/build.gradle`

    ```
    dependencies {
      compile(name: 'palplus-sdk-android', ext: 'aar', version: '+')
    }
    ```

 * Configure AndroidManifest.xml for `project/app`

   * INTERNET permission is required.
   * Add `me.palplus.sdk.InstallReferrerReceiver`

	```
	<?xml version="1.0" encoding="utf-8"?>
	<manifest xmlns:android="http://schemas.android.com/apk/res/android" >
	
	    <uses-permission android:name="android.permission.INTERNET"/>
	
	    <application>
	        <receiver android:exported="true" android:name="me.palplus.sdk.InstallReferrerReceiver">
	            <intent-filter>
	                <action android:name="com.android.vending.INSTALL_REFERRER"/>
	            </intent-filter>
	        </receiver>
	    </application>
	
	</manifest>
	
	``` 

	if you want to use multiple trackers, please refer to the [Appendix][1]

 * Initialization

   In your application class, init the PalPlus SDK with `PalPlus.init(this)`
   
	```
	public class DemoApp extends Application {
	  @Override
	  public void onCreate() {
	    super.onCreate();
	    PalPlus.init(this);
	  }
	}
	```

## Usage

  * Prepare board ID
    You can obtain your target forum board id from https://palplus.me/space/
    e.g. the board id of Selfie board is the last component of the URL: `94be6940-c24b-11e4-84a2-031799f6bc4f` for https://palplus.me/space/global/board/94be6940-c24b-11e4-84a2-031799f6bc4f 

  * Open board

  ```
  if (PalPlus.getForum().canResolveOpenBoardIntent(boardId)) {
    startActivity(PalPlus.getForum().createOpenBoardIntent(boardId));
  } else {
    // error handling
  }
  ```

  * Post article

  ```
  if (PalPlus.getForum().canResolveCreateArticleIntent(boardId)) {
    Uri pictureUri = //... , optional local picture URI
    String title = "hello"; // optional title
    startActivity(PalPlus.getForum()
        .createCreateArticleIntent(boardId, pictureUri, title));
  } else {
    // error handling
  }
  ```

## Demo

Download sample code at https://github.com/palplus-api/palplus-sdk-android-demo
Don't forget to change the `boardId` to your target board id.

## Appendix

#### How can I use multiple install trackers with the Android library?

Only one `BroadcastReceiver` will be invoked by the Android system for the INSTALL_REFERRER intent, so if you want to install multiple trackers, you have to define your own `BroadcastReceiver` as follows:

```
import me.palplus.sdk.InstallReferrerReceiver;

public class MultipleInstallTrackersReceiver extends BroadcastReceiver {
  @Override
   public void onReceive(Context context, Intent intent) {
     InstallReferrerReceiver palplus = new InstallReferrerReceiver();
     palplus.onReceive(context, intent);
     
     // call onReceive for other trackers
   }
}
```

In `AndroidManifest.xml`, use your own `MultipleInstallTrackersReceiver` instead of the one provided by Pal+ SDK

```
<receiver
  android:name=".MultipleInstallTrackersReceiver"
  android:exported="true">
  <intent-filter>
    <action
     android:name="com.android.vending.INSTALL_REFERRER" />
  </intent-filter>
</receiver>
```

[1]: #appendix