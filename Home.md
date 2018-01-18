When you start developing a React Native app that uses `react-native-spatialconnect` and need to make changes to the SpatialConnect SDKs, 

First update the `package.json` of your RN app to use the relative path of where you checked out `react-native-spatialconnect`.  For example,
```
"react-native-spatialconnect": "file:../react-native-spatialconnect",
```

#### For Android
If you want `react-native-spatialconnect` to pickup changes you’ve made to a local branch of `spatialconnect-android-sdk`, you need to:
 
1. Increment the version numbers in `spatialconnect-android-sdk/spatialconnect/build.gradle`

2. Build the .aar with `./gradlew uploadArchives` so it is stored in your local maven repo

3. Update `react-native-spatialconnect/android/build.gradle` to depend on the new version you built

