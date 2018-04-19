I am writing this from my experience and not guarantee it will work for your use case. My app was fully android based and used android studio to build. I performed the following task, 

1. clone project using `git clone https://github.com/jitsi/jitsi-meet.git`
2. perform `cd jitsi-meet && npm install`
3. then go to `cd android`
4. here I have to executed the following commands,
```
$ ./gradlew :react-native-bacakground-timer:assembleRelease
$ ./gradlew :react-native-bacakground-timer:publish
$ ./gradlew :react-native-fetch-blob:assembleRelease
$ ./gradlew :react-native-fetch-blob:publish
$ ./gradlew :react-native-immersive:assembleRelease
$ ./gradlew :react-native-immersive:publish
$ ./gradlew :react-native-keep-awake:assembleRelease
$ ./gradlew :react-native-keep-awake:publish
$ ./gradlew :react-native-locale-detector:assembleRelease
$ ./gradlew :react-native-locale-detector:publish
$ ./gradlew :react-native-vector-icons:assembleRelease
$ ./gradlew :react-native-vector-icons:publish
$ ./gradlew :react-native-webrtc:assembleRelease
$ ./gradlew :react-native-webrtc:publish
$ ./gradlew :sdk:assembleRelease
$ ./gradlew :sdk:publish
```
5. If everything goes well you will see the jitsi folder create in `/User/user` directory. Of course, assuming your jitsi-meet folder is located at Desktop. If you go  inside `/path/to/jitsi/jitsi-maven-repository/releases` you will see 2 folder called `com/fackbook/react` and `org/jitsi/react` and inside of these directory you have all your dependencies. 
6. Now last step is getting the react-native to maven repo. Do the following step,
```
$ cp -R /path/to/jitsi-meet/node_modules/android/com/facebook/react/react-native /path/to/jitsi/jitsi-maven-repository/releases/com/fackbook/react/
```
7. So now all done open your project in Android Studio and add `jitsi-meet-sdk` as your dependency and gradle-sync. It should sync properly and you will be able to add `import org.jitsi.meet.sdk.JitsiMeetActivity` or `import org.jitsi.meet.sdk.JitsiMeetView` in your .java file.