## Resource directories

Create "app" for app-wide resources, and any other necessary directories for package-specific resources. Add following code to you app Gradle file:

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

## Dagger 2

**app/build.gradle**
```gradle
dependencies {
....
    // Dagger 2
    compile "com.google.dagger:dagger:2.11"
    annotationProcessor "com.google.dagger:dagger-compiler:2.11"
    provided "javax.annotation:jsr250-api:1.0"
}
```
### Quick start
***app/dagger** (package)*
**AppModule.java**
```java
import android.app.Application;

import javax.inject.Singleton;

import dagger.Module;
import dagger.Provides;

@Module
public class AppModule {
    private Application mApplication;

    public AppModule(Application application){
        mApplication = application;
    }

    @Provides
    @Singleton
    Application provideApplication(){
        return mApplication;
    }
}
```
**AnyModule.java**
```java
@Module
public class AnyModule {
    private Something mSomething;
    private SomethingElse mSomethingElse;

    public AnyModule(MyApp application) {
        // Init the module
    }

    @Provides
    @Singleton
    SomeSingleton provideSomeSingleton() {
        return mSomeSingleton;
    }

    @Provides
    Something provideSomething() {
        return mSomething;
    }

    @Provides
    SomethingElse provideSomethingElse() {
        return mSomethingElse;
    }
}
```
**AppComponent.java**
```java
@Singleton
@Component(
        modules = {
                AppModule.class,
                AnyModule.class
        })
public interface AppComponent {
    void inject(MainActivity activity);
    void inject(AnyActivity activity);

}
```
**Application** (***MyApp.java***)
```java
public class MyApp extends Application {
    private AppComponent mAppComponent;

    @Override
    public void onCreate() {
        super.onCreate();

        mAppComponent = DaggerAppComponent.builder()
                .appModule(new AppModule(this))
                .anyModule(new AnyModule(this))
                .build();
    }

    public AppComponent getAppComponent() {
        return mAppComponent;
    }
}
```
**AndroidManifest**
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ...>

    <application
        android:allowBackup="true"
        android:name=".dagger.MyApp"
        ...
```

**Injection** (*MainActivity.java*)
```java
    ....
    @Inject
    MyClass mMyObject;
    ....
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
      
        ((MyApp) getApplication()).getAppComponent().inject(this);
       ...
}
```

## Object Box
**app/build.gradle**
```gradle
apply plugin: 'io.objectbox'
```

**Root build.gradle**
```gradle
buildscript {
    ....
    repositories {
        ....
        maven { url "http://objectbox.net/beta-repo/" }
    }
    dependencies {
        ....
        classpath "io.objectbox:objectbox-gradle-plugin:1.0.1"
    }
}
 
allprojects {
    repositories {
        ...
        maven { url "http://objectbox.net/beta-repo/" }
    }
}
```
Create at least one entity class, e.g.:
**MyEntity.java**
```java
@Entity
public class MyEntity{
    @Id long id;
    String content;
}
```
**Dagger 2 module for ObjectBox**
```java
@Module
public class ObjectBoxModule {
    private BoxStore mStore;

    public ObjectBoxModule(MyApp application) {
        mStore = MyObjectBox.builder().androidContext(application).build();
    }

    @Provides
    @Singleton
    BoxStore provideBoxStore() {
        return mStore;
    }

    @Provides
    Box<MyEntity> provideBoxForTMyEntity() {
        return mStore.boxFor(MyEntity.class);
    }

}
```
## ButterKnife
**app/build.gradle**
```gradle
dependencies {
....
    // ButterKnife
    compile 'com.jakewharton:butterknife:8.8.1'
    annotationProcessor 'com.jakewharton:butterknife-compiler:8.8.1'
}
```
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