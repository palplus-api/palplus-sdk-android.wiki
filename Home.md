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
   * Add `me.palplus.sdk.InstallReferrerReceiver`. 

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

## Usage

 * Board ID

 * Open board

 * Post article

## Demo

## Appendix: handle multiple install referrer
