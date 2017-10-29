[[OD]](http://objectbox.io/documentation/)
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
    Box<MyEntity> provideBoxForMyEntity() {
        return mStore.boxFor(MyEntity.class);
    }

}
```