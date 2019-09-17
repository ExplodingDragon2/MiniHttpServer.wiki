> 这是一个基于 Kotlin 的微型 Http 服务器，适合嵌入低性能设备(Android)

# 入门
> 如果想在自己的项目下引入，可参照如下方法

最新版本：[![](https://jitpack.io/v/ExplodingDragon/MiniHttpServer.svg)](https://jitpack.io/#ExplodingDragon/MiniHttpServer)

## Gradle
1. 将其添加到根build.gradle的存储库末尾中
``` gradle
allprojects {
    repositories {
        ......
        maven { url 'https://jitpack.io' }
    }
}
```
2. 添加依赖项
``` gradle
    implementation 'com.github.ExplodingDragon:MiniHttpServer:core:$Version'
    //$Version 可用最新版本代替
```
