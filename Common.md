## Resource directories

Create **_res/app_** for app-wide resources, and any other necessary directories for package-specific resources. Add following code to your app Gradle file:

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
### FloatingActionButton and RecyclerView

```xml
<FrameLayout
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1">

        <android.support.v7.widget.RecyclerView
            android:id="@+id/rv_list_id"
            android:layout_width="match_parent"
            android:layout_height="match_parent"/>

        <android.support.design.widget.FloatingActionButton
            android:id="@+id/fab_action_id"
            android:src="@drawable/ic_add"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="bottom|end"
            app:useCompatPadding="true"/>
</FrameLayout>
```