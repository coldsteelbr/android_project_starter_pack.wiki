## Resource directories

Create **_res/app_** for app-wide resources, and any other necessary directories for package-specific resources. Add following code to you app Gradle file:

**app/build.gradle**
```gradle
android {
...
    sourceSets {
        main {
            res.srcDirs = [
                    "src/main/res/app",
                    "src/main/res/mySpecificApp"
            ]
        }
    }
}
```
Move resource folders to just created ones according to their purpose.


## Widgets
```gradle
dependencies {
....
    // RecyclerView
    implementation 'com.android.support:recyclerview-v7:26.1.0'

    // Design Support library
    implementation 'com.android.support:design:26.1.0'
}
```