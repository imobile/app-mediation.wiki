# Preparing Mediated Networks

Copy the custom Gradle script to your app-level build.gradle.

```groovy
// Repos
repositories {
    maven { url "https://imobile-maio.github.io/maven" }                 // maioを利用しない場合は削除
    maven { url "https://applovin.bintray.com/Android-Adapter-SDKs" }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:+'
    implementation 'com.applovin.mediation:google-adapter:+'      // AdMobを利用しない場合削除
    implementation 'com.applovin.mediation:maio-adapter:+'        // maioを利用しない場合は削除
    implementation 'com.applovin.mediation:nend-adapter:+'        // nendを利用しない場合は削除
    implementation 'com.applovin.mediation:unityads-adapter:+'    // Unity Adsを利用しない場合は削除
```