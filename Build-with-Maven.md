Build with Maven
==


Deploy Android artifacts to local repository
---

To build with maven you will need to deploy to your local repository Android artifacts. 

In order to do so, you need to use the following project `maven-android-sdk-deployer`
```shell
git clone git@github.com:mosabua/maven-android-sdk-deployer.git
cd maven-android-sdk-deployer

export ANDROID_HOME=...path of your android sdk...
mvn install -P 4.4 -Dplatform.android.groupid=com.google.android -Dplatform.android.artifactid=android
```

Build project
---
You can then build the project (be careful on `android.version` property)
```shell
mvn clean install
```