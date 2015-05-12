# Pal+ SDK

## Prerequisite

 * Android Studio >= 1.1
 * Android SDK >= 2.3.3 (API level 10)

## Installation

 * Download aar

 Go to https://github.com/palplus-api/palplus-sdk-android/releases and download the latest aar. The file is `palplus-sdk-android-xx.xx.xx.aar`

 * configure SDK dependencies in build.gradle
  
   1. add directory `libs` as a repository in `project/build.gradle`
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

    2. add dependency in `project/app/build.gradle`
```
dependencies {
  compile(name: 'palplus-sdk-android', ext: 'aar', version: '+')
}
```
   
 
 * install referrer

## Usage

 * Board ID

 * Open board

 * Post article

## Demo

## Appendix: handle multiple install referrer