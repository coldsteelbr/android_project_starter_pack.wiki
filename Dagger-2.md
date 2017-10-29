**[Official docs](https://google.github.io/dagger/)**    
**[CodePath docs](https://github.com/codepath/android_guides/wiki/Dependency-Injection-with-Dagger-2)**

***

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