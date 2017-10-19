# Resource directories

Create "app" for app-wide resources, and any other necessary directories for package-specific resources. Add following code to you app Gradle file:

**app/build.gradle**
```gradle
android {
...
    sourceSets {
        main {
            res.srcDirs = [
                    "src/main/res/app",
                    "src/main/res/flashlight"
            ]
        }
    }
}
```
Move resource folders to just created ones according to their purpose.